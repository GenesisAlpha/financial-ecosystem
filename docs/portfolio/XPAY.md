# XPAY.EXPERT — Global Payment Orchestration
## Direção estabelecida
B2B/B2B2C para merchants, e-commerce, SaaS, plataformas e integradores; API unificada, checkout, métodos locais, visão de transações, Observer (informação) e Orchestrator (execução). O pagador final usa checkout e não se torna merchant. Não posicionar como conta corrente para particulares.
## Modelo comercial
A versão candidata Mission 003 documenta XPAY Free automático para merchant ativo, com exploração da plataforma e DEMO de inteligência. Catálogo versionado de planos Free/trial/compra única/permanente/mensal/anual/por uso; licenças múltiplas por merchant ou Store. Cobrança, renovação automática, medição de limites e UI administrativa comercial são pendentes. Tiers administrativos/risco do código existente não são planos comerciais. Não definir novos preços como aceites. Observe, Orchestrate, Commerce e Enterprise são hipóteses de embalagem comercial, não ofertas homologadas.
## Percursos
1. Registo merchant → KYB/KYC e aprovação → plano/entitlement → Store → métodos/provedores elegíveis → credencial scoped.
2. Observer: ligação autorizada read-only → normalização/dedupe → analytics/reconciliação. Hoje candidato só CSV sintético, sem escrever saldos ou executar pagamentos.
3. Orchestrator: checkout/link/direct API → validação Store, moeda, método, valor → tentativa idempotente e provider escolhido → confirmação autenticada → movimento pendente → release quando elegível → payout reconciliado.
4. Commerce: produtos, clientes, links reutilizáveis (sessão distinta por utilização), checkout hosted/embedded; faturas/recorrência e funcionalidade de negócio só quando comprovadas.
5. Admin: roles, risco, providers, routing, reconciliação, tesouraria e aprovações. IA assistiva sem autoridade financeira autónoma.
## Evidências
Main backend: Express/TS/Prisma, módulos merchant, auth, checkout, payments, routing, commerce, finance, wallet, treasury, admin, etc. Frontend e checkout Next separados. Main base Prisma tem Merchant, Store, Wallet, Transaction, CheckoutSession, ApiKey etc.; não assumir que representa todas as tabelas runtime. Candidato Mission 003 em PRs separados, não integrado na main à data da consulta. O relatório final explica bloqueio de deploy automático e compatibilidade. Observer real, billing comercial, failover e integrações de novos providers não homologados. Provider/método anunciado só com contrato, capacidade e teste.
## Fontes
[Relatório final Mission 003](https://github.com/GenesisAlpha/xpay-backend/blob/mission-003-gold/docs/releases/FINAL-MISSION-003-REPORT.md)
[Planos](https://github.com/GenesisAlpha/xpay-backend/blob/mission-003-gold/docs/PLANS-AND-LICENSES.md) · [Observer](https://github.com/GenesisAlpha/xpay-backend/blob/mission-003-gold/docs/OBSERVER-ARCHITECTURE.md) · [Orchestrator](https://github.com/GenesisAlpha/xpay-backend/blob/mission-003-gold/docs/ORCHESTRATOR-ARCHITECTURE.md)

## Control plane direction — 2026-12-14
See [XPAY Control Plane](XPAY-CONTROL-PLANE.md) and [ADR-0003](../../decisions/ADR-0003-XPAY-CONTROL-PLANE.md) for the latest Founder direction on administrator-managed Observer, multi-account routing, licenses, commissions and preserving the existing pilot. This is target architecture, not implemented status.

## Commercial clarification — 2026-12-14
[ADR-0004](../../decisions/ADR-0004-XPAY-COMMERCIAL-BILLING-COMMUNICATIONS.md) records the Founder direction on scoped licenses, all-inclusive XPAY fees, own-revenue billing and scheduled merchant communications. See [Commercial and billing](XPAY-COMMERCIAL-BILLING.md) and [Merchant Communications](XPAY-MERCHANT-COMMUNICATIONS.md). Existing production terms, credentials and endpoints remain unchanged.
