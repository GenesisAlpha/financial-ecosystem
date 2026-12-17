# MBWAY.PRO — Technical & Operational Handover

## 1. Repositories & Deployed Versions
- **Backend (`GenesisAlpha/mbway.pro-backend`):** `release/exec-001-mbway` @ `0e4c1a1` → `mbway-api:exec002-0e4c1a1` (`127.0.0.1:8086`, `healthy`). Rollback tag: `mbway-api:rollback-pre-f2499d7`.
- **Frontend (`GenesisAlpha/mbway.pro-frontend`):** `release/manual-license-billing` @ `c78f448` (Vercel ORBIA — pending promotion of `c78f448` to Production on `www.mbway.pro`).
- **Database:** Supabase `petbrfswseaszfsrtzgz` (Migrations `0001`–`0015` applied; `0016` ready in repo).
- **Runtime Flags (`/opt/mbway/.env`):** `MBWAY_LICENSE_ENGINE_V2=true`, `MBWAY_XPAY_PROCESSING_ENABLED=true`.

## 2. Architecture (Two Independent Circuits)
1. **Circuit A (License Purchase & Activation):**
   - `GET /api/billing/rails` → Returns active verified payment rails (`IBAN_EUR`, `PIX_BRL`, `USDT_ERC20`, `USDT_TRC20`, `USDT_SOLANA`, `BTC_BITCOIN`; `IBAN_GBP` remains disabled pending GBP FX rate).
   - `POST /api/billing/checkout` → Calls `create_manual_license_checkout` RPC, freezes server-side EUR price, FX rate, and authorized destination.
   - `POST /api/billing/orders/:id/declare` → Records buyer transfer reference (`declared_at`); **never** activates a license.
   - `POST /api/admin/billing/confirm-manual` → Restricted to `SUPER_ADMIN` / `FINANCE_ADMIN` with `verified_funds: true` and `reason >= 12 chars`; calls `confirm_manual_license_payment` RPC to issue perpetual licenses (`D0_LIMITED`, `D0_UNLIMITED`, `D3_UNLIMITED`) and audit logs.
2. **Circuit B (Merchant S2S Payment Processing via XPAY):**
   - `POST /api/payments` (`x-mbway-api-key: mbp_live_*`, `idempotency-key`) → Validates license ownership (`403 LICENSE_REQUIRED` if unlinked), reserves payment (`D0_LIMITED` 200 EUR/day UTC cap overflows to `D3Unlimited`), calls XPAY `/api/v1/checkout/session`, returns `checkout_url` + `settlement_mode` (`D0` / `D3`). Never exposes provider names or XPAY Store codes.
   - `POST /api/webhooks/xpay` → Verifies `x-xpay-signature` (HMAC-SHA256, ±300s replay window), deduplicates in `webhook_inbox`, updates `payments` & `payment_attempts`.
   - `GET /api/licenses/balances` → Per-license virtual balances (`D0` vs `D3` separation).

## 3. Verified Operational Accounts
- **Master Admin:** `admin@mbway.pro` (`user_id: de26b4d7-fae1-472e-a0e1-023afe7ee43e`, `SUPER_ADMIN`).
- **Pilot / Real Test Merchant (`mgj.expert@gmail.com` — Micaela Gomes de Jesus / MGJ Expert LTD):**
  - `merchant_id: fc585120-177f-47a7-9667-f14970641721` (`ACTIVE`, `processing_enabled: true`).
  - 3 Active Licenses (`D0_LIMITED`, `D0_UNLIMITED`, `D3_UNLIMITED`) + 3 S2S checkout sessions verified live (`HTTP 201`, `D0`/`D3` settlement).
- **Internal Merchant (`novidades@xpay.expert`):** `merchant_id: 796247a6-a6c0-4da5-a47c-d8719b1ed3ce` (`emailConfirmed: true`, `DEMO`).

## 4. Core API Surface (`https://api.mbway.pro`)
- `GET /health/live`, `GET /health/ready`
- `POST /api/auth/signup`, `POST /api/auth/login`, `GET /api/me`
- `GET /api/plans` (Next.js) / `GET /api/billing/rails`, `POST /api/billing/checkout`, `GET /api/billing/orders`, `GET /api/billing/orders/:id`, `POST /api/billing/orders/:id/declare`
- `GET /api/licenses/me`, `GET /api/licenses/balances`
- `GET / POST /api/merchant/api-keys`, `DELETE /api/merchant/api-keys/:id`
- `GET / POST /api/payments`
- `GET /api/admin/billing`, `POST /api/admin/billing/confirm-manual`
- `POST /api/webhooks/xpay`, `POST /api/webhooks/misticpay` (legacy webhook only)
- Retired (`410 Gone`): `GET /api/providers`, `POST /api/providers/stripe/connect`.

## 5. Pending Items
- **Vercel Promotion:** Promote `c78f448` (`release/manual-license-billing`) to Production so `www.mbway.pro` serves the new sales-first Dashboard, compact QR payment cards, and per-license API key generator.
- **Migration `0016`:** Apply `supabase/migrations/0016_fix_reserve_mbway_payment_role_check.sql` on Supabase (`petbrfswseaszfsrtzgz`) so `reserve_mbway_payment` uses PostgreSQL advisory locks without hitting `request.jwt.claim.role` (runtime fallback in `src/billing.ts` is already active).
- **FX Rate Refresh:** `PIX_BRL`, `USDT_*`, `BTC_BITCOIN` rates in `license_billing_rails` have a 24h `rate_expires_at` — schedule a cron/worker or admin refresh before expiry.
- **`IBAN_GBP`:** Beneficiary verified (`Micaela Gomes De Jesus`), `enabled=false` until GBP EUR rate & expiry are configured.
