---
title: "Cleanup"
date: 2026-12-19
weight: 8
chapter: false
pre: "<b>5.8. </b>"
---

## Overview

AWS resources may continue to generate charges even when they are no longer actively used.

After completing the workshop, resources that are no longer required should be removed to prevent unnecessary infrastructure costs.

The following instructions describe the cleanup procedure for a dedicated GamePulse workshop environment.

{{% notice warning %}}
The GamePulse environment is currently retained for demonstration and project evaluation. Do not perform the following deletion steps while the application is still required.

Resource deletion may permanently remove application data, database records, and infrastructure configurations.
{{% /notice %}}

## Step 1: Back up important data

Before deleting any resources:

- Back up the PostgreSQL database.
- Preserve required Amazon S3 objects.
- Retain the application source code and deployment configuration.
- Securely preserve any required operational documentation.
- Verify that the backups can be restored.

Do not include production passwords or access credentials in publicly accessible backups.

## Step 2: Disable automated deployment

Open the GamePulse GitHub repository and review the deployment workflows.

Disable workflows or scheduled jobs that may attempt to deploy the application or access AWS resources after cleanup.

Remove obsolete deployment secrets when they are no longer required.

This prevents automated processes from attempting to interact with deleted infrastructure.

## Step 3: Stop application containers

Connect to the EC2 instance and navigate to the application directory:

```bash
cd /home/ubuntu/Project-GamePulse
```

Stop and remove the application containers:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod down
```

This command stops and removes the Compose application containers and associated default networks.

Named volumes are retained unless volume removal is explicitly requested.

Stopping application containers does not stop Amazon EC2 infrastructure charges.

## Step 4: Terminate the EC2 instance

1. Open the Amazon EC2 console.
2. Navigate to **Instances**.
3. Select the GamePulse EC2 instance.
4. Verify that all required data has been backed up.
5. Disable termination protection if it is enabled.
6. Select **Instance state > Terminate instance**.
7. Confirm the termination.

After termination, verify the following resources:

- Unattached EBS volumes.
- Unnecessary EBS snapshots.
- Unused Elastic IP addresses, if allocated.

Delete or release these resources only when they are no longer required.

Retained storage and allocated public IPv4 addresses may continue to generate charges.

## Step 5: Delete the Amazon RDS database

1. Open the Amazon RDS console.
2. Navigate to **Databases**.
3. Select `gamepulse-db`.
4. Disable deletion protection if it is enabled.
5. Select **Actions > Delete**.
6. Create a final snapshot if database retention is required.
7. Confirm the deletion.

Verify that the database has been deleted successfully.

Review retained manual snapshots and automated backups, as these resources may continue to generate storage charges.

Only delete retained backups after confirming that they are no longer required.

### Clean up the additional analytics resources

When the Athena environment is no longer needed, preserve required results, then remove the `game_summary` table and `gamepulse_analytics` database in Glue Data Catalog if dedicated to the project. Review any project-specific workgroup and objects in `athena-results/`. Removing catalog metadata does not delete S3 data. Do not remove shared catalogs or workgroups.

## Step 6: Clean up Amazon S3

1. Open the Amazon S3 console.
2. Select the dedicated GamePulse bucket.
3. Back up all required objects.
4. Empty the bucket if its contents are no longer needed.
5. Delete the bucket.

If bucket versioning is enabled, ensure that unnecessary object versions and delete markers are also removed.

Review incomplete multipart uploads and other retained storage before completing the cleanup.

Do not delete buckets or objects shared with other applications.

## Step 7: Remove monitoring resources

Review the monitoring resources created for GamePulse:

- Amazon CloudWatch alarms.
- Amazon CloudWatch log groups.
- Amazon SNS topics and subscriptions.
- Project-specific AWS Budgets.

Delete only resources dedicated to the retired GamePulse environment.

Shared monitoring resources and account-wide budget controls should be retained.

## Step 8: Remove IAM resources

After confirming that the application and automation workflows no longer require AWS access:

1. Remove the GamePulse EC2 IAM role and associated instance profile.
2. Remove the GitHub Actions deployment IAM role.
3. Detach and delete unused customer-managed IAM policies.
4. Remove obsolete GitHub deployment credentials.

Delete the GitHub OIDC Identity Provider only if no other IAM roles or projects depend on it.

AWS-managed IAM policies should not be deleted.

## Step 9: Clean up networking resources

Review the networking resources associated with GamePulse:

- Application security groups.
- Database security groups.
- DB subnet groups.
- Custom route tables.
- Dedicated subnets.
- Dedicated Internet Gateway and VPC resources, if applicable.

Remove only resources created exclusively for the workshop and no longer required by other services.

Do not delete the default VPC or shared networking infrastructure.

Some networking resources cannot be deleted until their dependent resources have been removed.

## Step 10: Verify remaining AWS costs

Open **AWS Billing and Cost Management**.

Review the following:

- Current AWS service usage.
- Remaining EC2 and EBS resources.
- Remaining RDS backups and snapshots.
- Amazon S3 storage.
- Allocated public IPv4 addresses.
- Monitoring and other retained resources.

Billing information may take time to reflect recent resource changes.

Continue reviewing the billing dashboard until all unintended recurring charges have been identified and resolved.

## Cleanup checklist

| Resource | Cleanup action |
|----------|----------------|
| Docker containers | Stop and remove |
| Amazon EC2 | Terminate instance |
| Amazon EBS | Review and remove unused volumes and snapshots |
| Amazon RDS | Delete database after backup |
| RDS snapshots | Retain or delete according to backup requirements |
| Amazon S3 | Back up, empty, and delete dedicated bucket |
| Athena / Glue Data Catalog | Preserve results, remove dedicated metadata and unneeded query results |
| Public IPv4 | Release unused allocated addresses |
| CloudWatch | Remove dedicated alarms and unnecessary logs |
| Amazon SNS | Remove dedicated topics and subscriptions |
| AWS Budgets | Review project-specific budgets |
| IAM roles and policies | Remove unused project-specific resources |
| GitHub OIDC | Remove only if no other projects depend on it |
| Networking | Remove unused dedicated resources |
| AWS Billing | Verify remaining usage and charges |

## Conclusion

Proper resource cleanup is an essential part of AWS infrastructure management.

Removing unused resources helps control cloud expenditure, reduce unnecessary security exposure, and maintain an organized AWS environment.

For the current GamePulse project, the deployed environment remains available for demonstration and evaluation. The cleanup procedure is documented for future use when the infrastructure is no longer required.