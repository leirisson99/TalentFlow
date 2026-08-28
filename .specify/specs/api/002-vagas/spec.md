# Spec: Vagas

## Contexto
Vagas são as oportunidades de emprego (sintéticas) publicadas na
plataforma. Recrutadores precisam cadastrá-las e consultá-las — em
particular, localizar rapidamente quais estão ativas — para que
candidatos possam se candidatar e, futuramente, para que a camada MCP
(SPEC-P2) exponha essa busca como tool (`buscar_vagas_ativas`).

## Requisitos funcionais
- [ ] RF01: Cadastrar uma nova vaga (dados sintéticos: título, descrição,
      requisitos, status).
- [ ] RF02: Consultar uma vaga específica por identificador.
- [ ] RF03: Listar vagas ativas.
- [ ] RF04: Listar todas as vagas, independente do status.
- [ ] RF05: Ativar ou desativar uma vaga já existente.

## Requisitos não-funcionais
- [ ] Sem autenticação nesta fase — a API base fica aberta. Autenticação
      por token (RNF02 da SPEC-P2) é regra da camada MCP, que só entra em
      vigor quando aquela spec for aprovada (ver constitution, "Escopo
      Atual vs. Futuro").

## Regras de negócio
- [ ] RN01: Apenas dados sintéticos de vagas podem ser cadastrados —
      nenhuma vaga real de empresa/processo seletivo real.
- [ ] RN02: Toda vaga nasce com status "ativa" ou "inativa"; vagas
      inativas não aparecem na listagem de vagas ativas. Nenhum outro
      valor de status existe nesta fase (sem rascunho, pausada, etc.).
- [ ] RN03: O status de uma vaga pode ser alternado livremente entre
      ativa e inativa a qualquer momento (RF05), sem restrição de
      transição.

## Histórias de usuário
- Como recrutador, quero cadastrar uma vaga, para publicá-la na
  plataforma.
- Como recrutador, quero listar apenas as vagas ativas, para saber quais
  ainda aceitam candidaturas.
- Como candidato, quero consultar os detalhes de uma vaga, para decidir
  se quero me candidatar.
- Como recrutador, quero desativar uma vaga, para que ela pare de
  aceitar novas candidaturas quando a posição for preenchida.

## Critérios de aceite
- [ ] Dado um payload de vaga válido, quando cadastrada, então a vaga
      passa a existir e pode ser consultada por id.
- [ ] Dado que existem vagas ativas e inativas, quando a listagem de vagas
      ativas é chamada, então apenas as ativas retornam.
- [ ] Dado um id inexistente, quando consultado, então a API retorna que a
      vaga não foi encontrada.
- [ ] Dada uma vaga ativa, quando desativada via RF05, então ela some da
      listagem de vagas ativas mas continua consultável por id.

## Fora de escopo
- Autenticação/autorização de acesso à API.
- Vaga com dono/recrutador responsável explícito — fica para uma fase
  futura, quando autenticação/multiempresa existir.
- Exposição via MCP (tool `buscar_vagas_ativas`, resources, prompts) —
  fase SPEC-P2, futura.

## Perguntas em aberto
Nenhuma pendente — decisões confirmadas em 2026-08-28 (status binário
ativa/inativa sem transição restrita; sem dono/recrutador no modelo
nesta fase; sem autenticação na API base).
