# Project Overview: deploy-coolify

Dockerfile/Docker Compose deployment recipes for [Coolify](https://coolify.io), the self-hosted PaaS. Config-only infrastructure repo — no application source code. MIT licensed.

- **Remote:** https://github.com/rh-id/deploy-coolify.git
- **Branch:** `main` (single branch, linear history)
- **Languages:** YAML (Compose), Dockerfile (BuildKit/heredoc), Bash (inline entrypoint), Markdown docs. No package manifests, no CI.

## Services

| Service | Path | Build pack | Description |
|---|---|---|---|
| Moodle 5.2 | `moodle/` | Dockerfile | Moodle 5.2 + Apache + PHP 8.3; supports PostgreSQL, MySQL, MariaDB, Aurora MySQL, MS SQL |
| PostgreSQL 18.3 | `postgresql/` | Docker Compose | Standalone PostgreSQL; shared DB resource for the other services |
| Bifrost | `bifrost/` | Docker Compose | OpenAI-compatible AI gateway (maximhq/bifrost), SQLite or external PostgreSQL, tuned 100–500 RPS |

## How services compose into a stack
- `postgresql/` is the shared database. `moodle` and `bifrost` both document connecting to it externally (moodle's embedded PG was removed in commit df9bb5e).
- Cross-service networking via Coolify "Connect to Predefined Network"; hostname convention `postgresql-<resource-uuid>`.

## History themes
Iterative hardening of the same three services: HTTPS redirect-loop fixes (moodle sslproxy), DocumentRoot fix, externalizing databases, adopting Coolify magic variables (`SERVICE_PASSWORD_*`), resource tuning (bifrost).
