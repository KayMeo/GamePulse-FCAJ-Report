---
title: "Containerized Deployment on AWS"
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Introduction

Containerization provides a consistent way to package and deploy applications across different environments. By combining application code, dependencies, and runtime configuration into container images, development teams can reduce differences between local testing and production deployment.

For smaller projects, Amazon EC2 and Docker Compose offer a practical deployment approach without requiring a managed container orchestration platform.

GamePulse uses this architecture to host a web application consisting of multiple backend services, a frontend, and a reverse proxy. Container images are built through GitHub Actions, stored in GitHub Container Registry (GHCR), and deployed to an EC2 instance.

This article describes the deployment architecture, container configuration, automated delivery process, operational verification, and limitations.


**Verification scope:** `deploy.yml` defines the GHCR build/push and SSH deployment workflow. The demonstration ran images prepared on EC2; the complete registry build/push/deployment run is not claimed as verified. OIDC/SSM was tested in a separate workflow.

## 1. Deployment Architecture

The GamePulse application includes:

- **Vue.js and Vite:** Public frontend and administration interface.
- **TypeScript and Express:** Catalog, Analytics, and Admin backend services.
- **Caddy:** Reverse proxy and static frontend hosting.
- **Docker Compose:** Container lifecycle and service configuration.
- **GHCR:** Container image registry.
- **Amazon EC2:** Production container host.
- **Amazon RDS:** PostgreSQL database outside the application containers.

The production environment runs on:

| Resource | Configuration |
|---|---|
| AWS Region | ap-southeast-2 |
| EC2 instance | t3.small |
| Operating system | Ubuntu 24.04 LTS |
| EBS storage | 30 GiB |
| Swap | 2 GiB |
| Database | Amazon RDS PostgreSQL 18.4 |
| Deployment | Docker Compose |

The EC2 instance hosts the application services, while PostgreSQL runs separately on Amazon RDS.

```text
                  Internet
                     |
              HTTPS (443)
                     |
                 Amazon EC2
                     |
                Caddy Gateway
                     |
          +----------+----------+
          |          |          |
       Catalog    Analytics    Admin
          |          |          |
          +----------+----------+
                     |
                Amazon RDS
                 PostgreSQL
```

The gateway is the application entry point. Internal backend services do not publish their individual ports directly to the Internet.

![GamePulse AWS deployment architecture](/images/gamepulse-aws-architecture.png)

## 2. Container Image Management

GamePulse uses Docker images to package each backend service and the gateway.

The production workflow builds and publishes the following images:

```text
gamepulse-gateway
gamepulse-catalog
gamepulse-analytics
gamepulse-admin
gamepulse-pipeline
```

Images are published to GHCR using repository-scoped GitHub Actions credentials.

The build workflow uses Docker actions such as:

```yaml
- uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

The workflow grants package publishing permissions to the image build job.

The application images are built using the Dockerfiles maintained in the GamePulse repository.

Publishing images to a registry separates the build environment from the EC2 runtime. EC2 can download the required images instead of compiling the entire application during deployment.

The current workflow uses the `latest` tag. For stronger release control, immutable version tags or image digests would make deployments and rollbacks more reproducible.

## 3. Docker Compose Configuration

The production Docker Compose configuration is stored at:

```text
Project-GamePulse/docker-compose.prod.yml
```

It defines the gateway, Catalog, Analytics, Admin, and optional pipeline services.

The backend services communicate using Docker's internal service networking.

For example, Caddy can forward requests to:

```text
catalog:3001
analytics:3002
admin:3003
```

These names are resolved within the Compose network.

The backend containers use environment variables for database connections and service configuration.

Sensitive production settings are maintained separately from the committed Compose file.

### Container Security

The GamePulse Compose configuration includes several runtime restrictions for backend containers:

```yaml
read_only: true

cap_drop:
  - ALL

security_opt:
  - no-new-privileges:true
```

These settings reduce unnecessary filesystem modification and container privileges.

They do not completely isolate containers or eliminate application vulnerabilities.

The backend services also define HTTP health checks. For example:

```yaml
healthcheck:
  test:
    - CMD
    - node
    - -e
    - "fetch('http://127.0.0.1:3001/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
  interval: 15s
  timeout: 5s
  retries: 3
```

Health checks allow Docker Compose to evaluate whether a service is responding successfully.

## 4. Reverse Proxy with Caddy

Caddy serves as the public gateway for GamePulse.

It performs two main functions:

1. Serves the compiled frontend application.
2. Routes API requests to the appropriate backend containers.

The production configuration uses path-based routing:

```caddyfile
handle_path /api/catalog/* {
    reverse_proxy catalog:3001
}

handle_path /api/analytics/* {
    reverse_proxy analytics:3002
}

handle_path /api/admin/* {
    reverse_proxy admin:3003
}
```

The `handle_path` directive removes the matched path prefix before forwarding the request.

Caddy also serves the public frontend and Admin UI from files included in the gateway image.

This design avoids exposing individual backend service ports publicly.

On December 21, 2026, HTTPS was successfully enabled using DuckDNS, Caddy and Let's Encrypt. The DuckDNS domain points to the public IPv4 address of the EC2 instance.

Caddy automatically obtains and manages TLS certificates and redirects HTTP requests to HTTPS. The production website is available at https://pjgamepulse.duckdns.org.

Public verification confirmed HTTP 200 over HTTPS, HTTP 308 redirection, and successful Catalog and Analytics API connectivity.

[Caddy gateway configuration](https://github.com/KayMeo/Project-GamePulse/blob/main/Project-GamePulse/gateway/Caddyfile)

## 5. Production Deployment Process

The GamePulse deployment workflow is manually triggered through GitHub Actions.

After the CI workflows succeed, the deployment job builds and publishes the required container images.

The current remote deployment mechanism connects to EC2 using SSH.

On EC2, the deployment updates the repository and executes Docker Compose.

The primary deployment commands are:

```bash
docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  pull
```

This downloads the configured container images.

The services are then started or updated using:

```bash
docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  up -d --remove-orphans --wait
```

The `-d` option runs services in detached mode.

The `--remove-orphans` option removes containers no longer associated with the active Compose service definitions.

The `--wait` option waits for services to reach the required running or healthy state.

These checks help identify immediate startup failures, although they cannot guarantee long-term application reliability.

### Optional Data Collection

The data pipeline is defined under a separate Docker Compose profile:

```yaml
profiles: ["collection"]
```

Therefore, the collection workload is not part of the default application startup.

This separation is important because data collection can consume external API quotas and database resources.

The presence of a pipeline image does not mean that continuous collection is running on AWS.

## 6. Operational Verification

After deployment, the container runtime should be inspected.

A useful command is:

```bash
docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  ps
```

The expected result is that the gateway, Catalog, Analytics, and Admin services are running.

Application logs can be inspected using:

```bash
docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  logs --tail=100
```

HTTP endpoint checks should verify both service availability and gateway routing.

For example:

```bash
curl -i https://pjgamepulse.duckdns.org/api/catalog/health

curl -i https://pjgamepulse.duckdns.org/api/analytics/health
```


An HTTP 200 response indicates that the requested endpoint is responding successfully. Additional functional checks are necessary to establish correct application behavior.

The GamePulse AWS deployment was verified with the public website accessible and the Catalog and Analytics health endpoints responding successfully.

The production database contained 1,000 restored game records.

The gateway, Catalog, Analytics, and Admin containers were also confirmed to be running.

![Docker Compose running services](/images/18-running-containers.png)

![Successful public application and API endpoint verification](/images/27-gamepulse-website.png)

![API health checks](/images/28-api-health-check.png)

## 7. Monitoring and Operational Controls

Container health checks are only one part of operational monitoring.

The GamePulse AWS environment also includes CloudWatch alarms, Amazon SNS notifications, and AWS Budgets.

These services address different operational concerns:

- **CloudWatch:** Observes configured infrastructure metrics and alarm conditions.
- **SNS:** Distributes notifications from configured AWS services.
- **AWS Budgets:** Helps monitor AWS spending against budget thresholds.

Monitoring does not automatically provide recovery. Alarm thresholds, notification delivery, response procedures, and backup restoration must be evaluated separately.

For an EC2-based deployment, useful monitoring targets include CPU utilization, instance status checks, storage capacity, application availability, and database health.

## 8. Limitations and Future Improvements

The current GamePulse deployment provides a working, relatively lightweight infrastructure for an academic project.

However, several limitations remain.

### Single-Instance Architecture

All application containers run on one EC2 instance.

If that instance becomes unavailable, the application gateway and backend services become unavailable together.

There is no validated multi-instance failover mechanism.

### Single-AZ Database

The production RDS database uses Single-AZ deployment and does not provide Multi-AZ automatic failover.

### HTTPS and DNS considerations

Although CloudFront activation was blocked by AWS account restrictions, public HTTPS was successfully implemented using Caddy, DuckDNS and Let's Encrypt without requiring additional AWS services.

### Deployment Reproducibility

The current workflow uses mutable `latest` image tags.

Using immutable image digests and maintaining a documented rollback procedure would improve release safety.

### Deployment Authentication

The production workflow still uses SSH.

GitHub OIDC and SSM remote execution were tested successfully in a separate workflow, providing a foundation for future migration.

## 9. Conclusion

GamePulse demonstrates how Docker Compose and Amazon EC2 can be combined to deploy a multi-service web application on AWS.

The architecture separates application containers from persistent database infrastructure, uses a reverse proxy to provide a single public entry point, and integrates GitHub Actions with GHCR for container delivery.

The deployment verification confirmed that the core application services and public endpoints were operational.

At the same time, the project highlights the difference between a successful demonstration and a production-grade highly available system.

Future improvements should focus on stronger deployment authentication, immutable releases, database recovery testing, and infrastructure availability.

## References

1. [Docker – Compose Documentation](https://docs.docker.com/compose/)
2. [Docker – Using Profiles](https://docs.docker.com/compose/how-tos/profiles/)
3. [AWS – Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
4. [GitHub Docs – Working with GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
5. [GamePulse – Production Docker Compose](https://github.com/KayMeo/Project-GamePulse/blob/main/Project-GamePulse/docker-compose.prod.yml)
6. [GamePulse – Caddy Configuration](https://github.com/KayMeo/Project-GamePulse/blob/main/Project-GamePulse/gateway/Caddyfile)
