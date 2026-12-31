# ADR-001: Padrão Outbox no MySQL existente

## Status
Aceito

## Contexto
Clientes B2B querem ser notificados quando o status dos pedidos muda, com atraso abaixo de 10 segundos ([09:00] e [09:02] Marcos).

A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de uma transação que atualiza `orders`, insere em `order_status_history` e, conforme a transição, debita ou repõe estoque. Uma chamada HTTP dentro dessa transação deixaria um cliente lento travar mudanças de status, e um cliente fora do ar não pode causar rollback ([09:04] Bruno).

## Decisão
Gravar o evento em uma tabela `webhook_outbox` dentro da mesma transação SQL que muda o status. Um worker separado lê a tabela e faz o envio ([09:06] Diego, [09:08] Larissa).

- Se a inserção na outbox falhar, a mudança de status sofre rollback ([09:40] Bruno).
- A tabela tem índices por status e por `created_at`; o worker lê os pendentes em lotes pequenos ([09:08] Diego).
- O identificador é UUID, como no restante do projeto ([09:51] Larissa).

## Alternativas Consideradas
- **Envio HTTP síncrono no service de pedidos.** Descartado: acopla a transação à disponibilidade do cliente ([09:04] Bruno, [09:06] Diego).
- **Redis Streams ou fila equivalente.** Descartado: exige infraestrutura nova, desproporcional para um time pequeno ([09:07] Larissa e Diego).

## Consequências
**Positivas**
- Status commitado implica evento registrado; rollback remove o evento ([09:06] Diego).
- Nenhuma infraestrutura nova.

**Negativas**
- A transação de `changeStatus` ganha mais escritas, e um defeito no módulo de webhooks pode impedir mudanças de status.
- A tabela cresce. O arquivamento das linhas entregues (cerca de 30 dias) ficou fora do escopo ([09:08] Diego).

**Trade-off:** troca-se latência imediata e isolamento total do fluxo de pedidos por consistência sem infraestrutura adicional.
