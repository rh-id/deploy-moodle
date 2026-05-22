# Bifrost

AI gateway via Docker Compose. OpenAI-compatible API with multi-provider routing (OpenAI, Anthropic, Bedrock, and more).

## Quick Start

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Deploy:
   ```bash
   docker compose up -d
   ```
3. Open http://localhost:8080 for the Web UI
4. Test:
   ```bash
   curl -X POST http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{"model": "openai/gpt-4o-mini", "messages": [{"role": "user", "content": "Hello, Bifrost!"}]}'
   ```

## Coolify Setup

1. Create a new resource in Coolify
2. Set the **Build Pack** to **Docker Compose**
3. Set the **Docker Compose Location** to `bifrost/docker-compose.yml`
4. Deploy — Bifrost starts with SQLite by default, configurable via the Web UI at the resource's URL

> **Note:** No manual environment variables needed for SQLite mode. For PostgreSQL mode, set `BIFROST_DB_TYPE` and `BIFROST_DB_DSN` in Coolify's environment variable editor. Named volumes are automatically detected and managed.

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `LOG_LEVEL` | No | `info` | Log level (`debug`, `info`, `warn`, `error`) |
| `LOG_STYLE` | No | `json` | Log format (`json`, `pretty`) |
| `GOMEMLIMIT` | No | `900MiB` | Go runtime memory limit (~90% of container memory) |
| `BIFROST_DB_TYPE` | No | _(empty)_ | Database type. Leave empty for SQLite, set to `postgres` for PostgreSQL |
| `BIFROST_DB_DSN` | Conditional | _(empty)_ | PostgreSQL connection string. Required when `BIFROST_DB_TYPE=postgres` |

> **Note:** `GOGC=200` is set for throughput-optimized garbage collection and does not need adjustment for most workloads.

## Database Modes

### SQLite (Default)

No configuration needed. Bifrost stores all data (config, logs) in the `bifrost-data` volume at `/app/data`. Suitable for single-node deployments up to ~500 RPS.

### External PostgreSQL

For production deployments requiring persistent storage, set `BIFROST_DB_TYPE=postgres` and provide a connection string via `BIFROST_DB_DSN`:

```
BIFROST_DB_TYPE=postgres
BIFROST_DB_DSN=postgres://user:password@host:5432/bifrost?sslmode=disable
```

**Requirements:**
- PostgreSQL 16 or later
- Database must use `UTF8` encoding (create with `template0`):
  ```sql
  CREATE DATABASE bifrost WITH TEMPLATE template0 ENCODING 'UTF8' LC_COLLATE 'en_US.UTF-8' LC_CTYPE 'en_US.UTF-8';
  ```
- User must have permissions to create materialized views (for analytics)

#### Connecting to the standalone PostgreSQL service in this repo

If you deployed the [`postgresql/`](../postgresql/) service as a separate Coolify resource:

1. Enable **Connect to Predefined Network** on both the PostgreSQL and Bifrost resources
2. Set environment variables on the Bifrost resource:
   ```
   BIFROST_DB_TYPE=postgres
   BIFROST_DB_DSN=postgres://bifrost:<password>@postgresql-<resource-uuid>:5432/bifrost?sslmode=disable
   ```
3. Create the `bifrost` database (UTF8 encoded) on the PostgreSQL instance before starting Bifrost

## Data Persistence

Data is stored in the `bifrost-data` named volume (`/app/data`). This includes:

- `config.db` — SQLite configuration database (Web UI settings)
- `logs.db` — SQLite request logs database
- `config.json` — File-based configuration (if used)

When using external PostgreSQL, only `config.json` (if present) remains in the volume.

## Performance Tuning

This deployment is tuned for **100-500 RPS** workloads:

| Setting | Value | Purpose |
|---|---|---|
| CPU limit | 2 | 100-500 RPS with headroom for bursts |
| Memory limit | 1G | 512MB-1G range, 1G with headroom |
| `GOGC` | 200 | Less GC overhead, higher throughput |
| `GOMEMLIMIT` | 900MiB | 90% of 1G container memory |
| `nofile` ulimit | 16384 | Handles up to ~1000 concurrent connections |

For higher RPS, increase CPU/memory limits and adjust `GOMEMLIMIT` to ~90% of the new memory limit. See [Bifrost Docker Performance Tuning](https://docs.getbifrost.ai/deployment-guides/docker-tuning) and [Performance Tuning](https://docs.getbifrost.ai/providers/performance) for detailed guidance.

## File Structure

```
bifrost/
├── docker-compose.yml
├── .env.example
└── README.md
```