---
title: "OmniRoute Vercel Deployment Guide"
version: 3.8.56
lastUpdated: 2026-12-06
---

# OmniRoute Vercel Deployment Guide

This repository has a Vercel Services configuration for the root OmniRoute Next.js app. It is a deployment adaptation, not a Vercel version of the full Docker Compose stack. The current configuration defines one service and routes all public requests to it.

**For the full existing OmniRoute feature set, use a persistent host with Docker Compose.** The [persistent-host deployment guide](./PERSISTENT_HOST_DEPLOYMENT_GUIDE.md) covers durable SQLite, long-running runtime services, optional sidecars, and Redis-free defaults. Vercel is an optional limited dashboard/HTTP deployment, not the production-equivalent full-stack target for this repository today.

## Vercel project configuration

Import the repository into Vercel with the repository root (`.`) as the project root and Next.js as the framework. [`vercel.json`](../../vercel.json) declares service `omniroute`, installs with `npm ci`, builds with `NEXT_DIST_DIR=.next npm run build` so Vercel finds the Next.js output directory, and sets `npm run dev` as the development command. Its catch-all rewrite sends `/(.*)` to `omniroute`.

The dashboard, Next.js API routes such as `/api/*`, and the OpenAI-compatible API under `/v1/*` therefore reach the same service. The rewrite does not create separate API or WebSocket services, expose the Compose ports independently, or guarantee support for long-lived streams or WebSocket upgrades. Vercel runtime and duration limits still apply; verify the exact workload against current [Vercel runtime limits](https://vercel.com/docs/functions/limitations) and [WebSocket guidance](https://vercel.com/docs/functions/websockets).

Set secrets in Vercel's environment-variable settings rather than committing them. Before first use, configure unique values for `JWT_SECRET` and `API_KEY_SECRET`, and replace the public example value for `INITIAL_PASSWORD`. See [`.env.example`](../../.env.example) for the application’s security and environment-variable contract.

## Important state limitation

A successful build or deployment does not make the dashboard a durable, multi-instance production service. The primary application database is SQLite. In the app's cloud-detection path, [`src/lib/db/core.ts`](../../src/lib/db/core.ts) sets `SQLITE_FILE` to `null` and creates an in-memory database; local filesystem data and SQLite are not an external database adapter. Vercel instances can restart or scale independently, so dashboard settings, provider connections, and other database-backed state must not be assumed to survive or be shared across requests or instances.

`DATA_DIR` does not solve this: it selects a filesystem location for local operation, but does not turn the cloud-mode database into durable storage. The repository currently has no supported external primary-database configuration. Treat this Vercel setup as a build/routing adaptation or a non-durable evaluation deployment, not as a production-ready replacement for the Compose deployment. Production use requires a separately engineered and validated durable-state architecture.

## Native Compose services and external integrations

Only `omniroute` is declared as a Vercel service. No other service is currently included because the Compose dependencies either require persistent state, depend on host/container capabilities, or have unresolved runtime compatibility. The route configuration has no service bindings. Vercel bindings apply to services deployed in the same Vercel project; external endpoints must be configured through the application's supported environment variables instead. See [Vercel Services](https://vercel.com/docs/services), [service routing](https://vercel.com/docs/services/routing), and [service bindings](https://vercel.com/docs/services/bindings).

The following are external integration points, not Vercel services or bindings:

- **Redis:** use a separately managed Redis endpoint with `REDIS_URL`. Redis is optional in the application and some features fall back to process-local or SQLite state; that fallback is not shared durable state across Vercel instances. See `src/shared/utils/rateLimiter.ts` and [`docker-compose.yml`](../../docker-compose.yml).
- **Qdrant:** the optional memory integration can use an external Qdrant endpoint configured through `QDRANT_HOST`, `QDRANT_PORT`, and `QDRANT_API_KEY` in [`src/lib/memory/qdrant.ts`](../../src/lib/memory/qdrant.ts). The Compose Qdrant container and its storage volume are not deployed by this Vercel configuration.
- **Bifrost:** OmniRoute has a relay endpoint that can call an external instance through `BIFROST_BASE_URL`. Do not add the pinned Compose image (`ghcr.io/maximhq/bifrost:v1.6.11`) as a Vercel service based on the current evidence: the inspected Bifrost deployment guidance describes newer releases, and compatibility of the pinned image with the documented PostgreSQL-backed ephemeral configuration has not been verified. See [`docker-compose.yml`](../../docker-compose.yml), [`src/app/api/v1/relay/chat/completions/bifrost/route.ts`](../../src/app/api/v1/relay/chat/completions/bifrost/route.ts), and the [Bifrost runtime contract](https://docs.getbifrost.ai/deployment-guides/runtime-contract).
- **CLIProxyAPI:** keep the provider-credential-bearing instance on a separately managed persistent host. OmniRoute has external client hooks such as `CLIPROXYAPI_HOST`, `CLIPROXYAPI_PORT`, `CLIPROXYAPI_API_KEY`, and `CLIPROXYAPI_MANAGEMENT_KEY`; setting them does not deploy or persist the CLIProxyAPI service. See [`.env.example`](../../.env.example) and [`open-sse/executors/cliproxyapi.ts`](../../open-sse/executors/cliproxyapi.ts).
- **ChatGPT Web Codex browser:** a remote CDP endpoint can be selected with `CHATGPT_WEB_CODEX_CDP_URL`, with `CDP_PROXY_TOKEN` available for the proxy integration. Browser profile persistence and authentication must be provided and tested by the external browser service. The Compose Chromium container and profile volume are not deployed here. See [`.env.example`](../../.env.example) and [`docker-compose.yml`](../../docker-compose.yml).
- **Codex app-server:** an externally hosted endpoint can be configured with `OMNIROUTE_CODEX_APPSERVER_WS` and its token setting. This is not a Vercel sidecar; the Compose service depends on a long-running process and shared credentials/profile state. See [`.env.example`](../../.env.example) and [`docker-compose.yml`](../../docker-compose.yml).
- **CLI and host profiles:** the Compose CLI profile mounts the Docker socket, while the host profile mounts host binaries and user credential directories. Those capabilities are not provided by this Vercel configuration and should remain on an appropriately secured persistent host.

## Scope and assumptions

The verified service name is `omniroute`. Its only public Vercel route is the catch-all `/(.*)`, which sends the dashboard and application routes to that service. There are no internal Vercel-only components and no service bindings in this configuration. Redis, Qdrant, Bifrost, CLIProxyAPI, CDP, and Codex app-server endpoints are external integrations only when explicitly configured; they are not created or routed by Vercel here.

This repository configuration has not been deployed to a Vercel account as part of this change. A successful Vercel platform build, runtime behavior for streaming/WebSockets, external-service connectivity, and production persistence are therefore not claimed as validated.

## References

- [Vercel Services](https://vercel.com/docs/services)
- [Vercel service routing](https://vercel.com/docs/services/routing)
- [Vercel service bindings](https://vercel.com/docs/services/bindings)
- [Vercel function limitations](https://vercel.com/docs/functions/limitations)
- [Vercel WebSockets](https://vercel.com/docs/functions/websockets)
- [Bifrost runtime contract](https://docs.getbifrost.ai/deployment-guides/runtime-contract)
