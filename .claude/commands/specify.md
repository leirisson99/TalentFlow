---
description: Gera a especificação de uma nova feature do TalentFlow
argument-hint: api|web descrição da feature em linguagem natural
---
Leia .specify/memory/constitution.md antes de qualquer coisa.

Entrada do usuário: $ARGUMENTS

A primeira palavra de $ARGUMENTS é o escopo: "api" (backend/domínio) ou
"web" (frontend). O restante é a descrição da feature em linguagem
natural. Se a entrada não começar com "api" ou "web", pare e pergunte
o escopo antes de continuar.

1. Determine o próximo número sequencial NNN dentro do escopo e crie
   .specify/specs/{escopo}/NNN-nome-curto/spec.md.
2. Preencha usando .claude/templates/spec-template.md como estrutura.
3. Foque no "o quê" e "por quê" do negócio (candidatos, vagas,
   candidaturas) — não escolha detalhes técnicos de implementação aqui
   (isso é trabalho do /plan).
4. Use o vocabulário já estabelecido no domínio (Candidato, Vaga,
   Candidatura) para manter a linguagem ubíqua consistente entre spec,
   código e testes.
5. Liste toda ambiguidade relevante em "Perguntas em aberto" em vez de
   assumir — especialmente regras de negócio nunca antes definidas.
6. Não escreva nenhum código nesta etapa.
7. Ao final, aponte explicitamente qualquer coisa na entrada do usuário
   que pareça contradizer a constitution.