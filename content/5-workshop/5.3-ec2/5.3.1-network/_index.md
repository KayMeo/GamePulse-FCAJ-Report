---
title: "Configure VPC and Security Groups"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

## Overview

Amazon Virtual Private Cloud (Amazon VPC) provides an isolated network environment for the GamePulse application.

The application server is placed in a public subnet to provide Internet access, while the Amazon RDS database is placed in a private subnet to prevent direct public access.

In this section, we will configure the network infrastructure and Security Groups required for communication between the application and database.

## 1. Configure the VPC

1. Sign in to the AWS Management Console.
2. Select the Asia Pacific (Sydney) Region.
3. Search for **VPC** in the AWS search bar.
4. Navigate to **Your VPCs**.
5. Select an existing suitable VPC or create a new VPC for the application.

![VPC configuration](/images/01-vpc.png)

The VPC provides the network boundary for the EC2 instance and Amazon RDS database.

## 2. Configure subnets

Navigate to **Subnets** in the VPC Console.

Prepare the following network components:

- A public subnet for the EC2 application server.
- Private subnets for the RDS database subnet group.
- Database subnets distributed across at least two Availability Zones.

![Subnet configuration](/images/02-subnets.png)

Although the database uses a Single-AZ deployment, the RDS DB subnet group normally requires subnets in at least two Availability Zones.

## 3. Configure Internet Gateway and route tables

1. Navigate to **Internet gateways**.
2. Ensure that an Internet Gateway is attached to the VPC.
3. Navigate to **Route tables**.
4. Select the route table associated with the public subnet.
5. Ensure that the following route exists.

| Destination | Target |
|---|---|
| VPC CIDR | local |
| 0.0.0.0/0 | Internet Gateway |

![Public route table](/images/03-route-table.png)

The public route allows the EC2 instance to communicate with the Internet when a public IPv4 address is assigned.

The private database subnets should not have a direct route to the Internet Gateway.

A NAT Gateway is not required for the reference architecture.

## 4. Configure the EC2 Security Group

1. Navigate to **Security Groups**.
2. Select **Create security group** if a suitable Security Group does not already exist.
3. Enter a descriptive name, such as `gamepulse-ec2-sg`.
4. Select the application VPC.
5. Configure the inbound rules.

| Type | Protocol | Port | Source |
|---|---|---:|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |
| SSH | TCP | 22 | Authorized sources only |

![EC2 Security Group](/images/04-ec2-security-group.png)

TCP 80 supports HTTP redirects and domain validation when required; TCP 443 serves the public website over HTTPS. The screenshot records the initial setup; HTTPS was added during the Caddy and DuckDNS configuration on December 21, 2026.

SSH access is used for initial server configuration and the existing deployment workflow. Access should be restricted wherever possible.

The internal application ports 3001, 3002, and 3003 do not need to be publicly accessible because incoming requests are handled by the Caddy Gateway.

Outbound connectivity must allow the application server to access the required AWS services, container registry, and database.

## 5. Configure the RDS Security Group

Create a separate Security Group for Amazon RDS.

1. Select **Create security group**.
2. Enter a descriptive name, such as `gamepulse-rds-sg`.
3. Select the same VPC as the EC2 instance.
4. Configure the following inbound rule.

| Type | Protocol | Port | Source |
|---|---|---:|---|
| PostgreSQL | TCP | 5432 | EC2 Security Group |

![RDS Security Group](/images/05-rds-security-group.png)

Instead of allowing database connections from public IP addresses, the RDS Security Group references the EC2 Security Group as its source.

This configuration permits the application server to connect to PostgreSQL without exposing the database directly to the Internet.

## 6. Verify the network configuration

Before proceeding, verify that:

- The EC2 and RDS resources use the same VPC.
- The public subnet has a route to the Internet Gateway.
- The EC2 Security Group permits HTTP (TCP 80) and HTTPS (TCP 443).
- Administrative SSH access is appropriately restricted.
- The RDS Security Group permits PostgreSQL connections from the EC2 Security Group.
- PostgreSQL port 5432 is not publicly exposed.
- Internal backend API ports are not publicly exposed.

## Expected result

The network infrastructure is ready to support the GamePulse application.

Users can access the application server through the Internet, while database connectivity is restricted to authorized application resources within the VPC.

The next section will cover the configuration and launch of the EC2 instance.
