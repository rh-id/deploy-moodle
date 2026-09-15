# Services Cheat Sheet

## moodle/ — Moodle 5.2 LMS (Dockerfile build pack)
- Files: `Dockerfile` (~143 lines), `README.md` (env vars as table; no .env.example).
- Base: `moodlehq/moodle-php-apache:8.3`; clones `MOODLE_502_STABLE` from GitHub (build arg `MOODLE_BRANCH`).
- Port 80; VOLUME `/var/moodledata` (configure as Coolify persistent storage).
- Inline heredoc configs: PHP production ini (memory_limit 256M, opcache tuning), supervisord (apache + cron), custom `docker-entrypoint.sh`.
- Entrypoint: waits for external DB (bash /dev/tcp probe), runs `admin/cli/install.php` non-interactively on first run, injects `$CFG->sslproxy = true;` via sed (fixes HTTPS redirect loop behind Coolify proxy), installs per-minute cron via /etc/cron.d/moodle.
- Env vars (names): required `MOODLE_WWWROOT`, `MOODLE_PASSWORD`, `MOODLE_DATABASE_HOST`; optional `MOODLE_DATABASE_TYPE` (pgsql|mysqli|mariadb|auroramysql|sqlsrv, default pgsql), `MOODLE_DATABASE_NAME` (default moodle), `MOODLE_DATABASE_USER` (default moodle), `MOODLE_DATABASE_PASSWORD`, `MOODLE_DATABASE_PORT` (auto: 5432/3306/1433), `MOODLE_USERNAME` (default admin), `MOODLE_EMAIL` (default admin@example.com), `MOODLE_SITE_NAME`.
- Gotcha: DB password has weak placeholder default (`moodlepass`) — insecure fallback, placeholder only.
- Healthcheck: `curl -f http://localhost/`.

## postgresql/ — PostgreSQL 18.3 (Compose build pack)
- Files: `docker-compose.yml`, `.env.example`, `README.md`.
- Image `postgres:18.3`; no host port mapping (internal 5432 only).
- Volume `pgdata` → `/var/lib/postgresql` — NOT `/var/lib/postgresql/data` (PG 18+ data dir layout change; see docker-library/postgres#1259).
- Env vars (names): `SERVICE_PASSWORD_POSTGRES` (Coolify magic variable), `POSTGRES_USER` (default postgres). `POSTGRES_DB` deliberately removed ("ship only postgres database").
- Healthcheck: `pg_isready`.
- README documents cross-resource networking: hostname `postgresql-<resource-uuid>`, password sharing via Coolify shared env vars (`{{environment.DB_PASSWORD}}`).

## bifrost/ — AI gateway (Compose build pack)
- Files: `docker-compose.yml`, `.env.example`, `README.md`.
- Image `maximhq/bifrost:latest` (prebuilt, no Dockerfile). OpenAI-compatible gateway, multi-provider routing (OpenAI, Anthropic, Bedrock, etc.).
- Port 8080 (UI + API; healthcheck `/health`); no host port mapping.
- Volume `bifrost-data` → `/app/data` (config.db, logs.db, optional config.json).
- Env vars (names): `LOG_LEVEL` (default info), `LOG_STYLE` (default json), `GOMEMLIMIT` (default 900MiB), `BIFROST_DB_TYPE` (empty=SQLite, `postgres`=external PG), `BIFROST_DB_DSN` (required only in postgres mode). Hardcoded `GOGC=200`.
- Resources: CPU limit 2 / reserve 1, mem limit 1G / reserve 512M, nofile ulimit 16384 (100–500 RPS tuning).
- Healthcheck: `http://localhost:8080/health`.
