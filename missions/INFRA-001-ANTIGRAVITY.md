# INFRA-001 — Infrastructure consolidation
Assignee: Antigravity / Infrastructure Director. Priority: XPAY first. Status: prepared, awaiting operator initiation.
## A. Preflight and discovery
Read all founding documents and the latest sanitized product handover. Validate authorized source, hosting, SSH, cloud and database access. Inventory actual runtime, capacity, cost, service revisions, dependencies, ingress, workers, queues, backup and monitoring. Do not change production during discovery. Record internal details in an authorized private location.
## B. XPAY
Confirm exact release SHAs and deployment automation; compare current runtime against candidate. Review five reported migrations individually against actual schema. Prepare isolated staging and test native builds with synthetic data, disabled production providers and workers. Test frontend/checkout/backend contracts, authentication, isolation, idempotency, reconciliation and existing MBWAY compatibility without changing MBWAY. Verify backup and restore. Record GO/NO GO, rollback and evidence. Production migrations and promotion require recorded human GO.
## C. PIXBRASIL
Use the GenesisAlpha product repository and its [VPS backend implementation plan](https://github.com/GenesisAlpha/pixbrasil-platform/blob/main/docs/VPS-BACKEND-IMPLEMENTATION.md). Plan a clean installation with independent data and credentials on the XPAY host. Verify capacity, ingress, deployment isolation, payment readiness and XPAY continuity. Codex leads product engineering and Z.AI can provide scoped review.
## D. MBWAY and future products
After the PIXBRASIL backend phase, prepare the independent MBWAY runtime. Preserve API domain, cookies, CORS, license billing and webhook contracts. Avoid dual workers and run a separate cutover gate. DePiX.Center remains discovery. Establish minimal shared monitoring, backups and CI/CD within the approved budget.
## E. Hermes handover
Deliver service catalog, actual topology, access matrix, cost baseline, release and incident runbooks, alerts, restore drill and risk register. Start observation only; expand autonomy after acceptance.
## Acceptance
Private dated inventory, staging report, migration review, release gate, MBWAY plan, cost/capacity report and Hermes handover. Public repository receives sanitized summaries only. Fix safe non-production defects; do not stop at analysis. Do not execute real financial operations.
