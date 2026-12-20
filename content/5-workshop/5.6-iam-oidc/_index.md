---
title: "IAM and Secure Access"
date: 2026-12-19
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

## Overview

Security is an important consideration when deploying applications on AWS.

GamePulse uses AWS Identity and Access Management (IAM) to control resource access, AWS Systems Manager to manage the EC2 instance, and GitHub OpenID Connect (OIDC) to establish temporary AWS credentials for GitHub Actions.

These services help reduce reliance on long-term AWS credentials and provide controlled access to cloud resources.

The implementation follows the principle of least privilege by assigning permissions according to the responsibilities of each component.

## Objectives

- Configure an IAM role for Amazon EC2.
- Restrict Amazon S3 access through IAM policies.
- Manage the EC2 instance using AWS Systems Manager.
- Establish identity federation between GitHub Actions and AWS.
- Verify secure remote command execution without SSH.

## Content

- [5.6.1. Configure EC2 IAM Role](5.6.1-configure-ec2-iam-role/)
- [5.6.2. Configure AWS Systems Manager](5.6.2-configure-aws-systems-manager/)
- [5.6.3. Configure GitHub OIDC Federation](5.6.3-configure-github-oidc-federation/)
- [5.6.4. Test Secure Remote Execution](5.6.4-test-secure-remote-execution/)