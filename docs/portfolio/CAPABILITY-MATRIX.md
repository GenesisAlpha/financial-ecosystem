# Matriz transversal de capacidades — target e evidência

Legenda: T target/direção; P proposta; C código observado ou descrito em fonte; H histórico legado; D demo; U desconhecido; B bloqueio; N fora do âmbito inicial. Nenhuma célula C/H constitui homologação em produção.

| Capacidade | XPAY | MBWAY | PiXBrasil | DePiX | PagarPix |
|---|---|---|---|---|---|
| Conta PF para dia a dia | N | N | T / H | P | N/P |
| Merchant/Business | T/C | T/C | T/H | P | P |
| Premium / serviço especializado | P | por rota, não segmento | P Select | P | U |
| Plano Free | C candidato DEMO | explorar catálogo | P | U | U |
| Licença comercial | C candidato | T/C, multi-unit candidato | P tiers, não rotas | U | U |
| Store/API por escopo | T/C | T/C candidato por licença | T/H | P API | P |
| Checkout hosted/embedded | T/C | compra própria C; cliente futuro | terminal H; público pendente | N/P | P |
| Links reutilizáveis | C candidato | P após integração | não comprovado | N/P | P |
| Observer externo real | B; D sintético | N | N | P leitura de carteira | N |
| Multi-provider routing | C/validação pendente | delegado XPAY no futuro | H / nova instalação B | P parceiro | delegado P |
| BRL/fiat saldo | C por moeda, release a validar | referência não wallet | H / novo ledger B | não assumir | N |
| DePix wallet/entrega | U | N | T / integração pendente | P | N/P |
| Saída/payout | C, homologação pendente | T futuro, manual batches | H manual; resgate novo B | P | delegado P |
| KYC/KYB e risco | T/C | T/C a validar | T/H | P obrigatório conforme atividade | P |
| Admin/backoffice | C | C | H/C frontend | U | U |
| IA assistiva | C parcial/candidato | P | não comprovada | P | P |
| Repositórios | 3, main + draft | 2, main + drafts | 1, código herdado | 2 vazios | 1, documentação de discovery |

## Reutilização correta
Reutilizar componentes UI, bibliotecas de SDK, especificações de eventos, testes, padrões de segurança, monitorização e infra como código. Não partilhar ledger, chaves financeiras, base física ou login global por omissão. O único contrato interproduto já orientado é MBWAY–XPAY no escopo inicial de licenças; nenhuma ligação automática PiXBrasil–DePiX–PagarPix. O consumidor de uma API mantém o seu próprio âmbito e reconcilia referências, não lê tabelas internas do outro produto.

