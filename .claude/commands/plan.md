---
description: Gera o plano técnico a partir da spec aprovada (api ou web)
argument-hint: api/NNN ou web/NNN, ex: api/001
---
Leia .specify/memory/constitution.md, CLAUDE.md e
.specify/specs/$ARGUMENTS/spec.md.

A primeira parte de $ARGUMENTS (antes da barra) é o escopo: "api" ou
"web".

1. Gere .specify/specs/$ARGUMENTS/plan.md. Se o escopo for "api",
   use .claude/templates/plan-template.md como estrutura. Se for
   "web", use .claude/templates/plan-template-frontend.md.
2. Se o escopo for "api": siga a arquitetura DDD/Use Case fixada em
   CLAUDE.md — todo requisito vira um Use Case explícito na camada
   application, entidades e regras puras na camada domain, rotas
   Fastify finas na camada http. Toda rota tem um schema Zod de entrada
   definido antes do use case ser chamado, com o tipo do use case
   inferido do schema. Código vive em backend/src/.
3. Se o escopo for "web": siga as convenções do App Router fixadas
   em CLAUDE.md — Server Components por padrão, fetch direto para os
   endpoints do backend, Client Component só quando há interatividade
   real. Se existir um plan.md correspondente em .specify/specs/api/,
   referencie os contratos HTTP já definidos lá em vez de reinventá-los.
   Código vive em frontend/.
4. Defina a estratégia de testes apropriada ao escopo: unitário/
   integração na api; teste de componente/e2e na web.
5. Valide toda decisão técnica contra a constitution. Se algo da spec
   contradizer um princípio, pare e sinalize antes de continuar.