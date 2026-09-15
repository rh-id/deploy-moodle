# RustDesk Server

Self-hosted RustDesk remote-desktop server via Docker Compose. Uses the official `rustdesk/rustdesk-server-s6` image (RustDesk Server OSS 1.1.16) — one container running both `hbbs` (ID / rendezvous / signaling) and `hbbr` (relay). The relay is only the fallback path: when NAT hole punching succeeds, sessions go direct P2P and consume no server bandwidth.

## Before You Deploy

1. Set `RUSTDESK_RELAY` to the address clients will dial, with `:21117` appended (a bare IP works too). The value **must match** whatever clients configure as their ID server — if it does not, direct (P2P) sessions work but relayed sessions silently fail.
2. Open **TCP 21115–21117 + UDP 21116** in your provider's firewall/security group. Coolify does not manage this.
3. If the hostname is on Cloudflare, the DNS record must be **DNS-only (grey cloud)** — proxied mode only forwards HTTP/HTTPS ports and would break these.

## Ports

| Port | Protocol | Purpose |
|---|---|---|
| 21115 | TCP | NAT-type test (hbbs) |
| 21116 | TCP + UDP | ID registration, heartbeat, hole punching (hbbs) |
| 21117 | TCP | Relay traffic (hbbr) |
| 21118 | TCP | hbbs WebSocket for web clients (optional, commented out in the compose) |
| 21119 | TCP | hbbr WebSocket relay for web clients (optional, commented out in the compose) |

## Coolify Setup

1. Create a new resource in Coolify
2. Set the **Build Pack** to **Docker Compose**
3. Set the **Docker Compose Location** to `rustdesk/docker-compose.yml`
4. **Leave the domain field empty** — RustDesk speaks raw TCP/UDP, not HTTP, so Traefik cannot route it; exposure comes solely from the compose `ports:`
5. Deploy

> **Note:** The compose `healthcheck:` uses the image's built-in `/usr/bin/healthcheck.sh`. If Coolify's own HTTP health check complains about a non-HTTP service, disable it via Coolify's `exclude_from_hc` toggle (a UI option, not a compose key).

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `RUSTDESK_RELAY` | Yes (in practice) | `rustdesk.example.com:21117` | Relay address hbbs advertises to clients. Must match the client-facing address with `:21117` appended |
| `RUSTDESK_ENCRYPTED_ONLY` | No | `1` | `1` = hbbs and hbbr reject clients without the correct public key (prevents open-relay abuse) |

## Key Management

On first start, `hbbs` auto-generates an ed25519 keypair in the `rustdesk-data` volume:

- `id_ed25519` — private key
- `id_ed25519.pub` — public key; its contents are the **Key** every client configures

Retrieve the public key:

```bash
docker compose exec rustdesk cat /data/id_ed25519.pub
```

Critical files to back up (all inside `rustdesk-data`, a few KB total): `id_ed25519`, `id_ed25519.pub`, and `db_v2.sqlite3`.

> **Important:** Losing `id_ed25519` invalidates every configured client. Back up all three files daily:
>
> ```bash
> docker run --rm -v <project>_rustdesk-data:/data -v "$PWD:/backup" busybox tar czf /backup/rustdesk-data-$(date +%F).tgz -C /data .
> ```
>
> `<project>` is the compose/Coolify project name prefixing the volume.

## Client Configuration

RustDesk client → Settings → Network → unlock, then:

| Field | Value |
|---|---|
| ID Server | your address (`rustdesk.example.com` or bare IP) |
| Relay Server | leave blank (deduced as `:21117`) |
| API Server | leave blank (Pro only) |
| Key | contents of `id_ed25519.pub` |

With `ENCRYPTED_ONLY=1`, a client presenting a wrong or missing key is refused.

## Verify

1. Ports reachable from outside:
   ```bash
   for p in 21115 21116 21117; do nc -vz <address> "$p"; done
   ```
2. Two devices connect through your server (the connection banner shows your server ID).
3. Forced-relay test — proves the hbbr path works:
   ```bash
   docker compose exec rustdesk sh -c "printf 'always-use-relay Y' | nc 127.0.0.1 21115"
   ```
   Reconnect and confirm the session reports "Relayed", then revert:
   ```bash
   docker compose exec rustdesk sh -c "printf 'always-use-relay N' | nc 127.0.0.1 21115"
   ```

## Troubleshooting

| Symptom | Most likely cause | Where to look |
|---|---|---|
| Client never shows "ready" (green dot) | UDP 21116 blocked upstream, or the `/udp` mapping is missing | Provider security group; `ports:` contains `"21116:21116/udp"`; hbbs logs for client heartbeats |
| Direct sessions work, relayed sessions fail | `RUSTDESK_RELAY` doesn't match the address clients dial | Set RELAY to `<clients' address>:21117` |
| Client connects, then is refused | Key mismatch (`ENCRYPTED_ONLY=1` rejects wrong/absent keys) | Client Key field vs `id_ed25519.pub` contents |
| Container unhealthy, ports unreachable from inside | One s6 service crashed | `docker compose logs rustdesk` (both daemons log to the container log) |

## Upgrade

Bump the image tag in `docker-compose.yml`, then:

```bash
docker compose pull && docker compose up -d
```

Confirm the public key is unchanged afterwards. Stay on **≥ 1.1.16** — earlier releases have an unauthenticated UDP amplification issue.

## Further Reading

See [`PLAN.md`](PLAN.md) for the full research, sizing, and security rationale.
