# ADR-007: Reuso dos padrões existentes do projeto

## Status
Aceito

## Contexto
A aplicação já tem convenções de módulo, erros, validação, autorização e log. A reunião decidiu reaproveitá-las ao máximo ([09:30] Larissa).

## Decisão
- Módulo em `src/modules/webhooks` (a criar), com controller, service, repository, routes e schemas, como `src/modules/orders` ([09:27] Bruno).
- Lógica de processamento dentro do módulo, chamada por `src/worker.ts` (a criar) ([09:28] Bruno).
- Erros como subclasses de `AppError` (`src/shared/errors/app-error.ts`), com códigos `WEBHOOK_*` ([09:28] Bruno, [09:29] Larissa).
- Tratamento pelo `src/middlewares/error.middleware.ts` e logs com o Pino de `src/shared/logger/index.ts` ([09:29] Bruno).
- Replay protegido por `requireRole('ADMIN')` de `src/middlewares/auth.middleware.ts` ([09:36] Larissa).
- Publicação por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, chamada por `OrderService.changeStatus` com o `tx` da transação ([09:41] Bruno e Diego).

## Alternativas Consideradas
- **Injetar um repository de webhooks no `OrderService`.** Preterida: a função que recebe `tx` acopla menos ([09:41] Diego).
- **Serviço separado com stack própria.** Alternativa plausível, não debatida: isolaria falhas, mas duplicaria infraestrutura e convenções e perderia a transação única.

## Consequências
**Positivas**
- Curva de aprendizado baixa e respostas de erro no mesmo formato da API.

**Negativas**
- O módulo de pedidos passa a depender do módulo de webhooks.
- Erros de validação Zod saem como `VALIDATION_ERROR` (`src/middlewares/validate.middleware.ts`), não como `WEBHOOK_*`. Onde um código específico for exigido, a checagem terá de ficar no service.
- O projeto não tem biblioteca de métricas nem de tracing em `package.json`; a observabilidade começa apoiada em logs.

**Trade-off:** consistência e velocidade em troca de acoplamento ao monólito.
