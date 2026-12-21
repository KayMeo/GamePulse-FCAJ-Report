---
title: "Week 10 Worklog"
weight: 10
chapter: false
pre: " <b>1.10. </b> "
---

### Week 10 Objectives:

- Complete the deployment of GamePulse on AWS.
- Configure infrastructure security and private database connectivity.
- Verify deployment automation and application availability.
- Evaluate infrastructure operating costs and monitoring.
- Prepare technical documentation and workshop materials.

### Tasks to be carried out this week:

| No. | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 1 | Finalize VPC, EC2, EBS and Security Group configuration | 19/12/2026 | 19/12/2026 | [Amazon VPC](https://000003.awsfcaj.com/), [Amazon EC2](https://000004.awsfcaj.com/) |
| 2 | Configure Amazon RDS PostgreSQL and restore the demonstration database | 19/12/2026 | 19/12/2026 | [Amazon RDS](https://000005.awsfcaj.com/) |
| 3 | Configure Amazon S3 and restricted EC2 IAM permissions | 19/12/2026 | 19/12/2026 | [IAM Roles for EC2](https://000048.awsfcaj.com/) |
| 4 | Deploy containers using Docker Compose and review the GitHub Actions/GHCR workflow | 19/12/2026 | 19/12/2026 | [GitHub Actions](https://docs.github.com/en/actions) |
| 5 | Verify Systems Manager, GitHub OIDC authentication and SSM Run Command | 19/12/2026 | 19/12/2026 | [AWS Systems Manager](https://000031.awsfcaj.com/), [GitHub OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) |
| 6 | Evaluate CloudFront and HTTPS deployment limitations | 19/12/2026 | 19/12/2026 | [Amazon CloudFront](https://000094.awsfcaj.com/) |
| 7 | Review CloudWatch alarms, SNS notifications and AWS Budgets | 19/12/2026 | 20/12/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/), [AWS Budgets](https://000007.awsfcaj.com/) |
| 8 | Verify website availability, API health and database connectivity | 19/12/2026 | 20/12/2026 | [GamePulse Repository](https://github.com/KayMeo/Project-GamePulse) |
| 9 | Create the AWS architecture diagram and estimate monthly infrastructure costs | 19/12/2026 | 20/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 10 | Prepare technical blogs and bilingual workshop documentation | 19/12/2026 | 20/12/2026 | [FCAJ Workshop Sample](https://workshop-sample.awsfcaj.com/) |
| 11 | Review infrastructure security, resource configuration and potential improvements | 21/12/2026 | 23/12/2026 (Planned) | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| 12 | Review technical documentation, screenshots and demonstration materials | 24/12/2026 | 25/12/2026 (Planned) | [FCAJ Workshop Sample](https://workshop-sample.awsfcaj.com/) |
| 13 | Configure DuckDNS, enable automatic HTTPS using Caddy and Let's Encrypt, and verify public API connectivity | 21/12/2026 | 21/12/2026 | [Caddy Automatic HTTPS](https://caddyserver.com/docs/automatic-https) |
| 14 | Export 1,000 RDS records into CSV on S3; register an AWS Glue Data Catalog table and test Athena queries | 21/12/2026 | 21/12/2026 | [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/) |

### Week 10 Achievements:

- Successfully deployed the GamePulse application on AWS.
- Configured an Amazon EC2 t3.small instance and a private Amazon RDS PostgreSQL database in the Sydney Region.
- Restored a demonstration dataset containing 1,000 games.
- Verified that the Gateway, Catalog, Analytics and Admin containers were running.
- Confirmed public website availability and successful Catalog and Analytics API health checks.
- Configured restricted Amazon S3 permissions using an EC2 IAM role.
- Verified secure remote access using AWS Systems Manager.
- Successfully tested GitHub OIDC authentication and SSM remote command execution in a dedicated workflow.
- Prepared infrastructure monitoring and cost management controls.
- Estimated the monthly infrastructure operating cost at USD 48.09.
- Prepared the AWS architecture diagram, technical blogs and bilingual workshop documentation.

- Verified HTTPS and snapshot analytics using Amazon Athena and AWS Glue Data Catalog; this is not an automated collection pipeline.

### Remaining planned activities:

- Complete the infrastructure and security configuration review.
- Identify practical improvements for security, reliability and cost efficiency.
- Review technical documentation and prepare the final project demonstration.