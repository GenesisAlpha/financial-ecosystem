> **HISTÓRICO — SUPERSEDED (21/12/2026).** Este repositório contém a baseline Genesis de 13/12/2026 e deixou de representar o estado operacional atual. Não iniciar implementações ou deployments com base nele. Consultar a documentação oficial em [AtlasGlobal-Tech/atlascore-docs](https://github.com/AtlasGlobal-Tech/atlascore-docs). O conteúdo original é mantido para rastreabilidade; arquivamento administrativo pendente.

# Financial Ecosystem — Operating System

**Genesis baseline · 13 December 2026 · v0.1**

Repositório central de arquitetura, estratégia, governação e continuidade operacional do ecossistema financeiro. Não é uma aplicação financeira, uma base de dados partilhada, nem a constituição de uma holding jurídica.

> Edição pública sanitizada. Inventários reais, topologia interna, acessos, contratos comerciais e relatórios de incidentes pertencem a um espaço privado autorizado. Não guardar secrets ou dados pessoais, mesmo em repositórios privados.

## Princípios

Centralizar conhecimento, padrões de engenharia, observabilidade e governação; preservar a independência de cada produto, dos seus dados, credenciais, contas financeiras e responsabilidades. A infraestrutura comum é uma opção condicionada à capacidade, segurança e custos.

## Portefólio

| Produto | Âmbito |
|---|---|
| XPAY.EXPERT | Orquestração de pagamentos e inteligência financeira |
| MBWAY.PRO | Gestão de licenças e rotas de pagamento |
| PIXBRASIL.ORG | Plataforma independente orientada a PIX |
| DePiX.Center | Discovery; definição pendente |

## Modelo de execução

```mermaid
flowchart TD
  F[Human sponsor] --> G[Governance and decisions]
  G --> A[Antigravity: infrastructure and release engineering]
  G --> H[Hermes: future ongoing operations]
  A --> P[Independent product teams]
  P --> R[Reviewed releases]
  R --> H
  H --> G
```

## Índice

- [Estratégia](docs/STRATEGY.md)
- [Arquitetura](docs/ARCHITECTURE.md)
- [Fluxos](docs/FLOWS.md)
- [Governação](docs/GOVERNANCE.md)
- [Roadmap](docs/ROADMAP.md)
- [Decisões fundadoras](decisions/ADR-0001.md)
- [Registo de produtos](registry/products.yaml)
- [Instruções para agentes](AGENTS.md)
- [Missão INFRA-001](missions/INFRA-001-ANTIGRAVITY.md)
- [Modelo Hermes](operations/HERMES-OPERATING-MODEL.md)
- [Runbook de releases](operations/RELEASE-RUNBOOK.md)

## Evidências e estado

PROPOSED, REPORTED, VERIFIED, BLOCKED e SUPERSEDED são estados distintos. A publicação deste documento não comprova deployments nem autoriza alterações de produção. Consultar as fontes de produto e confirmar o estado antes de agir. A edição operacional completa deve permanecer privada.

## Portfolio Alignment — 13/12/2026

[Revisão transversal dos cinco produtos, modelo de contas, fluxos e evidências](docs/portfolio/README.md). Consultar este índice e o [ADR-0002](decisions/ADR-0002-PORTFOLIO-ALIGNMENT.md) antes de iniciar novas missões. PagarPix.org foi acrescentado ao registo em discovery. As propostas ainda requerem ratificação; não constituem alteração da infraestrutura ou autorização de produção.

