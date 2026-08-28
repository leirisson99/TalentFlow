# Spec: Candidaturas

## Contexto
Uma candidatura representa o vínculo entre um candidato e uma vaga — o
ato de um candidato se candidatar. É por meio da candidatura que se
acompanha o status de um candidato num processo seletivo e, futuramente,
que a camada MCP (SPEC-P2) fará a triagem (`buscar_candidatos` filtrado
por vaga/status/score, `consultar_status_candidatura`).

## Requisitos funcionais
- [ ] RF01: Registrar a candidatura de um candidato a uma vaga.
- [ ] RF02: Consultar o status de uma candidatura específica.
- [ ] RF03: Buscar candidaturas com filtros por vaga, status e score.
- [ ] RF04: Atualizar o status de uma candidatura.
- [ ] RF05: Atribuir ou atualizar o score de uma candidatura.

## Requisitos não-funcionais
- [ ] Sem autenticação nesta fase — a API base fica aberta. Autenticação
      por token (RNF02 da SPEC-P2) é regra da camada MCP, que só entra em
      vigor quando aquela spec for aprovada (ver constitution, "Escopo
      Atual vs. Futuro").

## Regras de negócio
- [ ] RN01: Uma candidatura sempre referencia um candidato e uma vaga já
      existentes na plataforma.
- [ ] RN02: Um candidato não pode se candidatar duas vezes à mesma vaga
      (candidatura duplicada é rejeitada).
- [ ] RN03: Toda candidatura nasce com status "recebida". Os status
      possíveis são: recebida, em_triagem, aprovada, rejeitada. Nesta
      fase, a transição entre esses status é livre (RF04) — nenhuma
      ordem é imposta.
- [ ] RN04: O score de uma candidatura é sempre atribuído manualmente
      (por um recrutador, via RF05); a plataforma não o calcula
      automaticamente nesta fase. É opcional — uma candidatura pode não
      ter score.

## Histórias de usuário
- Como candidato, quero me candidatar a uma vaga, para participar do
  processo seletivo.
- Como recrutador, quero consultar o status de uma candidatura, para
  acompanhar o andamento do candidato no processo.
- Como recrutador, quero buscar candidaturas filtrando por vaga, status
  ou score, para triar candidatos rapidamente.
- Como recrutador, quero atualizar o status de uma candidatura, para
  registrar o avanço do candidato no processo seletivo.
- Como recrutador, quero atribuir um score a uma candidatura, para
  priorizar candidatos na triagem.

## Critérios de aceite
- [ ] Dado um candidato e uma vaga existentes, quando a candidatura é
      registrada, então ela passa a existir com um status inicial e pode
      ser consultada.
- [ ] Dado que um candidato já se candidatou a uma vaga, quando tenta se
      candidatar novamente à mesma vaga, então a segunda tentativa é
      rejeitada.
- [ ] Dado um conjunto de candidaturas com vagas/status/scores distintos,
      quando a busca é feita com um filtro, então apenas as candidaturas
      que atendem ao filtro retornam.
- [ ] Dada uma candidatura existente, quando seu status é atualizado para
      um valor válido, então a consulta por RF02 reflete o novo status.
- [ ] Dada uma candidatura sem score, quando um score é atribuído via
      RF05, então a busca por score (RF03) passa a considerá-la.

## Fora de escopo
- Cálculo automático de score (ex.: por IA/matching de perfil) — o score
  é sempre manual nesta fase (RN04).
- Exclusão/cancelamento de uma candidatura — não suportado nesta fase,
  mesmo padrão de imutabilidade adotado para Candidatos.
- Restrição de transição de status (ex.: impedir voltar de "rejeitada"
  para "em_triagem") — toda transição é livre nesta fase (RN03).
- Envio de mensagem ao candidato (`enviar_mensagem_candidato`),
  confirmação humana, auditoria e rate limiting — regras da camada MCP
  (RN01-RN04 da SPEC-P2), futuras.
- Exposição via MCP (tools, resources, prompts) — fase SPEC-P2, futura.

## Perguntas em aberto
Nenhuma pendente — decisões confirmadas em 2026-08-28 (status:
recebida/em_triagem/aprovada/rejeitada, transição livre; score manual e
opcional; sem exclusão/cancelamento nesta fase; sem autenticação na API
base).
