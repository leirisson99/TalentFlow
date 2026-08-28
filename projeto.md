SPEC-P2 — TalentFlow: Servidor MCP para Plataforma de Recrutamento

Objetivo: demonstrar domínio em Model Context Protocol — diferencial citado na vaga Trinca e tendência forte do mercado em 2026.

Vaga que embasa: Trinca ("familiaridade com protocolos emergentes como MCP e A2A").

Regras de negócio
RN01: Nenhuma ação que modifique dado (enviar mensagem, ativar vaga) executa sem confirmação humana explícita — modo dry-run é o padrão.
RN02: Toda chamada de tool via MCP gera um registro de auditoria (quem, quando, qual ação, resultado).
RN03: Rate limiting nas tools que disparam mensagem, simulando limite real de WhatsApp Business API.
RN04: Tools são segregadas por permissão — leitura não exige confirmação; escrita exige.
RN05: Apenas dados sintéticos de candidatos são usados — nenhum dado real de pessoas.
Construção do zero
Modelagem de dados nova (candidatos, vagas, aplicações) em PostgreSQL.
Geração de dataset sintético de candidatos e vagas fictícias (com IA ou scripts).
API base da plataforma (Fastify ou Express, escrita nova).
Camada MCP expondo tools sobre essa API.
Simulação de envio de mensagem (mock de WhatsApp/Evolution API, sem integração real com número de produção).
Requisitos funcionais
RF01: Tool buscar_candidatos (filtros por vaga, status, score).
RF02: Tool buscar_vagas_ativas.
RF03: Tool enviar_mensagem_candidato com etapa de confirmação obrigatória.
RF04: Tool consultar_status_candidatura.
RF05: Resource MCP expondo lista de candidatos e vagas para contexto do modelo.
RF06: Prompt MCP pré-configurado, ex.: "triar candidatos para vaga X".
Requisitos não funcionais
RNF01: Latência de resposta por tool call abaixo de 2s.
RNF02: Autenticação via token para acesso ao servidor MCP.
Stack

MCP SDK (TypeScript), Fastify/Node, PostgreSQL, mock de API de mensageria.

Critério de aceite

Operar a plataforma via Claude Desktop/Cursor usando linguagem natural; confirmação humana funcionando; logs de auditoria visíveis.

Ângulo para LinkedIn

Vídeo curto mostrando o Claude Desktop operando um sistema construído do zero via MCP — conteúdo raro em português ainda.