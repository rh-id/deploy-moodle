# Suggested Commands (Windows, Git Bash)

## Read-only / analysis
- `git log --oneline`, `git status`, `git diff` — history inspection (single branch `main`)
- `grep -rn "ports:" */docker-compose.yml` — verify no host port mappings were introduced
- Serena search tools (`search_for_pattern`, `find_file`) for quick lookups

## Validation
- `docker compose -f bifrost/docker-compose.yml config` — validate compose syntax
- `docker compose -f postgresql/docker-compose.yml config` — validate compose syntax
- `docker build moodle/` — build Moodle image (needs network; clones Moodle from GitHub)
- `yamllint bifrost/ postgresql/` — if installed

## Git
- Commits go straight to `main` (single-branch repo). Push: `git push origin main`.
