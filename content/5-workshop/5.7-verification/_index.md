---
title: "System Verification and Evaluation"
date: 2026-12-19
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

## Objectives

Verify the functionality, connectivity, security, and operational status of the GamePulse platform after deployment on AWS.

This section also evaluates infrastructure costs, current limitations, and potential improvements.

## Step 1: Verify public application access

Open a web browser and access the public address of the GamePulse EC2 instance:

```text
https://pjgamepulse.duckdns.org
```

Verify the following functionality:

- The GamePulse homepage loads successfully.
- Game information is displayed.
- Users can browse the available game catalog.
- The frontend can communicate with the backend services.

![GamePulse deployed website](/images/27-gamepulse-website.png)

The successful display of application data demonstrates the integration between the frontend, Caddy gateway, backend services, and Amazon RDS.

## Step 2: Verify backend API availability

Connect to the EC2 instance through AWS Systems Manager Session Manager.

Execute the following commands to verify the Catalog and Analytics services through the gateway:

```bash
curl -i https://pjgamepulse.duckdns.org/api/catalog/health

curl -i https://pjgamepulse.duckdns.org/api/analytics/health
```

Both endpoints are expected to return an HTTP 200 response.

![GamePulse API health checks](/images/28-api-health-check.png)

The successful responses confirm that the gateway can route requests to the internal backend services.

These health checks verify service availability but do not replace comprehensive application or performance testing.

### Check logs and failure conditions

Review recent logs without changing resources:

```bash
cd /home/ubuntu/Project-GamePulse
docker compose -f docker-compose.prod.yml --env-file .env.prod logs --tail=50 gateway catalog analytics
```

Look for database connectivity or routing errors. In the verified deployment, both Catalog and Analytics returned `status: ok`, `database: connected`. In a separate lab, incorrect DNS or blocked TCP 443 can cause HTTPS failure; inspect DNS, security groups and Caddy logs before changing configurations. Do not deliberately interrupt the demonstration environment to test failures.

## Step 3: Verify infrastructure monitoring

Amazon CloudWatch is used to monitor the AWS infrastructure and provide operational visibility.

To inspect the configured alarms:

1. Open the Amazon CloudWatch console.
2. Navigate to **Alarms > All alarms**.
3. Review the configured GamePulse alarms.
4. Inspect their current states and alarm conditions.

![GamePulse CloudWatch alarms](/images/29-cloudwatch-alarms.png)

CloudWatch alarms help administrators identify potential infrastructure issues when monitored metrics exceed configured thresholds.

Amazon SNS can deliver notifications associated with configured alarm actions.

AWS Budgets is also used to support infrastructure cost monitoring.

## Step 4: Summarize system verification

The following table summarizes the verification activities performed during the workshop.

| Component | Verification | Result |
|-----------|--------------|--------|
| Amazon EC2 | Instance and operating system availability | Passed |
| Amazon RDS | PostgreSQL connectivity and authentication | Passed |
| Database | Restored schemas and game records | Passed |
| Docker Compose | Production container configuration | Passed |
| Gateway | Public application access | Passed |
| Catalog API | Health endpoint | Passed |
| Analytics API | Health endpoint | Passed |
| Admin service | Container status | Passed |
| EC2 IAM Role | Attached policies and restricted S3 permissions | Configured |
| AWS Systems Manager | Managed node and Session Manager access | Passed |
| GitHub OIDC | Temporary AWS credential authentication | Passed |
| SSM Run Command | Remote command execution | Passed |
| Amazon CloudWatch | Infrastructure alarm configuration | Configured |
| Amazon Athena / AWS Glue Data Catalog | SQL queries over an S3 snapshot | Passed (December 21, 2026) |

The results demonstrate that the primary GamePulse application components have been successfully integrated and deployed on AWS.

## Step 5: Evaluate infrastructure costs

The estimated monthly infrastructure cost was calculated using AWS Pricing Calculator for the Asia Pacific (Sydney) region.

![GamePulse monthly AWS cost estimate](/images/gamepulse-aws-cost-estimate.png)

The estimated costs are summarized below:

| AWS resource | Estimated monthly cost |
|--------------|-----------------------:|
| Amazon EC2 and EBS | $22.15 |
| Amazon RDS and storage | $21.01 |
| Public IPv4 address | $3.65 |
| AWS data transfer | $1.14 |
| Amazon S3 | $0.13 |
| **Total estimated monthly cost** | **$48.09** |

The estimate assumes approximately 730 operating hours per month.

Amazon EC2 and Amazon RDS represent the largest infrastructure expenses.

The selected instance classes and Single-AZ database deployment provide a cost-conscious environment suitable for the current demonstration workload.

The estimate is based on the configured usage assumptions and does not represent an actual AWS invoice. Additional usage, monitoring, backups, taxes, or other services may affect the final monthly cost.

Individual displayed amounts may differ slightly from the calculator total due to rounding.

This is the baseline estimate prepared before the Athena/Glue test; it excludes additional query and catalog costs.

## Step 6: Evaluate security

The GamePulse deployment implements several security measures:

- Private Amazon RDS connectivity.
- Security group restrictions between EC2 and RDS.
- Separate database credentials for application services.
- Restricted production environment file permissions.
- IAM-based Amazon S3 access.
- AWS Systems Manager administrative access.
- GitHub OIDC authentication for the dedicated verification workflow.
- Internal networking for backend application containers.
- Public HTTPS, HTTP-to-HTTPS redirection and HSTS through Caddy.

These measures establish a security foundation appropriate for the current project scope.

## Step 7: Identify current limitations

Although the deployment is operational, several limitations remain.

| Limitation | Description |
|------------|-------------|
| Single EC2 instance | Application availability depends on one server |
| Single-AZ RDS | Database deployment does not provide Multi-AZ failover |
| Database certificate verification | Encrypted connections are required, but full certificate and hostname verification is not enforced |
| SSH-based deployment | The primary deployment workflow still uses SSH |
| Optional data collection | The collection pipeline is not continuously enabled by default |
| Limited performance validation | Large-scale load testing has not been performed |

These limitations reflect the project's current demonstration scope and infrastructure budget.

## Step 8: Identify potential improvements

Future improvements may include:

- Introduce a load balancer and additional application instances.
- Evaluate Amazon RDS Multi-AZ deployment.
- Implement full PostgreSQL certificate verification.
- Migrate the primary deployment workflow from SSH to OIDC and Systems Manager.
- Improve centralized secret management using AWS Secrets Manager.
- Expand CloudWatch monitoring and application logging.
- Conduct application load testing and capacity evaluation.
- Optimize infrastructure resources based on observed usage.

These improvements should be evaluated according to application requirements and available infrastructure budget.

## Step 9: Verify HTTPS deployment

On December 21, 2026, HTTPS was successfully enabled using DuckDNS, Caddy, and Let's Encrypt.

| Verification | Result |
|---|---|
| Public HTTPS access | 200 OK |
| HTTP-to-HTTPS redirection | 308 Permanent Redirect |
| TLS certificate | Let's Encrypt – Successfully issued |
| Catalog API | OK – Database connected |
| Analytics API | OK – Database connected |
| HSTS security header | Enabled |
| Automatic certificate renewal | Configured |

The public website is available at [GamePulse](https://pjgamepulse.duckdns.org).

This solution provides encrypted public access without requiring additional AWS services or paid domain registration.

## Step 10: Verify the team's analytics integration

On December 21, 2026, the team exported 1,000 records from the PostgreSQL `marts.game_summary` table to a 15-column CSV (98,582 bytes) and uploaded it to the S3 prefix `raw/athena/game_summary/`. The `gamepulse_analytics.game_summary` table was registered in AWS Glue Data Catalog and queried in Amazon Athena. Query results were stored under a separate `athena-results/` prefix.

| Verification | Result |
|---|---|
| CSV export from RDS | 1,000 records |
| S3 snapshot upload | Passed |
| Glue metadata table | Created |
| Athena queries | Two top-10 queries passed |

This is a manually exported snapshot, not a direct Athena connection to RDS. No Glue crawler or automatic refresh was deployed. This section records team integration; the individual workshop focuses on EC2, RDS and IAM.

## Conclusion

The GamePulse platform has been successfully deployed and integrated on AWS.

Amazon EC2 provides the application hosting environment, Amazon RDS provides managed PostgreSQL storage, and Amazon S3 supports raw data and archive storage.

AWS IAM, Systems Manager, CloudWatch, and GitHub OIDC provide additional security, management, and monitoring capabilities.

The workshop demonstrates a functional cloud deployment that balances infrastructure cost, operational simplicity, and security while providing a foundation for future improvements.