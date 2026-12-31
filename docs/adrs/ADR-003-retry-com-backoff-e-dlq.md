# ADR-003: Retry com backoff exponencial e dead letter em tabela separada

## Status
Aceito

## Contexto
O endpoint do cliente pode ficar indisponível, inclusive por horas em manutenção planejada ([09:16] Diego).

## Decisão
- Falha de envio inclui não responder em 10 segundos ([09:42] Diego).
- Até 5 novas tentativas, após 1 min, 5 min, 30 min, 2 h e 12 h ([09:17] Diego e Larissa).
- Esgotadas as tentativas, o evento vai para a tabela `webhook_dead_letter`, com payload, motivo da falha e timestamp ([09:18] Diego).
- Reprocessamento manual por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego), restrito a `ADMIN` e com registro de quem executou ([09:36] Sofia).

### Interpretação adotada
A reunião fala em "5 tentativas" ([09:17] Larissa) e em cinco intervalos, com quase 15 horas "entre primeira falha e última tentativa" ([09:17] Diego). Este ADR adota **1 envio inicial mais 5 retentativas (até 6 chamadas)**, única leitura que usa os cinco intervalos (soma de 14 h 36 min). **Confirmar na revisão.**

## Alternativas Consideradas
- **Retry indefinido com backoff.** Descartado: eventos ficariam pendurados para sempre se o cliente sumisse ([09:15] Diego).
- **3 tentativas.** Descartado: não cobre uma indisponibilidade de duas horas ([09:16] Diego).
- **Marcar como `failed` na própria outbox.** Preterido: a tabela separada deixa a leitura da outbox limpa e preserva evidência para debug ([09:18] Diego).

## Consequências
**Positivas**
- Tolera indisponibilidades longas sem intervenção.
- Falhas permanentes ficam visíveis e reprocessáveis.

**Negativas**
- Um evento pode levar quase 15 horas para ser declarado morto.
- Retentativas podem quebrar a ordem por pedido ([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).
- O reprocessamento é manual, e não há aviso ao cliente nesta fase ([09:37] Larissa).

**Trade-off:** janela de recuperação ampla em troca de detecção lenta de falha permanente.
