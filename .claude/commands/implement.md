---
description: Implementa uma task específica (api ou web)
argument-hint: api/NNN/TXX ou web/NNN/TXX, ex: api/001/T03
---
Localize a task $ARGUMENTS em .specify/specs/[escopo]/[NNN]/tasks.md e
leia também o plan.md correspondente e CLAUDE.md.

1. Antes de escrever código de produção, escreva o teste que valida a
   task (unitário para domain/application no backend, teste de
   componente/e2e no frontend) e confirme que ele falha (red).
2. Implemente o mínimo necessário para o teste passar (green).
3. Refatore se necessário, mantendo os testes passando (refactor).
4. Se o escopo for "api": nunca importe Fastify ou driver de banco
   dentro de domain/; nunca coloque regra de negócio em um controller.
   Toda rota nova valida a entrada com um schema Zod antes de chamar o
   use case — se a task não tiver isso explícito no plan.md, sinalize
   antes de implementar sem validação.
5. Não avance para a próxima task sem confirmação minha.
6. Marque a task como concluída em tasks.md ao final, junto com o
   arquivo de teste correspondente.
7. Se a implementação exigir contradizer o plan.md ou a constitution,
   pare e sinalize em vez de decidir sozinho.