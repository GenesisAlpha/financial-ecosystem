# Release and recovery
1. Identify exact environment, commit, image and operator. Review automatic deployments.
2. Inventory dependencies and establish health baseline.
3. Verify encrypted backup and isolated restore; no live secrets in staging.
4. Review schema drift, migrations, locks and backward compatibility. Container rollback is not database rollback.
5. Build and test reviewed revisions with synthetic data; check tenant boundaries, signatures, idempotency and reconciliation.
6. Record GO/NO GO, scope, operator, timing and rollback triggers.
7. Release backward-compatible backend, then UI and checkout. Drain or coordinate workers; prevent duplicate financial events.
8. Verify health, safe read paths, queues, metrics and financial invariants. Use approved rollback or forward fix; never blindly overwrite newer financial events.
9. Update release evidence and operations handover. Retire obsolete resources only after dependency review and recovery retention.
## Incidents
P0: suspected financial integrity/security issue or critical outage, immediately escalate. P1: major degradation. P2: limited defect. Redact incident records. Follow approved containment; never manipulate balances or retry ambiguous payments to clear alerts.
