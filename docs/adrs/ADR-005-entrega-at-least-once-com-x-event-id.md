# ADR-005: Entrega at-least-once com deduplicação por X-Event-Id

## Status
Aceito

## Contexto
Com outbox e retentativas, o mesmo evento pode chegar mais de uma vez, por exemplo quando o cliente processa a requisição mas a resposta não chega até nós ([09:24] Diego).

## Decisão
Garantir entrega at-least-once. Cada evento recebe um UUID ao entrar na outbox, enviado no header `X-Event-Id`; o cliente deduplica por ele ([09:25] Diego, [09:26] Larissa). O comportamento será destacado no portal do desenvolvedor ([09:26] Marcos).

## Alternativas Consideradas
- **Exactly-once.** Descartada: exige coordenação dos dois lados, com complexidade muito maior ([09:25] Diego).

## Consequências
**Positivas**
- Implementação simples e alinhada ao que Stripe e GitHub fazem, segundo a reunião ([09:25] Diego).

**Negativas**
- A responsabilidade de deduplicar fica com o cliente ([09:25] Sofia).
- Um cliente que ignore o header pode processar o mesmo evento duas vezes.

**Trade-off:** simplicidade e confiabilidade do nosso lado em troca de exigência de idempotência do lado do cliente.

**Nota para implementação (proposta, não discutida):** o replay da DLQ deve preservar o `event_id` original, para que a deduplicação continue funcionando.
