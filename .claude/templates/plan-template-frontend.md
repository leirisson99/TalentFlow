# Plan: [Nome da Feature] (Frontend)

> Baseado em: specify/specs/frontend/[NNN]/spec.md
> Validado contra: specify/memory/constitution.md e CLAUDE.md
> Contratos de API consumidos: specify/specs/backend/[NNN]/plan.md
> (referencie em vez de redefinir, se existir)

## Rotas (App Router)
| Rota | Arquivo | Tipo |
|---|---|---|
| /vagas | app/vagas/page.tsx | Server Component |

## Componentes
| Componente | Tipo (Server/Client) | Responsabilidade |
|---|---|---|
| VagaCard | Server | ... |
| FiltroVagas | Client | interatividade de filtro |

## Data fetching
- [Quais endpoints do backend são chamados, a partir de qual Server
  Component, usando fetch direto]
- [Estratégia de cache/revalidação: no-store, revalidate, tags]

## Estados de UI
- Loading: [loading.tsx ou Suspense boundary]
- Erro: [error.tsx ou tratamento inline]
- Vazio: [estado sem resultados]

## Estratégia de testes (Vitest + Testing Library)
- [Quais Client Components têm teste de renderização/interação]
- [O que fica fora do escopo de teste unitário — Server Components de
  fetch puro, cobertos só por integração/e2e quando esse nível existir]

## Decisões técnicas e justificativa
- [Decisão]: [por quê, alternativas descartadas]

## Riscos e mitigações
- [Risco]: [como mitigar]