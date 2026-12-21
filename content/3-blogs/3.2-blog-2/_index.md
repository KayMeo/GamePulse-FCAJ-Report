---
title: "Secure CI/CD with GitHub OIDC"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Introduction

Continuous Integration and Continuous Deployment (CI/CD) automate software validation, packaging, and delivery. However, deployment automation introduces security challenges, particularly when a CI/CD platform needs access to cloud infrastructure.

Traditional approaches often rely on long-lived access keys or SSH credentials stored as repository secrets. If compromised, these credentials can be misused until they are revoked or expire.

OpenID Connect (OIDC) provides an alternative authentication mechanism. GitHub Actions can request an identity token, and AWS Security Token Service (STS) can exchange that identity for temporary AWS credentials when the request satisfies an IAM role's trust policy.

In GamePulse, GitHub Actions manages application testing, container image publishing, and deployment. A separate workflow has also been used to validate GitHub OIDC federation and remote command execution through AWS Systems Manager.

This article examines the authentication architecture, workflow permissions, IAM trust relationships, and verification results.

## 1. GamePulse CI/CD Architecture

The GamePulse repository contains several GitHub Actions workflows responsible for validating the application and preparing deployment artifacts.

The principal components are:

- **GitHub Actions:** Executes CI/CD workflows.
- **GitHub Container Registry (GHCR):** Stores application container images.
- **AWS IAM:** Defines which GitHub identities may assume AWS roles.
- **AWS STS:** Issues temporary credentials after successful federation.
- **AWS Systems Manager (SSM):** Supports remote administration and command execution on EC2.
- **Amazon EC2:** Runs the deployed containers.

The CI/CD pipeline separates application validation from deployment activities.

The main deployment workflow is manually triggered using `workflow_dispatch`. It invokes frontend, backend service, and data pipeline validation workflows before publishing container images to GHCR.

The production deployment workflow currently uses SSH to execute Docker Compose commands on EC2.

A separate OIDC testing workflow demonstrates AWS role assumption and SSM Run Command execution.

These two workflows must not be confused: successful OIDC testing does not automatically mean that the main deployment workflow has been migrated away from SSH.

## 2. Security Problems with Long-Lived Credentials

A traditional deployment pipeline may authenticate to AWS using an access key ID and secret access key.

Such credentials can create several security risks:

1. Credentials remain usable until expiration or revocation.
2. Accidental disclosure can provide unauthorized cloud access.
3. Key rotation requires additional operational work.
4. Excessively broad IAM permissions increase the impact of compromise.

SSH-based deployment has similar concerns regarding the protection and rotation of private keys.

Although GitHub Actions Secrets provide controlled storage, reducing the number of persistent credentials is preferable when a suitable identity federation mechanism is available.

OIDC addresses AWS authentication without requiring static AWS access keys in the repository.

It does not automatically eliminate unrelated credentials such as database passwords, container registry credentials, or SSH keys used by a separate deployment workflow.

## 3. How GitHub OIDC Federation Works

GitHub provides an OIDC identity provider for eligible GitHub Actions jobs.

The authentication process follows these steps:

1. A GitHub Actions job starts with permission to request an OIDC identity token.
2. GitHub issues a signed token containing claims about the workflow identity.
3. The AWS IAM role's trust policy evaluates those claims.
4. When the trust policy matches, AWS STS allows the role to be assumed.
5. The workflow receives temporary AWS credentials.
6. AWS API requests are authorized according to the assumed role's permissions.

```text
GitHub Actions
      |
      | Request OIDC token
      v
GitHub OIDC Provider
      |
      | Signed identity token
      v
AWS IAM + AWS STS
      |
      | Validate trust conditions
      v
Temporary AWS Credentials
      |
      v
AWS Systems Manager
      |
      | Run Command
      v
Amazon EC2
```

This approach removes the need to store long-lived AWS access keys in GitHub Actions for the federated workflow.

![AWS IAM Identity provider for GitHub OIDC](/images/22-github-oidc-provider.png)

## 4. IAM Trust Policy

Creating an IAM OIDC identity provider is only the first part of the configuration.

An IAM role also requires a trust policy defining which GitHub Actions identities may assume that role.

A restricted trust policy can use the repository, branch, token audience, and identity provider as conditions.

The following example limits access to the `main` branch of the GamePulse repository.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:KayMeo/Project-GamePulse:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

`ACCOUNT_ID` is a placeholder and must be replaced with the appropriate AWS account identifier when configuring the actual role.

The `aud` condition ensures that the token is intended for AWS STS.

The `sub` condition restricts role assumption to the specified GitHub repository and branch identity.

The IAM role must also have a separate permissions policy defining which AWS operations the workflow can execute. A trust policy alone does not authorize SSM commands or other AWS API operations.

For secure remote execution, permissions should be limited to the required managed instances, SSM documents, and command operations whenever supported by the relevant IAM resources and conditions.

![IAM role trust relationship with sensitive identifiers hidden](/images/24-github-oidc-trust-policy.png)

## 5. Configuring GitHub Actions for OIDC

The GamePulse repository includes a separate workflow:

```text
.github/workflows/test-aws-oidc.yml
```

This workflow was created specifically to verify AWS federation and Systems Manager remote execution.

The essential authentication configuration is:

```yaml
name: Test AWS OIDC

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  test-oidc:
    runs-on: ubuntu-latest

    if: github.ref == 'refs/heads/main'

    steps:
      - name: Authenticate with AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::ACCOUNT_ID:role/DEPLOY_ROLE
          aws-region: ap-southeast-2

      - name: Verify AWS identity
        run: aws sts get-caller-identity
```

The example replaces the real role ARN with placeholders.

The permission:

```yaml
id-token: write
```

allows the workflow to request an OIDC token.

It does not grant direct write access to AWS. AWS access still depends on the IAM role's trust policy and attached permissions.

The `aws-actions/configure-aws-credentials` action exchanges the GitHub OIDC identity for temporary credentials.

The subsequent `aws sts get-caller-identity` command verifies which AWS identity the workflow successfully assumed.

## 6. Secure Remote Execution with Systems Manager

After successful authentication, GamePulse tested remote command execution using AWS Systems Manager Run Command.

Instead of opening an SSH connection from the GitHub runner, the workflow sends an authorized command request to SSM.

The relevant command pattern is:

```bash
COMMAND_ID=$(aws ssm send-command \
  --instance-ids INSTANCE_ID \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["hostname","uptime","docker ps"]' \
  --query 'Command.CommandId' \
  --output text)

aws ssm wait command-executed \
  --command-id "$COMMAND_ID" \
  --instance-id INSTANCE_ID
```

The instance identifier is represented by `INSTANCE_ID` rather than an actual production value.

The test checks the managed instance's hostname, uptime, and running Docker containers.

After execution, the workflow retrieves the command result using:

```bash
aws ssm get-command-invocation \
  --command-id "$COMMAND_ID" \
  --instance-id INSTANCE_ID \
  --query StandardOutputContent \
  --output text
```

For this mechanism to work, EC2 must be registered as an SSM managed node, have a functioning SSM Agent, appropriate instance permissions, and network connectivity to the required AWS Systems Manager endpoints.

Successful Run Command execution demonstrates that the workflow can authenticate to AWS and request remote operations without creating an SSH session.

It does not prove that every production deployment step has been migrated to SSM.

![GitHub Actions OIDC test workflow completed successfully](/images/25-github-oidc-authentication.png)

![AWS Systems Manager command execution result](/images/26-ssm-remote-execution.png)

## 7. Current Deployment Workflow

The production workflow is located at:

```text
.github/workflows/deploy.yml
```

It performs three main stages:

1. Run application validation workflows.
2. Build and publish container images to GHCR.
3. Connect to EC2 through SSH and update Docker Compose services.

The deployment command executes operations equivalent to:

```bash
git pull --ff-only origin main

docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  pull

docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  up -d --remove-orphans --wait
```

This workflow demonstrates an operational CI/CD deployment path.

However, it still depends on SSH-related GitHub secrets.

Consequently, the GamePulse security evaluation distinguishes between:

- **Implemented production deployment:** GitHub Actions, GHCR, SSH, and Docker Compose.
- **Successfully validated AWS federation:** GitHub OIDC, AWS STS, and SSM Run Command.
- **Future improvement:** Migrating the complete production deployment workflow to an appropriately restricted OIDC and SSM approach.

## 8. Verification Results

The OIDC smoke test completed successfully.

The verified capabilities include:

- GitHub Actions requesting an OIDC identity token.
- AWS STS accepting role assumption.
- The workflow obtaining temporary AWS credentials.
- Systems Manager receiving a remote command request.
- EC2 executing diagnostic commands.
- GitHub Actions retrieving command execution output.

The results demonstrate that federated AWS authentication and SSM remote execution are technically feasible for the GamePulse infrastructure.

The test does not establish that every deployment operation, credential, or production workflow has already been converted.

## 9. Lessons Learned

OIDC improves CI/CD security by reducing dependence on static AWS access keys.

However, secure federation requires more than enabling an identity provider.

Trust policies must be restricted, permissions must follow least-privilege principles, workflow identities must be controlled, and the remote execution mechanism must be verified.

The GamePulse implementation demonstrates both a functional SSH-based deployment pipeline and a validated foundation for a more secure AWS-native deployment mechanism.

The next improvement is to integrate OIDC and SSM into the main deployment workflow, remove unnecessary SSH credentials, and introduce stronger deployment auditing and rollback controls.

## References

1. [GitHub Docs – Configuring OpenID Connect in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
2. [AWS – Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
3. [AWS – Running commands using Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/running-commands-console.html)
4. [GamePulse – OIDC Test Workflow](https://github.com/KayMeo/Project-GamePulse/blob/main/.github/workflows/test-aws-oidc.yml)
5. [GamePulse – Deployment Workflow](https://github.com/KayMeo/Project-GamePulse/blob/main/.github/workflows/deploy.yml)
