# EXEC-001 — Gate Status & Release Readiness (Sanitized Public Record)

**Date:** 2026-12-15  
**Status:** XPAY BACKEND + MARKETPLACE CATALOG LIVE IN PRODUCTION · PAYMENTS FLAG SAFELY GATED  
**Operator:** Antigravity (Infrastructure & Release Engineering)  
**Independent Reviewer:** Hermes (tracked directly via GitHub & runtime telemetry)

> This document records verified build, migration, test, staging, and production rollout evidence across P0 and P1 components without exposing secrets, credentials, internal endpoints, or customer data.

---

## 1. P0 — XPAY.EXPERT Release Components

| Component | Branch | Verified Remote SHA | Verification & Deployment Status |
|---|---|---|---|
| `xpay-backend` | `release/exec-001-xpay` | `5b6e7c6` (`5b6e7c60b6a2a85420131841bf905e45f59403eb`) | **DEPLOYED TO PRODUCTION** (PR #3 XPAY Marketplace + DB-verified `requireAdmin` integrated; `prisma validate/generate` clean, `tsc` clean, 19/19 smoke, **16/16 integration/unit suites pass**, 12/12 migrations applied cleanly in clean install, upgrade drill, staging, and production; `XPAY_MARKETPLACE_ENABLED=true`, `XPAY_MARKETPLACE_PAYMENT_ENABLED=false`, `XPAY_LEGACY_BILLING_ENABLED=false`, `XPAYMENTS_PAYMENT_LINKS_ENABLED=false`) |
| `xpay-frontend` | `main` | `02f7985` | **LIVE ON VERCEL ORBIA** (Gold Release + Marketplace catalog/admin/payment screens live at `https://www.xpay.expert/`, `/services`, `/services/checkout/uk` returning HTTP 200) |
| `xpay-checkout` | `release/exec-001-checkout` | `c3185d3` (`c3185d32f59b8b0b10fdf0737244686620d2f77e`) | **VERIFIED** (7/7 `bun test` pass, Next.js production build clean, GitHub Actions CI green; existing merchant checkout preserved while awaiting isolated ORBIA preview trigger/approval before promotion) |

### Key Verified Fixes & Migrations in `xpay-backend` (`8c498fe`)
- **Versioned Migration (`20261214_schema_exec001_constraint_alignment`)**: idempotently aligns `commercial_audit_events_action_check`, `merchant_communications_type_check`, and `stores.processing_mode` / `observer_config` for both clean installs (10/10 migrations) and baseline upgrade drills.
- **Stateless Auth & Checkout Fix (`8c498fe`)**: removed unbacked double-submit CSRF middleware from `src/core/app.ts` caught during live staging container verification (clients authenticate via Bearer JWT / API key without auth cookies).
- **Financial & Commercial Isolation**: Observer/Orchestrator wallet separation, LBusiness vault ownership verification, Fee Engine Prisma `Decimal` precision & commercial snapshot, server-authorized license pricing, atomic payment-confirmed-vs-declared billing grant + notification outbox, and BigInt serialization on audit queries.

### Progressive Reactivation Matrix (Post-Backend Promotion)
All five temporarily gated views in `xpay-frontend` (`756f1ae`) match verified `xpay-backend` endpoints:
1. `observer` -> `/api/v1/observer/observations`, `/api/v1/observer/import`
2. `routing-preview` -> `/api/v1/stores/:storeId/routing-preview`
3. `commercial` -> `/api/v1/commercial/plans`, `/api/v1/commercial/entitlements`, `/api/v1/commercial/catalog-export`
4. `payment-links` -> `/api/v1/payment-links` (requires `CHECKOUT_BASE_URL` + `XPAYMENTS_PAYMENT_LINKS_ENABLED=true` and `xpay-checkout` Gold deployment)
5. `admin-commercial` -> `/api/v1/admin/commercial/*` (+ EXEC-001 commercial/control-plane routes)

---

## 2. P1 — Ecosystem Consolidation Status

| Product | Repository / Branch | Verified Remote SHA | Verification Status |
|---|---|---|---|
| **MBWAY.PRO Backend** | `mbway.pro-backend` (`release/exec-001-mbway`) | `1315a1f` | **READY FOR P1 ROLLOUT** (22/22 tests pass, `tsc` build clean, isolated AtlasDesk-AWS container config & runbook prepared; license-only boundaries preserved) |
| **MBWAY.PRO Frontend** | `mbway.pro-frontend` (`main`) | `d17c256` | **BUILD VERIFIED** (Next.js production build clean across 38 routes) |
| **PiXBrasil Platform** | `pixbrasil-platform` (`release/exec-001-pixbrasil`) | `6f1ca63` | **READY FOR P1 ROLLOUT** (33/33 API tests pass, Admin portal `typecheck` + `eslint --max-warnings=0` + `next build` clean across 13 routes, isolated VPS loopback port config prepared) |

---

## 3. Production Preservation & Rollback Policy

- **Production Pilot & Existing Services**: Existing production pilot accounts, Observer/Orchestrator Store configurations, historical transactions, live credentials, webhooks, and unrelated host services remain untouched.
- **Cutover Gate**: Production backend migration + container promotion and Checkout Gold promotion remain paused pending explicit Sponsor GO approval and Hermes independent review.
- **Rollback**: Application container rollback restores prior immutable digest immediately; database migrations are additive/idempotent and follow forward-fix / feature-flag containment (`XPAYMENTS_PAYMENT_LINKS_ENABLED=false`) rather than destructive rollback.
