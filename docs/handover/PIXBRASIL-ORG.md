# PiXBrasil.ORG — Technical & Operational Handover

## 1. Repository & Deployed Version
- **Platform Monorepo (`GenesisAlpha/pixbrasil-platform`):** `release/exec-001-pixbrasil` @ `f0ba7fa` → `pixbrasil-api:exec003-f0ba7fa` (`127.0.0.1:8087`, `ONLINE` / `READY`, `RUNTIME_STRICT=true`) + `pixbrasil-redis`.
- **Database:** Supabase `caycwnnuhsvhpcykllhx` (55 tables across `controlplane`, `pixbrasil`, `public`; RLS active on all 55 tables; zero direct `anon`/`authenticated` table grants).

## 2. What Is Implemented & Configured
- **Master Admin:** `admin@pixbrasil.org` (`auth_user_id: 4968e390-22b7-4d61-82d3-96451ebe6883`, `SUPER_ADMIN`, TOTP MFA verified).
- **Self-Service Onboarding (`f0ba7fa`):** `ClientAuthService.bootstrapClientProfile` (`services/api/src/modules/client-auth/client-auth.service.ts`) automatically creates `public.users`, `public.accounts` (`INDIVIDUAL` or `BUSINESS`, `kyc_status: PENDING`), `public.account_memberships`, zero-balance `BRL` wallet, and (for Business) `pixbrasil.merchants` (`BUSINESS_START`) + `pixbrasil.stores` on first authenticated session.
- **Internal Business Merchant `Novidades` (`novidades@xpay.expert`):**
  - `merchantId`: `df5820df-db64-4827-9c8f-c183a7668b51` (`BUSINESS_START`, `kyc_status: PENDING`, Wallet `BRL 0.00`).
  - Store `novidades` (`357f4f98-a968-403d-b19f-e7086035a72a`), API Key prefix `pb_live_92ab` (`payments:write`, `payments:read`).
  - Auth login + `/api/v1/me/session` (`200`) + `/api/v1/admin/onboarding` isolation (`403`) verified.
- **Providers & Commercial Baseline (Non-Live):**
  - `PIXGO` (priority) and `MISTICPAY` (complementary) registered in `public.providers` as `DISABLED`.
  - Baseline profiles seeded: `release_profiles` (`D0_INSTANT`, `D1_STANDARD`), `fee_profiles` (`FEE_BUSINESS_START_BRL`, `FEE_PERSONAL_STANDARD_BRL`), `routing_policies` (`PIX BRL Priority (PixGo -> MisticPay)`, `PRIORITY_FAILOVER`, `SHADOW`, `PAUSED`).
  - All `controlplane.feature_flags` (`pilot_live_execution`, `routing_enforcement`, `manual_payouts`, `manual_ledger_adjustments`, `provider_auto_webhook_registration`) are `false`; `BRL` & `DEPIX` `deposit_enabled`/`withdraw_enabled` are `false`.

## 3. Core API Surface (`https://api.pixbrasil.org`)
- `GET /api/health`, `GET /api/health/ready`
- `GET /api/v1/me/session`, `GET /api/v1/me/accounts/:accountId/overview`
- `GET / POST /api/v1/me/accounts/:accountId/api-keys`, `webhooks`, `terminal/charge`
- `POST /api/v1/payments/charge`, `GET /api/v1/payments/:paymentIntentId` (`x-api-key`)
- `GET /api/v1/admin/overview`, `GET /api/v1/admin/onboarding`, provider/routing/fee admin routes

## 4. Remaining Blockers Before Financial Go-Live
- **Vault Credentials:** Insert verified `PIXGO` and `MISTICPAY` credentials via Master Admin Vault (`controlplane.provider_credential_versions` + `pixbrasil.gateway_connections`).
- **Route Promotion:** Test connection health, promote `routing_policies` from `SHADOW`/`PAUSED` to `ACTIVE`, enable `pilot_live_execution` & `routing_enforcement`, and run an authorized R$ 5,00 PIX charge + webhook reconciliation test.
