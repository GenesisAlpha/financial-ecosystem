# XPAY — Merchant Communications Center
Status: Founder requirement recorded; implementation proposal. No deployed feature claimed.

## Purpose
Master Admin creates and schedules communications inside merchant dashboard: new routes, method availability, maintenance, product news, license opportunities and service notices. Keep operational messaging separate from entitlement/routing state; a popup cannot activate a route.

## Formats
Modal popup; banner (including critical operational banner); notification center; contextual notice per dashboard area. Optional email later only with appropriate consent/contract and approved messaging policy. Preview before publishing.

## Configuration
Title, localized body (plain text or sanitized limited Markdown), type/severity, CTA label and approved internal/allowlisted URL, display placement, start/end with explicit timezone (store UTC), priority, audience and exclusions, frequency (once, per session, every login, acknowledgment required where appropriate), dismissibility, version and status. Audience: all merchants or selected merchant/Store, plan/tier, active license, eligible route, country/language/currency/method where relevant. Evaluate server-side; no cross-tenant audience data exposed. Draft -> Scheduled -> Active -> Expired/Paused/Archived; approved admin can cancel immediately. Version changes and schedule audit.
Do not display expired or ineligible offers. Do not ask for credentials or payment keys via popup; prohibit arbitrary HTML/scripts and unapproved external redirects. Use trusted application templates and accessible modals, keyboard/focus management, reduced motion, translations and mobile responsiveness.

## Tracking
Per-recipient impression, acknowledgment, dismissal and CTA click as appropriate, with idempotency, minimal data and retention. Avoid repeated interruption; prioritize critical notices, frequency cap promotional messages. Dashboard-only by default; checkout/payer UI separate. Marketing communications respect preferences; essential service notices remain distinguishable. Availability statements must be backed by current operational status, not just schedule.
## Admin UX
Communications > Campaigns / New Message / Audiences / Calendar / Preview / Delivery & Audit. Test preview with synthetic persona before activation. No runtime provider details exposed.
## Acceptance
Scheduled activation/expiry, timezone, targeting and exclusion, once/dismissal, pause, overlapping priorities, localization, accessibility, escaped content, safe CTA, tenant isolation, audit, no entitlement mutation. No sending or activation authorized by this document.
