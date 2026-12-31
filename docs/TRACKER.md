# Tracker de Rastreabilidade

Itens marcados como proposta nos documentos apontam para a fala ou o arquivo que os motivou, não para uma decisão.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-PROB-01 | `docs/PRD.md` | Problema | Polling em GET /orders é lento e caro | TRANSCRICAO | `[09:00] Marcos` |
| PRD-PROB-02 | `docs/PRD.md` | Problema | Risco de a Atlas migrar para concorrente | TRANSCRICAO | `[09:00] Marcos` |
| PRD-PUB-01 | `docs/PRD.md` | Público | Três clientes B2B solicitantes | TRANSCRICAO | `[09:00] Marcos` |
| PRD-PUB-02 | `docs/PRD.md` | Público | Usuários do sistema representam o cliente | TRANSCRICAO | `[09:32] Marcos` |
| PRD-PUB-03 | `docs/PRD.md` | Público | Administrador reprocessa falhas | TRANSCRICAO | `[09:36] Sofia` |
| PRD-CEN-01 | `docs/PRD.md` | Cenário | Aviso em SHIPPED e DELIVERED | TRANSCRICAO | `[09:33] Marcos` |
| PRD-CEN-02 | `docs/PRD.md` | Cenário | Recebimento após indisponibilidade | TRANSCRICAO | `[09:16] Diego` |
| PRD-CEN-03 | `docs/PRD.md` | Cenário | Investigação pelo histórico | TRANSCRICAO | `[09:34] Marcos` |
| PRD-OBJ-01 | `docs/PRD.md` | Métrica | Menos de 10 segundos | TRANSCRICAO | `[09:02] Marcos` |
| PRD-OBJ-02 | `docs/PRD.md` | Métrica | Atender os três solicitantes | TRANSCRICAO | `[09:00] Marcos` |
| PRD-OBJ-03 | `docs/PRD.md` | Métrica | Três sprints | TRANSCRICAO | `[09:46] Larissa` |
| PRD-OUT-01 | `docs/PRD.md` | Fora de escopo | E-mail de aviso | TRANSCRICAO | `[09:37] Larissa` |
| PRD-OUT-02 | `docs/PRD.md` | Fora de escopo | Dashboard visual | TRANSCRICAO | `[09:40] Larissa` |
| PRD-OUT-03 | `docs/PRD.md` | Fora de escopo | Rate limiting de saída | TRANSCRICAO | `[09:39] Diego` |
| PRD-OUT-04 | `docs/PRD.md` | Fora de escopo | Webhooks de entrada | TRANSCRICAO | `[09:02] Marcos` |
| PRD-OUT-05 | `docs/PRD.md` | Fora de escopo | Ordenação global | TRANSCRICAO | `[09:13] Larissa` |
| PRD-OUT-06 | `docs/PRD.md` | Fora de escopo | Arquivamento de entregues | TRANSCRICAO | `[09:08] Diego` |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook | TRANSCRICAO | `[09:31] Marcos` |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Editar webhook | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Remover webhook | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Listar webhooks | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Filtro por status | TRANSCRICAO | `[09:33] Marcos` |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Notificar mudança de status | TRANSCRICAO | `[09:00] Marcos` |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Retentativas e fila de falhas | TRANSCRICAO | `[09:17] Larissa` |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Replay por ADMIN com auditoria | TRANSCRICAO | `[09:36] Sofia` |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Rotação de secret | TRANSCRICAO | `[09:21] Sofia` |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Histórico de entregas | TRANSCRICAO | `[09:34] Marcos` |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Validar origem e integridade | TRANSCRICAO | `[09:19] Sofia` |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Identificar duplicatas | TRANSCRICAO | `[09:25] Diego` |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Menos de 10 s, polling de 2 s | TRANSCRICAO | `[09:10] Larissa` |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Timeout de 10 s | TRANSCRICAO | `[09:42] Diego` |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Atomicidade com o status | TRANSCRICAO | `[09:40] Bruno` |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | At-least-once | TRANSCRICAO | `[09:24] Diego` |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | HTTPS e HMAC por endpoint | TRANSCRICAO | `[09:23] Sofia` |
| PRD-NFR-06 | `docs/PRD.md` | Restrição | Payload até 64 KB | TRANSCRICAO | `[09:24] Larissa` |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Autorização por papel | TRANSCRICAO | `[09:36] Larissa` |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Logs com Pino | TRANSCRICAO | `[09:29] Bruno` |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Disponibilidade a definir; worker separado | TRANSCRICAO | `[09:11] Diego` |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Alteração no módulo de pedidos | TRANSCRICAO | `[09:40] Bruno` |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Revisão de segurança | TRANSCRICAO | `[09:46] Sofia` |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Documentação no portal | TRANSCRICAO | `[09:26] Marcos` |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Cliente expõe https e valida assinatura | TRANSCRICAO | `[09:20] Sofia` |
| PRD-RISK-01 | `docs/PRD.md` | Risco | Atraso e perda da Atlas | TRANSCRICAO | `[09:45] Marcos` |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Indisponibilidade além da janela | TRANSCRICAO | `[09:17] Marcos` |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Processamento duplicado | TRANSCRICAO | `[09:25] Sofia` |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Rajada no cliente | TRANSCRICAO | `[09:38] Diego` |
| PRD-RISK-05 | `docs/PRD.md` | Risco | Sem vínculo entre usuário e cliente | CODIGO | `prisma/schema.prisma` |
| PRD-AC-01 | `docs/PRD.md` | Critério de Aceite | Cadastro devolve secret | TRANSCRICAO | `[09:31] Marcos` |
| PRD-AC-02 | `docs/PRD.md` | Critério de Aceite | Notificação em menos de 10 s | TRANSCRICAO | `[09:02] Marcos` |
| PRD-AC-03 | `docs/PRD.md` | Critério de Aceite | Status não escolhido não notifica | TRANSCRICAO | `[09:34] Bruno` |
| PRD-AC-04 | `docs/PRD.md` | Critério de Aceite | Retry e replay | TRANSCRICAO | `[09:18] Diego` |
| PRD-AC-05 | `docs/PRD.md` | Critério de Aceite | Consulta de histórico | TRANSCRICAO | `[09:34] Marcos` |
| PRD-AC-06 | `docs/PRD.md` | Critério de Aceite | Revisão de segurança antes do deploy | TRANSCRICAO | `[09:49] Sofia` |
| PRD-TEST-01 | `docs/PRD.md` | Teste | Unitários de assinatura, backoff e filtro | TRANSCRICAO | `[09:48] Larissa` |
| PRD-TEST-02 | `docs/PRD.md` | Teste | Atomicidade | TRANSCRICAO | `[09:41] Diego` |
| PRD-TEST-03 | `docs/PRD.md` | Teste | Ponta a ponta | TRANSCRICAO | `[09:46] Larissa` |
| PRD-TEST-04 | `docs/PRD.md` | Teste | Revisão de HMAC e secret | TRANSCRICAO | `[09:46] Sofia` |
| PRD-TEST-05 | `docs/PRD.md` | Teste | Validação com cliente (proposta) | TRANSCRICAO | `[09:00] Marcos` |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa | Envio síncrono | TRANSCRICAO | `[09:04] Bruno` |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa | Redis Streams | TRANSCRICAO | `[09:07] Diego` |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa | Trigger no banco | TRANSCRICAO | `[09:09] Diego` |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa | Exactly-once | TRANSCRICAO | `[09:25] Diego` |
| RFC-OPEN-01 | `docs/RFC.md` | Questão em aberto | Rate limiting | TRANSCRICAO | `[09:39] Larissa` |
| RFC-OPEN-02 | `docs/RFC.md` | Questão em aberto | Vários workers | TRANSCRICAO | `[09:13] Diego` |
| RFC-OPEN-03 | `docs/RFC.md` | Questão em aberto | E-mail de aviso | TRANSCRICAO | `[09:37] Larissa` |
| RFC-OPEN-04 | `docs/RFC.md` | Questão em aberto | Endurecer autorização | TRANSCRICAO | `[09:37] Sofia` |
| RFC-OPEN-05 | `docs/RFC.md` | Questão em aberto | Contagem de tentativas | TRANSCRICAO | `[09:17] Diego` |
| RFC-OPEN-06 | `docs/RFC.md` | Questão em aberto | Retry inverte ordem | TRANSCRICAO | `[09:12] Diego` |
| RFC-OPEN-07 | `docs/RFC.md` | Questão em aberto | Secret em repouso | TRANSCRICAO | `[09:21] Sofia` |
| RFC-OPEN-08 | `docs/RFC.md` | Questão em aberto | User sem relação com Customer | CODIGO | `prisma/schema.prisma` |
| RFC-OPEN-09 | `docs/RFC.md` | Questão em aberto | Timestamp fora da assinatura | TRANSCRICAO | `[09:44] Diego` |
| RFC-OPEN-10 | `docs/RFC.md` | Questão em aberto | Suspender notificações por período (sugestão posterior à reunião) | TRANSCRICAO | `[09:16] Diego` |
| RFC-RISK-01 | `docs/RFC.md` | Risco | Gerenciar webhook alheio | CODIGO | `src/middlewares/auth.middleware.ts` |
| RFC-RISK-02 | `docs/RFC.md` | Risco | Worker parado acumula eventos | TRANSCRICAO | `[09:11] Diego` |
| RFC-RISK-03 | `docs/RFC.md` | Risco | Rajada no cliente | TRANSCRICAO | `[09:38] Diego` |
| FDD-OBJ-01 | `docs/FDD.md` | Objetivo Técnico | Entrega em menos de 10 s | TRANSCRICAO | `[09:02] Marcos` |
| FDD-OBJ-02 | `docs/FDD.md` | Objetivo Técnico | Sem status sem evento | TRANSCRICAO | `[09:40] Bruno` |
| FDD-OBJ-03 | `docs/FDD.md` | Objetivo Técnico | At-least-once com X-Event-Id | TRANSCRICAO | `[09:26] Larissa` |
| FDD-OBJ-04 | `docs/FDD.md` | Objetivo Técnico | Sem HTTP na transação | TRANSCRICAO | `[09:04] Bruno` |
| FDD-EXC-01 | `docs/FDD.md` | Fora de escopo | E-mail | TRANSCRICAO | `[09:37] Larissa` |
| FDD-EXC-02 | `docs/FDD.md` | Fora de escopo | Dashboard | TRANSCRICAO | `[09:40] Larissa` |
| FDD-EXC-03 | `docs/FDD.md` | Fora de escopo | Rate limiting | TRANSCRICAO | `[09:39] Diego` |
| FDD-EXC-04 | `docs/FDD.md` | Fora de escopo | Webhooks de entrada | TRANSCRICAO | `[09:02] Marcos` |
| FDD-EXC-05 | `docs/FDD.md` | Fora de escopo | Arquivamento | TRANSCRICAO | `[09:08] Diego` |
| FDD-EXC-06 | `docs/FDD.md` | Fora de escopo | Múltiplos workers | TRANSCRICAO | `[09:13] Diego` |
| FDD-DADOS-01 | `docs/FDD.md` | Modelo de Dados | Tabela de endpoints | TRANSCRICAO | `[09:21] Bruno` |
| FDD-DADOS-02 | `docs/FDD.md` | Modelo de Dados | Tabela outbox | TRANSCRICAO | `[09:06] Diego` |
| FDD-DADOS-03 | `docs/FDD.md` | Modelo de Dados | Tabela de entregas | TRANSCRICAO | `[09:34] Marcos` |
| FDD-DADOS-04 | `docs/FDD.md` | Modelo de Dados | Tabela dead letter | TRANSCRICAO | `[09:18] Diego` |
| FDD-DADOS-05 | `docs/FDD.md` | Modelo de Dados | Payload gravado como texto (proposta) | TRANSCRICAO | `[09:52] Larissa` |
| FDD-FLOW-01 | `docs/FDD.md` | Fluxo | Criação do evento | TRANSCRICAO | `[09:41] Bruno` |
| FDD-FLOW-02 | `docs/FDD.md` | Fluxo | Processamento pelo worker | TRANSCRICAO | `[09:09] Diego` |
| FDD-FLOW-03 | `docs/FDD.md` | Fluxo | Retry | TRANSCRICAO | `[09:17] Diego` |
| FDD-FLOW-04 | `docs/FDD.md` | Fluxo | DLQ e replay | TRANSCRICAO | `[09:18] Diego` |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | Criar webhook | TRANSCRICAO | `[09:31] Marcos` |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | Listar webhooks | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | Editar webhook | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | Remover webhook | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | Rotacionar secret | TRANSCRICAO | `[09:21] Sofia` |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | Histórico de entregas | TRANSCRICAO | `[09:34] Marcos` |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | Replay de dead letter | TRANSCRICAO | `[09:35] Diego` |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Headers e payload enviados | TRANSCRICAO | `[09:44] Diego` |
| FDD-ERR-01 | `docs/FDD.md` | Erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | `[09:28] Bruno` |
| FDD-ERR-02 | `docs/FDD.md` | Erro | WEBHOOK_INVALID_URL | TRANSCRICAO | `[09:28] Bruno` |
| FDD-ERR-03 | `docs/FDD.md` | Erro | WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | `[09:28] Bruno` |
| FDD-ERR-04 | `docs/FDD.md` | Erro | Payload acima de 64 KB | TRANSCRICAO | `[09:24] Larissa` |
| FDD-ERR-05 | `docs/FDD.md` | Erro | Status não elegível | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-ERR-06 | `docs/FDD.md` | Erro | Dead letter inexistente | TRANSCRICAO | `[09:18] Diego` |
| FDD-ERR-07 | `docs/FDD.md` | Erro | Timeout de entrega | TRANSCRICAO | `[09:42] Diego` |
| FDD-ERR-08 | `docs/FDD.md` | Erro | Falha de entrega | TRANSCRICAO | `[09:15] Diego` |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Timeout de 10 s | TRANSCRICAO | `[09:42] Diego` |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Cinco retentativas | TRANSCRICAO | `[09:17] Larissa` |
| FDD-RES-03 | `docs/FDD.md` | Resiliência | Fallback na dead letter | TRANSCRICAO | `[09:18] Diego` |
| FDD-RES-04 | `docs/FDD.md` | Resiliência | Sem circuit breaker (proposta) | TRANSCRICAO | `[09:39] Diego` |
| FDD-RES-05 | `docs/FDD.md` | Resiliência | Erro isolado por evento (proposta) | TRANSCRICAO | `[09:42] Diego` |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Contador de entregas (proposta) | TRANSCRICAO | `[09:34] Marcos` |
| FDD-OBS-02 | `docs/FDD.md` | Observabilidade | Duração da entrega (proposta) | TRANSCRICAO | `[09:34] Marcos` |
| FDD-OBS-03 | `docs/FDD.md` | Observabilidade | Pendentes e idade (proposta) | TRANSCRICAO | `[09:07] Bruno` |
| FDD-OBS-04 | `docs/FDD.md` | Observabilidade | Total em dead letter (proposta) | TRANSCRICAO | `[09:18] Diego` |
| FDD-OBS-05 | `docs/FDD.md` | Observabilidade | Logs com Pino | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-06 | `docs/FDD.md` | Observabilidade | Auditoria do replay | TRANSCRICAO | `[09:36] Sofia` |
| FDD-OBS-07 | `docs/FDD.md` | Observabilidade | Redação de secrets | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-08 | `docs/FDD.md` | Observabilidade | Correlação por eventId | TRANSCRICAO | `[09:25] Diego` |
| FDD-OBS-09 | `docs/FDD.md` | Observabilidade | Alertas (proposta) | TRANSCRICAO | `[09:02] Marcos` |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Node 20 ou superior | CODIGO | `package.json` |
| FDD-DEP-02 | `docs/FDD.md` | Dependência | Prisma 5.22.0 | CODIGO | `package.json` |
| FDD-DEP-03 | `docs/FDD.md` | Dependência | MySQL existente | TRANSCRICAO | `[09:07] Diego` |
| FDD-DEP-04 | `docs/FDD.md` | Dependência | Revisão de segurança | TRANSCRICAO | `[09:46] Sofia` |
| FDD-INT-01 | `docs/FDD.md` | Integração | changeStatus publica evento | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Status elegíveis | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | Classes de erro | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Error middleware | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | Autenticação e papéis | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Validação Zod | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Registro de rotas | CODIGO | `src/routes/index.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | Composição | CODIGO | `src/app.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | PrismaClient do worker | CODIGO | `src/config/database.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | Bootstrap do worker | CODIGO | `src/server.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | Logger | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-12 | `docs/FDD.md` | Integração | Novos modelos | CODIGO | `prisma/schema.prisma` |
| FDD-INT-13 | `docs/FDD.md` | Integração | Script worker | CODIGO | `package.json` |
| FDD-AC-01 | `docs/FDD.md` | Critério de Aceite | Atomicidade | TRANSCRICAO | `[09:40] Bruno` |
| FDD-AC-02 | `docs/FDD.md` | Critério de Aceite | Sem inscrito, sem linha | TRANSCRICAO | `[09:34] Bruno` |
| FDD-AC-03 | `docs/FDD.md` | Critério de Aceite | Menos de 10 s | TRANSCRICAO | `[09:02] Marcos` |
| FDD-AC-04 | `docs/FDD.md` | Critério de Aceite | Assinatura confere | TRANSCRICAO | `[09:20] Sofia` |
| FDD-AC-05 | `docs/FDD.md` | Critério de Aceite | Intervalos e DLQ | TRANSCRICAO | `[09:17] Diego` |
| FDD-AC-06 | `docs/FDD.md` | Critério de Aceite | Replay só ADMIN | TRANSCRICAO | `[09:36] Sofia` |
| FDD-AC-07 | `docs/FDD.md` | Critério de Aceite | http recusado | TRANSCRICAO | `[09:23] Sofia` |
| FDD-AC-08 | `docs/FDD.md` | Critério de Aceite | Secret antiga expira em 24 h | TRANSCRICAO | `[09:21] Sofia` |
| FDD-AC-09 | `docs/FDD.md` | Critério de Aceite | Testes existentes passam | CODIGO | `tests/orders.test.ts` |
| FDD-RISK-01 | `docs/FDD.md` | Risco | Publicação bloqueia status | TRANSCRICAO | `[09:40] Bruno` |
| FDD-RISK-02 | `docs/FDD.md` | Risco | Endpoint lento atrasa fila | TRANSCRICAO | `[09:42] Diego` |
| FDD-RISK-03 | `docs/FDD.md` | Risco | SSRF, levantado na análise de URL | TRANSCRICAO | `[09:23] Sofia` |
| FDD-RISK-04 | `docs/FDD.md` | Risco | Vazamento de secret | TRANSCRICAO | `[09:22] Diego` |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL | TRANSCRICAO | `[09:08] Larissa` |
| ADR-002 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Decisão | Worker separado com polling | TRANSCRICAO | `[09:10] Larissa` |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Retry e DLQ | TRANSCRICAO | `[09:17] Larissa` |
| ADR-004 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256 por endpoint | TRANSCRICAO | `[09:22] Sofia` |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | At-least-once | TRANSCRICAO | `[09:26] Larissa` |
| ADR-006 | `docs/adrs/ADR-006-snapshot-e-filtro-na-insercao-da-outbox.md` | Decisão | Snapshot na inserção | TRANSCRICAO | `[09:52] Larissa` |
| ADR-007 | `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso dos padrões | TRANSCRICAO | `[09:30] Larissa` |
