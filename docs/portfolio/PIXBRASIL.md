# PIXBRASIL.ORG — Brazilian financial experience
## Decisão de âmbito
Recomeçar sem importar históricos/dados da instalação antiga. Usar projeto DB dedicado, API persistente e identidade, ledger, providers/vault e backoffice próprios. Reutilizar código e padrões testados quando apropriado; não usar o antigo Atlas Financial Core físico. Mercado Brasil, linguagem pt-BR e BRL como unidade de apresentação quando apropriado. Não anunciar conta bancária, conta Pix transacional ou custódia própria sem enquadramento e parceiros adequados.
## Segmentação proposta
| Segmento | Cliente | Funcionalidades de partida | Evolução |
|---|---|---|---|
| Pessoal | PF elegível | Perfil, onboarding, histórico, receber/cobrar quando permitido, estado da entrega | Saída Pix via parceiro, carteira conforme custódia, gestão de despesas somente após validação |
| Negócios | MEI/autônomo/PJ elegível | Cobrança QR, terminal, Store, extrato, relatórios | Links, API, webhooks, colaboradores, reconciliação, múltiplas lojas e policies |
| Select/Premium | PF ou PJ com contrato/necessidades especiais | Atendimento e análise individual | Limites, SLA e preços negociados somente com provider e risco aprovados |
Essencial/Pro/Business/Select são nomes e hipóteses de tier; não são status de autorização. Mensalidade e taxa de cobrança devem resultar de economia unitária. Plano grátis de exploração não promete Pix grátis ou dinheiro disponível.
## Percursos
- Onboarding PF ou PJ → confirmação de identidade/titularidade → conta de produto e segmento → método, provider, política e contrato aprovados.
- Cobrança: QR/copia e cola → Pix confirmado pelo parceiro → obrigação de liquidação → entrega do ativo DePix em carteira Liquid aprovada no D+1 de calendário da rota PixGo. Evidenciar cada estado. Não mostrar DePix entregue como BRL livre. Para autocustódia, chaves com cliente.
- Saída: DePix confirmado → cotação/fee/validade/titularidade → parceiro autorizado de resgate → confirmação Pix em BRL → reconciliação. Conversão USDt somente futura, após integração e análise regulatória.
- D0: não nativo da cobrança comercial PixGo; somente rota alternativa homologada ou antecipação com liquidez, contrato e controles específicos. MisticPay é candidato, não prova de D0.
## O que existe
Auditoria GENESIS 001 do código legado descreve NestJS, portal Next, Admin, terminal, Personal/Business, adapters, routing, webhooks, ledger e payout manual. Isso descreve a instalação anterior. O antigo documento database-boundaries determina partilha física, contradizendo a decisão atual. O documento VPS mais recente explica que SQL incremental depende de objetos base que faltam numa instalação limpa. Draft de tiers/Liquid não aplicado e ainda orientado ao core antigo; não executar cegamente. IA, links públicos e operação de nova DB não estão demonstrados. A base dedicada requer bootstrap, teste isolado, segregação e homologação. Não importar seeds piloto ou dados de terceiros.
## Fontes
[Auditoria anterior](https://github.com/GenesisAlpha/pixbrasil-platform/blob/main/docs/CURRENT-STATE-AUDIT.md) · [Fronteiras herdadas](https://github.com/GenesisAlpha/pixbrasil-platform/blob/main/docs/architecture/database-boundaries.md) · [Plano VPS/DB independente](https://github.com/GenesisAlpha/pixbrasil-platform/blob/main/docs/VPS-BACKEND-IMPLEMENTATION.md) · [PixGo termos](https://pixgo.org/termos) · [PixGo API](https://pixgo.org/api/v1/docs)

