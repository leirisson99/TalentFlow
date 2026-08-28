# Tasks: [Nome da Feature]

> Baseado em: .specify/specs/[NNN]/plan.md

## Fase 1 — Domain
- [ ] T01: escrever teste de [regra/entidade] (deve falhar) → implementar
      → teste passa (depende de: nenhuma)

## Fase 2 — Application (use cases)
- [ ] T02: escrever teste de [UseCase] com repositório fake → implementar
      → teste passa (depende de: T01)

## Fase 3 — Infrastructure
- [ ] T03: implementar repositório Postgres de [Entidade] (depende de: T02)

## Fase 4 — Http (Fastify)
- [ ] T04: escrever teste de integração da rota [método] [rota] →
      implementar controller fino → teste passa (depende de: T03)

## Fase 5 — Polimento
- [ ] T05: revisão final, lint, atualizar CLAUDE.md/constitution.md se
      necessário