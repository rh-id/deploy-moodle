# Conventions & Structure

## Uniform per-service layout
Each service dir = `README.md` + deploy artifact. Compose services additionally get `.env.example` + a `docker-compose.yml` with exactly one service. Moodle (Dockerfile pack) has no `.env.example` — env vars documented as README table instead.

## README structure (all services)
Title → one-line description → Quick Start → "Coolify Setup" (build pack + location) → Environment Variables table (Variable / Required / Default / Description) → Data Persistence → "File Structure" ASCII tree (last section).

## Coolify-first rules
- Never map host ports — Coolify reverse proxy fronts everything.
- `restart: unless-stopped` everywhere.
- Every service/compose file has a healthcheck.
- Secrets via Coolify magic variables (`SERVICE_PASSWORD_POSTGRES`) or shared env vars (`{{environment.DB_PASSWORD}}`) — never commit real values. `.env.example` holds placeholders only.
- Cross-service networking: Coolify "Connect to Predefined Network"; hostname `postgresql-<resource-uuid>` (documented identically in all three READMEs).

## Line endings
`.gitattributes`: `* text=auto`, `*.sh text eol=lf`. Moodle's entrypoint is a heredoc inside the Dockerfile; the Dockerfile defensively runs `sed -i 's/\r$//'` due to past CRLF issues. Keep LF for shell content.
