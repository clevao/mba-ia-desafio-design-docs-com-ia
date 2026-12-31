# ADR-006: Payload renderizado e filtrado no momento da inserção na outbox

## Status
Aceito

## Contexto
É preciso definir quando o conteúdo do evento é montado e quando se aplica o filtro de status escolhido por cada endpoint ([09:33] Marcos, [09:51] Bruno).

## Decisão
- Guardar na outbox o payload já renderizado, retrato do pedido no momento da mudança ([09:52] Larissa, Diego e Bruno).
- Inserir somente se algum webhook do customer quiser aquele status ([09:34] Bruno e Diego).
- Payload enxuto, sem itens do pedido ([09:43] Diego), limitado a 64 KB ([09:24] Larissa).

## Alternativas Consideradas
- **Guardar só `order_id` e renderizar no envio.** Descartada: alterações posteriores fariam o evento refletir um estado diferente ([09:52] Larissa).
- **Filtrar no envio.** Descartada: gravaria linhas que ninguém vai consumir ([09:34] Bruno).

## Consequências
**Positivas**
- Evento fiel ao momento da transição e outbox menor.

**Negativas**
- Um webhook cadastrado ou alterado depois não recebe eventos passados.
- A inserção precisa consultar as configurações dentro da transação de `changeStatus`.
- Dados duplicados na outbox.

**Trade-off:** fidelidade histórica e economia de linhas em troca de mais trabalho dentro da transação.
