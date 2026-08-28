# Tasks: Candidaturas

> Baseado em: .specify/specs/api/003-candidaturas/plan.md
> Pré-requisito: `CandidatoRepository` (001-candidatos) e
> `VagaRepository` (002-vagas) já implementados — `CriarCandidaturaUseCase`
> depende de ambos para validar RN01.

## Fase 1 — Domain
- [ ] T01: escrever teste de `Candidatura.criar` (sempre nasce com status
      "recebida" e sem score) (deve falhar) → implementar entidade
      `Candidatura` → teste passa (depende de: nenhuma)
- [ ] T02: escrever teste de `Candidatura.atualizarStatus` /
      `atribuirScore` (alteram os respectivos campos) → implementar
      métodos → teste passa (depende de: T01)

## Fase 2 — Application (use cases)
- [ ] T03: escrever teste de `CriarCandidaturaUseCase` (sucesso, com
      `CandidaturaRepository`, `CandidatoRepository` e `VagaRepository`
      fakes) → implementar → teste passa (depende de: T01)
- [ ] T04: escrever teste de `CriarCandidaturaUseCase` (rejeita quando
      candidatoId não existe, RN01) → implementar checagem via
      `CandidatoRepository.buscarPorId` → teste passa (depende de: T03)
- [ ] T05: escrever teste de `CriarCandidaturaUseCase` (rejeita quando
      vagaId não existe, RN01) → implementar checagem via
      `VagaRepository.buscarPorId` → teste passa (depende de: T03)
- [ ] T06: escrever teste de `CriarCandidaturaUseCase` (rejeita
      candidatura duplicada para o mesmo candidato+vaga, RN02) →
      implementar checagem via
      `CandidaturaRepository.existeParaCandidatoEVaga` → teste passa
      (depende de: T03)
- [ ] T07: escrever teste de `BuscarCandidaturaPorIdUseCase` (encontrada;
      não encontrada) → implementar → teste passa (depende de: T01)
- [ ] T08: escrever teste de `BuscarCandidaturasUseCase` (filtra por
      vagaId, por status, por score, e combinações) → implementar →
      teste passa (depende de: T01)
- [ ] T09: escrever teste de `AtualizarStatusCandidaturaUseCase`
      (sucesso; candidatura inexistente) → implementar → teste passa
      (depende de: T02)
- [ ] T10: escrever teste de `AtribuirScoreCandidaturaUseCase` (sucesso;
      candidatura inexistente) → implementar → teste passa
      (depende de: T02)

## Fase 3 — Infrastructure
- [ ] T11: implementar `CandidaturaRepository` Postgres (salvar,
      buscarPorId, buscar com filtros, atualizar,
      existeParaCandidatoEVaga) + migration da tabela `candidaturas` com
      `UNIQUE (candidato_id, vaga_id)` e `FOREIGN KEY` para candidatos e
      vagas (depende de: T03, T04, T05, T06, T07, T08, T09, T10)

## Fase 4 — Http (Fastify)
- [ ] T12: escrever teste de integração de `POST /candidaturas` (201;
      404 candidato inexistente; 404 vaga inexistente; 409 duplicada) →
      implementar schema Zod `criarCandidaturaBodySchema` + rota +
      controller fino → teste passa (depende de: T11)
- [ ] T13: escrever teste de integração de `GET /candidaturas/:id` (200
      com status incluso; 404) → implementar rota → teste passa
      (depende de: T11)
- [ ] T14: escrever teste de integração de `GET /candidaturas` com
      filtros vagaId/status/score (200) → implementar schema Zod
      `buscarCandidaturasQuerySchema` + rota → teste passa
      (depende de: T11)
- [ ] T15: escrever teste de integração de `PATCH /candidaturas/:id/status`
      (200; 404) → implementar schema Zod `atualizarStatusBodySchema` +
      rota → teste passa (depende de: T11)
- [ ] T16: escrever teste de integração de `PATCH /candidaturas/:id/score`
      (200; 404) → implementar schema Zod `atribuirScoreBodySchema` +
      rota → teste passa (depende de: T11)

## Fase 5 — Polimento
- [ ] T17: revisão final, lint, atualizar CLAUDE.md/constitution.md se
      necessário
