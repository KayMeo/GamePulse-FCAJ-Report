---
title: "Verify Database Access"
date: 2026-12-19
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

## Objectives

Verify that the GamePulse EC2 instance can establish an authenticated and encrypted connection to Amazon RDS and access the restored application data.

## Step 1: Connect to the EC2 instance

1. Open the Amazon EC2 console.
2. Select the GamePulse EC2 instance.
3. Select **Connect**.
4. Open the **Session Manager** tab.
5. Select **Connect**.

## Step 2: Prepare the PostgreSQL client

Check whether the PostgreSQL client is installed:

```bash
psql --version
```

If the client is not available, install it using the following commands:

```bash
sudo apt update
sudo apt install -y postgresql-client
```

## Step 3: Connect to Amazon RDS

Use the PostgreSQL client to connect to the RDS database:

```bash
psql "host=<RDS-ENDPOINT> port=5432 dbname=gamepulse user=postgres sslmode=require"
```

Replace `<RDS-ENDPOINT>` with the actual database endpoint and enter the database password when prompted.

The `sslmode=require` parameter requires an encrypted connection between the PostgreSQL client and the database server.

After connecting successfully, execute the following commands:

```sql
\conninfo

SELECT current_database(), current_user;

SELECT version();
```

![Successful PostgreSQL connection](/images/15-rds-connection-test.png)

The output confirms that the EC2 instance can establish an authenticated PostgreSQL connection to Amazon RDS.

### Prepare data in a fresh environment

A newly created RDS database does not contain GamePulse schemas or records. The project restored a prepared database backup. To reproduce the workshop, use an authorized, compatible backup containing the necessary schemas, grants and data. The repository's `infra/db` documentation describes development schemas; do not reuse local passwords in production. If a PostgreSQL custom-format backup is available, an example restoration into a new empty database is:

```bash
PGSSLMODE=verify-full PGSSLROOTCERT=/path/to/rds-ca-bundle.pem \
  pg_restore -h "<RDS-ENDPOINT>" -p 5432 -U "<DB-ADMIN>" \
  -d gamepulse --exit-on-error /path/to/gamepulse.dump
```

Replace the placeholders, configure the RDS CA bundle and prepare compatible production roles/grants before running. Do not restore over the operational demonstration database. The production dataset dump is not attached publicly; an authorized backup or independently prepared dataset is required. See the [database schema documentation](https://github.com/KayMeo/Project-GamePulse/tree/main/Project-GamePulse/infra/db).

## Step 4: Verify the database schemas

Execute the following query to inspect the application schemas:

```sql
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name IN ('core', 'marts', 'ops', 'raw');
```

The GamePulse database is organized into separate schemas:

| Schema | Purpose |
|--------|---------|
| core | Core application data |
| marts | Analytical datasets |
| ops | Operational data |
| raw | Raw collected data |

## Step 5: Verify restored application data

Execute the following query to verify that game records are available:

```sql
SELECT COUNT(*) FROM core.dim_game;
```

![GamePulse database verification](/images/16-rds-data-verification.png)

The restored demonstration dataset contains approximately 1,000 game records.

These verification queries are read-only and do not modify the application database.

Exit the PostgreSQL client:

```sql
\q
```

## Security considerations

The current deployment requires encrypted PostgreSQL connections using `sslmode=require`.

However, this configuration does not explicitly enforce full server certificate and hostname verification.

For a hardened production environment, the Amazon RDS CA certificate bundle should be configured together with `sslmode=verify-full`.

## Expected result

The verification confirms that:

- EC2 can reach Amazon RDS through the configured VPC network.
- PostgreSQL authentication works correctly.
- The database connection uses encrypted transport.
- The application schemas and restored game records are accessible.

The database is ready to support the GamePulse application services.