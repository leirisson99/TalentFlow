---
description: Quebra o plano em tarefas atômicas seguindo TDD e as camadas DDD
argument-hint: api/NNN ou web/NNN, ex: api/001
---
Leia .specify/specs/$ARGUMENTS/plan.md.

1. Gere .specify/specs/$ARGUMENTS/tasks.md usando
   .claude/templates/task-template.md como estrutura.
2. Organize as tasks por camada, na ordem em que devem ser implementadas:
   domain → application (use cases) → infrastructure (repositórios) →
   http (rotas Fastify) → testes de integração → polimento.
3. Toda task que envolve uma regra de domínio ou use case deve incluir,
   como parte da própria task (não separado), o teste que valida essa
   regra — reflita o ciclo red-green-refactor: "escrever teste de X (deve
   falhar) → implementar X → teste passa".
4. Cada task deve ser pequena o suficiente para revisar em poucos
   minutos e ter dependências explícitas (depende de: TXX).
5. Não marque nenhuma task como pronta nesta etapa — isso é trabalho do
   /implement.