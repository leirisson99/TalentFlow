---
description: Cria ou atualiza a constitution do projeto TalentFlow
argument-hint: [princípios novos ou área a atualizar]
---
Leia CLAUDE.md e .specify/memory/constitution.md (se já existir).

Entrada do usuário: $ARGUMENTS

O projeto já tem princípios arquiteturais fixados em CLAUDE.md: DDD em
camadas (domain/application/infrastructure/http), TDD não-negociável,
Use Case pattern, Fastify, dados sintéticos apenas. Trate isso como base.

1. Se .specify/memory/constitution.md não existir, crie-o incorporando
   os princípios de CLAUDE.md como itens formais e numerados.
2. Incorpore a entrada do usuário ($ARGUMENTS) como princípios adicionais
   ou atualizações — nunca remova um princípio existente sem confirmação
   explícita.
3. Mantenha o documento curto, declarativo, sem ambiguidade. Cada
   princípio deve ser verificável (dá para dizer sim/não se uma
   implementação o viola).
4. Não modifique specs, plans ou tasks já existentes nesta etapa.
5. Ao final, mostre um resumo do que mudou (adicionado/atualizado/removido).