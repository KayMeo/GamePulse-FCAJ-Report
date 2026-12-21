---
title: "Amazon EC2 Setup"
date: 2026-12-19
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

## Overview

Amazon Elastic Compute Cloud (Amazon EC2) provides the computing environment required to host and operate the GamePulse application.

In this workshop, a single EC2 instance is deployed within a public subnet. The instance hosts the application components using Docker Compose, while the PostgreSQL database is managed separately by Amazon RDS.

This approach simplifies application deployment and reduces infrastructure management overhead.

## EC2 configuration

The following configuration is used for the GamePulse application server:

| Parameter | Configuration |
|---|---|
| Region | Asia Pacific (Sydney) |
| Instance type | t3.small |
| Operating system | Ubuntu Server 24.04 LTS |
| Architecture | x86_64 |
| vCPU | 2 |
| Memory | 2 GiB |
| EBS storage | 30 GiB |
| Swap space | 2 GiB |
| Network | Public subnet |
| Public IPv4 address | Enabled |
| Application deployment | Docker Compose |

The t3.small instance provides a cost-effective computing environment suitable for the demonstration workload.

A 2 GiB swap space is configured to provide additional memory flexibility during container deployment and application operation.

## Network and security

The EC2 instance is protected by a dedicated Security Group.

Caddy serves HTTPS on TCP 443 and redirects HTTP on TCP 80 to HTTPS. Restrict administrative SSH to authorized sources where required; Session Manager supports access without opening SSH.

Application containers communicate through an internal Docker network. Backend API ports are not directly exposed to the Internet.

The EC2 instance communicates with Amazon RDS through the private network using PostgreSQL port 5432.

## Implementation steps

In this section, we will perform the following tasks:

1. Configure VPC and Security Groups.
2. Launch an EC2 instance.
3. Connect to the instance and prepare the application environment.

After completing these steps, the EC2 instance will be ready for database connectivity and application deployment.
