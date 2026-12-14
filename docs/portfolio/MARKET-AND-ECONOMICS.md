# Mercado e economia unitária — referências 13/12/2026
Pesquisa inicial baseada em páginas públicas oficiais/comerciais. Não é proposta de tarifa ou validação de contrato. Preços podem variar por conta, segmento, promoção, país, método e prazo; comparar serviços equivalentes.
| Referência | Proposta e tarifa pública observada | Implicação |
|---|---|---|
| Nu Empresas | Pix PJ anunciado gratuito/ilimitado (sujeito a condições e limites de segurança) | Cobrar por Pix básico não diferencia conta cotidiana |
| Asaas | Conta sem mensalidade/adesão; cobrança por serviços utilizados, condições/promoções variáveis | Business pode monetizar gestão, automação, conciliação |
| Mercado Pago | Link/checkout Pix anunciado 0,99% em material comercial | PagarPix precisa simplicidade ou nicho; não duplicar gateway |
| Stripe Brasil | 1,19% por Pix pago na página de preços | Benchmark de cobrança fiat, não custo garantido para XPAY |
| PixGo | 2% + R$1 abaixo de R$50 (mín. R$10), 2% a partir de R$50, mais R$0,50 de envio D+1 conforme tabela | Produto de liquidação em DePix não é Pix fiat gratuito |
| SIBS Gateway | MB WAY, referência Multibanco e cartão em gateway comercial | Validar autorização/contrato e valor do produto MBWAY especializado |
| Eulen/DePix | Ativo referenciado BRL, API de conversão Pix↔DePix e redes específicas | DePiX.Center pode estudar integração, não presumir ser emissor |
## Simulação conservadora PixGo
Hipótese: uma cobrança com uma tarifa de envio integral atribuída a ela; não assumir forma de agregação de lote sem contrato. Custos antes de margem, impostos, resgate, risco, suporte e infra.
| Ticket | 2% | Fixo abaixo de 50 | Envio | Custo total | Efetivo |
|---:|---:|---:|---:|---:|---:|
| R$20 | 0,40 | 1,00 | 0,50 | 1,90 | 9,50% |
| R$50 | 1,00 | 0 | 0,50 | 1,50 | 3,00% |
| R$100 | 2,00 | 0 | 0,50 | 2,50 | 2,50% |
| R$500 | 10,00 | 0 | 0,50 | 10,50 | 2,10% |
Margem contribuição = receita líquida do produto menos custo provider, liquidação/rede, conversão, fraude/perdas esperadas, suporte e custo variável. Mensalidade, fixo por transação, percentagem, mínimo, limites e subsídios devem ser simulados por ticket e volume. Não vender a preço abaixo do custo sem hipótese explícita e orçamento aprovado. Comparar tempo/ativo de liquidação; D+1 DePix não equivale a BRL imediato. D0 requer financiamento e risco.
## Segmentação e pricing
PiXBrasil: Pessoal Essencial (exploração/grátis proposto), Pro e Business (gestão/automação por valor), Select negociado. Tarifas ainda não ratificadas; simular distribuição de tickets. XPAY: licenças por feature/uso; não confundir Free com processing. MBWAY: preservar catálogo histórico separado, revalidar D0/D3, fee e saídas. DePiX: spread/fee por conversão apenas após contrato; PagarPix: fee por cobrança ou referral a avaliar. Não fixar novas tarifas comerciais nesta revisão.
## Regulação e integridade
BCB diferencia conta de pagamento, instituição de pagamento e participação Pix. Verificar entidade e parceiro, papel contratual, autorização, KYC/KYB/AML, LGPD, segregação, responsabilidade, reclamações, segurança, MED e suitability conforme atividade. Ativos virtuais: Resoluções BCB 519/520/521, alterações aplicáveis incluindo 589/2026; analisar custódia, intermediação, transferências e câmbio antes de lançar. Verificar listas BCB e termos do provider atuais. Não afirmar que token é depósito bancário, garantia de FGC ou resgate garantido. Jurisdições europeias e métodos locais exigem análise equivalente e contratos; não usar marcas como alegação de licença. Nenhuma integração com setores restritos (incluindo jogos) sem enquadramento e autorização específica do provider.
## Fontes
- https://nubank.com.br/empresas/conta/pix
- https://www.asaas.com/precos-e-taxas
- https://www.mercadopago.com.br/blog/conta-pj-do-mercado-pago
- https://stripe.com/br/pricing
- https://pixgo.org/faq?lang=pt
- https://pixgo.org/termos
- https://www.pay.sibs.com/solucoes/api-market/
- https://depix.info/
- https://docs.eulen.app/
- https://www.bcb.gov.br/estabilidadefinanceira/instituicaopagamento
- https://www.bcb.gov.br/estabilidadefinanceira/participantespix
- https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?numero=520&tipo=Resolu%C3%A7%C3%A3o+BCB
- https://www.bcb.gov.br/detalhenoticia/20918/nota

