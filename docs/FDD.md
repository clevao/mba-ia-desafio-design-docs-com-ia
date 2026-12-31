# FDD: Sistema de Webhooks de Notificação de Pedidos

Versão: v1
Data: 2026-12-31
Responsável: Cleverson Melo

Itens marcados com **(proposta)** não foram decididos na reunião: são escolhas de desenho para revisão.

---

## 1. Contexto e motivação técnica
Mudanças de status passam por `OrderService.changeStatus`, em uma única transação. É preciso emitir um evento sem chamar o cliente dentro dela. A solução é outbox transacional mais worker separado ([RFC](RFC.md)). Atores: usuário autenticado que configura webhooks, administrador que reprocessa falhas, worker e endpoint do cliente. Limite: somente webhooks de saída.

---

## 2. Objetivos técnicos
- FDD-OBJ-01: entregar em menos de 10 segundos quando o endpoint responde normalmente.
- FDD-OBJ-02: nenhuma mudança de status commitada sem o evento correspondente registrado.
- FDD-OBJ-03: entrega at-least-once, identificável por `X-Event-Id`.
- FDD-OBJ-04: nenhuma chamada HTTP externa dentro da transação de pedidos.

---

## 3. Escopo e exclusões

**Incluído**
- Cadastro e manutenção de endpoints, rotação de secret, outbox, worker, retry, DLQ, replay e histórico de entregas.

**Excluído**
- FDD-EXC-01: e-mail de aviso de falha.
- FDD-EXC-02: dashboard visual.
- FDD-EXC-03: rate limiting de saída.
- FDD-EXC-04: webhooks de entrada.
- FDD-EXC-05: arquivamento de eventos entregues.
- FDD-EXC-06: múltiplos workers e ordenação global.

---

## 4. Fluxos detalhados

### Modelo de dados (proposta de campos)
Segue `prisma/schema.prisma`: UUID `Char(36)` e tabelas em snake_case.

| ID | Tabela | Campos principais |
| --- | --- | --- |
| FDD-DADOS-01 | `webhook_endpoint` | id, customerId, url, secret, previousSecret, previousSecretExpiresAt, events, active, createdAt, updatedAt |
| FDD-DADOS-02 | `webhook_outbox` | id (= event_id), webhookId, orderId, payload, status, attempts, nextAttemptAt, createdAt |
| FDD-DADOS-03 | `webhook_delivery` | id, webhookId, eventId, attempt, success, responseStatus, responseBody, durationMs, createdAt |
| FDD-DADOS-04 | `webhook_dead_letter` | id, webhookId, eventId, orderId, payload, reason, failedAt |

Índices na outbox: `status` e `createdAt`. Estados: `PENDING`, `PROCESSING`, `FAILED` (aguardando nova tentativa), `DELIVERED`.

**FDD-DADOS-05 (proposta): tipo da coluna `payload`.** Na outbox e na dead letter, guardar o JSON já serializado como texto (`String @db.MediumText` no Prisma), para assinar e enviar em todas as tentativas exatamente o que foi gravado. O tipo `JSON` do MySQL reorganiza o conteúdo (por exemplo, a ordem das chaves), e `@db.Text` comporta 65.535 bytes, um a menos que o limite de 64 KB. Base64 foi descartado: aumenta o tamanho em cerca de 33%, dificulta a depuração e não protege os dados.

### FDD-FLOW-01: criação do evento
1. `changeStatus` valida a transição, ajusta estoque, atualiza o pedido e grava o histórico.
2. Ainda na transação, chama `publishWebhookEvent(tx, order, fromStatus, toStatus)`.
3. A função busca os endpoints ativos do `order.customerId` inscritos em `toStatus`. Sem nenhum, não insere.
4. Renderiza o payload e valida o limite de 64 KB.
5. Insere uma linha por endpoint inscrito, cada uma com seu `event_id` **(proposta)**.
6. Qualquer erro propaga e reverte a transação.

A criação do pedido (`PENDING`) não passa por `changeStatus` e não gera evento. Por isso os valores aceitos em `events` são `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED` e `CANCELLED` **(proposta)**.

### FDD-FLOW-02: processamento pelo worker
1. Na subida, devolve a `PENDING` linhas presas em `PROCESSING` por uma parada anterior **(proposta)**.
2. A cada 2 s, busca um lote de `PENDING`, e de `FAILED` com `nextAttemptAt` vencido, por `createdAt` crescente.
3. Marca como `PROCESSING`.
4. Assina o corpo e envia `POST` com timeout de 10 s.
5. Registra a tentativa em `webhook_delivery`.
6. Resposta 2xx: `DELIVERED`. Qualquer outro resultado, inclusive redirecionamento **(proposta)**: fluxo de retry.

### FDD-FLOW-03: retry
| Falhas acumuladas | Próxima tentativa após |
| --- | --- |
| 1 | 1 minuto |
| 2 | 5 minutos |
| 3 | 30 minutos |
| 4 | 2 horas |
| 5 | 12 horas |
| 6 | não há: segue para a DLQ |

O `event_id` e o payload não mudam entre tentativas.

### FDD-FLOW-04: DLQ e replay
1. Na sexta falha, em uma transação, grava em `webhook_dead_letter` com o motivo e remove da outbox **(proposta)**.
2. `POST /api/v1/admin/webhooks/dead-letter/:id/replay` recoloca na outbox como `PENDING`, com `attempts = 0` e o mesmo `event_id` **(proposta)**.
3. O usuário que executou é registrado em log.

### Diagrama de estados
```
PENDING ─► PROCESSING ─► DELIVERED
   ▲            │
   │            ├─► FAILED ─► PROCESSING
   │            └─► dead letter
   └──────── replay ──┘
```

---

## 5. Contratos públicos

Base `/api/v1`, `Authorization: Bearer <JWT>`. Erros no formato existente: `{"error":{"code","message","details"}}`. Os caminhos fora do replay e do histórico são **(proposta)**.

### FDD-CONTRATO-01: criar webhook
`POST /api/v1/webhooks`. Status: `201`, `400`, `401`, `404`.

```json
{
  "customerId": "7b0f6a52-1d2e-4c7a-9a51-0f4f2f6d9a10",
  "url": "https://integracao.example.com/hooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```
Resposta `201` (única ocasião, além da rotação, em que a secret aparece):
```json
{
  "id": "b3c1e0d4-55a1-4f0e-8c2b-6a1f9d2e7c33",
  "customerId": "7b0f6a52-1d2e-4c7a-9a51-0f4f2f6d9a10",
  "url": "https://integracao.example.com/hooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<gerada pelo servidor>",
  "createdAt": "2026-12-31T12:00:00.000Z"
}
```

### FDD-CONTRATO-02: listar webhooks de um cliente
`GET /api/v1/webhooks?customerId=7b0f6a52-1d2e-4c7a-9a51-0f4f2f6d9a10&page=1&pageSize=20`. Status: `200`, `400`, `401`.

```json
{
  "data": [{
    "id": "b3c1e0d4-55a1-4f0e-8c2b-6a1f9d2e7c33",
    "url": "https://integracao.example.com/hooks/pedidos",
    "events": ["SHIPPED", "DELIVERED"],
    "active": true
  }],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

### FDD-CONTRATO-03: editar webhook
`PATCH /api/v1/webhooks/:id`. Status: `200`, `400`, `401`, `404`.

Requisição:
```json
{ "events": ["PAID", "SHIPPED"], "active": false }
```
Resposta `200`:
```json
{
  "id": "b3c1e0d4-55a1-4f0e-8c2b-6a1f9d2e7c33",
  "url": "https://integracao.example.com/hooks/pedidos",
  "events": ["PAID", "SHIPPED"],
  "active": false
}
```

### FDD-CONTRATO-04: remover webhook
`DELETE /api/v1/webhooks/:id`. Status: `204` sem corpo, `401`, `404`. Sem corpo de requisição. Eventos pendentes do endpoint deixam de ser enviados **(proposta)**.

### FDD-CONTRATO-05: rotacionar secret
`POST /api/v1/webhooks/:id/rotate-secret`. Status: `200`, `401`, `404`. Sem corpo de requisição.

```json
{ "secret": "<nova secret>", "previousSecretExpiresAt": "2027-01-01T12:00:00.000Z" }
```

### FDD-CONTRATO-06: histórico de entregas
`GET /api/v1/webhooks/:id/deliveries`. Retorna até as 100 mais recentes. Status: `200`, `401`, `404`.

```json
{
  "data": [{
    "eventId": "e2a9c7f1-0b34-4d8e-9f62-3c5d1a7b8e90",
    "attempt": 1,
    "success": false,
    "responseStatus": 503,
    "responseBody": "Service Unavailable",
    "durationMs": 412,
    "payload": { "event_type": "order.status_changed" },
    "createdAt": "2026-12-31T12:00:02.000Z"
  }]
}
```

### FDD-CONTRATO-07: replay de dead letter
`POST /api/v1/admin/webhooks/dead-letter/:id/replay`. Exige `ADMIN`. Sem corpo de requisição. Status: `202`, `401`, `403`, `404`.

```json
{ "eventId": "e2a9c7f1-0b34-4d8e-9f62-3c5d1a7b8e90", "status": "PENDING" }
```

### FDD-CONTRATO-08: requisição enviada ao cliente

| Header | Semântica |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento, para deduplicação |
| `X-Signature` | HMAC-SHA256 do corpo, em hexadecimal **(proposta de codificação)** |
| `X-Timestamp` | Momento do envio |
| `X-Webhook-Id` | Endpoint que originou o envio |

```json
{
  "event_id": "e2a9c7f1-0b34-4d8e-9f62-3c5d1a7b8e90",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-31T12:00:00.000Z",
  "order_id": "1f4c9b2a-7d60-4a3e-b5c8-9e2d0a6f4b17",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "7b0f6a52-1d2e-4c7a-9a51-0f4f2f6d9a10",
  "total_cents": 15990
}
```
Resposta esperada: qualquer `2xx` em até 10 s. O corpo é guardado só para o histórico.

Durante a rotação há duas secrets válidas. **Em aberto:** assinar com a nova, ou enviar as duas assinaturas.

---

## 6. Erros, exceções e fallback

| ID | Código | HTTP | Condição e tratamento |
| --- | --- | --- | --- |
| FDD-ERR-01 | `WEBHOOK_NOT_FOUND` | 404 | Endpoint inexistente |
| FDD-ERR-02 | `WEBHOOK_INVALID_URL` | 400 | URL que não é `https` |
| FDD-ERR-03 | `WEBHOOK_SECRET_REQUIRED` | 422 | Endpoint sem secret; não enviar |
| FDD-ERR-04 | `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Payload acima de 64 KB; reverte a transação **(proposta)** |
| FDD-ERR-05 | `WEBHOOK_INVALID_EVENT` | 400 | Status não elegível em `events` **(proposta)** |
| FDD-ERR-06 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay de item inexistente **(proposta)** |
| FDD-ERR-07 | `WEBHOOK_DELIVERY_TIMEOUT` | interno | Sem resposta em 10 s; retry **(proposta)** |
| FDD-ERR-08 | `WEBHOOK_DELIVERY_FAILED` | interno | Erro de rede ou resposta fora de 2xx; retry **(proposta)** |

As validações de formato do Zod continuam retornando `VALIDATION_ERROR`. Para devolver `WEBHOOK_INVALID_URL`, a checagem de `https` fica no service. A reunião citou o schema Zod ([09:23] Sofia); confirmar na revisão.

**Resiliência**
- FDD-RES-01: timeout de 10 s por envio.
- FDD-RES-02: até 5 retentativas com backoff 1m, 5m, 30m, 2h, 12h.
- FDD-RES-03: fallback é a dead letter com replay manual. Não há canal alternativo.
- FDD-RES-04: sem circuit breaker nesta fase **(proposta)**.
- FDD-RES-05: erro em um evento não interrompe o restante do lote **(proposta)**.

**Invariantes:** evento e mudança de status commitam juntos; o payload nunca é alterado após a inserção; a secret nunca aparece em logs.

---

## 7. Observabilidade
O projeto tem logs com Pino, mas nenhuma biblioteca de métricas ou tracing. Nomes abaixo são **(proposta)**.

**Métricas**
- FDD-OBS-01: `webhook_delivery_total{result}`.
- FDD-OBS-02: `webhook_delivery_duration_ms`.
- FDD-OBS-03: `webhook_outbox_pending` e idade do pendente mais antigo.
- FDD-OBS-04: `webhook_dead_letter_total`.

Na fase 1, emitidas como campos de log, sem dependência nova.

**Logs**
- FDD-OBS-05: JSON via `src/shared/logger/index.ts`, com `eventId`, `webhookId`, `orderId`, `attempt`, `responseStatus`, `durationMs`.
- FDD-OBS-06: replay registra `userId` e `requestId`.
- FDD-OBS-07: acrescentar `*.secret` e `*.previousSecret` à redação.

**Tracing**
- FDD-OBS-08: correlação por `eventId` do registro na outbox até a entrega. Spans `publish` e `deliver` ficam para quando houver instrumentação.

**Alertas**
- FDD-OBS-09: pendente mais antigo acima de 10 s por período contínuo; crescimento da dead letter.

---

## 8. Dependências e compatibilidade

| ID | Componente | Versão | Observações |
| --- | --- | --- | --- |
| FDD-DEP-01 | Node.js | 20 ou superior | `fetch` e `crypto` nativos |
| FDD-DEP-02 | Prisma | 5.22.0 | Migração com as quatro tabelas |
| FDD-DEP-03 | MySQL | o já usado | Sem infraestrutura nova |
| FDD-DEP-04 | Revisão de segurança | n/a | Mínimo de dois dias úteis antes do deploy |

**Compatibilidade:** as mudanças são aditivas. Nenhum contrato existente muda. `changeStatus` pode passar a falhar se a publicação falhar.

---

## Integração com o sistema existente

| ID | Arquivo | Integração |
| --- | --- | --- |
| FDD-INT-01 | `src/modules/orders/order.service.ts` | Em `changeStatus`, chamar `publishWebhookEvent(tx, ...)` após `orderStatusHistory.create`, dentro do `$transaction` |
| FDD-INT-02 | `src/modules/orders/order.status.ts` | Base dos status elegíveis; `canTransition` continua decidindo o que é válido |
| FDD-INT-03 | `src/shared/errors/http-errors.ts` | Classes `WEBHOOK_*` estendem `AppError` ou subclasses que aceitam código, como `BadRequestError` e `UnprocessableEntityError` |
| FDD-INT-04 | `src/middlewares/error.middleware.ts` | Já converte `AppError`; sem alteração |
| FDD-INT-05 | `src/middlewares/auth.middleware.ts` | `authenticate` no CRUD e `requireRole('ADMIN')` no replay |
| FDD-INT-06 | `src/middlewares/validate.middleware.ts` | Validação Zod de body, query e params |
| FDD-INT-07 | `src/routes/index.ts` | Registrar `/webhooks` e `/admin/webhooks` e ampliar o tipo `Controllers` |
| FDD-INT-08 | `src/app.ts` | Instanciar repository, service e controller em `buildControllers` |
| FDD-INT-09 | `src/config/database.ts` | O worker usa `createPrismaClient()` |
| FDD-INT-10 | `src/server.ts` | Modelo de bootstrap e encerramento para `src/worker.ts` (a criar) |
| FDD-INT-11 | `src/shared/logger/index.ts` | Reuso do logger e ampliação de `redactPaths` |
| FDD-INT-12 | `prisma/schema.prisma` | Novos modelos e relação com `Customer` |
| FDD-INT-13 | `package.json` | Script `worker` |

`NotFoundError` fixa o código `NOT_FOUND`, por isso `WEBHOOK_NOT_FOUND` precisa estender `AppError` diretamente.

Novos arquivos (a criar): `src/worker.ts` e, em `src/modules/webhooks/`, controller, service, repository, routes, schemas, publisher e processor.

---

## 9. Critérios de aceite técnicos
- FDD-AC-01: rollback de `changeStatus` não deixa linha na outbox, e falha na outbox reverte o status.
- FDD-AC-02: sem inscrito no status, nenhuma linha é criada.
- FDD-AC-03: com endpoint saudável, entrega em menos de 10 s.
- FDD-AC-04: a assinatura confere com HMAC-SHA256 calculado pelo receptor.
- FDD-AC-05: falhas seguem os cinco intervalos e terminam na dead letter.
- FDD-AC-06: replay por `OPERATOR` retorna 403; por `ADMIN`, recoloca e registra quem fez.
- FDD-AC-07: URL `http` é recusada.
- FDD-AC-08: após rotação, a secret antiga expira em 24 h.
- FDD-AC-09: os testes existentes em `tests/orders.test.ts` continuam passando.

---

## 10. Riscos e mitigação

### FDD-RISK-01: defeito na publicação bloqueia mudanças de status
- Probabilidade: baixa
- Impacto: alto
- Mitigação: função pequena, testes de integração da transação
- Plano de contingência: desativar os endpoints (`active = false`)

### FDD-RISK-02: endpoint lento atrasa os demais (worker único)
- Probabilidade: média
- Impacto: médio, pois a meta de 10 s pode ser perdida
- Mitigação: timeout de 10 s; monitorar idade da fila
- Plano de contingência: desativar o endpoint lento

### FDD-RISK-03: URL cadastrada apontar para a rede interna (SSRF)
- Probabilidade: baixa
- Impacto: alto
- Mitigação: avaliar bloqueio de IPs privados na revisão de segurança
- Plano de contingência: desativar o endpoint

### FDD-RISK-04: vazamento de secret
- Probabilidade: média
- Impacto: alto
- Mitigação: secret por endpoint, redação em logs, revisão de segurança
- Plano de contingência: rotação
