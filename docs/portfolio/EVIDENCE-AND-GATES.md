# Reconciliation snapshot — 13/12/2026
Escopo: metadados GitHub, árvores main/candidatos, documentos selecionados, PRs, estado de deployments/domínios e catálogo de schemas/migrations autorizado. Não foi executada auditoria exaustiva de cada linha, SSH à VPS, teste de integração live ou teste financeiro. O relatório anterior de Work não está integralmente disponível; distinguir legado de instalação dedicada. Evidências operacionais sensíveis mantêm-se em espaço privado.
## GitHub
| Repo | Main SHA abreviado | Candidato/estado |
|---|---|---|
| xpay-backend | 34554c5695c5 | draft #2 7f9be4e77180; #1 MBWAY separado |
| xpay-frontend | c55bec38acff | draft #1 4696701c3020 |
| xpay-checkout | ca3d75874729 | draft #1 c3185d32f59b |
| mbway.pro-backend | a9fe2600974e | draft #5 832cad1489e3, #6 c036b5167f8e, #7 7a03f9d7c1bf |
| mbway.pro-frontend | d17c256da599 | draft #3 1ec22b90d871, #6 e2d8fe39e4aa |
| pixbrasil-platform | ecd94b97000e | auditoria e plano VPS; sem PR aberto observado |
| depix-frontend | empty | discovery |
| depix-backend | empty | discovery |
| pagarpix-platform | 549d4b18e16c | documentação de discovery; recuperar código/decisões |
Os três projetos XPAY, ambos MBWAY e PiXBrasil já estão na GenesisAlpha. PRs de XPAY ainda draft; relatório final da Mission 003 indica não merge e necessidade de preview seguro e staging.
## Hosting e dados
Frontends XPAY, checkout, MBWAY, PiXBrasil portal e admin: deployments production READY e domínios de produto verificados no painel consultado; READY não comprova autenticação/API/fluxo financeiro. MBWAY API continua serverless na origem. Runtime da VPS e XPAY DB efetiva não foram confirmados nesta revisão. A base de dados dedicada MBWAY tem fundação e migrações iniciais; evoluções de licenças precisam validação. A instalação limpa PiXBrasil ainda precisa de baseline e migrations (catálogo consultado; sem schema aplicacional nas áreas inspecionadas). Não ativar contra a DB antiga. DePiX/PagarPix DB e runtime desconhecidos.
## Gates
1. Founder ratifica dossiers e fronteiras; não inventar decisões para discovery.
2. Antigravity faz inventário privado de cada app: repo/branch/SHA, image digest, domínio, DNS, env names (sem valores), DB schema/migration, owner, dependency, provider e estado; diferenciar runtime efetivo de repo.
3. XPAY: testar staging com cinco migrations candidatas e backup/restore; confirmar webhook, contratos, isolamento e compatibilidade dos clientes; nova versão Gold não está comprovada em produção.
4. MBWAY: reconciliar catálogo, estado DB e branches, ciclo A+A+B, callbacks idempotentes, falha/timeout e credenciais scoped. API AWS com proteção de cookies/proxies e sem duplicar workers. Não ativar pagamento de cliente final.
5. PiXBrasil: criar DDL baseline completo dedicado, não importar seeds ou dados antigos; teste descartável, KYC/MFA, adapters e asset delivery; portal/admin apontam apenas para DB/API aprovadas. Validar saldo por ativo e resgate.
6. DePiX/PagarPix: discovery e decisão de produto, contrato/entidade e ownership; sem infra financeira nova até gate.
7. Hermes: handover com estado verificado, alertas, runbooks, riscos e escopo de acesso; iniciar read-only.
## Aceitação por capacidade
Evidência de código + teste isolado + compatibilidade + contrato/provider + runtime identificado + verificação autorizada + reconciliação = elegibilidade para decisão de lançamento, não GO automático. Manter distinção entre operação demo, piloto, live e suspensa. Financeiro/DB/DNS/despesas requerem gates de governação.

