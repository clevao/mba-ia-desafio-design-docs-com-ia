# ADR-002: Worker em processo separado, com polling de 2 segundos

## Status
Aceito

## Contexto
Os eventos da outbox ([ADR-001](ADR-001-outbox-no-mysql.md)) precisam ser lidos e enviados com atraso abaixo de 10 segundos ([09:02] Marcos).

## Decisão
- Novo ponto de entrada `src/worker.ts` (a criar), ao lado de `src/server.ts`, com script `npm run worker` ([09:11] Larissa).
- Processo separado da API, para que reiniciar a API não derrube o worker ([09:11] Diego).
- Polling a cada 2 segundos, buscando os eventos pendentes mais antigos ([09:09] Diego, [09:10] Larissa).
- Mesmo banco e mesma `DATABASE_URL`, com instância própria de `PrismaClient` ([09:30] Bruno), que pode ser criada com `createPrismaClient()` de `src/config/database.ts`.
- Uma única instância do worker.

## Alternativas Consideradas
- **Trigger no banco para avisar o worker.** Descartada: o MySQL não tem equivalente ao `LISTEN/NOTIFY` do Postgres e um trigger não notifica processo externo ([09:09] Diego).
- **Worker dentro do processo da API.** Descartada: o ciclo de vida dos dois ficaria acoplado ([09:11] Diego).

## Consequências
**Positivas**
- Simples de operar e suficiente para a meta de 10 segundos.
- Falhas de envio não afetam a API.

**Negativas**
- Há consultas ao banco mesmo sem eventos, e cada evento pode esperar até 2 segundos antes de ser lido ([09:10] Larissa).
- Passa a existir mais um processo para implantar e monitorar.
- `src/config/env.ts` exige `JWT_SECRET`; se o worker o reutilizar, precisará dessa variável mesmo sem usar JWT.
- Uma única instância é ponto único de parada e limita a vazão.

### Limitação conhecida: ordenação
Não há garantia de ordem global ([09:13] Larissa). Por pedido, a ordem de `created_at` vale enquanto há um só worker ([09:12] Diego) **e nenhum envio falha**.

Observação desta análise, não discutida na reunião: com o backoff do [ADR-003](ADR-003-retry-com-backoff-e-dlq.md), um evento aguardando nova tentativa pode ser ultrapassado por um evento posterior do mesmo pedido. Resolver isso exigiria bloquear os eventos seguintes do pedido. **Ponto em aberto para revisão.**

**Trade-off:** simplicidade operacional em troca de escalabilidade horizontal. Escalar exigirá particionar por `order_id` ou usar lock ([09:13] Diego).
