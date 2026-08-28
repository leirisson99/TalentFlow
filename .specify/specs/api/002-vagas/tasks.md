# Tasks: Vagas

> Baseado em: .specify/specs/api/002-vagas/plan.md

## Fase 1 — Domain
- [ ] T01: escrever teste de `Vaga.criar` (status padrão "ativa" quando
      não informado; rejeita titulo/descricao ausentes) (deve falhar) →
      implementar entidade `Vaga` → teste passa (depende de: nenhuma)
- [ ] T02: escrever teste de `Vaga.ativar()` / `Vaga.desativar()`
      (alteram o status; são idempotentes) → implementar métodos → teste
      passa (depende de: T01)

## Fase 2 — Application (use cases)
- [ ] T03: escrever teste de `CriarVagaUseCase` (sucesso) com
      `VagaRepository` fake → implementar → teste passa (depende de: T01)
- [ ] T04: escrever teste de `BuscarVagaPorIdUseCase` (encontrada; não
      encontrada) → implementar → teste passa (depende de: T01)
- [ ] T05: escrever teste de `ListarVagasAtivasUseCase` (retorna só
      vagas com status ativa) → implementar → teste passa (depende de: T01)
- [ ] T06: escrever teste de `ListarVagasUseCase` (retorna todas,
      independente do status) → implementar → teste passa (depende de: T01)
- [ ] T07: escrever teste de `AtualizarStatusVagaUseCase` (sucesso; vaga
      inexistente) → implementar (usa `Vaga.ativar()`/`desativar()`) →
      teste passa (depende de: T02)

## Fase 3 — Infrastructure
- [ ] T08: implementar `VagaRepository` Postgres (salvar, buscarPorId,
      listarAtivas, listarTodas, atualizar) + migration da tabela `vagas`
      (depende de: T03, T04, T05, T06, T07)

## Fase 4 — Http (Fastify)
- [ ] T09: escrever teste de integração de `POST /vagas` (201 com vaga
      criada) → implementar schema Zod `criarVagaBodySchema` + rota +
      controller fino → teste passa (depende de: T08)
- [ ] T10: escrever teste de integração de `GET /vagas/:id` (200; 404) →
      implementar rota → teste passa (depende de: T08)
- [ ] T11: escrever teste de integração de `GET /vagas/ativas` (200, só
      as ativas) → implementar rota → teste passa (depende de: T08)
- [ ] T12: escrever teste de integração de `GET /vagas` (200, todas) →
      implementar rota → teste passa (depende de: T08)
- [ ] T13: escrever teste de integração de `PATCH /vagas/:id/status`
      (200 com vaga atualizada; 404) → implementar schema Zod
      `atualizarStatusVagaBodySchema` + rota → teste passa
      (depende de: T08)

## Fase 5 — Polimento
- [ ] T14: revisão final, lint, atualizar CLAUDE.md/constitution.md se
      necessário
