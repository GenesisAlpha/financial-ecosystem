# ADR-0003 — XPAY administrative control plane
Date: 2026-12-14. Status: Founder direction recorded; detailed implementation and release gates pending. Sanitized public record.

## Decisions
- Preserve the existing production pilot, merchant access, recorded payment, Stores, credentials and existing webhook configuration. No rotation or Connect account creation in this checkpoint. Deferral does not resolve the previously reported security risk; monitor and reassess privately. Never publish incident details or credential values.
- Merchant requests Observer activation; authorized XPAY administrators validate ownership, collect credentials securely, provision and activate the connection. No merchant self-activation.
- New Stripe integrations should automate account discovery, capability discovery and webhook provisioning where permissions and provider terms permit. Existing endpoints are unchanged; automatic provisioning must not modify them implicitly.
- Master Admin manages multiple provider accounts and multiple logical routes. Routes can be granted by tier, approved volume criteria, merchant/Store assignment, and licenses. Payment methods can be enabled/disabled independently within verified capabilities and contractual limits.
- Stripe is the immediate provider priority; three available accounts reported, not yet verified. dLocal is a subsequent international expansion; MisticPay and PixGo later, Viva and other adapters possible. No live activation or provider enrollment authorized by this ADR.
- Commercial plan, license, access to route, fees, risk and settlement are independent dimensions. Free/Starter may be granted without a license charge. Transaction commissions remain separately configurable. Existing pilot terms and completed transactions must be preserved. Do not assume new commission rates or automatic collection.
- MBWAY's approved licenses-only integration boundary remains in force; XPAY owns its future underlying processing. Do not expose internal provider credentials or mapping.
## Open decisions
Actual account ownership and allowed merchant activity; route/account mapping; tier names and prices; license purchase and renewal models; fee calculation and collection for Observer and Orchestrator; settlement terms, currencies, limits, country and method coverage; cutover approval. No production changes authorized.
See [control plane specification](../docs/portfolio/XPAY-CONTROL-PLANE.md).
