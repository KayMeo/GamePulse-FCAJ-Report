---
title: "Configure EC2 IAM Role"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.6.1. </b>"
---

## Objectives

Configure an IAM role that allows the GamePulse EC2 instance to interact with authorized AWS services without storing long-term AWS access keys on the application server.

## Step 1: Create an IAM role

1. Open the AWS Management Console.
2. Navigate to **IAM > Roles**.
3. Select **Create role**.
4. Select **AWS service** as the trusted entity type.
5. Select **EC2** as the use case.
6. Continue to the permissions configuration.

The EC2 service is allowed to assume the role and obtain temporary AWS credentials.

## Step 2: Configure Systems Manager permissions

Attach the following AWS managed policy:

```text
AmazonSSMManagedInstanceCore
```

This policy provides the permissions required for the SSM Agent to communicate with AWS Systems Manager.

It enables supported management capabilities such as Session Manager and Run Command.

## Step 3: Create a custom Amazon S3 policy

GamePulse uses Amazon S3 to store raw collected data and database archive files.

Instead of granting unrestricted Amazon S3 access, create a custom IAM policy that limits access to the required bucket and object prefixes.

Navigate to **IAM > Policies > Create policy** and select the JSON editor.

The following policy represents the S3 permissions used by GamePulse:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::gamepulse-data-prod",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "raw/*",
            "dumps/*"
          ]
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::gamepulse-data-prod/raw/*",
        "arn:aws:s3:::gamepulse-data-prod/dumps/*"
      ]
    }
  ]
}
```

For another deployment, replace the bucket name with the corresponding Amazon S3 bucket.

The policy grants the following permissions:

| Permission | Purpose |
|------------|---------|
| s3:ListBucket | List objects under authorized prefixes |
| s3:GetObject | Retrieve authorized objects |
| s3:PutObject | Upload objects to authorized locations |

The policy does not grant unrestricted S3 access or object deletion permissions.

## Step 4: Attach the IAM role to EC2

After creating the IAM role and attaching the required policies:

1. Navigate to **EC2 > Instances**.
2. Select the GamePulse EC2 instance.
3. Select **Actions > Security > Modify IAM role**.
4. Select the configured IAM role.
5. Save the changes.

For an existing deployment, verify the attached role instead of replacing it.

## Step 5: Verify IAM permissions

Open the IAM role associated with the GamePulse EC2 instance.

Review the attached permissions policies.

![GamePulse EC2 IAM role](/images/19-ec2-iam-role.png)

Open the custom Amazon S3 policy and inspect its JSON configuration.

![GamePulse restricted S3 policy](/images/20-ec2-s3-policy.png)

Verify from EC2 using AWS CLI v2 (without entering long-lived access keys). Use the authorized bucket and prefix:

```bash
aws sts get-caller-identity --region ap-southeast-2
aws s3 ls "s3://<BUCKET-NAME>/raw/" --region ap-southeast-2
```

Replace `<BUCKET-NAME>` with your own bucket. Expect an assumed-role identity and an object listing under the permitted prefix; do not publish real account IDs or role ARNs in screenshots.

## Security considerations

Using an EC2 IAM role allows applications and supported AWS SDKs to obtain temporary credentials through the EC2 instance profile.

This approach avoids the need to manually distribute long-term AWS access keys to the application server.

Restricting the S3 policy to specific actions, resources, and object prefixes also reduces the potential impact of unauthorized access.

## Expected result

The GamePulse EC2 instance has an associated IAM role with permissions for AWS Systems Manager and restricted Amazon S3 operations.

The configured role supports application and infrastructure management while following the principle of least privilege.