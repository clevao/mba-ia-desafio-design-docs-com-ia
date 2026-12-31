# Design Docs: Sistema de Webhooks de Notificação de Pedidos

## Sobre o desafio
Transformar a transcrição de uma reunião técnica ([TRANSCRICAO.md](TRANSCRICAO.md)) e o código de um Order Management System em um pacote de design docs para uma feature ainda não implementada: notificar clientes B2B, por webhooks, quando o status de um pedido muda.

A regra central é a rastreabilidade: cada requisito, decisão ou restrição precisa ter origem na reunião ou no código. A entrega é só documental. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Ferramentas de IA utilizadas
- **Claude Code (Claude Sonnet 5.6):** leitura do código e da transcrição, redação dos documentos e scripts de conferência.
- **Prompts e exemplos do curso (PRD e FDD):** usados como esqueleto. Não vi modelo de RFC nem de ADR no material, então os ADRs seguem MADR.

## Workflow adotado
1. A IA leu o enunciado, a transcrição e a estrutura do repositório, e apontou ambiguidades.
2. Busquei o material do curso no Notion.
3. A IA leu o código: service e máquina de estados de pedidos, erros, middlewares, logger, rotas e schema.
4. Ordem de produção: ADRs, RFC, FDD, PRD, Tracker e README.
5. Conferência por script: IDs sem linha no Tracker, citações com timestamp e nome, caminhos de arquivo e links.

## Prompts customizados
Os pedidos que escrevi foram curtos. O direcionamento veio do enunciado e dos modelos do curso.

```
preciso da sua ajuda pra completar esse desafio. Leia o README e me dia o que você consegue fazer
```

```
instalei o plugin. Aqui deve estar o padrão: https://devfullcycle.notion.site/Design-e-Arquitetura-2a01423c038880068dbff012c80c4aa2
```

Os prompts do curso conduzem uma entrevista, uma pergunta por vez. Aqui a entrevista não foi feita: a transcrição e o código fizeram o papel das respostas, e o que não tinha origem foi marcado como proposta.

## Iterações e ajustes
1. **Reunião contra código:** "5 tentativas" não bate com cinco intervalos; o backoff pode quebrar a ordem que a reunião supôs garantida; `User` não tem relação com `Customer`; o Zod responde `VALIDATION_ERROR` e não `WEBHOOK_INVALID_URL`. Os pontos viraram interpretações explícitas ou questões em aberto.
2. **Correção no FDD:** um texto confuso sobre `NotFoundError` foi reescrito. Essa classe fixa o código `NOT_FOUND`.
3. **Correção no PRD:** a primeira versão omitiu a seção de arquitetura e resumiu os requisitos em uma tabela, fora do modelo do curso.

4. **Suspensão de notificações (revisão minha):** perguntei se valeria permitir a pausa durante manutenções do cliente. A IA avaliou o desenho e recomendou não tratar como requisito, por não ter sido discutido na reunião. Entrou como questão em aberto (RFC-OPEN-10), candidata à fase 2. O prompt:

```
pensando nos cenários de manutenção dos clientes, valeria a pena ter uma opção para suspender a notificação por um período? Como funcionaria: ao habilitar essa opção, as mensagens seriam enfileiradas na tabela, mas não seriam consumidas. Quando reativar a notificação, o worker voltaria a consumir essas mensagens. O que acha?
```

5. **Armazenamento do snapshot (revisão minha):** perguntei se valeria guardar o payload em Base64. A IA recomendou não, pelo aumento de tamanho, pela dificuldade de depuração e por não proteger os dados. A discussão mostrou que o FDD não definia o tipo da coluna, e foi registrada a proposta FDD-DADOS-05: texto em `MediumText`. O prompt:

```
sobre o snapshot, valeria a pena armazenar em base64?
```

Foram uma geração principal por documento, as correções acima e essas duas rodadas de revisão.

## Como navegar a entrega
Ordem sugerida:
1. [PRD](docs/PRD.md): por que e o quê.
2. [RFC](docs/RFC.md): proposta, alternativas e questões em aberto.
3. [ADRs](docs/adrs/): cada decisão isolada.
4. [FDD](docs/FDD.md): como implementar.
5. [Tracker](docs/TRACKER.md): origem de cada item.
