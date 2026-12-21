---
title: "Architecture and Overview"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

## Overview

GamePulse is a web-based platform designed to provide video game discovery, price tracking, and analytical information.

In this workshop, we will deploy a containerized GamePulse application on AWS using Amazon EC2, Amazon RDS for PostgreSQL, and Amazon S3. The infrastructure is designed to balance deployment simplicity, security, and operational cost for a small-scale application.

## Architecture

![GamePulse AWS Architecture](/images/gamepulse-aws-architecture.png)

The architecture is deployed in the Asia Pacific (Sydney) Region (ap-southeast-2).

### Main components

| Component | Purpose |
|---|---|
| Amazon VPC | Provides network isolation for application and database resources. |
| Amazon EC2 | Hosts the containerized application using Docker Compose. |
| Amazon EBS | Provides persistent block storage for the EC2 instance. |
| Amazon RDS | Provides a managed PostgreSQL database in a private network. |
| Amazon S3 | Stores raw data and archived datasets. |
| Internet Gateway | Enables Internet connectivity for the public subnet. |
| Security Groups | Control network access to EC2 and RDS. |
| AWS IAM | Manages permissions and access to AWS resources. |
| AWS STS | Provides temporary AWS credentials. |
| AWS Systems Manager | Supports secure remote instance management. |
| Amazon CloudWatch | Monitors infrastructure metrics and alarms. |
| Amazon SNS | Delivers operational notifications. |
| AWS Budgets | Supports cost monitoring and budget alerts. |
| AWS Glue Data Catalog | Stores table metadata for snapshots in Amazon S3. |
| Amazon Athena | Queries snapshot data in S3 using SQL. |
| GitHub Actions | Automates application validation, image builds, and deployment. |
| GitHub Container Registry | Stores application container images. |

### Individual report scope

This report focuses on Amazon EC2, Amazon RDS and AWS IAM, with their supporting networking, deployment and management configurations. The diagram represents the overall team project, including the additional analytics path verified on December 21, 2026: a 1,000-game PostgreSQL snapshot exported to S3, registered in Glue Data Catalog and queried with Athena. Athena does not connect directly to RDS in this implementation, and snapshot refresh is not automated.

## Application architecture

The application runs on an Amazon EC2 t3.small instance using Docker Compose.

The application consists of:

- Caddy Gateway and Vue.js frontend.
- Catalog API.
- Analytics API.
- Admin API.
- Python data collection and processing pipeline, enabled separately when required.

Caddy acts as the entry point for incoming web requests and forwards API requests to the appropriate backend services.

Backend services communicate with Amazon RDS through PostgreSQL connections on TCP port 5432. The database is not publicly accessible.

## Deployment and security

The `deploy.yml` workflow defines image builds, publishing to GitHub Container Registry, and EC2 updates through SSH. The demonstration was verified with images prepared on EC2; the complete deployment workflow is not claimed as verified end-to-end.

A separate GitHub Actions workflow verifies AWS authentication through OpenID Connect (OIDC) and remote command execution through AWS Systems Manager.

This verification demonstrates an alternative approach to deployment using temporary AWS credentials and managed remote access instead of long-lived AWS access keys.

## Estimated operating cost

The following estimate was prepared using AWS Pricing Calculator for a monthly operating scenario.

![AWS Monthly Cost Estimate](/images/gamepulse-aws-cost-estimate.png)

| Service | Estimated monthly cost |
|---|---:|
| Amazon EC2 and EBS | $22.15 |
| Amazon RDS and storage | $21.01 |
| Amazon S3 | $0.13 |
| AWS Data Transfer | $1.14 |
| Public IPv4 address | $3.65 |
| **Total estimated cost** | **$48.09** |

The estimate assumes continuous operation for approximately 730 hours per month, 30 GB of EC2 storage, 20 GB of database storage, and 5 GB of S3 Standard storage.

The total is taken directly from AWS Pricing Calculator. Minor differences between individual costs and the total may occur due to rounding.

This estimate excludes promotional credits, discounts, additional monitoring charges, notification charges, and other usage-dependent costs.

The baseline estimate predates the Athena/Glue verification and excludes any resulting Athena query or Glue Data Catalog charges.

## Workshop objectives

After completing this workshop, participants will be able to:

- Configure network isolation using Amazon VPC and Security Groups.
- Provision and prepare an Amazon EC2 instance.
- Configure a private Amazon RDS PostgreSQL database.
- Deploy a containerized application using Docker Compose.
- Configure IAM permissions and AWS Systems Manager.
- Verify GitHub OIDC authentication and secure remote execution.
- Validate the deployed infrastructure and application.
- Clean up AWS resources to avoid unnecessary charges.

## Architecture limitations

This architecture is intended for a small-scale demonstration environment.

The deployment uses a single EC2 instance and a Single-AZ RDS database. Therefore, it does not provide automatic application scaling or high availability.

The demonstration website is accessible over HTTPS at https://pjgamepulse.duckdns.org. Caddy provides automatic TLS certificate management through Let's Encrypt, while DuckDNS provides domain resolution. Additional security and availability controls remain potential production improvements.