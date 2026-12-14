# Portfolio Alignment — baseline 2026-12-13

Estado: revisão de evidências concluída nesta etapa; propostas comerciais e arquiteturais em revisão pelo Founder. Esta edição pública é sanitizada. Não é autorização de lançamento, de custódia, de processamento ou de alterações em produção.

## Objetivo
Eliminar confusão entre marca, cliente, conta, licença, Store, credencial, ativo, saldo, provider e infraestrutura. A centralização é de conhecimento, padrões e operação, não de fundos ou identidade financeira. Cada produto preserva domínio, responsabilidade, dados e ciclo de vida próprios, salvo integração explicitamente aprovada.

## Índice
- [Dicionário e modelo de contas](ACCOUNT-MODEL.md)
- [XPAY.EXPERT](XPAY.md)
- [MBWAY.PRO](MBWAY.md)
- [PiXBrasil.ORG](PIXBRASIL.md)
- [DePiX.Center](DEPIX.md)
- [PagarPix.org](PAGARPIX.md)
- [Matriz de capacidades](CAPABILITY-MATRIX.md)
- [Fluxos e contratos de integração](FINANCIAL-FLOWS.md)
- [Mercado e economia unitária](MARKET-AND-ECONOMICS.md)
- [Evidências técnicas e gates](EVIDENCE-AND-GATES.md)
- [Decisão de alinhamento pendente](../../decisions/ADR-0002-PORTFOLIO-ALIGNMENT.md)

## Estados de evidência
TARGET = intenção aprovada; PROPOSAL = proposta não aprovada; CODE = código observado em SHA; TESTED_REPORTED = teste declarado em fonte identificada; HOST_READY = build/deployment pronto no painel, não homologação; HISTORICAL = instalação anterior, não prova da nova; BLOCKED = condição objetiva impede aceitação; UNKNOWN = sem evidência. LIVE_VERIFIED exige teste autorizado, contrato e evidência do runtime/versão efetivos. Nunca converter HOST_READY em LIVE_VERIFIED.

## Ordem
P0: confirmar arquitetura e significado das contas; XPAY homologação e PiXBrasil fundação independente; MBWAY migração de API e validação das licenças sem alterar âmbito. P1: decidir interfaces entre produtos. DePiX e PagarPix ficam em discovery até aprovação. Antigravity deve receber a versão ratificada; Hermes apenas depois de inventário, runbooks e handover.

## XPAY control plane update
- [Administrative control plane](XPAY-CONTROL-PLANE.md)
- [ADR-0003 — Founder direction](../../decisions/ADR-0003-XPAY-CONTROL-PLANE.md)

## Commercial clarification — 2026-12-14
[ADR-0004](../../decisions/ADR-0004-XPAY-COMMERCIAL-BILLING-COMMUNICATIONS.md) records the Founder direction on scoped licenses, all-inclusive XPAY fees, own-revenue billing and scheduled merchant communications. See [Commercial and billing](XPAY-COMMERCIAL-BILLING.md) and [Merchant Communications](XPAY-MERCHANT-COMMUNICATIONS.md). Existing production terms, credentials and endpoints remain unchanged.

## Integrated execution round
- [EXEC-001 — Master engineering and release mission](../../missions/EXEC-001-FINANCIAL-ECOSYSTEM.md)
- [Release readiness and remaining gates](RELEASE-READINESS.md)
- [ADR-0005 — Execution and risk gates](../../decisions/ADR-0005-EXECUTION-AND-RISK-GATES.md)
