# deploy-coolify

Dockerfile-based deployments for [Coolify](https://coolify.io).

## Services

| Service | Path | Description |
|---|---|---|
| Moodle 5.2 | [`moodle/`](moodle/) | Moodle 5.2 + Apache + PHP 8.3 (PostgreSQL, MySQL, MariaDB, Aurora MySQL, MS SQL) |
| PostgreSQL 18.3 | [`postgresql/`](postgresql/) | Standalone PostgreSQL via Docker Compose |
| Bifrost | [`bifrost/`](bifrost/) | AI gateway with SQLite/PostgreSQL via Docker Compose (100-500 RPS tuned) |
| RustDesk Server 1.1.16 | [`rustdesk/`](rustdesk/) | Self-hosted hbbs + hbbr (ID/rendezvous + relay) via Docker Compose (Coolify-ready) |

## License

[MIT](LICENSE)
