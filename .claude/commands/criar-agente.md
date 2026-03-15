---
name: criar-agente
description: Cria um novo agente seguindo o template padronizado do LABI-JFCE
tools: Read Write
model: sonnet
---

# Criar Novo Agente — LABI-JFCE

> **Uso:** `/criar-agente <nome-do-agente>`

## Instruções

1. Ler o template em `.claude/spec/templates/agent-labi.md`
2. Perguntar ao usuário:
   - Qual a **categoria** do agente? (ideacao, especificacao, qualidade, compliance, revisao, deploy)
   - Qual a **capacidade** principal? (O QUE sabe fazer — verbo no infinitivo)
   - Qual o **tipo de tarefa**? (Jurídica → opus, Pesquisa → sonnet, Operacional → haiku)
3. Preencher o template com as informações fornecidas
4. Salvar em `.claude/agents/<categoria>/$ARGUMENTS.md`
5. Validar contra o checklist do template
