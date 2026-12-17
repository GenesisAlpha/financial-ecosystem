# Financial Ecosystem — Canonical Handover Index (EXEC-001 → EXEC-003)

**Last Updated:** 2026-12-17  
**Host Infrastructure:** AtlasDesk-AWS (`18.227.179.255`, private internal host `ip-10-20-1-44`, Tailscale `100.85.113.101`)  
**Reverse Proxy:** Caddy (`gwd-caddy`) over Docker network `gwd_gwd-net`

## Handover Documents
1. [XPAY-EXPERT.md](./XPAY-EXPERT.md) — Core Orchestrator, Observer (`LBusiness`), Fee Engine, Marketplace & Billing V3
2. [MBWAY-PRO.md](./MBWAY-PRO.md) — License Engine V2, Manual Payment Rails (`0015`), XPAY S2S Bridge & Per-License Keys
3. [PIXBRASIL-ORG.md](./PIXBRASIL-ORG.md) — Clean Baseline (`55` tables), Personal/Business Onboarding, Provider Library & Policy Engine
4. [OMH-HERMES-STAFFING-AND-OPERATIONS.md](./OMH-HERMES-STAFFING-AND-OPERATIONS.md) — Two-Track Team Proposal (Engineering vs. OMH/Hermes Client Ops) & Guardrails

## Live Infrastructure Topology

| Service | Container | Internal Bind | Public Endpoint | Definitive Supabase Ref |
| --- | --- | --- | --- | --- |
| XPAY API (Prod) | `xpay-api` | `127.0.0.1:8084` | `https://api.xpay.expert` | `ymxjrcjfzqmkauzygtli` |
| XPAY API (Staging) | `xpay-api-staging` | `127.0.0.1:8085` | `https://staging-api.xpay.expert` | Local `xpay-staging-pg` (`15432`) |
| MBWAY.PRO API (Prod) | `mbway-api` | `127.0.0.1:8086` | `https://api.mbway.pro` | `petbrfswseaszfsrtzgz` |
| PiXBrasil API (Prod) | `pixbrasil-api` | `127.0.0.1:8087` | `https://api.pixbrasil.org` | `caycwnnuhsvhpcykllhx` |
| PiXBrasil Redis | `pixbrasil-redis` | `6379` (internal) | — | — |
| OMH / Hermes Agent | `atlasbot` | internal | — | — |
| Atlas Radar Monitor | `atlas-radar` | `8787/tcp` | — | — |

> **Security Rule:** All `.env` files on VPS (`/opt/xpay/backend/.env`, `/opt/mbway/.env`, `/opt/pixbrasil/.env`) and `/opt/xpay/.novidades-credentials.private.json` are `chmod 600`. Never commit secrets, service role keys, DB URLs, or private wallet details to GitHub or send them to Telegram bots.
