# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint

## Status
Aceito

## Contexto
Dados de pedidos saem para fora da nossa infraestrutura. O cliente precisa confirmar a origem e a integridade da requisição ([09:19] Sofia).

## Decisão
- Assinar o corpo da requisição com HMAC-SHA256 e enviar no header `X-Signature` ([09:20] Sofia, [09:22] Sofia).
- Uma secret por endpoint de webhook, gerada por nós e devolvida na criação ([09:21] Sofia, [09:31] Marcos).
- Rotação pela API, com a secret anterior válida por 24 horas em paralelo ([09:21] Sofia).
- URLs somente `https` ([09:23] Sofia).

## Alternativas Consideradas
- **Secret global da plataforma.** Descartada: o vazamento de uma comprometeria todos os clientes ([09:21] Sofia). Já houve cliente que vazou secret em log ([09:22] Diego).
- **Apenas TLS, sem assinatura.** Alternativa plausível, não debatida: protege o transporte, mas não prova ao cliente que o remetente somos nós.

## Consequências
**Positivas**
- Padrão de mercado, com bibliotecas disponíveis ([09:20] Sofia).
- Vazamento fica restrito a um endpoint e é corrigível por rotação.

**Negativas**
- A secret precisa ser recuperável para assinar, portanto não pode ser guardada como hash (ao contrário de `User.passwordHash` em `prisma/schema.prisma`). A proteção em repouso **não foi discutida** e precisa entrar na revisão de segurança ([09:46] Sofia).
- A lista `redactPaths` de `src/shared/logger/index.ts` não cobre campos de secret e precisa ser ampliada.
- Durante a rotação há duas secrets ativas. O formato do envio nesse período (uma ou duas assinaturas) **não foi definido**.

**Trade-off:** o cliente ganha verificação simples, e nós assumimos a guarda de segredos reversíveis.
