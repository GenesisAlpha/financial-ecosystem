# Release readiness snapshot — 2026-12-14
This is a review of known evidence, not a new live infrastructure audit.
GitHub verified 10 ecosystem repositories in GenesisAlpha, all public at consultation. XPAY candidate PRs remain draft: backend #2 7f9be4e77180, frontend #1 4696701c3020, checkout #1 c3185d32f59b; separate MBWAY integration backend #1 5f4a439d830b. MBWAY backend #5/#6/#7 and frontend #3/#6 remain draft. PiXBrasil no open PR observed. Earlier DB consultation found dedicated PiXBrasil without application migrations; reverify before action. Hermes reports existing XPAY service and legacy pilot in production, runtime drift and shared network; independently confirm exact evidence privately. Do not publish report containing secrets.
| Area | State | Next gate |
|---|---|---|
| Portfolio/ADR | direction documented | review EXEC-001 |
| XPAY production | operational reported, residual risk | recover baseline, verify real runtime and history |
| Gold | candidate drafts | safe preview, merge/staging compatibility |
| Observer | legacy partial; new demo | verified ownership, actual observation, reconciliation |
| Provider/Routing | direction ratified; implementation not verified | multi-account admin, methods, scoped grants |
| Commercial/Fees | specification | scoped licenses and inclusive fee tests |
| Own billing | specification | beneficiary/rails, manual evidence and approval |
| Communications | specification | scheduling/targeting QA |
| Risk | controls proposed | contractual authority and no auto penalties |
| Infra | reported shared host/network | capacity, isolation, backup restore, release |
| MBWAY | initial DB/code, drafts | license confirmation and API migration |
| PiXBrasil | inherited code, dedicated baseline pending | clean installation and safe homologation |
| DePiX/PagarPix | discovery | product decisions only |
All five are not ready for simultaneous financial launch. Do not claim full implementation. Remaining business input: actual provider ownership and allowed activities; approved license pricing/fee rates and scope; billing receiving details and currency/crypto network; settlement terms; risk contract; private report location; production GO. Continue staging and synthetic tests without waiting for all commercial decisions. See [EXEC-001](../../missions/EXEC-001-FINANCIAL-ECOSYSTEM.md).
