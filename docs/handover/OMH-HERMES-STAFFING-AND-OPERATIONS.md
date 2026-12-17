# Staff & Operations Proposal — Engineering vs. OMH/Hermes Client Ops

To scale **XPAY.EXPERT**, **MBWAY.PRO**, and **PiXBrasil.ORG** safely without mixing code changes with financial approvals, we recommend splitting operations into **two strictly separated tracks** with zero shared write authority over production funds.

---

## Track 1 — Engineering, Maintenance & Release Team

| Role | Responsibility | Scope & Guardrails |
| --- | --- | --- |
| **1. Principal / Staff Backend Engineer** (Node.js / TypeScript / NestJS / PostgreSQL) | Maintain `xpay-backend`, `mbway.pro-backend`, `pixbrasil-platform` APIs; Supabase migrations, RLS, advisory locks, webhook idempotency & FX/fee precision. | Single write authority per PR/migration; never runs destructive DB resets or tests with live Stripe/PIX funds. |
| **2. Frontend & Checkout Engineer** (Next.js / React / Vercel) | Maintain `xpay-frontend`, `xpay-checkout`, `mbway.pro-frontend`, PiXBrasil portal; UX polish, CORS/auth proxies, QR/checkout flows. | Zero `service_role` or provider secrets in client bundles; preview validation before Vercel Production promotion. |
| **3. DevOps / SRE / Release Manager** (Docker / Caddy / AtlasDesk-AWS / CI) | Container builds, `redeploy-*.sh` scripts, Caddy TLS/routing, `.env` (`chmod 600`), backups, rollback tags & resource monitoring. | Keeps internal ports (`8084`–`8087`, `15432`–`15434`) bound to `127.0.0.1`; never alters `LuanBusiness` keys/webhooks without gate approval. |

---

## Track 2 — Client Support, Onboarding & Operations (OMH / Hermes on VPS)

**Recommended Human + Agentic Model:**
- **1× Human Operations & Finance Lead (Owner / Finance Admin):** Holds `SUPER_ADMIN` / `FINANCE_ADMIN` MFA credentials. Sole authority to verify bank/PIX/crypto receipts (`confirm-manual`), approve KYC/KYB, enable payment rails, and authorize provider credentials.
- **1× Client Onboarding & Support Specialist:** Guides merchants through signup, API key setup (`x-mbway-api-key` / `x-api-key`), webhook testing, and tier upgrades (`D0_LIMITED` → `D0_UNLIMITED` / `D3_UNLIMITED`) via CRM / Telegram (`HelpXPAY_BOT`, `XPayIA_bot`).
- **OMH / Hermes (`atlasbot` + `atlas-radar` on AtlasDesk-AWS) as Operational Co-Pilot:**

| OMH / Hermes Agent Role | Allowed Actions (Read-Only / Assisted) | Strictly Forbidden Actions |
| --- | --- | --- |
| **Infrastructure & Payment Watchdog** | Poll `/health/ready` on all 3 APIs, watch HTTP `5xx`, container restarts, `reconciliation_required=true` payments, and pending `declared_at` license orders; alert Ops Lead on Telegram. | Never restart prod DBs, alter Caddy, or disable security checks. |
| **Onboarding & Support Assistant** (`HelpXPAY_BOT` / `XPayIA_bot`) | Answer API/docs questions (`/api/*` contracts), check order/KYC checklist status, collect transfer receipts & txids, and queue them for Finance Admin review. | **Never** auto-approve KYC, **never** call `confirm-manual`, **never** move funds, and **never** receive API keys/passwords/secrets in bot chats. |
| **Reconciliation Assistant** | Cross-check pending orders, expired FX quotes (`rate_expires_at`), and Stripe Observer unmatched events; prepare structured review briefs for the Finance Lead. | Never credit wallets or alter financial ledger entries autonomously. |

---

## Immediate Weekly Operational Cadence
1. **Daily (Automated via Hermes):** Healthcheck summary (`xpay-api`, `mbway-api`, `pixbrasil-api`), pending manual license reviews, and FX rate expiry alerts (`PIX_BRL`, `USDT_*`, `BTC_BITCOIN`).
2. **Weekly (Engineering + Ops):** Review `webhook_inbox` failures, `reconciliation_required` items, and release small tagged checkpoints with rollback images preserved.
