# PRD: Order Management System, Webhooks de Notificação de Pedidos

Versão: v1
Data: 2026-12-31
Responsável: Cleverson Melo

---

## Resumo e contexto da feature
O OMS passará a notificar sistemas de clientes B2B quando o status de um pedido mudar, por webhooks de saída. A feature entra no sistema existente.

---

## Problema e motivação
- PRD-PROB-01: clientes consultam `GET /orders` repetidamente, o que torna a integração lenta e cara. Prioridade alta.
- PRD-PROB-02: a Atlas Comercial pode migrar para um concorrente se não houver entrega até o fim do trimestre. Prioridade alta.

---

## Público-alvo e cenários de uso
- PRD-PUB-01: clientes B2B, inicialmente Atlas Comercial, MaxDistribuição e Nova Cargo.
- PRD-PUB-02: usuários do sistema que representam o cliente e configuram os webhooks.
- PRD-PUB-03: administradores que reprocessam entregas falhas.

**Cenários**
- PRD-CEN-01: o cliente recebe aviso quando o pedido vira `SHIPPED` ou `DELIVERED`.
- PRD-CEN-02: após indisponibilidade, o cliente continua recebendo os eventos pelas retentativas.
- PRD-CEN-03: o cliente investiga uma falha pelo histórico de entregas.

---

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| PRD-OBJ-01 | Notificar em "tempo real" | Tempo entre a mudança de status e o envio, com endpoint saudável | Menos de 10 segundos |
| PRD-OBJ-02 | Atender os clientes que pediram | Clientes solicitantes com acesso à feature | 3 de 3 |
| PRD-OBJ-03 | Cumprir o prazo | Duração do projeto | 3 sprints, com revisão de segurança |

---

## Escopo

**Incluso**
- Os requisitos funcionais abaixo.

**Fora de escopo**
- PRD-OUT-01: aviso por e-mail quando o webhook falha (próxima fase).
- PRD-OUT-02: dashboard visual (projeto separado do frontend).
- PRD-OUT-03: rate limiting de envio (observar).
- PRD-OUT-04: receber webhooks dos clientes.
- PRD-OUT-05: ordenação global de eventos.
- PRD-OUT-06: arquivamento de eventos entregues.

---

## Requisitos funcionais

### PRD-FR-01 Cadastrar webhook com URL, cliente e status de interesse
**Fluxo principal:** Informa dados; recebe a secret gerada.

**Alternativas, exceções e erros:** URL sem `https` é recusada.

**Prioridade:** alta

### PRD-FR-02 Editar webhook
**Fluxo principal:** Altera URL, filtro ou estado.

**Alternativas, exceções e erros:** Webhook inexistente.

**Prioridade:** média

### PRD-FR-03 Remover webhook
**Fluxo principal:** Solicita remoção.

**Alternativas, exceções e erros:** Webhook inexistente.

**Prioridade:** média

### PRD-FR-04 Listar webhooks de um cliente
**Fluxo principal:** Informa o cliente.

**Alternativas, exceções e erros:** Lista vazia.

**Prioridade:** média

### PRD-FR-05 Filtrar eventos por status
**Fluxo principal:** Só gera evento para status escolhidos.

**Alternativas, exceções e erros:** Sem inscrito, nada é gerado.

**Prioridade:** alta

### PRD-FR-06 Notificar mudança de status
**Fluxo principal:** Status muda; cliente recebe o evento.

**Alternativas, exceções e erros:** Falha segue para retentativa.

**Prioridade:** alta

### PRD-FR-07 Tentar novamente após falha
**Fluxo principal:** Reenvia com intervalos crescentes.

**Alternativas, exceções e erros:** Esgotadas, vai para a fila de falhas.

**Prioridade:** alta

### PRD-FR-08 Reprocessar falha definitiva
**Fluxo principal:** `ADMIN` solicita o replay; ação auditada.

**Alternativas, exceções e erros:** Outro papel é recusado.

**Prioridade:** média

### PRD-FR-09 Rotacionar secret
**Fluxo principal:** Pede nova secret; a antiga vale 24 h.

**Alternativas, exceções e erros:** Webhook inexistente.

**Prioridade:** alta

### PRD-FR-10 Consultar histórico de entregas
**Fluxo principal:** Vê até 100 entregas com resultado, payload, resposta e tempo.

**Alternativas, exceções e erros:** Webhook inexistente.

**Prioridade:** média

### PRD-FR-11 Permitir validar origem e integridade
**Fluxo principal:** Cliente confere a assinatura.

**Alternativas, exceções e erros:** Assinatura divergente é rejeitada por ele.

**Prioridade:** alta

### PRD-FR-12 Permitir identificar duplicatas
**Fluxo principal:** Cliente compara o identificador do evento.

**Alternativas, exceções e erros:** Evento repetido é ignorado por ele.

**Prioridade:** alta

---

## Requisitos não funcionais
- PRD-NFR-01 (performance): entrega em menos de 10 segundos; leitura da fila a cada 2 segundos.
- PRD-NFR-02 (performance): timeout de 10 segundos por envio.
- PRD-NFR-03 (confiabilidade): evento registrado atomicamente com a mudança de status.
- PRD-NFR-04 (confiabilidade): entrega at-least-once.
- PRD-NFR-05 (segurança): somente `https`, HMAC-SHA256, secret por endpoint.
- PRD-NFR-06 (limite): payload de até 64 KB.
- PRD-NFR-07 (autorização): CRUD para usuários autenticados; replay só `ADMIN`.
- PRD-NFR-08 (observabilidade): logs estruturados com Pino.
- PRD-NFR-09 (disponibilidade): meta não discutida na reunião; a definir. O worker roda separado da API.

---

## Arquitetura e abordagem
Módulo novo dentro do monólito, com comunicação assíncrona: o pedido registra o evento em uma outbox no MySQL e um worker separado o envia por HTTPS. Componentes: API, banco, worker e endpoint do cliente. A proposta está no [RFC](RFC.md) e o detalhamento no [FDD](FDD.md).

---

## Decisões e trade-offs principais

| Decisão | Justificativa | Trade-off | ADR |
| --- | --- | --- | --- |
| Outbox no MySQL | Consistência sem infraestrutura nova | Transação maior | [001](adrs/ADR-001-outbox-no-mysql.md) |
| Worker em polling | Simplicidade | Até 2 s de espera; um só worker | [002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| Retry e dead letter | Tolera indisponibilidade | Falha definitiva demora | [003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| HMAC por endpoint | Isola vazamentos | Guardar segredos | [004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| At-least-once | Simplicidade | Cliente deduplica | [005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Retrato na inserção | Fidelidade ao momento | Dados duplicados | [006](adrs/ADR-006-snapshot-e-filtro-na-insercao-da-outbox.md) |
| Reuso de padrões | Velocidade | Acoplamento | [007](adrs/ADR-007-reuso-dos-padroes-do-projeto.md) |

---

## Dependências
- PRD-DEP-01 (técnica): alteração no módulo de pedidos.
- PRD-DEP-02 (organizacional): revisão de segurança, ao menos dois dias úteis antes do deploy.
- PRD-DEP-03 (organizacional): documentação no portal do desenvolvedor, incluindo deduplicação.
- PRD-DEP-04 (externa): cada cliente expor um endpoint `https` e validar a assinatura.

---

## Riscos e mitigação
Probabilidade e impacto são avaliação desta análise; a reunião não os classificou.

| ID | Risco | Probabilidade | Impacto | Mitigação | Contingência |
| --- | --- | --- | --- | --- | --- |
| PRD-RISK-01 | Atraso e perda da Atlas | Média | Alto | Três sprints com revisão incluída; confirmar data | Renegociar com o cliente |
| PRD-RISK-02 | Cliente indisponível por mais que a janela de retentativas | Baixa | Médio | Dead letter e histórico | Replay manual |
| PRD-RISK-03 | Cliente processar evento duplicado | Média | Médio | Documentar `X-Event-Id` | Apoiar correção no cliente |
| PRD-RISK-04 | Rajada sobrecarregar o cliente | Baixa | Médio | Observar volume | Implementar rate limiting |
| PRD-RISK-05 | Usuário configurar webhook de outro cliente | Média | Alto | Avaliar restrição na revisão de segurança | Exigir `ADMIN` |

---

## Critérios de aceitação
- PRD-AC-01: cliente cadastra um webhook e recebe a secret.
- PRD-AC-02: mudança para um status escolhido gera notificação em menos de 10 segundos.
- PRD-AC-03: status não escolhido não gera notificação.
- PRD-AC-04: falhas são retentadas e, esgotadas, podem ser reprocessadas por `ADMIN`.
- PRD-AC-05: o cliente consulta o histórico de entregas.
- PRD-AC-06: a revisão de segurança foi concluída antes do deploy.

---

## Estratégia de testes e validação
- PRD-TEST-01: testes unitários de assinatura, backoff e filtro.
- PRD-TEST-02: testes de integração da atomicidade entre status e outbox.
- PRD-TEST-03: testes ponta a ponta com um receptor de teste, cobrindo falhas e timeout.
- PRD-TEST-04: revisão de segurança de HMAC e geração de secret.
- PRD-TEST-05: validação com um cliente solicitante antes da liberação geral (proposta).
