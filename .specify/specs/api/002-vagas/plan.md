# Plan: Vagas

> Baseado em: .specify/specs/api/002-vagas/spec.md
> Validado contra: .specify/memory/constitution.md e CLAUDE.md

## Entidades e value objects (domain)
| Nome | Tipo | Campos/regras |
|---|---|---|
| Vaga | Entidade | id, titulo, descricao, requisitos, status ("ativa" \| "inativa"), criadoEm. `Vaga.criar(...)` nasce com status "ativa" por padrão se não informado; valida titulo/descricao obrigatórios. `Vaga.ativar()` / `Vaga.desativar()` são os únicos métodos que alteram status (RN03) — nenhuma outra forma de mutação. |

## Use cases (application)
| Use case | Requisito atendido | Entrada | Saída |
|---|---|---|---|
| CriarVagaUseCase | RF01, RN01, RN02 | titulo, descricao, requisitos, status? | Vaga criada |
| BuscarVagaPorIdUseCase | RF02 | id | Vaga ou "não encontrada" |
| ListarVagasAtivasUseCase | RF03 | (nenhuma) | lista de Vaga com status "ativa" |
| ListarVagasUseCase | RF04 | (nenhuma) | lista de todas as Vaga |
| AtualizarStatusVagaUseCase | RF05, RN03 | id, novoStatus | Vaga atualizada ou "não encontrada" |

## Contratos HTTP (interface/http)
| Método | Rota | Use case chamado | Request | Response |
|---|---|---|---|---|
| POST | /vagas | CriarVagaUseCase | body: titulo, descricao, requisitos, status? | 201 + vaga criada |
| GET | /vagas/:id | BuscarVagaPorIdUseCase | route param: id | 200 + vaga / 404 |
| GET | /vagas/ativas | ListarVagasAtivasUseCase | — | 200 + lista de vagas ativas |
| GET | /vagas | ListarVagasUseCase | — | 200 + lista de todas as vagas |
| PATCH | /vagas/:id/status | AtualizarStatusVagaUseCase | route param: id; body: status | 200 + vaga atualizada / 404 |

## Validação de entrada (Zod)
| Rota | Schema | Campos validados |
|---|---|---|
| POST /vagas | criarVagaBodySchema | titulo (string, obrigatório), descricao (string, obrigatório), requisitos (string, opcional), status (enum "ativa"\|"inativa", opcional, default "ativa") |
| GET /vagas/:id | vagaParamsSchema | id (string/uuid, obrigatório) |
| PATCH /vagas/:id/status | atualizarStatusVagaBodySchema | status (enum "ativa"\|"inativa", obrigatório) |

## Repositórios (infrastructure)
`VagaRepository` (porta): `salvar(vaga)`, `buscarPorId(id)`,
`listarAtivas()`, `listarTodas()`, `atualizar(vaga)`. Implementação
Postgres em `infrastructure/`.

## Estratégia de testes
- Domain: `Vaga.criar` aplica status padrão "ativa"; `Vaga.ativar()` /
  `Vaga.desativar()` alteram o status corretamente e são idempotentes
  (ativar uma vaga já ativa não quebra).
- Application: `CriarVagaUseCase` (sucesso), `BuscarVagaPorIdUseCase`
  (encontrada; não encontrada), `ListarVagasAtivasUseCase` (filtra só
  ativas), `ListarVagasUseCase` (retorna todas), `AtualizarStatusVagaUseCase`
  (sucesso; vaga inexistente) — todos com `VagaRepository` fake em
  memória.
- Http: integração cobrindo status/shape de POST /vagas (201),
  GET /vagas/:id (200 e 404), GET /vagas/ativas (200, só ativas),
  GET /vagas (200, todas), PATCH /vagas/:id/status (200 e 404).

## Decisões técnicas e justificativa
- Sem autenticação nesta fase: confirmado pela constitution ("Escopo
  Atual vs. Futuro").
- Status binário ativa/inativa, sem outros valores nem dono/recrutador
  no modelo: confirmado com o usuário em 2026-08-28.
- Transição de status livre e sem restrição de ordem (RN03): confirmado
  com o usuário — ativar/desativar a qualquer momento.
- Rota dedicada `GET /vagas/ativas` em vez de query param
  (`GET /vagas?status=ativa`): mantém RF03 e RF04 como recursos HTTP
  explícitos e simples de testar/documentar, evitando ambiguidade sobre
  o comportamento padrão de `GET /vagas` sem filtro.

## Riscos e mitigações
- Nenhum risco técnico relevante identificado para esta fase (sem
  concorrência crítica: status é um campo simples, sem regra de
  transição a proteger).
