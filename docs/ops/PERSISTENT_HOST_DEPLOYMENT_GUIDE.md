---
title: "OmniRoute Persistent-Host Deployment Guide"
version: 3.8.56
lastUpdated: 2026-12-06
---

# OmniRoute on a persistent host

Use this deployment model when you need the existing OmniRoute runtime to retain durable SQLite state, long-running WebSocket listeners, scheduled/background work, or host-integrated tools. It runs OmniRoute on a persistent Linux machine with Docker Compose and a durable `/app/data` mount. It is not a Vercel deployment.

The Vercel configuration remains a limited single-Next.js-service option. It does not provide durable primary storage or the persistent processes and host capabilities described here. See the [Vercel deployment guide](./VERCEL_DEPLOYMENT_GUIDE.md) for that scope.

## Requirements

Use a Linux host that stays online, has Docker Engine with the Compose v2 plugin, and has durable disk space for the database, logs, provider configuration, browser profiles, and backups. For public access, put a TLS reverse proxy such as Nginx or Caddy in front of OmniRoute. The Compose files bind application ports to loopback by default; preserve that setting when using a same-host reverse proxy.

Keep a backup of the host's `data/` directory and any enabled sidecar volumes. Protect the host as a single-tenant system. In particular, the `cli` Compose profile mounts the Docker socket and grants the app container broad control of the host Docker daemon.

## Start the app without Redis

From a trusted checkout of the desired release:

```bash
cp .env.example .env
```

Set unique, high-entropy values for `JWT_SECRET`, `API_KEY_SECRET`, `STORAGE_ENCRYPTION_KEY`, and `MACHINE_ID_SALT`. Set `INITIAL_PASSWORD` to a strong first-login password, enable `AUTH_COOKIE_SECURE=true` for HTTPS, and set `REQUIRE_API_KEY=true` when the inference API is publicly reachable without an upstream authentication layer. Configure provider credentials in the dashboard or supported environment variables. Do not commit `.env`.

Choose exactly one main app profile. Start the minimal service with:

```bash
docker compose --profile base up -d --build
```

Use `web` instead of `base` when you need the bundled Chromium/Playwright runtime and browser-backed providers:

```bash
docker compose --profile web up -d --build
```

Use `cli` when you need the bundled CLI executors. This profile also mounts `/var/run/docker.sock`, which gives the container broad host control. Use it only on a trusted single-tenant host and keep the published app ports private behind the reverse proxy. Use the `host` profile instead when you explicitly want to mount host CLI binaries and credential directories; it is Linux-first and its mounts must be reviewed for your machine. The main app profiles share a container name, so do not start `base`, `web`, `cli`, and `host` simultaneously.

The runtime state is stored under `./data` on the host and mounted at `/app/data`. Ensure the directory is writable by the container's `node` user (UID 1000), for example with `sudo chown -R 1000:1000 ./data` before first start.

## Redis is opt-in

The Compose stack now runs without Redis by default. Leave `REDIS_URL` empty and do not enable the `redis` profile. OmniRoute uses its supported SQLite or process-local fallbacks for features that can run without Redis. Process-local rate limits are not globally shared across multiple app instances; this does not affect the durability of the primary SQLite database on the persistent host.

If shared Redis-backed rate limiting or another explicitly Redis-backed feature is needed, add this to `.env`:

```dotenv
REDIS_URL=redis://redis:6379
```

Then start the selected app profile and Redis together. For example:

```bash
docker compose --profile base --profile redis up -d --build
```

Replace `base` with the one app profile you selected. Redis is optional coordination/cache infrastructure; it is not a substitute for the primary database.

## Optional integrations

Add optional Compose profiles only when you need their feature and have reviewed their credentials and persistence requirements:

- `memory` adds Qdrant. SQLite remains the canonical memory store in the current design; Qdrant is an optional vector side-index.
- `cliproxyapi` adds the CLIProxyAPI sidecar and its separate provider-credential storage.
- `codex-app-server` adds the Codex CLI app-server sidecar and its persistent Codex home/token volumes.
- `bifrost` adds the pinned Bifrost sidecar. Its compatibility should be verified against the exact release before enabling it in a production deployment.

For example, a CLI app with the Codex app-server and CLIProxyAPI profiles, still without Redis, can be started with:

```bash
docker compose --profile cli --profile codex-app-server --profile cliproxyapi up -d --build
```

Not all provider or host integrations are enabled by one Compose command. Select a main app profile and only the optional sidecars needed for the integrations you actually configured. Some capabilities still require host-side binaries, a persistent browser profile, or separately configured provider credentials.

## Verify and operate

Check service state and logs:

```bash
docker compose ps
docker compose logs -f
curl -fsS http://127.0.0.1:20128/api/health/ping
```

The app should report a healthy response. Confirm login, configure a provider credential, and run a small inference request before exposing the service publicly. These steps verify your deployed host; a successful Compose start alone does not verify provider credentials or every optional integration.

Back up `./data` regularly and separately back up any enabled sidecar volumes that contain credentials or profiles. Test restore procedures before upgrading. Upgrade from a clean, trusted release checkout and preserve the durable data directory. Do not run multiple OmniRoute replicas against the same SQLite file; the repository's SQLite architecture is a single-writer deployment model.

## Vercel boundary

Vercel may still serve a limited dashboard/HTTP subset, but this repository does not currently provide a supported external primary-database adapter for the full app. Cloud-mode SQLite is in-memory. Raw WebSocket upgrades, process-resident schedulers, CLI/Docker controls, and embedded/browser sidecars also need capabilities not created by the Vercel service declaration. Use the persistent-host path above when those features are required, or engineer and validate external database, worker, WebSocket, storage, and integration services before claiming Vercel feature parity.
