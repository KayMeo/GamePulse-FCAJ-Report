---
title: "Amazon RDS and Network Isolation"
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Introduction

A production database should not be exposed to the public Internet simply because a web application needs to access it. For applications deployed on AWS, Amazon Virtual Private Cloud (VPC), Amazon RDS, and Security Groups provide a foundation for separating public-facing services from private data infrastructure.

In the GamePulse project, PostgreSQL stores game information, price history, analytical datasets, and application administration data. The database is accessed by backend services running on Amazon EC2, while users interact with the system through a public web gateway.

This article explains how network isolation was applied to GamePulse using Amazon RDS for PostgreSQL, private database connectivity, Security Groups, and encrypted connections.

## 1. Infrastructure Architecture

GamePulse uses a simplified deployment architecture in the AWS Sydney Region (`ap-southeast-2`).

The main infrastructure components include:

- **Amazon EC2:** Hosts the application containers and Caddy reverse proxy.
- **Amazon RDS:** Provides managed PostgreSQL database hosting.
- **Amazon VPC:** Establishes the network boundary for infrastructure resources.
- **Security Groups:** Control allowed inbound and outbound traffic.
- **AWS IAM:** Controls access to AWS services independently of PostgreSQL authentication.

The production environment uses an EC2 `t3.small` instance running Ubuntu 24.04 LTS and an RDS PostgreSQL 18.4 `db.t4g.micro` instance configured for Single-AZ deployment.

The application gateway is publicly accessible, while RDS is configured without public accessibility.

### Network Communication Flow

```text
                 Internet
                    |
                 HTTPS :443 (HTTP :80 redirects)
                    |
              Amazon EC2
              Caddy Gateway
                    |
          +---------+---------+
          |         |         |
       Catalog   Analytics   Admin
          |         |         |
          +---------+---------+
                    |
             PostgreSQL :5432
                    |
               Amazon RDS
          (Private Connectivity)
```

Only the gateway needs to accept public application traffic. Backend services communicate with PostgreSQL over the VPC network.

![AWS architecture diagram showing public EC2 access and private RDS connectivity](/images/gamepulse-aws-architecture.png)

## 2. Network Isolation with Amazon VPC

An Amazon VPC provides a logically isolated network in which AWS resources can communicate using private IP addresses.

For GamePulse, the central security requirement is that the database should not accept direct connections from arbitrary Internet clients.

Amazon RDS supports this requirement through its network configuration and the setting:

```text
Publicly accessible: No
```

With public accessibility disabled, the RDS instance is not assigned a publicly reachable database endpoint. Applications must have a valid network path to the private database endpoint.

The EC2 instance and RDS database operate within compatible VPC networking, allowing the backend services to reach PostgreSQL without exposing port 5432 to the Internet.

However, disabling public accessibility alone does not guarantee complete security. Security Group rules, database credentials, network routing, and transport encryption must also be configured correctly.

## 3. Security Group Configuration

AWS Security Groups act as stateful virtual firewalls controlling traffic to supported resources.

GamePulse separates access into two primary security boundaries.

### EC2 Security Group

The EC2 Security Group permits application traffic through the public gateway.

| Protocol | Port | Source | Purpose |
|---|---|---|---|
| TCP | 80 | 0.0.0.0/0 | HTTP redirect / ACME validation |
| TCP | 443 | 0.0.0.0/0 | Public HTTPS access |
| TCP | 22 | Restricted administrator IP, if SSH is required | Administration |

SSH access should never be permanently opened to all Internet addresses. AWS Systems Manager Session Manager offers an alternative that does not require an inbound SSH port.

### RDS Security Group

The RDS Security Group allows PostgreSQL connections from the EC2 application Security Group.

| Protocol | Port | Source | Purpose |
|---|---|---|---|
| TCP | 5432 | EC2 Security Group | Application database access |

Using a Security Group as the source is preferable to allowing a broad public IP range because the rule describes the trusted application resource rather than arbitrary clients.

The database must not use a rule such as:

```text
PostgreSQL TCP 5432
Source: 0.0.0.0/0
```

This configuration would allow connections from any reachable source, subject to the remaining network and authentication controls.

![EC2 Security Group inbound rules](/images/04-ec2-security-group.png)

The screenshot records the initial configuration before HTTPS was added on December 21, 2026.

![RDS Security Group allowing TCP 5432 from the EC2 Security Group](/images/05-rds-security-group.png)

## 4. Private PostgreSQL Connectivity

GamePulse uses Amazon RDS for PostgreSQL rather than hosting the production database inside a Docker container.

This separates database persistence from the application runtime and reduces direct operational responsibility for database server installation and maintenance.

The database configuration includes:

| Component | Configuration |
|---|---|
| Database engine | PostgreSQL |
| Engine version | 18.4 |
| Instance class | db.t4g.micro |
| Deployment | Single-AZ |
| Region | ap-southeast-2 |
| Public accessibility | Disabled |
| Connection port | 5432 |

The backend containers use database connection strings supplied through the production environment configuration.

An example connection format is:

```text
postgresql://SERVICE_USER:PASSWORD@RDS_ENDPOINT:5432/gamepulse?sslmode=require
```

Real database passwords and connection strings must not be committed to GitHub or included in public screenshots.

GamePulse maintains separate database connection settings for Catalog, Analytics, Admin, and the optional data pipeline. This supports the separation of application responsibilities and database privileges.

## 5. Encryption in Transit

Private connectivity and encrypted connectivity solve different security problems.

A private RDS endpoint limits the network paths that can reach the database. TLS protects information transmitted over those paths.

Amazon RDS for PostgreSQL supports encrypted database connections using SSL/TLS.

GamePulse currently uses encrypted PostgreSQL transport. However, strict server certificate authority verification is not yet enforced consistently across the application configuration.

This is a temporary compatibility limitation rather than the recommended production security standard.

A stronger configuration would validate the RDS server certificate using the appropriate AWS RDS certificate authority bundle and a PostgreSQL client mode such as:

```text
sslmode=verify-full
```

This requires the client runtime to support the selected TLS settings and trust the appropriate CA certificate.

Encryption without strict server identity verification provides weaker protection against an endpoint impersonation attack than fully verified TLS.

## 6. Verification

Network and database isolation should be validated rather than assumed from configuration alone.

For GamePulse, the operational checks include:

1. Confirming that the RDS instance reports `Available`.
2. Checking that public accessibility is disabled.
3. Reviewing the database Security Group's inbound rules.
4. Confirming that application containers can connect to PostgreSQL.
5. Verifying Catalog and Analytics health endpoints.
6. Confirming that the application can retrieve records from the restored production database.

The GamePulse production database was restored with 1,000 game records, and the deployed application successfully accessed the database through its backend services.

The network configuration demonstrated that application access could be maintained without enabling public RDS connectivity.

![RDS Connectivity & security configuration](/images/14-rds-connectivity.png)

![Application health checks or successful database query with sensitive data hidden](/images/16-rds-data-verification.png)

## 7. Limitations and Lessons Learned

The GamePulse environment is suitable for a learning project and a controlled demonstration, but it should not be described as a highly available production architecture.

The main limitations are:

- Single-AZ RDS does not provide Multi-AZ failover.
- A single EC2 instance remains an application availability risk.
- Full PostgreSQL server certificate verification is not yet enforced.
- Network isolation does not replace database role management, monitoring, backup validation, or application security.

The most important lesson is that database security requires multiple independent controls.

VPC networking establishes private reachability, Security Groups restrict traffic, PostgreSQL credentials control database access, and TLS protects data in transit.

Together, these controls provide a practical security baseline for deploying a database-backed application on AWS.

## References

1. [AWS – Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)
2. [AWS – Controlling access with Security Groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html)
3. [AWS – Using SSL with a PostgreSQL DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.SSL.html)
4. [GamePulse GitHub Repository](https://github.com/KayMeo/Project-GamePulse)
