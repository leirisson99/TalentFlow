# CLAUDE.md — TalentFlow

## Contexto do projeto

Plataforma simples de busca de empregos (candidatos, vagas, candidaturas).
Esta é a API base do TalentFlow — a fundação sobre a qual a camada MCP
(ver SPEC-P2) será construída em uma fase posterior. Por ora, o foco é
a plataforma em si: dados, regras de domínio e endpoints REST.

Regra de negócio válida desde já:
- **Apenas dados sintéticos** de candidatos e vagas. Nenhum dado real de pessoas.

## Arquitetura obrigatória

Todo o código descrito abaixo vive em `backend/src/`. Camadas, de dentro
para fora — dependências sempre apontam para dentro:

- **domain/** — entidades, value objects, regras de negócio puras.
  Zero dependência de framework, banco ou HTTP. Se um arquivo aqui importa
  Fastify ou um driver de Postgres, está no lugar errado.
- **application/** — use cases. Cada ação do sistema é um use case explícito
  (ex: `CriarCandidatoUseCase`, `BuscarVagasAtivasUseCase`). Um use case,
  uma responsabilidade, um teste. Use cases orquestram entidades e repositórios
  via interface (porta), nunca dependem da implementação concreta.
- **infrastructure/** — implementações concretas: repositórios Postgres,
  adapters externos, configuração de banco.
- **http/** — rotas Fastify e controllers. Controllers são finos: validam
  input, chamam um use case, formatam a resposta. Nenhuma regra de negócio
  aqui.

Regras adicionais:
- Toda dependência entre camadas é via interface/porta definida no domain
  ou application — infrastructure implementa, nunca o contrário.
- Nomes de entidades e use cases refletem a linguagem do negócio já usada
  na spec (`Candidato`, `Vaga`, `Candidatura`, `BuscarCandidatosUseCase`) —
  mantenha esse vocabulário consistente entre spec, código e testes.

## TDD — não-negociável

Nenhum código de produção é escrito sem um teste que falhe primeiro
(red → green → refactor):
- Toda regra de domínio e todo use case têm teste unitário, sem tocar banco
  real (repositórios mockados/fake).
- Rotas HTTP têm teste de integração cobrindo o contrato (status, shape da
  resposta), não a lógica de negócio em si — essa já foi coberta no use case.
- Não avance para a próxima task de `tasks.md` com testes quebrados ou
  ausentes.

## Frontend

- Next.js App Router. Server Components por padrão — só vira Client
  Component quando precisa de interatividade real (estado, eventos,
  hooks de navegador). Use `"use client"` apenas quando estritamente
  necessário, no componente mais folha possível da árvore.
- Data fetching via `fetch` direto dentro de Server Components,
  chamando os endpoints do backend. Sem biblioteca de client-state para
  dados remotos (nada de React Query/SWR). Estado de UI puramente local
  (`useState`/`useReducer`) quando necessário dentro de Client
  Components.
- Cada rota define seus próprios `loading.tsx` e `error.tsx` para
  estados de carregamento e erro — não trate isso como opcional.
- Testes com Vitest + Testing Library, focados em Client Components com
  lógica ou interação real. Server Components de fetch puro não exigem
  teste unitário isolado — a cobertura deles vem de teste de
  integração/e2e quando esse nível existir no projeto.
- Código vive em `frontend/` seguindo a estrutura do projeto base já
  criado (pasta `app/` do App Router).

## Validação de entrada (Zod)

- Toda entrada externa (body, query params, route params das rotas
  Fastify) é validada com um schema Zod **antes** de chegar no use case.
  Nenhum use case recebe dado não validado.
- O tipo de entrada do use case é inferido do schema (`z.infer<typeof
  schema>`) — não se escreve a interface de input à mão em paralelo ao
  schema; isso gera drift entre os dois.
- Schemas Zod ficam na camada `http/` (ou em `http/schemas/`), junto da
  rota que os usa. **Zod é uma dependência de borda, não de domínio**:
  segue a mesma regra já fixada acima — nunca importe Zod dentro de
  `domain/`.
- Dentro do `domain/`, invariantes de negócio continuam validadas nos
  construtores/factory methods das entidades e value objects (ex:
  `Candidato.criar(...)` lança erro se e-mail for inválido), sem
  depender de nenhuma lib externa. Zod valida "o formato do dado
  chegou certo"; o domínio valida "essa regra de negócio se sustenta" —
  são validações em camadas diferentes, não a mesma coisa duas vezes.
- Falha de validação Zod na rota retorna 400 com a lista de erros do
  próprio Zod formatada — não deixa a exceção estourar sem tratamento.

## Fluxo de trabalho (Spec-Driven Development)

1. Antes de qualquer mudança, leia `specify/memory/constitution.md`.
2. Toda feature nova segue, sem pular etapas:
   `/specify` → aprovação → `/plan` → aprovação → `/tasks` → aprovação →
   `/analyze` → `/implement` (uma task por vez).
3. Não gere código a partir de um pedido informal sem passar por esse ciclo,
   a menos que eu diga explicitamente "sem spec, só implementa".
4. Qualquer decisão que contradiga a constitution ou as regras de
   arquitetura acima deve ser sinalizada antes de prosseguir, não corrigida
   silenciosamente.

## Stack

- Backend: Fastify (HTTP), PostgreSQL (persistência), Zod (validação de
  entrada), TypeScript
- Frontend: Next.js (App Router), TypeScript
- Testes frontend: Vitest + Testing Library