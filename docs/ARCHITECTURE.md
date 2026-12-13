# Target architecture
Status: PROPOSED; actual runtime must be inventoried privately.
```mermaid
flowchart TD
  G[Versioned source and governance] --> C[CI and reviewed releases]
  C --> F[Presentation layer]
  C --> R[Persistent application runtime]
  F --> E[HTTPS ingress]
  E --> R
  R --> X[XPAY services]
  R --> M[MBWAY services]
  R --> P[PIXBRASIL services]
  R -. future .-> D[DePiX discovery]
  X --> DX[(Independent XPAY data)]
  M --> DM[(Independent MBWAY data)]
  P --> DP[(Independent PIXBRASIL data)]
  X --> T[Redacted telemetry]
  M --> T
  P --> T
  T --> H[Scoped operations]
```
Use per-product containers, network boundaries, identities, queues, databases and secret stores. A shared ingress and monitoring layer may be appropriate. Prefer reproducible releases and existing working configuration rather than unnecessary rebuilds. Assess compute, storage, database pools, throughput and costs before consolidation. Keep management and inference workloads from competing with payments. A single host is a failure domain: require encrypted off-host backups, restore drills and later redundancy. Internal hostnames, addresses and configurations belong in private inventory.
