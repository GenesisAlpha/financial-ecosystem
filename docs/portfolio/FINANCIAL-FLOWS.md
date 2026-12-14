# Fluxos financeiros e contratos
## Semântica de estados
Order created → payment intent → pending → payment confirmed → provider settlement expected → asset actually received → ledger available (se aplicável) → payout requested → reserved → approved → execution submitted → payout confirmed → reconciled. Falhas, reversões, dispute, refund e reconciliação são estados próprios. O status de pagamento não autoriza uma segunda tentativa quando a primeira é ambígua.
```mermaid
flowchart LR
 A[Pedido] --> B[Intent idempotente]
 B --> C[Provider]
 C --> D[Evento autenticado]
 D --> E[Pagamento confirmado]
 E --> F[Liquidação esperada]
 F --> G[Ativo entregue e reconciliado]
 G --> H[Disponível conforme contrato]
 H --> I[Saída aprovada]
 I --> J[Confirmação externa]
```
## XPAY Observer vs Orchestrator
Observer só observa, sem gerar cobrança ou movimento de saldo. Orchestrator valida Store e elegibilidade, vincula tentativa, método, montante e provider antes da chamada, reconcilia resposta perdida antes de permitir nova tentativa; checkout/browser nunca determina confirmação financeira. No modelo de provider do merchant, saldos podem ser observações externas; no modelo de plataforma, apurar quem detém fundos e passivo e não misturar ambos.
## MBWAY
```mermaid
flowchart TD
 A[Merchant] --> B[Compra A+A+B]
 B --> C[Billing próprio]
 C --> D[Confirmação verificável]
 D --> E[3 licenças virtuais]
 E --> K[3 credenciais MBWAY]
 K -. futura autorização de processamento .-> X[XPAY Store por tier]
 X -. evento reconciliado .-> M[Estado merchant]
```
Billing da licença separado do pagamento do cliente final. Nunca usar a Store de processamento como Store de venda da licença por suposição. As credenciais do merchant e as do upstream são distintas. Forecast não é saldo.
## PiXBrasil
```mermaid
flowchart LR
 A[Pix em BRL] --> B[PSP/parceiro]
 B --> C[Confirmação Pix]
 C --> D[DePix a receber]
 D --> E[Entrega Liquid comprovada]
 E --> F[Carteira do titular / modelo aprovado]
 F -. resgate aprovado .-> G[Parceiro]
 G --> H[Pix BRL confirmado]
```
Separar valores bruto/líquido, custos PSP, margem, custo rede, resgate e taxa de conversão; não creditar BRL disponível contra mera expectativa DePix. Em autocustódia o saldo apresentado pode ser leitura da carteira; se custódia, a responsabilidade, segregação e ledger exigem análise própria. USDt e D0 não assumidos.
## DePiX e PagarPix
Diagramas dos dossiers são hipóteses; não autorizar transferências entre produtos. Fixar entidade contratante, custodiante, provider, ativo/rede, fees, KYC, responsabilidades, data controller e suporte. Eventos idempotentes e assinados, correlação opaca, retry bounded, auditoria, versão de contrato, reconciliação bilateral. Sem acesso cross-DB.
## Invariantes
Montantes inteiros minor units ou decimal exato com código de moeda/ativo e escala; dupla entrada quando há passivos; nenhuma mistura de ativos sem conversão explícita. Autorização por tenant e operação; payee validado; confirmação independente; evidência de entrega/settlement; segregação; trilha de auditoria. Limites, políticas e tarifas versionadas. Reembolso, chargeback, MED quando aplicável, contestação e reversão com referência à operação original. Fluxos reais exigem parceiro e controles homologados.

