---
title: "Deploy and Verify Containers"
date: 2026-12-19
weight: 2
chapter: false
pre: "<b>5.5.2. </b>"
---

## Objectives

Deploy the GamePulse application containers on Amazon EC2 and verify that the application services operate correctly within the production environment.

## Step 1: Understand the container architecture

GamePulse uses multiple containers to separate application responsibilities.

| Service | Responsibility | Port |
|---------|----------------|------|
| Gateway | Public entry point, frontend hosting, and API routing | 80/443 |
| Catalog | Game information and catalog API | 3001 |
| Analytics | Historical data and analytics API | 3002 |
| Admin | Administration API | 3003 |
| Pipeline | Data collection and processing | Internal workload |

The Gateway container uses Caddy to serve the frontend and route requests to the backend services.

Only the gateway publishes application ports to the EC2 host. The backend services communicate through the internal Docker network.

The Pipeline service is an optional workload and is not started by the default production deployment.

## Step 2: Retrieve production container images

`deploy.yml` defines the GHCR build and push process. The running demonstration was verified using prepared images on EC2 (tagged `ghcr.io/local/...`); the complete registry push/pull and SSH deployment sequence was not verified end-to-end in this test.

Navigate to the application directory:

```bash
cd /home/ubuntu/Project-GamePulse
```

For a new deployment or an authorized application update, retrieve the production images:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod pull
```

Run pull only when `GHCR_OWNER` points to published, accessible images; authenticate if they are private. For locally prepared images, do not attempt to pull the `local` tag. Use the actual production configuration and prepared images.

## Step 3: Start the application containers

Deploy the application using Docker Compose:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod up -d --remove-orphans --wait
```

The command performs the following operations:

- Creates or updates the required application containers.
- Starts the services in detached mode.
- Removes containers belonging to obsolete Compose services.
- Waits for the services to become running or healthy.

For an existing operational deployment, this command does not need to be repeated solely for verification.

## Step 4: Verify container status

Check the status of the production containers:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod ps
```

![GamePulse running containers](/images/18-running-containers.png)

Verify that the following application services are running:

- Gateway.
- Catalog.
- Analytics.
- Admin.

The backend services should report a healthy status according to their configured health checks.

The absence of a running Pipeline container is expected when the optional collection profile has not been activated.

## Step 5: Understand gateway routing

The Caddy gateway routes incoming requests to the appropriate internal application service.

| Request path | Destination |
|--------------|-------------|
| / | Public frontend |
| /api/catalog/* | Catalog service |
| /api/analytics/* | Analytics service |
| /api/admin/* | Admin service |
| /admin/ | Administration frontend |

This configuration provides a centralized application entry point while keeping backend service ports internal to the container network.

### Enable gateway HTTPS

After configuring DNS, security groups and `DOMAIN` (Section 5.5.1), recreate only the gateway when an existing gateway configuration needs to be updated:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --no-deps --force-recreate gateway
docker compose -f docker-compose.prod.yml --env-file .env.prod logs --tail=100 gateway
```

On initial issuance, check the log for `certificate obtained successfully`. Test `curl -I https://your-gamepulse.duckdns.org` and the redirect from HTTP. Do not remove certificate volumes.

## Step 6: Understand the deployment workflow

The current GamePulse deployment workflow uses GitHub Actions to validate application code, build container images, and publish them to GitHub Container Registry.

The deployment job connects to the EC2 instance using SSH and updates the application containers through Docker Compose.

A separate workflow has successfully tested AWS authentication using GitHub OpenID Connect and remote command execution through AWS Systems Manager.

The OIDC and Systems Manager configuration is presented in Section 5.6.

## Expected result

The GamePulse application containers are running on Amazon EC2.

The gateway provides access to the application, while the backend services communicate with Amazon RDS using their configured database connections.

Application availability and API responses will be verified in Section 5.7.