# RustDesk Relay Server — Deployment Plan

> Status: **plan** (not yet implemented). Target platform: [Coolify](https://coolify.io) as a Docker Compose resource, matching the conventions of `bifrost/` and `postgresql/` in this repo.

## 1. Scope and recommendation

RustDesk is an open-source remote desktop (TeamViewer/AnyDesk alternative). Self-hosting the server replaces RustDesk's public rendezvous/relay cluster with your own, so device discovery and traffic stay on your infrastructure.

**A "relay server" alone is not deployable.** The server side is two cooperating daemons:

| Daemon | Role |
|---|---|
| `hbbs` | ID / rendezvous / signaling server. Clients register and heartbeat here; it brokers NAT hole punching. |
| `hbbr` | **Relay server.** Pure TCP data pipe used only when hole punching fails and direct P2P is impossible. |

**Recommendation: RustDesk Server OSS (free) v1.1.16, `rustdesk/rustdesk-server-s6` image**, one container running both `hbbs` + `hbbr`.

Rationale:
- OSS covers ID registration, hole punching and relay — everything needed for private remote access. Pro ($11.88–23.88+/mo per the pricing page as of 2026-09) adds a web console (port 21114), address book, 2FA, user management, audit logs, custom client generator, and geo-distributed relays. None of that is required for a relay deployment; OSS→Pro migration later is just "deploy Pro, copy `id_ed25519` into the new volume".
- The **s6** variant is preferred over the classic `rustdesk/rustdesk-server` image because it ships a built-in `HEALTHCHECK` script, an `ENCRYPTED_ONLY` switch, `KEY_PUB`/`KEY_PRIV` env injection, and a BusyBox shell (so `docker exec` debugging works — the classic image is `FROM scratch` with no shell).
- Pin `1.1.16` (2026-07-20) or later: it fixes an unauthenticated UDP punch-hole reflection/amplification issue and an i32 overflow that marked peers offline after ~25–50 days.

## 2. Key research findings

### 2.1 How connections flow
1. Client A asks `hbbs` to reach client B.
2. `hbbs` attempts NAT hole punching (UDP 21116 primary; 21115/TCP for NAT-type test, 21116/TCP for TCP hole punching).
3. If punching succeeds → **direct P2P, zero server bandwidth** (official docs: majority of cases).
4. If it fails → session relays through `hbbr` (port 21117). A relayed 1080p session moves **30 Kbps–3 Mbps upstream + the same downstream through the server**; typical office work ≈ 100 Kbps.

### 2.2 Port matrix

| Port | Proto | Daemon | Purpose | Required? |
|---|---|---|---|---|
| 21114 | TCP | — | Pro web console/API only | No (OSS) |
| 21115 | TCP | hbbs | NAT type test | **Yes** |
| 21116 | **TCP + UDP** | hbbs | ID registration, heartbeat, hole punching | **Yes — both protocols** |
| 21117 | TCP | hbbr | Relay traffic | **Yes** |
| 21118 | TCP | hbbs | WebSocket for web clients | Optional |
| 21119 | TCP | hbbr | WebSocket relay for web clients | Optional |

Minimum public surface: **TCP 21115–21117 + UDP 21116**. The core protocol is raw TCP/UDP — it cannot go through Coolify's Traefik HTTP proxy; ports must be published directly. Only 21118/21119 (WebSocket) could sit behind a proxy, and official docs warn hbbs/hbbr then trust unvalidated `X-Real-IP` headers — keep them firewalled unless web clients are actually needed.

### 2.3 Keys and encryption
- On first start `hbbs` auto-generates an ed25519 keypair: `id_ed25519` (private) + `id_ed25519.pub` (public), stored in the data volume. **The contents of `id_ed25519.pub` are the "Key" clients paste into their settings. Losing the private key invalidates every configured client.**
- `hbbr`'s default is **no key validation** (anyone could relay through an exposed relay). The s6 image's `ENCRYPTED_ONLY=1` fixes this — plan sets it.
- `ALWAYS_USE_RELAY=Y` optionally forbids direct P2P (compliance/inspection use case; costs server bandwidth).

### 2.4 Versions (verified 2026-09-15)
| Artifact | Latest stable | Date |
|---|---|---|
| rustdesk-server (OSS images) | 1.1.16 | 2026-07-20 |
| rustdesk-server-pro | 1.8.6 | 2026-08-31 |
| RustDesk client | 1.4.9 | 2026-07-06 |

Known traps: Docker Hub has stray `1.4.5-amd64`-style server tags with no matching release (do not use); the "rename the installer to `RustDesk-host=…,key=….exe`" config trick is reported broken on client 1.4.7 (issue #15177) — use the Export/Import config string or `--config` instead.

### 2.5 Coolify compatibility
- **No official Coolify template** (0 hits in `service-templates.json`; open feature requests #9453, #10217).
- Community-verified working pattern (discussion #9453): deploy as a **Docker Compose resource** with plain `ports:` mappings (including `21116/udp`), rely on the image's healthcheck rather than Coolify's HTTP health check, and **do not attach a Coolify domain** to the resource — RustDesk is not an HTTP app. If the hostname is behind Cloudflare it must be **DNS-only (grey cloud)**.
- `network_mode: host` (official default) also works and preserves real client IPs, but bypasses Coolify's port management; bridge mode with explicit mappings is the better fit for this repo and is confirmed working.

### 2.6 Sizing
Official guidance: minimal — "a basic cloud server, even a Raspberry Pi" (RustDesk's own public servers run 2 vCPU / 4 GB). CPU/RAM are trivial; **bandwidth is the real constraint** because each relayed session costs 2× its traffic. Suggested floor: 1 vCPU / 1–2 GB RAM for the whole VPS (including OS and Coolify — the compose caps the container itself at 512M, ample for the two daemons); pick the VPS by monthly transfer budget and latency to clients (relay location = added latency for relayed sessions only).

## 3. Target architecture

```
                 ┌─────────────────────── VPS (Coolify) ───────────────────────┐
                 │ compose resource "rustdesk" (rustdesk-server-s6:1.1.16)     │
 Client A ─────▶ │   hbbs :21115/tcp  :21116/tcp+udp   ID, heartbeat, punching │
 Client B ─────▶ │   hbbr :21117/tcp                   relay, ENCRYPTED_ONLY   │
                 │   volume: rustdesk-data (id_ed25519, id_ed25519.pub, db)    │
                 └─────────────────────────────────────────────────────────────┘
 Path 1 (normal):  A ↔ B direct P2P after hbbs-brokered hole punch (no server traffic)
 Path 2 (fallback):A ↔ hbbr ↔ B relayed (server carries 2× session bandwidth)
```

Prerequisites:
- A VPS reachable on TCP 21115–21117 + UDP 21116. Both gates must be open: the provider security group/cloud firewall and, if present, the host OS firewall (Docker-published ports normally bypass ufw INPUT rules, so the provider security group is usually the effective gate). Coolify itself has no firewall component and does not block published ports.
- A DNS A record, e.g. `rustdesk.example.com → VPS IP`, **DNS-only if on Cloudflare**.

## 4. Implementation steps

1. **Create `rustdesk/docker-compose.yml`** (draft below), `rustdesk/.env.example` (`RUSTDESK_RELAY`, `RUSTDESK_ENCRYPTED_ONLY`), and `rustdesk/README.md`; add a row to the repo README services table.
2. **In Coolify:** New Resource → *Docker Compose* → point it at this repo/path (or paste the compose). Do **not** assign a domain. If Coolify's own HTTP health check complains about a non-HTTP service, disable it via Coolify's per-service health-check option (`exclude_from_hc` — a Coolify UI toggle/label, not a compose key); the compose `healthcheck:` below already uses the image's own `/usr/bin/healthcheck.sh`.
3. **Deploy**, then confirm `rustdesk` container is `healthy` and first-start logs contain the generated `Key: …`.
4. **Record the public key**: `docker compose exec rustdesk cat /data/id_ed25519.pub`, the Coolify container terminal, or the first-start logs (`Key: …`). Coolify prefixes container names, so a bare `docker exec rustdesk …` may not resolve. Back up **both** key files immediately (§7).
5. **Configure clients** (§5): ID Server = `rustdesk.example.com`, Key = public key. Relay is deduced as `rustdesk.example.com:21117` automatically; set explicitly if preferred.
6. **Verify** (§6), then harden (§8).

### docker-compose.yml (draft, repo conventions)

```yaml
services:
  rustdesk:
    image: rustdesk/rustdesk-server-s6:1.1.16
    environment:
      # Advertised relay address handed to clients by hbbs
      RELAY: ${RUSTDESK_RELAY:-rustdesk.example.com:21117}
      # Require the correct key on hbbs AND hbbr (no open relay)
      ENCRYPTED_ONLY: ${RUSTDESK_ENCRYPTED_ONLY:-1}
      # Optional: forbid direct P2P, always relay (compliance mode)
      # ALWAYS_USE_RELAY: ${RUSTDESK_ALWAYS_USE_RELAY:-0}
    volumes:
      - rustdesk-data:/data
    ports:
      - "21115:21115/tcp"   # hbbs NAT-type test
      - "21116:21116/tcp"   # hbbs TCP hole punching / connection service
      - "21116:21116/udp"   # hbbs ID registration, heartbeat, UDP hole punching
      - "21117:21117/tcp"   # hbbr relay
      # Uncomment only if the web client (rustdesk.com/web or /web) is needed:
      # - "21118:21118/tcp" # hbbs WebSocket
      # - "21119:21119/tcp" # hbbr WebSocket relay
    healthcheck:
      test: ["CMD", "/usr/bin/healthcheck.sh"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 15s
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 128M
    restart: unless-stopped

volumes:
  rustdesk-data:
```

Notes:
- Keys auto-generate into the `rustdesk-data` volume on first start. To pre-seed a known keypair instead, set `KEY_PUB` + `KEY_PRIV` env (both or neither).
- Alternative (official-style, two containers, classic image, `network_mode: host`) is documented in official docs but loses the healthcheck and Coolify port management; not recommended here.
- Set `RUSTDESK_RELAY` in Coolify's env vars to the real address clients will dial (hostname or `<public-ip>:21117` — see §9); keep `RUSTDESK_ENCRYPTED_ONLY=1`.

## 5. Client configuration (per device)

RustDesk client → Settings → Network → unlock, then:

| Field | Value |
|---|---|
| ID Server | `rustdesk.example.com` (or `host:21116` if non-standard port) |
| Relay Server | leave blank (deduced `:21117`) or `rustdesk.example.com:21117` |
| API Server | leave blank (Pro only) |
| Key | contents of `id_ed25519.pub` |

Distribution options: Export/Import Server Config string from a configured client, `rustdesk --config <string>`, deployment scripts/MDM. Avoid the installer-rename trick on client ≥1.4.7 (reported broken). Unconfigured clients silently fall back to RustDesk's **public** servers — spot-check the green "ready" dot shows your server ID.

## 6. Verification checklist

1. Container `healthy`; `docker compose logs rustdesk` shows `Key: <pubkey>` and no punch-service errors.
2. TCP ports reachable from outside: `for p in 21115 21116 21117; do nc -vz rustdesk.example.com "$p"; done`; UDP 21116 reachable (hbbs logs a heartbeat from a test client).
3. Connect device A → device B through the custom server; connection banner shows server ID.
4. Confirm relay path works: send `always-use-relay Y` to hbbs's loopback runtime console (port 21115), reconnect, verify the session reports "Relayed", then revert with `always-use-relay N`. The console only accepts loopback connections, so in this containerized (bridge) deployment run it inside the container: `docker compose exec rustdesk sh -c "printf 'always-use-relay Y' | nc 127.0.0.1 21115"`.
5. Wrong-key rejection: a client with a wrong Key must fail to connect (proves `ENCRYPTED_ONLY`).
6. Bandwidth sanity: relayed-session bitrate stays within the expected range (30 Kbps–3 Mbps per §2.1) and the VPS uplink isn't saturated; direct sessions are unaffected by the server.

Common failure modes:

| Symptom | Most likely cause | Where to look |
|---|---|---|
| Client never shows "ready" (green dot) | UDP 21116 blocked upstream, or the `/udp` mapping is missing | Provider security group; `ports:` contains `"21116:21116/udp"`; hbbs logs for client heartbeats |
| Direct sessions work, relayed sessions fail | `RUSTDESK_RELAY` doesn't match the address clients dial | §9 FAQ; set RELAY to `<clients' address>:21117` |
| Client connects, then is refused | Key mismatch (`ENCRYPTED_ONLY=1` rejects wrong/absent keys) | Client Key field vs `id_ed25519.pub` contents |
| Container unhealthy, ports unreachable from inside | One s6 service crashed | `docker compose logs rustdesk` (both daemons log to the container log) |

## 7. Backup and recovery

- Critical data (all inside `rustdesk-data`): `id_ed25519`, `id_ed25519.pub`, `db_v2.sqlite3`.
- Backup: `docker run --rm -v <project>_rustdesk-data:/data -v "$PWD:/backup" busybox tar czf /backup/rustdesk-data-$(date +%F).tgz -C /data .` — automate daily (the files are a few KB); losing `id_ed25519` means reconfiguring every client.
- Restore: recreate the stack, drop the two key files (+ db) into the volume (or use `KEY_PUB`/`KEY_PRIV`), restart.

## 8. Security hardening

- Firewall: expose **only** TCP 21115–21117 + UDP 21116; keep 21118/21119 closed unless web clients are required (they trust `X-Real-IP` when exposed raw).
- `ENCRYPTED_ONLY=1` everywhere (set in compose) — prevents open-relay abuse.
- Keep server image ≥ 1.1.16 (UDP amplification fix); upgrade via tag bump + `docker compose pull && docker compose up -d`, verifying the key is unchanged afterward.
- Hostname need not be secret, but don't advertise it; access control is the key + client-side permissions. OSS has no audit log (Pro feature) — ship `docker logs` to your log stack if you need traces.
- No login surface exists on OSS (nothing to brute-force); the s6 image's services still run as root in-container (official images do) — acceptable risk for a single-purpose VPS, note in README.

## 9. FAQ — ports, DNS, and the Coolify domain field

**How does port mapping work here?** The `ports:` block in the compose file is the entire mechanism: Docker publishes those ports on the host and forwards them into the container (bridge network). A client resolves `rustdesk.example.com` to the VPS IP and dials TCP 21115, TCP+UDP 21116, and TCP 21117 directly — no reverse proxy in the path. The provider security group and OS firewall must allow these ports; Coolify does not manage either.

**Is a subdomain A record required?** No — clients accept a bare IP for ID/relay server. The name is a convenience: it survives VPS migration without reconfiguring every client, and is only required later for TLS-terminated endpoints (Pro console, web client WSS). If wanted, it is one A record (`rustdesk`) in the existing `example.com` zone → VPS IP, set **DNS-only (grey cloud)** on Cloudflare — proxied mode only forwards HTTP/HTTPS ports and would break 21115–21117. If you point clients at the bare IP instead, set `RUSTDESK_RELAY=<public-ip>:21117` in the compose env — the `RELAY` value must always match the address clients dial, or direct sessions work while relayed sessions silently fail.

**Why can't `rustdesk.example.com` be set in Coolify's domain field?** That field only generates Traefik rules: "route HTTPS requests with `Host: rustdesk.example.com` to the container's HTTP port". RustDesk clients never speak HTTP — they dial raw TCP/UDP on 21115–21117 — so the field would route to a port that serves nothing (OSS serves no HTTP at all) and would not open the ports clients actually use; exposure comes solely from compose `ports:`. Leave it empty. The one future exception: enabling the web client, where a domain + Traefik WSS → 21118/21119 would make sense.

## 10. Open decisions (needed before implementation)

1. **Hostname** for the A record (plan draft uses `rustdesk.example.com`) and which VPS this lands on.
2. **Web client** needed? If yes, uncomment 21118/21119 and plan a proxied WSS setup; otherwise leave closed.
3. **`ALWAYS_USE_RELAY`**: default off (direct P2P preferred, saves bandwidth); turn on only for inspection/compliance requirements.
4. OSS confirmed as the choice (Pro deferred) — revisit if a web console/SSO/audit log becomes a requirement.
