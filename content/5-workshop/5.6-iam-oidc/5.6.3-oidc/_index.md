---
title: "Configure GitHub OIDC Federation"
date: 2026-12-19
weight: 3
chapter: false
pre: "<b>5.6.3. </b>"
---

## Objectives

Establish identity federation between GitHub Actions and AWS using OpenID Connect (OIDC).

This configuration allows authorized GitHub Actions workflows to obtain temporary AWS credentials without storing long-term AWS Access Keys in GitHub repository secrets.

## Step 1: Create an OIDC identity provider

1. Open the AWS Management Console.
2. Navigate to **IAM > Identity providers**.
3. Select **Add provider**.
4. Select **OpenID Connect** as the provider type.
5. Configure the following values:

| Parameter | Value |
|-----------|-------|
| Provider URL | https://token.actions.githubusercontent.com |
| Audience | sts.amazonaws.com |

6. Select **Add provider**.

If the GitHub OIDC provider already exists in the AWS account, reuse the existing provider.

![GitHub OIDC identity provider](/images/22-github-oidc-provider.png)

## Step 2: Create an IAM role for GitHub Actions

Navigate to **IAM > Roles > Create role**.

Configure the trusted entity:

- Trusted entity type: **Web identity**.
- Identity provider: `token.actions.githubusercontent.com`.
- Audience: `sts.amazonaws.com`.

Configure the role name:

```text
gamepulse-github-deploy-role
```

This role is used by authorized GitHub Actions workflows to obtain temporary AWS credentials.

## Step 3: Configure role permissions

The GitHub Actions role requires permissions to perform the authorized AWS operations.

For the GamePulse remote execution test, the relevant Systems Manager actions include:

| Action | Purpose |
|--------|---------|
| ssm:SendCommand | Submit a remote command |
| ssm:GetCommandInvocation | Retrieve command execution status and output |

The command submission permission should be restricted to the intended EC2 instance and authorized SSM document wherever supported.

Some status retrieval operations require a wildcard resource because they do not support resource-level permissions.

The role does not require unrestricted administrative access.

Review the permissions associated with the GamePulse GitHub Actions role.

![GitHub Actions IAM role permissions](/images/23-github-oidc-role.png)

## Step 4: Configure the trust relationship

The IAM role trust policy determines which external identities are permitted to assume the role.

The following example restricts access to the GamePulse repository and its main branch:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<AWS-ACCOUNT-ID>:oidc-provider/token.actions.githubusercontent.com"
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

Replace `<AWS-ACCOUNT-ID>` with the corresponding AWS account ID.

The trust policy contains two important conditions:

- `aud` validates the intended token audience.
- `sub` restricts the trusted GitHub identity to the specified repository and branch.

Open the **Trust relationships** tab of the configured IAM role to verify the deployed policy.

![GitHub OIDC trust relationship](/images/24-github-oidc-trust-policy.png)

## Step 5: Understand the authentication process

The authentication process operates as follows:

1. An authorized GitHub Actions workflow requests an OIDC token.
2. GitHub issues a signed identity token.
3. AWS Security Token Service validates the token against the configured identity provider and trust policy.
4. AWS STS issues temporary credentials for the IAM role.
5. The workflow uses these credentials to perform authorized AWS operations.
6. The temporary credentials expire after their configured lifetime.

This mechanism removes the requirement to maintain long-term AWS Access Keys for the OIDC-enabled workflow.

## Security considerations

The IAM trust policy and permissions policy serve different purposes.

The trust policy controls who can assume the role, while the permissions policy controls which AWS operations can be performed after the role is assumed.

Both policies should be restricted according to the principle of least privilege.

The OIDC configuration should also be combined with appropriate repository access controls and branch protection.

## Expected result

GitHub Actions can establish a trusted identity relationship with AWS and obtain temporary credentials for the configured IAM role.

The authentication mechanism is ready for verification through a dedicated GitHub Actions workflow.