---
title: "Amazon RDS Setup"
date: 2026-12-19
weight: 4
chapter: false
pre: "<b>5.4. </b>"
---

## Overview

Amazon Relational Database Service (Amazon RDS) is used as the managed database service for the GamePulse platform.

Instead of hosting PostgreSQL directly on the EC2 instance, GamePulse uses a separate RDS database to isolate application workloads from database operations and simplify database administration.

The database stores game information, historical prices, analytics data, and operational records.

The RDS instance is deployed within the same VPC as the application server, with private network access and security group restrictions.

## Objectives

- Create an Amazon RDS PostgreSQL database.
- Configure private database connectivity.
- Restrict database access using security groups.
- Verify encrypted database connections from Amazon EC2.
- Validate the restored GamePulse database.

## Content

- [5.4.1. Create a PostgreSQL Database](5.4.1-create-a-postgresql-database/)
- [5.4.2. Configure Database Connectivity](5.4.2-configure-database-connectivity/)
- [5.4.3. Verify Database Access](5.4.3-verify-database-access/)