# MBWAY.PRO — Merchant access and payment licenses
## Direção aprovada
Produto comercial dirigido a merchants/negócios digitais, não conta pessoal. Possui catálogo, compras, licenças, referências virtuais, identidade merchant e credenciais próprias. XPAY centraliza provider, execução financeira, Stores e routing. A primeira fase é estritamente licenças: cobrança do cliente final futura, dependente de homologação. Não reintroduzir gestão Stripe/providers no MBWAY. Não alegar licença oficial SIBS, vínculo institucional ou aprovação por marca sem evidência.
## Catálogo histórico (seed 0002, terms draft-1)
| Rota | Preço base histórico | Prazo/limite pretendido |
|---|---:|---|
| D0 Limited | €200 | €200/dia em D0; excedente segue D3 |
| D0 Unlimited | €500 | D0, sem limite comercial específico indicado |
| D3 Unlimited | €60 | D3, sem limite comercial específico indicado |
Seed contém 12% de taxa comercial. Preços, campanhas, taxas, cutoffs, limites técnicos, prazos e custos de saída precisam reconciliação com catálogo ativo e contratos; não são promessa de disponibilidade. “Unlimited” não elimina limites de provider, AML, risco ou liquidez. Compra única/perpétua nos termos definidos, com suspensão/revogação previstas.
## Fluxo 1 — aquisição da licença
Registo e verificação → catálogo/quantidade → order e snapshot server-side → pagamento da própria licença (MisticPay PIX previsto; IBAN/USDT com validação independente; eventual XPAY Store de billing separada a confirmar) → evento autenticado ou evidência manual → confirmação de referência, valor e moeda → transação atómica cria uma licença e referência por unidade → owner autenticado reclama chave reveal-once. A+A+B = três licenças e três referências, não três contas bancárias nem três Stores XPAY novas.
## Fluxo 2 — processamento futuro (não ativar por compra)
Merchant usa chave por licença → validação de ownership, limites e métodos → mapping servidor para Store XPAY do tier → execução XPAY → evento autenticado correlacionado → estado para merchant. Sem escolha de provider pelo merchant ou exposição de chaves upstream. A licença, por si só, não autoriza processamento.
## Fluxo 3 — saídas futuras
Previsão de liberação ≠ saldo disponível → confirmação da origem/settlement → destino PIX/IBAN/crypto autorizado e titularidade → lote de Master Admin → dupla validação quando aplicável → execução externa → prova e reconciliação → pago. Não marcar pago por clique ou previsão.
## Evidência
Main inclui billing/licensing inicial e guardas da arquitetura; evolução multi-license, callbacks, reconciliação e frontend em PRs draft. DB com migrações iniciais não prova checkout/payout homologado. Prioridade de runtime: retirar API/proxies financeiros da dependência serverless sem alterar escopo.
[Arquitetura aprovada](https://github.com/GenesisAlpha/mbway.pro-backend/blob/main/docs/ARCHITECTURE-XPAY-LICENSE-ACCOUNTS.md) · [Seed histórico](https://github.com/GenesisAlpha/mbway.pro-backend/blob/main/supabase/migrations/0002_seed_tiers.sql) · [Gates](https://github.com/GenesisAlpha/mbway.pro-backend/blob/main/docs/ENGINEERING-STATUS-AND-RELEASE-GATES.md)

