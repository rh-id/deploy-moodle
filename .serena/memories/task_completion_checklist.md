# Task Completion Checklist

Before delivering changes to this repo:
1. Compose files validate: `docker compose -f <file> config` (or YAML lint).
2. No host port mappings introduced (Coolify proxy fronts all services).
3. `restart: unless-stopped` present on all services.
4. Healthcheck present/unchanged on every service.
5. No real secrets committed — placeholders only in `.env.example`; use Coolify magic variables for passwords.
6. README updated if env vars/volumes/structure changed: env table (Variable/Required/Default/Description) + "File Structure" ASCII tree.
7. Shell content keeps LF endings (`.gitattributes` enforces `*.sh eol=lf`; Dockerfile heredocs rely on it).
8. New services follow the uniform layout: README.md + deploy artifact (+ .env.example for Compose).
