---
title: "Test Secure Remote Execution"
date: 2026-12-19
weight: 4
chapter: false
pre: "<b>5.6.4. </b>"
---

## Objectives

Verify that GitHub Actions can authenticate with AWS through OpenID Connect and execute remote commands on the GamePulse EC2 instance using AWS Systems Manager Run Command.

This test demonstrates a remote execution mechanism that does not require SSH keys or long-term AWS Access Keys.

## Step 1: Prepare the GitHub Actions workflow

The GamePulse repository contains a dedicated OIDC verification workflow:

```text
.github/workflows/test-aws-oidc.yml
```

The workflow is manually triggered through GitHub Actions and is restricted to the main branch.

It performs the following operations:

- Request a GitHub OIDC token.
- Assume the configured AWS IAM role.
- Verify the AWS identity.
- Submit a remote command through AWS Systems Manager.
- Wait for command completion.
- Retrieve the execution output.

## Step 2: Configure workflow permissions

The workflow requires the following GitHub Actions permissions:

```yaml
permissions:
  id-token: write
  contents: read
```

The `id-token: write` permission allows the workflow to request an OIDC token.

The `contents: read` permission provides read access to repository contents.

## Step 3: Configure temporary AWS credentials

The workflow uses the AWS credentials configuration action.

The following example illustrates the authentication configuration:

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::<AWS-ACCOUNT-ID>:role/gamepulse-github-deploy-role
    aws-region: ap-southeast-2
```

Replace the AWS account ID placeholder with the corresponding account ID.

The action exchanges the GitHub OIDC token for temporary AWS credentials through AWS STS.

## Step 4: Verify AWS identity

After authentication, execute:

```bash
aws sts get-caller-identity
```

This command returns information about the authenticated AWS identity, including the assumed role ARN.

Open the completed GitHub Actions workflow and inspect the **Verify AWS identity** step.

![Successful GitHub OIDC authentication](/images/25-github-oidc-authentication.png)

The successful result confirms that GitHub Actions can assume the configured IAM role.

## Step 5: Execute a remote command using Systems Manager

The workflow uses the AWS-managed `AWS-RunShellScript` document to execute verification commands on the GamePulse EC2 instance.

The following example illustrates the command execution process:

```bash
COMMAND_ID=$(aws ssm send-command \
  --instance-ids "<EC2-INSTANCE-ID>" \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["hostname","uptime","docker ps"]' \
  --query "Command.CommandId" \
  --output text)
```

Replace `<EC2-INSTANCE-ID>` with the target managed EC2 instance ID.

The remote commands perform basic infrastructure verification:

| Command | Purpose |
|---------|---------|
| hostname | Identify the target server |
| uptime | Verify operating system availability |
| docker ps | Inspect running application containers |

These commands do not modify the application or database.

## Step 6: Wait for command completion

Wait until the remote command completes successfully:

```bash
aws ssm wait command-executed \
  --command-id "$COMMAND_ID" \
  --instance-id "<EC2-INSTANCE-ID>"
```

Retrieve the command output:

```bash
aws ssm get-command-invocation \
  --command-id "$COMMAND_ID" \
  --instance-id "<EC2-INSTANCE-ID>" \
  --query "StandardOutputContent" \
  --output text
```

Inspect the **Test SSM Run Command** step in the completed GitHub Actions workflow.

![Successful Systems Manager remote execution](/images/26-ssm-remote-execution.png)

The output confirms that the workflow can remotely inspect the EC2 instance and its running Docker containers.

## Step 7: Evaluate the security improvement

The OIDC and Systems Manager combination provides several advantages compared with traditional SSH-based remote execution.

| Aspect | SSH-based execution | OIDC and Systems Manager |
|--------|---------------------|--------------------------|
| Authentication | SSH key | Temporary AWS credentials |
| Direct inbound SSH connection | Required | Not required |
| Access control | SSH and operating system permissions | IAM policies and trust relationships |
| Remote execution | SSH session | Systems Manager Run Command |
| Credential lifetime | Depends on SSH key management | Temporary AWS session |

Systems Manager Run Command is a privileged management capability and should be restricted to authorized workflows and target instances.

## Implementation scope

The current GamePulse application deployment workflow continues to use SSH for container updates.

The OIDC and Systems Manager workflow is implemented and verified separately as a secure remote execution test.

Migrating the complete deployment process to OIDC and Systems Manager is a potential future improvement rather than a completed feature of the current deployment.

## Expected result

The GitHub Actions verification workflow completes successfully.

GitHub Actions can authenticate with AWS using temporary credentials and execute authorized commands on the GamePulse EC2 instance through AWS Systems Manager.

This confirms the feasibility of an IAM-controlled remote execution mechanism without requiring SSH credentials for the tested workflow.