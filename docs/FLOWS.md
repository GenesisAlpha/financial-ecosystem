# Product and operational flows
Conceptual target flows, not proof of implementation.
```mermaid
flowchart LR
  M[Merchant] --> A[Payment request]
  A --> E[Ownership and entitlement]
  E --> R[Authorized routing]
  R --> P[Approved provider]
  P --> W[Authenticated status event]
  W --> C[Idempotent reconciliation]
  C --> L[Product ledger]
  L --> S[Settlement]
  S --> Q[Controlled payout]
```
XPAY Observer is read-only; Orchestrator executes only eligible requests. Provider confirmation is not settlement or available balance. MBWAY retains independent license billing; processing integrations require explicit scoped contracts. PIXBRASIL keeps independent ledger and adapters; provider settlement, conversion and payout are separate stages. DePiX.Center remains discovery; do not assume custody, issuance or conversion model.
```mermaid
flowchart LR
  D[Product agent] --> P[PR and tests]
  P --> A[Antigravity staging]
  A --> G{Release gate}
  G -->|GO| R[Versioned rollout]
  G -->|NO GO| B[Corrections]
  R --> V[Verification]
  V --> H[Hermes monitoring]
  H --> I[Issue and escalation]
```
Never duplicate active workers during cutovers or retry ambiguous payments without reconciliation.
