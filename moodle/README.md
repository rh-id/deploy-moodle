# Moodle 5.2

Docker image running Moodle 5.2 with Apache and PHP 8.3. Requires an external database.

**No manual installation required** — set the required environment variables, deploy, and Moodle installs itself via CLI on first run.

## Supported Databases

| Database | `MOODLE_DATABASE_TYPE` | Default Port |
|---|---|---|
| PostgreSQL | `pgsql` | 5432 |
| MySQL | `mysqli` | 3306 |
| MariaDB | `mariadb` | 3306 |
| Aurora MySQL | `auroramysql` | 3306 |
| Microsoft SQL Server | `sqlsrv` | 1433 |

All PHP database extensions (mysqli, pgsql, sqlsrv) are included in the base image — no additional configuration needed.

## Quick Start

1. Deploy a database service first (e.g. see [../postgresql/](../postgresql/) for standalone PostgreSQL)
2. Create a new **Public Repository** service in Coolify (or connect this repo)
3. Set the **Build Pack** to **Dockerfile**
4. Set the **Dockerfile Location** to `moodle/Dockerfile`
5. Set these **Environment Variables**:

| Variable | Required | Example |
|---|---|---|
| `MOODLE_WWWROOT` | **Yes** | `https://moodle.example.com` |
| `MOODLE_PASSWORD` | **Yes** | your admin password |
| `MOODLE_DATABASE_HOST` | **Yes** | `postgresql-<resource-uuid>` |

6. Configure **Persistent Storage** for this path:

| Mount Path | Purpose |
|---|---|
| `/var/moodledata` | Moodle file storage (uploads, cache, etc.) |

7. Deploy — Moodle installs automatically, no installation page needed

## Architecture

| Component | Details |
|---|---|
| Base image | `moodlehq/moodle-php-apache:8.3` |
| Moodle | 5.2 (`MOODLE_502_STABLE`) |
| Process manager | supervisord (apache + cron) |

## Build Args

| Arg | Default | Description |
|---|---|---|
| `MOODLE_BRANCH` | `MOODLE_502_STABLE` | Moodle Git branch |

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `MOODLE_WWWROOT` | **Yes** | — | Full public URL (e.g. `https://moodle.example.com`) |
| `MOODLE_PASSWORD` | **Yes** | — | Admin account password — must be set before first deploy |
| `MOODLE_DATABASE_HOST` | **Yes** | — | Database hostname (e.g. `postgresql-<resource-uuid>`) |
| `MOODLE_DATABASE_TYPE` | No | `pgsql` | Database driver: `pgsql`, `mysqli`, `mariadb`, `auroramysql`, `sqlsrv` |
| `MOODLE_DATABASE_NAME` | No | `moodle` | Database name |
| `MOODLE_DATABASE_USER` | No | `moodle` | Database user |
| `MOODLE_DATABASE_PASSWORD` | No | `moodlepass` | Database password |
| `MOODLE_DATABASE_PORT` | No | auto | Database port (auto-detected from `MOODLE_DATABASE_TYPE` if not set) |
| `MOODLE_USERNAME` | No | `admin` | Moodle admin username |
| `MOODLE_EMAIL` | No | `admin@example.com` | Moodle admin email |
| `MOODLE_SITE_NAME` | No | `Moodle Site` | Moodle site full name |

## How It Works

1. **First deploy** — set `MOODLE_WWWROOT`, `MOODLE_PASSWORD`, and `MOODLE_DATABASE_HOST`, then deploy. The container waits for the external database to be ready, runs Moodle's CLI installer, and generates `config.php`. Everything is automatic.
2. **Subsequent deploys** — the container detects existing data and skips initialization. Services start via supervisord.
3. **Cron** — Moodle's scheduled tasks run every minute automatically.

> **Important:** The CLI installer only runs once (when `config.php` doesn't exist). If you deploy without setting `MOODLE_WWWROOT`, `MOODLE_PASSWORD`, and `MOODLE_DATABASE_HOST` the first time, Moodle won't install and you'll need to redeploy with them set.

## Prerequisites

An external database is required. See the [../postgresql/](../postgresql/) directory for a standalone PostgreSQL deployment suitable for Coolify, or use any supported database (MySQL, MariaDB, Aurora MySQL, MS SQL Server).

Before deploying Moodle, ensure the database and user are created on your database instance. The credentials specified in `MOODLE_DATABASE_NAME`, `MOODLE_DATABASE_USER`, and `MOODLE_DATABASE_PASSWORD` must match the database and user you create.

**Coolify Cross-Resource Networking:**

- Enable "Connect to Predefined Network" on both the database and Moodle resources
- Use the database resource's UUID as the hostname (e.g., `postgresql-<resource-uuid>`) for `MOODLE_DATABASE_HOST`
- Both resources will be able to communicate securely within the same network

## Data Persistence

You **must** configure Coolify persistent storage for this path — otherwise data is lost when the container is replaced:

- `/var/moodledata` — Moodle file storage

## File Structure

```
moodle/
└── Dockerfile
```
