---
title: "Prepare Production Configuration"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.5.1. </b>"
---

## Objectives

Prepare the GamePulse production environment on Amazon EC2, including container configuration, database connectivity, and secure environment variables.

## Step 1: Access the application directory

Connect to the EC2 instance using AWS Systems Manager Session Manager.

Switch to the application deployment user:

```bash
sudo -iu ubuntu
```

Navigate to the GamePulse application directory:

```bash
cd /home/ubuntu/Project-GamePulse
```

Verify the current directory:

```bash
pwd
```

The application directory contains the source code, Docker Compose configuration, gateway configuration, and environment configuration templates.

For a fresh server without source files, clone the repository into a separate directory as `ubuntu` and enter its nested application directory:

```bash
git clone https://github.com/KayMeo/Project-GamePulse.git ~/gamepulse-source
cd ~/gamepulse-source/Project-GamePulse
```

`/home/ubuntu/Project-GamePulse` is the application directory prepared for the demonstration. If you use a fresh clone, run subsequent commands from the actual directory containing `docker-compose.prod.yml`. Do not overwrite an operational deployment.

## Step 2: Prepare the production environment file

GamePulse uses the following configuration files:

| File | Purpose |
|------|---------|
| docker-compose.prod.yml | Defines production containers and service dependencies |
| .env.prod.example | Provides an environment configuration template |
| .env.prod | Stores the actual production environment variables |

For a new deployment, create the production environment file from the provided template:

```bash
test -e .env.prod || (umask 077; cp .env.prod.example .env.prod)
```

Do not overwrite an existing production environment file.

Edit the configuration:

```bash
nano .env.prod
```

Configure the required environment variables according to the deployed AWS resources.

| Environment variable | Purpose |
|----------------------|---------|
| GHCR_OWNER | GitHub Container Registry owner |
| DOMAIN | Application hostname or domain |
| DATABASE_URL_CATALOG | Catalog database connection |
| DATABASE_URL_ANALYTICS | Analytics database connection |
| DATABASE_URL_ADMIN | Administration database connection |
| DATABASE_URL_PIPELINE | Data pipeline database connection |
| RAW_STORAGE | Raw data storage mode |
| S3_BUCKET | Amazon S3 bucket name |
| AWS_REGION | AWS deployment region |

For the GamePulse deployment, the AWS region is:

```env
AWS_REGION=ap-southeast-2
```

When Amazon S3 storage is enabled for the data pipeline, configure the appropriate storage mode and bucket name.

### Configure HTTPS

Create your own DuckDNS hostname and point its DNS record to the EC2 public IPv4 address (prefer an Elastic IP if allocated). Set `DOMAIN` to the hostname without `https://` or `:80`.

```env
DOMAIN=your-gamepulse.duckdns.org
```

The demonstration hostname is `pjgamepulse.duckdns.org`. Allow TCP 80 and 443 as described in Section 5.3.1. Caddy uses DOMAIN to configure TLS automatically; retain `caddy_data` and `caddy_config` volumes to preserve certificate state.

## Step 3: Configure Amazon RDS connectivity

Each backend service uses a separate database connection configuration.

The following example illustrates the Catalog service connection format:

```env
DATABASE_URL_CATALOG=postgres://catalog_ro:PASSWORD@RDS-ENDPOINT:5432/gamepulse?sslmode=require
```

Replace the placeholders with the appropriate database credentials and RDS endpoint.

Using separate database accounts allows database permissions to be assigned according to the responsibilities of each service.

The current deployment requires encrypted database connections using `sslmode=require`.

## Step 4: Protect the production configuration

The production environment file contains sensitive information and must not be committed to the source code repository.

Restrict its file permissions:

```bash
chmod 600 .env.prod
```

Verify the configuration files:

```bash
ls -l docker-compose.prod.yml .env.prod .env.prod.example
```

The `.env.prod` file should have the following permission format:

```text
-rw-------
```

This limits normal file access to the file owner.

## Step 5: Validate Docker Compose configuration

List the services defined in the production configuration:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod config --services
```

![GamePulse production configuration](/images/17-production-config.png)

This command verifies that Docker Compose can process the configuration and list the application services without displaying their environment variable values.

## Security considerations

- Keep production credentials outside the source code.
- Restrict access to the production environment file.
- Use separate database credentials for application services.
- Use the EC2 IAM role for authorized Amazon S3 access instead of storing long-term AWS access keys on the server.
- Avoid exposing internal backend service ports directly to the Internet.

## Expected result

The production environment configuration is prepared, protected, and ready for container deployment.

Docker Compose can process the configuration, and the application services have the required connection settings for the AWS infrastructure.