# Governance and security
| Level | Authority |
|---|---|
| L0 | Observe approved health and redacted metrics |
| L1 | Diagnose, prepare issues and PRs, test in isolation |
| L2 | Bounded reversible operations under approved runbooks |
| L3 | Sensitive production, DNS, database migration and security changes: recorded human GO |
| L4 | Financial movement, routing policy, beneficiaries, credentials and risk controls: specific authorization and dual controls where applicable |
Separate product identities and data. No unrestricted agent credentials. No new spending without approval. No secrets, personal data, raw logs or database dumps in Git. Record operator, scope, evidence, expected impact and rollback. Treat regulatory and provider claims as unverified until supported by authoritative documentation. Escalate suspected financial integrity or security incidents immediately.
