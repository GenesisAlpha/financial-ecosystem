# Modelo de contas, licenças e permissões

## Vocabulário comum (proposta sem impor schema comum)
| Conceito | Significado |
|---|---|
| User | Identidade autenticada; não é conta financeira |
| Party/Customer | Pessoa física ou jurídica identificada |
| Product account | Relação contratual do cliente com UM produto |
| Membership | Relação usuário-conta, com escopo e papel |
| Merchant | Titular da atividade comercial aprovada |
| Store | Canal comercial/integração sob merchant; não é conta bancária |
| Segment | Pessoal, Business ou Select quando aplicável |
| Plan/version | Oferta comercial versionada; preço, vigência e benefícios |
| Entitlement | Direito de utilizar uma funcionalidade |
| License | Concessão comercial específica; não é saldo ou autorização regulatória |
| Virtual account | Referência lógica para correlacionar uma licença; não é wallet |
| Wallet | Representação de ativo e direitos efetivos, definida pelo modelo de custódia |
| Ledger | Registo contabilístico, não substitui prova de liquidação |
| Provider account | Relação contratual externa aprovada; separada da API key |
| Risk policy | KYC/KYB, métodos, limites, setores, geografia, bloqueios |
| Settlement policy | Ativo, prazo, calendário, taxas, reservas e evidência de liquidação |
| Payout | Saída efetiva após disponibilidade e validação do beneficiário |
| Admin role | Autoridade operacional; nunca confundida com plano comercial |

## Dimensões independentes
account_type PF/PJ/internal; segment; plan/version; roles; lifecycle; KYC/KYB status; risk profile; enabled methods; provider eligibility; limits; asset/currency; settlement terms; custody model. Premium é segmento/serviço e não tipo jurídico. Um cliente PF pode exercer atividade profissional quando permitido, sem simular PJ; CNPJ/CPF e beneficiário verificados. Um pagador não precisa de abrir conta para um checkout simples. Uma conta premium não contorna KYC, limites ou controles.
## Matriz
XPAY: merchant empresarial/profissional elegível, Free/demo e licenças por merchant/Store; sem conta pessoal bancária.
MBWAY: merchant com múltiplas licenças/rotas; cada unidade tem referência virtual e credencial própria; sem wallet real por licença.
PiXBrasil: Personal PF e Business PF profissional/PJ conforme elegibilidade; Select proposto como camada sobre PF/PJ, não terceira natureza jurídica.
DePiX: perfis Individual/Business/API apenas hipótese; distinguir autocustódia, serviço técnico e custódia por parceiro.
PagarPix: pagador convidado e merchant/criador de cobranças conforme hipótese; não inventar carteira própria.

## Regras de implementação
Não unificar Auth/DB entre produtos por conveniência. Identificadores de correlação opacos e contratos versionados em integrações; não copiar PII ou segredos. Validar no servidor os preços, o escopo e estado. Separar titularidade e autorização comercial da autorização financeira. Dados de auditoria redigidos, segregados e com retenção definida.

