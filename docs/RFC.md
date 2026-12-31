# RFC: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Autor | Cleverson Melo |
| Status | Em revisão |
| Data | 2026-12-31 |
| Revisores | Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Segurança) |

## TL;DR
Propomos notificar clientes B2B sobre mudanças de status de pedidos por webhooks de saída. O evento é gravado em uma outbox no MySQL, na mesma transação da mudança de status, e enviado por um worker separado em polling de 2 segundos. A entrega é at-least-once, assinada com HMAC-SHA256, com retentativas e dead letter. Não há infraestrutura nova.

## Contexto e problema
Atlas Comercial, MaxDistribuição e Nova Cargo pediram notificação quando o status dos pedidos muda. Hoje consultam `GET /orders` repetidamente, o que torna a integração lenta e cara, e a Atlas sinalizou que pode migrar para um concorrente se não houver entrega até o fim do trimestre ([09:00] Marcos). Para eles, menos de 10 segundos é "tempo real" ([09:02] Marcos). O fluxo é apenas de saída ([09:02] Marcos).

A aplicação não tem eventos, filas ou webhooks. A mudança de status é transacional (`src/modules/orders/order.service.ts`) e não pode depender da disponibilidade de um terceiro ([09:04] Bruno).

## Proposta técnica

```
PATCH /api/v1/orders/:id/status
  └─ transação: orders + order_status_history + estoque + webhook_outbox
                                                              │
                              worker (processo próprio, 2 s) ─┘
                                 ├─ POST https assinado ──► endpoint do cliente
                                 ├─ falhou: backoff
                                 └─ esgotou: webhook_dead_letter ◄─ replay (ADMIN)
```

- **Captura:** outbox transacional, com payload renderizado e filtrado na inserção.
- **Entrega:** worker único, timeout de 10 s, at-least-once com `X-Event-Id`.
- **Resiliência:** backoff 1m, 5m, 30m, 2h, 12h e dead letter.
- **Segurança:** HTTPS, HMAC-SHA256, secret por endpoint com rotação e 24 h de convivência.
- **API:** cadastro, edição, remoção, listagem, rotação de secret, histórico de entregas e replay administrativo.
- **Código:** módulo `src/modules/webhooks` (a criar), seguindo os padrões existentes.

O detalhamento está no [FDD](FDD.md).

## Alternativas consideradas

| ID | Alternativa | Trade-off que levou ao descarte |
| --- | --- | --- |
| RFC-ALT-01 | Envio síncrono dentro de `changeStatus` | Latência mínima, mas cliente lento trava pedidos e cliente fora do ar forçaria rollback ([09:04] Bruno) |
| RFC-ALT-02 | Redis Streams ou fila dedicada | Desacopla melhor, mas exige subir e operar infraestrutura nova em um time pequeno ([09:07] Diego) |
| RFC-ALT-03 | Trigger no banco para acordar o worker | Seria mais reativo, mas o MySQL não notifica processo externo sem improviso ([09:09] Diego) |
| RFC-ALT-04 | Exactly-once | Tiraria a deduplicação do cliente, ao custo de coordenação dos dois lados ([09:25] Diego) |

## Questões em aberto

| ID | Questão | Origem |
| --- | --- | --- |
| RFC-OPEN-01 | Rate limiting de saída: observar e decidir depois | [09:39] Diego |
| RFC-OPEN-02 | Escalar para vários workers (partição por `order_id` ou lock) | [09:13] Diego |
| RFC-OPEN-03 | Aviso por e-mail ao cliente quando o webhook falha: adiado | [09:37] Larissa |
| RFC-OPEN-04 | Endurecer a autorização do CRUD de configuração | [09:37] Sofia |

Surgiram nesta análise e precisam de decisão na revisão:

| ID | Questão | Proposta provisória |
| --- | --- | --- |
| RFC-OPEN-05 | "5 tentativas" inclui o envio inicial? | Não: 1 envio e 5 retentativas |
| RFC-OPEN-06 | Retentativa pode inverter a ordem de eventos do mesmo pedido, mesmo com um worker | Documentar como limitação; o payload leva `timestamp` |
| RFC-OPEN-07 | Como proteger a secret em repouso | Definir na revisão de segurança |
| RFC-OPEN-08 | `User` não se relaciona com `Customer` no schema | Aceitar na fase 1 e registrar o risco |
| RFC-OPEN-09 | A assinatura cobre só o corpo, então `X-Timestamp` pode ser alterado sem detecção | Manter o decidido; o cliente deduplica por `event_id` |
| RFC-OPEN-10 | Permitir que o cliente suspenda as notificações por um período (ex.: manutenção), mantendo os eventos na outbox sem consumi-los até a reativação. Sugestão posterior à reunião, motivada por [09:16] Diego | Candidata à fase 2. A definir: prazo máximo com reativação automática, campo próprio (sem reaproveitar `active`) e ritmo de envio na volta |

## Impacto e riscos
- **Módulo de pedidos:** `changeStatus` ganha consulta e escrita dentro da transação. Uma falha na outbox reverte a mudança de status ([09:40] Bruno).
- **Operação:** um processo novo para implantar e monitorar.
- **Prazo:** três sprints, incluindo a revisão de segurança ([09:46] Larissa), que precisa de ao menos dois dias úteis ([09:46] Sofia). A Atlas espera a entrega para o fim de novembro ([09:45] Marcos).

| ID | Risco | Mitigação |
| --- | --- | --- |
| RFC-RISK-01 | Usuário autenticado gerenciar webhooks de outro cliente (`src/middlewares/auth.middleware.ts` não tem vínculo com customer) | Revisão de segurança; avaliar exigir `ADMIN` |
| RFC-RISK-02 | Worker parado acumula eventos sem afetar a API | Alerta sobre a idade do evento pendente mais antigo |
| RFC-RISK-03 | Rajada de eventos sobrecarregar o cliente | Observar antes de limitar ([09:39] Diego) |

## Decisões relacionadas
- [ADR-001: Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker separado com polling](adrs/ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003: Retry, backoff e DLQ](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: HMAC-SHA256 por endpoint](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: At-least-once com X-Event-Id](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Snapshot e filtro na inserção](adrs/ADR-006-snapshot-e-filtro-na-insercao-da-outbox.md)
- [ADR-007: Reuso dos padrões](adrs/ADR-007-reuso-dos-padroes-do-projeto.md)
