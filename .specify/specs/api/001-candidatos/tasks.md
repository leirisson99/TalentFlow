# Tasks: Candidatos

> Baseado em: .specify/specs/api/001-candidatos/plan.md

## Fase 1 — Domain
- [ ] T01: escrever teste de `Candidato.criar` (aceita dados válidos;
      rejeita email em formato inválido; rejeita nome/email ausentes)
      (deve falhar) → implementar entidade `Candidato` → teste passa
      (depende de: nenhuma)

## Fase 2 — Application (use cases)
- [ ] T02: escrever teste de `CriarCandidatoUseCase` (sucesso, salva via
      `CandidatoRepository` fake) → implementar → teste passa
      (depende de: T01)
- [ ] T03: escrever teste de `CriarCandidatoUseCase` (rejeita email já
      cadastrado, RN02) → implementar checagem via
      `CandidatoRepository.buscarPorEmail` → teste passa (depende de: T02)
- [ ] T04: escrever teste de `BuscarCandidatoPorIdUseCase` (encontrado;
      não encontrado) → implementar → teste passa (depende de: T01)
- [ ] T05: escrever teste de `ListarCandidatosUseCase` (lista vazia; lista
      com itens) → implementar → teste passa (depende de: T01)

## Fase 3 — Infrastructure
- [ ] T06: implementar `CandidatoRepository` Postgres (salvar,
      buscarPorId, buscarPorEmail, listar) + migration da tabela
      `candidatos` com constraint UNIQUE em `email` (depende de: T02, T03,
      T04, T05)

## Fase 4 — Http (Fastify)
- [ ] T07: escrever teste de integração de `POST /candidatos` (201 com
      candidato criado; 400 com body inválido) → implementar schema Zod
      `criarCandidatoBodySchema` + rota + controller fino → teste passa
      (depende de: T06)
- [ ] T08: escrever teste de integração de `GET /candidatos/:id` (200 com
      candidato; 404 quando não existe) → implementar rota → teste passa
      (depende de: T06)
- [ ] T09: escrever teste de integração de `GET /candidatos` (200 com
      lista) → implementar rota → teste passa (depende de: T06)

## Fase 5 — Polimento
- [ ] T10: revisão final, lint, atualizar CLAUDE.md/constitution.md se
      necessário
