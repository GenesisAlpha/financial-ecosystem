# XPAY.EXPERT — Technical & Operational Handover

## 1. Repositories & Deployed Versions
- **Backend (`GenesisAlpha/xpay-backend`):** `main` @ `60ec7bd` → `xpay-api:exec002-60ec7bd` (`127.0.0.1:8084`, `healthy`). Rollback tag: `xpay-api:rollback-pre-60ec7bd`.
- **Frontend (`GenesisAlpha/xpay-frontend`):** `main` @ `e95a604` → `https://www.xpay.expert` (Vercel ORBIA).
- **Checkout (`GenesisAlpha/xpay-checkout`):** `release/exec-001-checkout` @ `c3185d3` → `https://xpay-checkout-mft6g28wp-orbia7.vercel.app` (preview linked to `staging-api.xpay.expert`).
- **Database:** Supabase `ymxjrcjfzqmkauzygtli` (12/12 Prisma migrations applied).

## 2. What Is Implemented & Live
- **LuanBusiness Continuity (Protected Pilot):**
  - Merchant `lb@xpay.expert` (`b85854ae-c80f-4d1b-acb3-0b8399135cac`), Orchestrator EUR wallet (`20.15 EUR`), Observer Store `LBusiness` (`9e616163-437d-4282-a9be-862cf7e27c48`, `gabriel-campaign-live` binding, `observations: 9`).
  - Existing Stripe keys & webhooks (`/webhook/stripe/:alias`) untouched; Observer transactions remain strictly separated from Orchestrator payout balances.
- **Control Plane & Commercial Engines:**
  - Fee Engine (`Net = Gross - XPAY Fees`) + Fee Simulator in `admin-control-plane.tsx` (`e95a604` passes `merchantId`).
  - Routing Studio, Provider Accounts, Gateway Vault, Observer Bindings & Reconciliation (`STRIPE_OBSERVER_RECONCILIATION_ENABLED=true`).
  - Marketplace catalog & Billing V3 admin rails (`XPAY_MARKETPLACE_ENABLED=true`, legacy billing `XPAY_LEGACY_BILLING_ENABLED=false`).
- **Internal Merchant `Novidades` (`novidades@xpay.expert`):**
  - `merchantId`: `681cea40-1247-4086-834f-47190efe1881` (`mustChangePassword: true`, `kycStatus: pending`).
  - Store `novidades` (`9d352928-cc8d-421b-b53d-9c05e0326d69`), key prefix `xp_live_800b` (`payments_write`, `payments_read`).
  - Checkout session creation verified (`POST /api/v1/checkout/session` → `HTTP 201`, session `76e234f2-6c18-487e-9e92-ec6d822777b7`).
- **MBWAY.PRO S2S Integration Stores (`ORCHESTRATED`, active):**
  - `D0Limited` (`af60db26-8906-499d-a4a8-34f58a91464e`, key prefix `xp_live_5880`)
  - `D0Unlimited` (`584551c4-2e11-4a8a-a8f3-d3ebe0e6a6e8`, key prefix `xp_live_b05a`)
  - `D3Unlimited` (`6cb3b412-058f-452a-9c4a-24174b4bf005`, key prefix `xp_live_a3e0`)
  - Webhook registered on all 3 Stores: `https://api.mbway.pro/api/webhooks/xpay` (`payment.succeeded`, `payment.failed`, `payment.canceled`).

## 3. Core API Surface (`https://api.xpay.expert`)
- `GET /api/health` — Liveness & readiness
- `POST /api/v1/auth/login` — Merchant / Admin JWT auth
- `POST /api/v1/checkout/session` — Hosted checkout session creation (`x-api-key`, `idempotency-key`)
- `GET /api/v1/commercial-exec001/admin/fee/calculate` — Fee calculation (`merchantId`, `amount`, `currency`, `method`, `flow`)
- `GET / PUT /api/v1/marketplace/admin/rails` — Billing V3 rail management (`requireAdmin`)
- `POST /webhook/stripe/:alias` & `/api/v1/payments/webhooks/stripe` — Stripe webhook receivers

## 4. Remaining Blockers
- **Billing V3 Live Payments (`XPAY_MARKETPLACE_PAYMENT_ENABLED=false`):** Requires Founder resolution of beneficiary/network discrepancies on private V3 payment destinations before enabling live Marketplace payments.
- **Transactional Notifications:** `RESEND_API_KEY` is configured on `xpay-api`; Telegram alert destinations (`HelpXPAY_BOT` / `XPayIA_bot`) await production token/chat ID wiring.
