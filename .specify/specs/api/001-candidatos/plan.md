# Plan: Candidatos

> Baseado em: .specify/specs/api/001-candidatos/spec.md
> Validado contra: .specify/memory/constitution.md e CLAUDE.md

## Entidades e value objects (domain)
| Nome | Tipo | Campos/regras |
|---|---|---|
| Candidato | Entidade | id, nome, email, telefone, resumo, criadoEm. `Candidato.criar(...)` valida formato de email e campos obrigatórios (nome, email) no construtor/factory — lança erro de domínio se inválido. |
| Email | Value Object | Encapsula validação de formato de email, usado por Candidato (evita duplicar regex de validação em múltiplas entidades futuras). |

## Use cases (application)
| Use case | Requisito atendido | Entrada | Saída |
|---|---|---|---|
| CriarCandidatoUseCase | RF01, RN01, RN02 | nome, email, telefone, resumo | Candidato criado |
| BuscarCandidatoPorIdUseCase | RF02 | id | Candidato ou "não encontrado" |
| ListarCandidatosUseCase | RF03 | (nenhuma) | lista de Candidato |

`CriarCandidatoUseCase` consulta `CandidatoRepository.buscarPorEmail` antes
de salvar e rejeita se já existir (RN02) — a unicidade de email é regra de
negócio, não apenas constraint de banco.

## Contratos HTTP (interface/http)
| Método | Rota | Use case chamado | Request | Response |
|---|---|---|---|---|
| POST | /candidatos | CriarCandidatoUseCase | body: nome, email, telefone, resumo | 201 + candidato criado |
| GET | /candidatos/:id | BuscarCandidatoPorIdUseCase | route param: id | 200 + candidato / 404 |
| GET | /candidatos | ListarCandidatosUseCase | — | 200 + lista de candidatos |

## Validação de entrada (Zod)
| Rota | Schema | Campos validados |
|---|---|---|
| POST /candidatos | criarCandidatoBodySchema | nome (string, obrigatório), email (string, formato email, obrigatório), telefone (string, obrigatório), resumo (string, opcional) |
| GET /candidatos/:id | candidatoParamsSchema | id (string/uuid, obrigatório) |

## Repositórios (infrastructure)
`CandidatoRepository` (porta definida em `domain/` ou `application/`):
`salvar(candidato)`, `buscarPorId(id)`, `buscarPorEmail(email)`,
`listar()`. Implementação Postgres em `infrastructure/`, com constraint
`UNIQUE` na coluna email como segunda linha de defesa além da checagem no
use case (evita corrida entre duas requisições simultâneas com o mesmo
email).

## Estratégia de testes
- Domain: `Candidato.criar` rejeita email inválido; rejeita nome/email
  ausentes.
- Application: `CriarCandidatoUseCase` (sucesso; rejeita email
  duplicado), `BuscarCandidatoPorIdUseCase` (encontrado; não encontrado),
  `ListarCandidatosUseCase` (lista vazia; lista com itens) — todos com
  `CandidatoRepository` fake em memória.
- Http: integração cobrindo status/shape de POST /candidatos (201 e erro
  de validação 400), GET /candidatos/:id (200 e 404), GET /candidatos
  (200).

## Decisões técnicas e justificativa
- Sem autenticação nesta fase: confirmado pela constitution ("Escopo
  Atual vs. Futuro") — RNF02 da SPEC-P2 só se aplica quando a camada MCP
  for construída.
- Sem edição/remoção: confirmado com o usuário em 2026-08-28 — cadastro
  imutável nesta fase (criar/consultar/listar apenas).
- Unicidade de email verificada no use case (regra de negócio, RN02) e
  reforçada por constraint no banco (defesa contra concorrência) — as
  duas camadas são necessárias, não redundantes.

## Riscos e mitigações
- Duas requisições simultâneas de cadastro com o mesmo email (race
  condition): mitigado pela constraint UNIQUE no Postgres; o use case
  trata a violação de constraint como o mesmo erro de negócio "email já
  cadastrado".
