---
title: "Application Deployment"
date: 2026-12-19
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

## Overview

GamePulse uses a containerized deployment architecture based on Docker and Docker Compose.

The application services are packaged into container images and distributed through GitHub Container Registry (GHCR). Amazon EC2 serves as the application hosting environment, while Amazon RDS provides the managed PostgreSQL database.

A Caddy gateway acts as the entry point for public requests and routes API traffic to the appropriate backend services.

This architecture separates application deployment from database infrastructure and simplifies application updates.

## Objectives

- Prepare the production environment configuration.
- Configure application connectivity to Amazon RDS.
- Protect sensitive environment variables.
- Deploy application containers using Docker Compose.
- Verify container health and application availability.

## Content

- [5.5.1. Prepare Production Configuration](5.5.1-prepare-production-configuration/)
- [5.5.2. Deploy and Verify Containers](5.5.2-deploy-and-verify-containers/)