---
title: "2. Proposal"
weight: 2
---

# GamePulse – Game Data Intelligence Platform

## Cloud-Based Game Discovery and Analytics on AWS

### 1. Executive Summary

GamePulse is a cloud-based data intelligence platform designed to help users discover, compare, and analyze video games through a centralized web application.

The platform collects information from multiple external data sources, including Steam and IsThereAnyDeal, and transforms raw responses into structured datasets for analytical purposes.

The project aims to integrate automated data collection, a relational data warehouse, backend services, interactive visualization, and administrative tools within an AWS-based deployment environment.

The initial implementation focuses on approximately 1,000 tracked games, providing a practical foundation for future expansion while maintaining manageable infrastructure and operational costs.

### 2. Problem Statement

#### Current Challenges

Video game information is distributed across multiple platforms and third-party services. Users often need to consult different websites to obtain information about game characteristics, player activity, reviews, and historical prices.

This creates several challenges:

- Fragmented and inconsistent information across data sources.
- Difficulty comparing historical player and price trends.
- Limited visibility into market activity and game popularity.
- Manual effort required to aggregate and analyze data.
- Lack of centralized data quality and freshness monitoring.

From a technical perspective, collecting data continuously also introduces challenges related to API rate limits, storage, data transformation, security, and system maintenance.

#### Proposed Solution

GamePulse addresses these challenges by establishing a centralized data collection and analytical platform.

The proposed system provides:

- Game discovery with searching, filtering, and sorting.
- Detailed game information and historical metrics.
- Side-by-side game comparison.
- Analytics dashboards for genres, platforms, player activity, and pricing.
- Automated data collection and transformation.
- Administrative tools for monitoring data sources and pipeline operations.
- Cloud infrastructure supporting deployment, security, and operational monitoring.

#### Benefits

The platform reduces the effort required to collect and compare gaming information manually.

From an engineering perspective, the project establishes a reusable foundation for cloud deployment, data engineering, service-oriented development, and operational management.

### 3. Solution Architecture

The proposed architecture separates the system into five functional layers.

![GamePulse overall AWS architecture](/images/gamepulse-aws-architecture.png)

#### Presentation Layer

The presentation layer consists of a Vue.js web application that allows users to explore game information, compare games, and view analytical dashboards.

A separate administration interface supports system management and operational inspection.

#### Application Layer

The application layer consists of three backend services:

| Service | Responsibility |
|---|---|
| Catalog Service | Game discovery, game details, filtering, and historical information |
| Analytics Service | Aggregated statistics, market trends, and analytical dashboards |
| Admin Service | Authentication, tracked game management, pipeline monitoring, and audit records |

The services are implemented using TypeScript and Express and communicate with PostgreSQL.

Docker provides a consistent execution environment, while Caddy acts as the reverse proxy and serves the frontend applications.

#### Data Processing Layer

A Python-based data pipeline collects information from supported external APIs.

Raw responses are preserved before transformation. The dbt transformation layer processes collected information into structured analytical models.

The PostgreSQL database is organized into multiple schemas:

| Schema | Purpose |
|---|---|
| raw | Original API response records |
| staging | Initial data cleaning and normalization |
| core | Dimensions and historical fact tables |
| marts | Aggregated data for application and analytics services |
| ops | Pipeline execution and data quality records |
| admin | Administrative accounts and management records |

This separation allows data processing and application development to evolve independently while maintaining a consistent database contract.

#### Infrastructure Layer

Amazon EC2 hosts the containerized application, while Amazon RDS provides the managed PostgreSQL database.

Amazon S3 stores raw data archives and supports backup or data handoff workflows.

Network access is controlled through Amazon VPC and security groups. The database is not intended to be directly accessible from the public Internet.

#### Security and Operations Layer

AWS IAM manages permissions for cloud resources.

GitHub Actions supports automated build and testing workflows. OpenID Connect federation provides a mechanism for obtaining temporary AWS credentials without storing permanent AWS access keys in the repository.

AWS Systems Manager supports remote server management and command execution.

CloudWatch, SNS, and AWS Budgets support infrastructure monitoring, notifications, and cost management.

### AWS Services Used

| AWS Service | Purpose | Reason for Selection |
|---|---|---|
| Amazon EC2 | Application hosting | Flexible execution environment for Docker containers |
| Amazon EBS | Persistent instance storage | Durable storage for the operating system and application environment |
| Amazon RDS | Managed PostgreSQL database | Reduces database infrastructure administration |
| Amazon S3 | Raw data and archive storage | Separates collected data from application compute resources |
| Amazon VPC | Network isolation | Provides controlled communication between resources |
| Security Groups | Network access control | Restricts access to required ports and trusted resources |
| AWS IAM | Identity and permission management | Supports least-privilege resource access |
| AWS STS | Temporary credentials | Supports federated authentication through GitHub OIDC |
| AWS Systems Manager | Remote instance management | Supports administrative access and remote command execution |
| Amazon CloudWatch | Infrastructure monitoring | Provides visibility into operational metrics and resource health |
| Amazon SNS | Notifications | Supports delivery of operational alerts |
| AWS Budgets | Cost monitoring | Helps track cloud spending against the project budget |
| AWS Glue Data Catalog | Metadata for S3 datasets | Registers databases and tables for SQL queries |
| Amazon Athena | SQL queries over S3 | Analyzes exported snapshots without a separate analytics server |

Additional services may be evaluated as future improvements according to application requirements and AWS account availability.

**December 21, 2026 update:** The team verified a snapshot analytics path from RDS to S3, AWS Glue Data Catalog and Amazon Athena. The 1,000 records were exported manually from `marts.game_summary`; no crawler or automatic refresh has been deployed. The main deployment workflow still uses SSH, with OIDC/SSM tested separately.

### 4. Technical Implementation

#### Phase 1 – System Design

- Define application requirements and responsibilities.
- Design the PostgreSQL database structure.
- Establish API and database contracts.
- Select suitable AWS services.
- Separate development responsibilities among team members.

#### Phase 2 – Application and Data Development

- Implement the game catalog and user interface.
- Develop data collectors and transformation models.
- Implement analytical APIs.
- Develop administrative and operational features.
- Establish authentication and service-level permissions.

#### Phase 3 – System Integration

- Integrate independently developed modules.
- Resolve dependency and configuration conflicts.
- Validate database compatibility.
- Execute automated tests.
- Prepare Docker images and deployment configuration.
- Test the complete application in a local environment.

#### Phase 4 – AWS Deployment

- Provision Amazon EC2 and Amazon RDS.
- Configure networking and security groups.
- Prepare Amazon S3 and IAM permissions.
- Initialize the production database using the prepared dataset.
- Deploy application containers.
- Verify public web access and backend connectivity.

#### Phase 5 – Security and Operations

- Configure AWS Systems Manager.
- Establish GitHub OIDC federation.
- Validate role-based remote execution.
- Configure infrastructure monitoring and cost notifications.
- Document system limitations and future improvements.

### 5. Timeline and Milestones

| Milestone | Main Activities | Deliverables |
|---|---|---|
| M1 – Planning | Requirements and architecture | Technical design |
| M2 – Development | Application and data modules | Individual functional components |
| M3 – Integration | Merge, testing, and containerization | Integrated local application |
| M4 – Deployment | AWS resource configuration and application deployment | Cloud-hosted demonstration |
| M5 – Operations | Security, monitoring, and verification | Validated deployment environment |
| M6 – Documentation | Workshop and project evaluation | Technical documentation |

### 6. Budget Estimation

The project is designed within an initial AWS credit budget of approximately USD 200.

To control expenditure, the demonstration uses a small EC2 instance and a Single-AZ RDS instance rather than a large-scale, highly available deployment.

| Resource | Initial Configuration | Cost Consideration |
|---|---|---|
| EC2 | t3.small | Instance running hours |
| EBS | 30 GiB gp3 | Provisioned storage |
| RDS PostgreSQL | db.t4g.micro, Single-AZ | Instance hours and database storage |
| S3 | Raw data and archives | Storage volume and requests |
| CloudWatch | Selected infrastructure metrics and alarms | Metric, alarm, and log usage |
| Public IPv4 | Application access | Address allocation hours |
| Data Transfer | External application traffic | Transferred data volume |

The actual monthly cost depends on the selected AWS Region, resource utilization, and applicable pricing.

AWS Budgets is used to improve cost visibility. Budget notifications do not automatically guarantee that spending remains below the configured threshold.

Resources should be removed when no longer required.

![AWS Pricing Calculator estimate](/images/gamepulse-aws-cost-estimate.png)

The baseline infrastructure estimate is **USD 48.09/month** before credits, not an actual bill. Athena queries, Glue Data Catalog and additional usage costs are not included in this baseline estimate.

### 7. Risk Assessment

| Risk | Impact | Mitigation |
|---|---|---|
| External API limits | Incomplete or delayed collection | Rate limiting, retries, and scheduled execution |
| Data source changes | Transformation failures | Data validation and source monitoring |
| Database connectivity failure | Application unavailability | Network verification and health checks |
| Unauthorized access | Security incidents | IAM permissions and restricted security groups |
| Credential exposure | Unauthorized resource usage | Temporary credentials and secure secret handling |
| Limited cloud resources | Performance degradation | Resource monitoring and workload control |
| Unexpected AWS costs | Budget exhaustion | AWS Budgets and resource cleanup |
| Single-instance failure | Temporary service interruption | Backups and a documented recovery procedure |
| Insufficient historical data | Incomplete analytical metrics | Display unavailable values until sufficient observations exist |

### 8. Expected Outcomes

Upon completion, the project is expected to deliver:

- A functional web application supporting game discovery and comparison.
- A structured dataset covering approximately 1,000 tracked games.
- Analytical dashboards displaying available player, review, and pricing information.
- A managed PostgreSQL database hosted on Amazon RDS.
- A containerized application deployed on Amazon EC2.
- Controlled network and resource access through security groups and IAM.
- Automated build and testing workflows.
- A validated GitHub OIDC and AWS Systems Manager integration.
- Infrastructure monitoring and cost management capabilities.
- Technical documentation supporting future maintenance and expansion.

### 9. Future Development

The initial architecture prioritizes functionality, reproducibility, and cost efficiency.

Future improvements may include:

- Content delivery and caching through Amazon CloudFront as a potential future improvement. HTTPS is currently provided by Caddy and Let's Encrypt.
- Verified database TLS certificates.
- Independent scaling of application and data processing workloads.
- Load balancing and multi-instance deployment.
- Multi-AZ database deployment.
- Additional game data sources and analytical metrics.
- More automated deployment and rollback procedures.

These improvements would be evaluated against actual workload requirements and available resources.
