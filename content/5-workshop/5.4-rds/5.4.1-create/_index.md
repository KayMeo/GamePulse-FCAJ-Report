---
title: "Create a PostgreSQL Database"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

## Objectives

In this section, we create a managed PostgreSQL database using Amazon RDS to support the GamePulse application.

## Step 1: Open Amazon RDS

1. Sign in to the AWS Management Console.
2. Select the Asia Pacific (Sydney) region (`ap-southeast-2`).
3. Search for **RDS**.
4. Navigate to **Databases**.
5. Select **Create database**.

## Step 2: Configure the database engine

Select the following options:

- Database creation method: **Standard create**.
- Engine type: **PostgreSQL**.
- Engine version: **PostgreSQL 18.4**.
- DB instance identifier: `gamepulse-db`.

Configure the master database credentials and store them securely.

Do not include database passwords in source code or commit them to a Git repository.

## Step 3: Configure instance resources

The GamePulse database uses the following configuration:

| Parameter | Configuration |
|-----------|---------------|
| DB instance class | db.t4g.micro |
| Deployment option | Single-AZ |
| Storage type | General Purpose SSD (gp3) |
| Allocated storage | 20 GiB |
| Database engine | PostgreSQL |
| Region | ap-southeast-2 |

The selected instance class provides a cost-effective configuration for the current demonstration workload.

Single-AZ deployment is selected to reduce infrastructure costs. This configuration does not provide the same availability guarantees as a Multi-AZ deployment.

Under **Additional configuration**, set the initial database name to `gamepulse` to match the application's connection strings. Do not recreate an existing database.

## Step 4: Configure network connectivity

Under **Connectivity**, configure the following:

- Select the VPC containing the GamePulse EC2 instance.
- Select a DB subnet group containing private subnets.
- Set **Public access** to **No**.
- Use PostgreSQL port `5432`.
- Configure a security group that permits database connections from the application server.

Detailed security group configuration is covered in the next section.

## Step 5: Create and verify the database

Review the configuration and select **Create database**.

Wait until the database status changes to **Available**.

![GamePulse RDS database](/images/12-rds-database.png)

Open the database details and navigate to the **Configuration** tab to verify the selected engine, instance class, deployment option, and storage configuration.

![RDS database configuration](/images/13-rds-configuration.png)

## Expected result

The `gamepulse-db` RDS instance is available and ready to accept authorized PostgreSQL connections from the application environment.

At this stage, the database infrastructure has been provisioned. Network connectivity and application data are verified in the following sections.