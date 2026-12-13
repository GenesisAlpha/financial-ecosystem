# INFRA-001 — Infrastructure consolidation
Assignee: Antigravity / Infrastructure Director. Priority: XPAY first. Status: prepared, awaiting operator initiation.
## A. Preflight and discovery
Read all founding documents and the latest sanitized product handover. Validate authorized source, hosting, SSH, cloud and database access. Inventory actual runtime, capacity, cost, service revisions, dependencies, ingress, workers, queues, backup and monitoring. Do not change production during discovery. Record internal details in an authorized private location.
## B. XPAY
Confirm exact release SHAs and deployment automation; compare current runtime against candidate. Review five reported migrations individually against actual schema. Prepare isolated staging and test native builds with synthetic data, disabled production providers and workers. Test frontend/checkout/backend contracts, authentication, isolation, idempotency, reconciliation and existing MBWAY compatibility without changing MBWAY. Verify backup and restore. Record GO/NO GO, rollback and evidence. Production migrations and promotion require recorded human GO.
## C. MBWAY
After XPAY stability, identify serverless API and proxy consumption. Prepare independent runtime preserving existing API domain, cookies, CORS, license billing and webhook contracts. No relocation of API load merely to another frontend account. Avoid dual workers. Separate cutover approval.
## D. PIXBRASIL and future products
Coordinate Z.AI handover; prepare independent deployment only with capacity evidence. DePiX.Center remains discovery. Establish minimal shared monitoring, backups, security and CI/CD. No additional expenses without approval.
## E. Hermes handover
Deliver service catalog, actual topology, access matrix, cost baseline, release and incident runbooks, alerts, restore drill and risk register. Start observation only; expand autonomy after acceptance.
## Acceptance
Private dated inventory, staging report, migration review, release gate, MBWAY plan, cost/capacity report and Hermes handover. Public repository receives sanitized summaries only. Fix safe non-production defects; do not stop at analysis. Do not execute real financial operations.
