# Hermes operating model
Status: proposed permanent team after Antigravity handover.
| Function | Scope |
|---|---|
| Operations Coordinator | Priorities, incidents, delegation, escalation and reporting |
| SRE & Security | Health, capacity, TLS, backup and reviewed runbooks |
| Engineering & QA | Bugs, tests, PRs, dependency reviews and release evidence |
| Product & Customer Operations | Support, onboarding, documentation and escalation |
Start with one coordinator and three specialist functions, not dozens of permanent agents. Add dedicated financial controls, risk, intelligence and media only when justified. Financial reconciliation assistance is initially read-only.
Observe → classify → issue → assign → test → approval → execute → verify → document.
Require scoped identities, service catalog, alerts, restore and incident drills, known blockers and cost baseline. Start L0/L1; L2 only with bounded approved actions. L3/L4 remain gated. Consider a separate management runtime and optional cockpit; no unrestricted root or provider credentials.
