# Plan: Candidaturas

> Baseado em: .specify/specs/api/003-candidaturas/spec.md
> Validado contra: .specify/memory/constitution.md e CLAUDE.md
> Depende de: .specify/specs/api/001-candidatos/plan.md (CandidatoRepository)
> e .specify/specs/api/002-vagas/plan.md (VagaRepository)

## Entidades e value objects (domain)
| Nome | Tipo | Campos/regras |
|---|---|---|
| Candidatura | Entidade | id, candidatoId, vagaId, status ("recebida" \| "em_triagem" \| "aprovada" \| "rejeitada"), score (number, opcional), criadoEm. `Candidatura.criar(...)` sempre nasce com status "recebida" (RN03) e score ausente. `Candidatura.atualizarStatus(novoStatus)` e `Candidatura.atribuirScore(valor)` são os únicos métodos que alteram esses campos. |

## Use cases (application)
| Use case | Requisito atendido | Entrada | Saída |
|---|---|---|---|
| CriarCandidaturaUseCase | RF01, RN01, RN02 | candidatoId, vagaId | Candidatura criada |
| BuscarCandidaturaPorIdUseCase | RF02 | id | Candidatura ou "não encontrada" |
| BuscarCandidaturasUseCase | RF03 | filtros: vagaId?, status?, score? | lista de Candidatura |
| AtualizarStatusCandidaturaUseCase | RF04, RN03 | id, novoStatus | Candidatura atualizada ou "não encontrada" |
| AtribuirScoreCandidaturaUseCase | RF05, RN04 | id, score | Candidatura atualizada ou "não encontrada" |

`CriarCandidaturaUseCase` orquestra três repositórios via porta:
`CandidatoRepository.buscarPorId` e `VagaRepository.buscarPorId` para
validar que ambos existem (RN01) antes de chamar
`CandidaturaRepository.salvar`; e
`CandidaturaRepository.existeParaCandidatoEVaga` para bloquear duplicidade
(RN02).

## Contratos HTTP (interface/http)
| Método | Rota | Use case chamado | Request | Response |
|---|---|---|---|---|
| POST | /candidaturas | CriarCandidaturaUseCase | body: candidatoId, vagaId | 201 + candidatura criada / 404 se candidato ou vaga não existir / 409 se duplicada |
| GET | /candidaturas/:id | BuscarCandidaturaPorIdUseCase | route param: id | 200 + candidatura (inclui status) / 404 |
| GET | /candidaturas | BuscarCandidaturasUseCase | query: vagaId?, status?, score? | 200 + lista de candidaturas |
| PATCH | /candidaturas/:id/status | AtualizarStatusCandidaturaUseCase | route param: id; body: status | 200 + candidatura atualizada / 404 |
| PATCH | /candidaturas/:id/score | AtribuirScoreCandidaturaUseCase | route param: id; body: score | 200 + candidatura atualizada / 404 |

## Validação de entrada (Zod)
| Rota | Schema | Campos validados |
|---|---|---|
| POST /candidaturas | criarCandidaturaBodySchema | candidatoId (string/uuid, obrigatório), vagaId (string/uuid, obrigatório) |
| GET /candidaturas | buscarCandidaturasQuerySchema | vagaId (string/uuid, opcional), status (enum "recebida"\|"em_triagem"\|"aprovada"\|"rejeitada", opcional), score (number, opcional) |
| PATCH /candidaturas/:id/status | atualizarStatusBodySchema | status (enum "recebida"\|"em_triagem"\|"aprovada"\|"rejeitada", obrigatório) |
| PATCH /candidaturas/:id/score | atribuirScoreBodySchema | score (number, inteiro, entre 0 e 100, obrigatório) |

## Repositórios (infrastructure)
`CandidaturaRepository` (porta): `salvar(candidatura)`,
`buscarPorId(id)`, `buscar(filtros)`, `atualizar(candidatura)`,
`existeParaCandidatoEVaga(candidatoId, vagaId)`. Implementação Postgres em
`infrastructure/`, com constraint `UNIQUE (candidato_id, vaga_id)` como
segunda linha de defesa para RN02, e `FOREIGN KEY` para candidato_id e
vaga_id garantindo RN01 no nível de banco.

## Estratégia de testes
- Domain: `Candidatura.criar` sempre nasce "recebida" sem score;
  `atualizarStatus`/`atribuirScore` alteram os campos corretamente.
- Application: `CriarCandidaturaUseCase` (sucesso; candidato inexistente;
  vaga inexistente; duplicada), `BuscarCandidaturaPorIdUseCase`
  (encontrada; não encontrada), `BuscarCandidaturasUseCase` (filtra por
  vaga/status/score, isolado e combinado), `AtualizarStatusCandidaturaUseCase`
  (sucesso; não encontrada), `AtribuirScoreCandidaturaUseCase` (sucesso;
  não encontrada) — todos com repositórios fake em memória.
- Http: integração cobrindo status/shape de POST /candidaturas (201, 404
  x2, 409), GET /candidaturas/:id (200, 404), GET /candidaturas com
  filtros (200), PATCH .../status (200, 404), PATCH .../score (200, 404).

## Decisões técnicas e justificativa
- Sem autenticação nesta fase: confirmado pela constitution.
- Status recebida/em_triagem/aprovada/rejeitada, transição livre, sem
  restrição de ordem: confirmado com o usuário em 2026-08-28.
- Score manual, opcional, faixa 0–100 inteiro: atribuição manual
  confirmada com o usuário; a faixa 0–100 é decisão técnica desta etapa
  (não havia definição de escala na spec) — ajustável se o negócio
  definir outra escala depois.
- Sem exclusão/cancelamento de candidatura: mesmo padrão de imutabilidade
  já adotado para Candidato, mantém consistência entre as duas specs.
- `PATCH` separado para status e para score (em vez de um único PATCH
  genérico): mantém cada rota com validação de entrada restrita ao campo
  que de fato muda, evitando que o schema aceite atualização parcial de
  campos não previstos no RF04/RF05.

## Riscos e mitigações
- Duas requisições simultâneas criando a mesma candidatura (candidato +
  vaga): mitigado pela constraint UNIQUE no Postgres; o use case trata a
  violação de constraint como o mesmo erro de negócio "candidatura
  duplicada" (409).
- Candidatura referenciando candidato/vaga apagados: não se aplica nesta
  fase (RN01 dos planos de Candidatos/Vagas não prevê exclusão).
