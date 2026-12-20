---
title: "Prerequisites"
date: 2026-12-19
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

Before starting this workshop, participants should prepare the following accounts, tools, and technical knowledge.

## AWS account

An active AWS account with sufficient permissions to create and configure the following resources:

- Amazon VPC and Security Groups.
- Amazon EC2 and Amazon EBS.
- Amazon RDS for PostgreSQL.
- Amazon S3.
- AWS IAM roles and policies.
- AWS Systems Manager.
- Amazon CloudWatch and Amazon SNS.

Throughout this workshop, AWS resources will be deployed in the Asia Pacific (Sydney) Region (ap-southeast-2).

Participants should also configure AWS Budgets to monitor estimated and actual resource costs.

## GitHub account

A GitHub account is required to access the GamePulse source code and configure the deployment workflow.

Project repository:

[GamePulse GitHub Repository](https://github.com/KayMeo/Project-GamePulse)

Participants should have permission to configure GitHub Actions, repository secrets, and container image access in their own repository or fork.

## Required tools

| Tool | Purpose |
|---|---|
| Web browser | Access the AWS Management Console and GitHub. |
| Git | Clone and manage the project source code. |
| SSH Client | Establish the initial connection to the EC2 instance. |
| Visual Studio Code | Review and modify configuration files. |
| AWS CLI v2 | Interact with AWS services and verify configurations when required. |

Docker Engine, Docker Compose, and PostgreSQL client tools will be installed on the EC2 instance during the workshop.

## Recommended knowledge

Participants should have a basic understanding of:

- Linux command-line operations.
- IP addresses, subnets, and network ports.
- Docker containers and Docker Compose.
- PostgreSQL databases.
- Git and GitHub Actions.
- AWS IAM roles and permissions.

Advanced knowledge of application development or data engineering is not required because this workshop focuses primarily on AWS infrastructure, deployment, and security.

## Security considerations

Before proceeding, ensure that:

- Multi-factor authentication (MFA) is enabled for the AWS account.
- The AWS root user is not used for routine deployment operations.
- Passwords, private keys, and access credentials are not committed to GitHub.
- Database credentials are stored in protected environment configuration files.
- SSH access is restricted to authorized sources.
- AWS account identifiers and sensitive information are hidden in public documentation.

## Cost considerations

This workshop provisions AWS resources that may incur charges.

The estimated monthly operating cost of the reference architecture is approximately $48.09 before discounts and promotional credits, based on the assumptions described in the previous section.

Participants should monitor resource usage throughout the workshop and remove unnecessary resources after completing the exercises.
