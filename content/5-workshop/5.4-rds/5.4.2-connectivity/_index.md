---
title: "Configure Database Connectivity"
date: 2026-12-19
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

## Objectives

Configure secure network connectivity between the GamePulse EC2 instance and the Amazon RDS PostgreSQL database without exposing the database directly to the public Internet.

## Step 1: Verify the database network configuration

1. Open the Amazon RDS console.
2. Navigate to **Databases**.
3. Select `gamepulse-db`.
4. Open the **Connectivity & security** tab.

The database is deployed within the application VPC and uses private network connectivity.

Record the RDS endpoint and PostgreSQL port for application configuration.

The default PostgreSQL port is `5432`.

## Step 2: Configure EC2 connectivity

Amazon RDS supports automatic connectivity configuration with an EC2 instance.

To establish this connection:

1. Select the RDS database.
2. Open the **Actions** menu.
3. Select **Set up EC2 connection**.
4. Select the GamePulse EC2 instance.
5. Confirm the configuration.

AWS can create and associate the required security groups to establish communication between the EC2 instance and the database.

The GamePulse environment uses the following security groups:

| Security Group | Purpose |
|----------------|---------|
| ec2-rds-1 | Allows the EC2 instance to connect to RDS |
| rds-ec2-1 | Allows authorized PostgreSQL connections from EC2 |

![RDS connectivity configuration](/images/14-rds-connectivity.png)

## Step 3: Verify the database security group

Navigate to **EC2 > Security Groups** and select `rds-ec2-1`.

Verify that the inbound rule contains the following configuration:

| Parameter | Value |
|-----------|-------|
| Type | PostgreSQL |
| Protocol | TCP |
| Port | 5432 |
| Source | ec2-rds-1 |

![RDS security group inbound rule](/images/05-rds-security-group.png)

Using a security group as the source allows the database to accept connections from authorized EC2 network interfaces without relying on a fixed application server IP address.

The database security group should not allow PostgreSQL connections from `0.0.0.0/0`.

## Step 4: Configure database authentication

GamePulse uses PostgreSQL database credentials for application authentication.

IAM Database Authentication is not enabled in the current deployment.

Application database credentials are stored in the production environment configuration rather than being embedded directly in application source code.

The application uses separate database connection settings for its services.

## Expected result

The EC2 application server can communicate with Amazon RDS over TCP port `5432` through the private VPC network.

Database connectivity is restricted through security groups, and the RDS instance does not require direct public Internet access.