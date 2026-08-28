# Plan: [Nome da Feature]

> Baseado em: .specify/specs/[NNN]/spec.md
> Validado contra: .specify/memory/constitution.md e CLAUDE.md

## Entidades e value objects (domain)
| Nome | Tipo | Campos/regras |
|---|---|---|
| Candidato | Entidade | ... |

## Use cases (application)
| Use case | Requisito atendido | Entrada | Saída |
|---|---|---|---|
| BuscarCandidatosUseCase | RF01 | filtros | lista de candidatos |

## Contratos HTTP (interface/http)
| Método | Rota | Use case chamado | Request | Response |
|---|---|---|---|---|
| GET | /candidatos | BuscarCandidatosUseCase | query params | JSON |

## Validação de entrada (Zod)
| Rota | Schema | Campos validados |
|---|---|---|
| GET /candidatos | buscarCandidatosQuerySchema | filtros, status, score (opcionais/obrigatórios, tipos, formatos) |

## Repositórios (infrastructure)
[Interfaces definidas em domain/application, implementação Postgres aqui]

## Estratégia de testes
- Domain: [regras cobertas por teste unitário puro]
- Application: [use cases cobertos, com repositórios fake/mock]
- Http: [rotas cobertas por teste de integração]

## Decisões técnicas e justificativa
- [Decisão]: [por quê, alternativas descartadas]

## Riscos e mitigações
- [Risco]: [como mitigar]