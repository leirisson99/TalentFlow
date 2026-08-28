# TalentFlow Constitution

## Princípios

### 1. Dados Sintéticos Apenas
Apenas dados sintéticos de candidatos e vagas são usados em qualquer ambiente
(desenvolvimento, teste, seed, demo). Nenhum dado real de pessoas é
armazenado, processado ou exibido.

### 2. Arquitetura em Camadas (DDD)
Todo código de produção vive em `backend/src/`, organizado em quatro
camadas, com dependências apontando sempre para dentro:

- **domain/** — entidades, value objects, regras de negócio puras. Zero
  dependência de framework, banco ou HTTP.
- **application/** — use cases. Dependem de `domain/` e de
  interfaces/portas, nunca de implementações concretas.
- **infrastructure/** — implementações concretas (repositórios Postgres,
  adapters externos, configuração de banco). Implementa portas definidas em
  `domain/` ou `application/`, nunca o contrário.
- **http/** — rotas Fastify e controllers finos: validam input, chamam um
  use case, formatam a resposta. Nenhuma regra de negócio aqui.

Violação verificável: qualquer import de Fastify, driver de Postgres ou
outro framework dentro de `domain/` ou `application/`.

### 3. Use Case Pattern
Cada ação do sistema é um use case explícito, nomeado na linguagem do
negócio (ex.: `CriarCandidatoUseCase`, `BuscarVagasAtivasUseCase`,
`BuscarCandidatosUseCase`). Um use case tem uma responsabilidade e um
teste. Use cases orquestram entidades e repositórios exclusivamente via
interface/porta, nunca via implementação concreta.

### 4. Vocabulário Consistente
Nomes de entidades, use cases, tabelas e testes usam a linguagem de negócio
já fixada na spec: `Candidato`, `Vaga`, `Candidatura`. Esse vocabulário é
idêntico entre spec, código e testes — sem sinônimos, traduções ou
abreviações alternativas.

### 5. TDD Não-Negociável
Nenhum código de produção é escrito sem um teste que falhe primeiro
(red → green → refactor):

- Toda regra de domínio e todo use case tem teste unitário, sem tocar banco
  real (repositórios mockados/fake).
- Rotas HTTP têm teste de integração cobrindo o contrato (status, shape da
  resposta) — não a lógica de negócio, já coberta no teste do use case.
- Nenhuma task de `tasks.md` é considerada concluída com testes quebrados
  ou ausentes.

### 6. Fluxo Spec-Driven
Toda feature nova segue o ciclo completo, sem pular etapas:
`/specify` → aprovação → `/plan` → aprovação → `/tasks` → aprovação →
`/analyze` → `/implement` (uma task por vez). Código não é gerado a partir
de um pedido informal fora desse ciclo, exceto quando o usuário disser
explicitamente "sem spec, só implementa".

### 7. Sinalização de Conflitos
Qualquer decisão de implementação que contradiga esta constitution ou as
regras de arquitetura acima deve ser sinalizada ao usuário antes de
prosseguir — nunca corrigida ou ignorada silenciosamente.

## Stack Tecnológica

- Fastify (HTTP)
- PostgreSQL (persistência)
- TypeScript

## Escopo Atual vs. Futuro

A API base descrita nesta constitution é a fundação do TalentFlow. A camada
MCP (SPEC-P2) é uma fase posterior; seus próprios princípios (confirmação
humana obrigatória para escrita, auditoria, rate limiting) só entram em
vigor quando sua spec for aprovada, e não são exigidos da API base hoje.

## Governança

Esta constitution tem precedência sobre convenções informais de código e
sobre preferências pontuais de implementação. Emendas exigem: registro
explícito do que mudou, justificativa, e nunca a remoção de um princípio
existente sem confirmação explícita do usuário.

**Versão**: 1.0.0 | **Ratificada em**: 2026-08-28 | **Última alteração**: 2026-08-28
