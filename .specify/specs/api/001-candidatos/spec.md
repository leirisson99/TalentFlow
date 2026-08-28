# Spec: Candidatos

## Contexto
Candidatos são pessoas (representadas por dados sintéticos) que buscam
vagas na plataforma. Para que possam se candidatar a vagas e serem
localizados por recrutadores — hoje via API REST, futuramente também pela
camada MCP (SPEC-P2) — é preciso primeiro existir um cadastro de
candidatos na plataforma.

## Requisitos funcionais
- [ ] RF01: Cadastrar um novo candidato (dados sintéticos: nome, email,
      telefone, resumo/experiência).
- [ ] RF02: Consultar um candidato específico por identificador.
- [ ] RF03: Listar candidatos cadastrados na plataforma.

## Requisitos não-funcionais
- [ ] Sem autenticação nesta fase — a API base fica aberta. Autenticação
      por token (RNF02 da SPEC-P2) é regra da camada MCP, que só entra em
      vigor quando aquela spec for aprovada (ver constitution, "Escopo
      Atual vs. Futuro").

## Regras de negócio
- [ ] RN01: Apenas dados sintéticos de candidatos podem ser cadastrados —
      nenhum dado real de pessoa.
- [ ] RN02: Email do candidato é único na plataforma.

## Histórias de usuário
- Como recrutador, quero cadastrar um candidato, para que ele passe a
  existir na base e possa ser associado a candidaturas.
- Como recrutador, quero consultar os dados de um candidato, para avaliar
  seu perfil.
- Como recrutador, quero listar os candidatos cadastrados, para ter visão
  geral da base disponível.

## Critérios de aceite
- [ ] Dado um payload de candidato válido, quando cadastrado, então o
      candidato passa a existir e pode ser consultado por id.
- [ ] Dado um email já cadastrado, quando um novo candidato tenta se
      cadastrar com o mesmo email, então o cadastro é rejeitado.
- [ ] Dado um id inexistente, quando consultado, então a API retorna que o
      candidato não foi encontrado.

## Fora de escopo
- Autenticação/autorização de acesso à API (não definida ainda para a API
  base).
- Busca de candidatos filtrada por vaga, status ou score de candidatura —
  isso pertence à feature Candidaturas, pois depende da relação
  candidato-vaga.
- Exposição desses dados via MCP (tools, resources, prompts) — fase
  SPEC-P2, futura.
- Edição e remoção de candidato — decisão confirmada: cadastro é
  imutável nesta primeira fase (só criar/consultar/listar).

## Perguntas em aberto
Nenhuma pendente — decisões confirmadas em 2026-08-28 (sem
edição/remoção nesta fase; sem autenticação na API base; campos do
cadastro ficam limitados a nome/email/telefone/resumo, conforme RF01).
