# Design Spec: Metodologia de Desenvolvimento de Produtos — LABI-JFCE

**Data:** 2026-03-15
**Autor:** Victor (LABI-JFCE) + Claude Code
**Status:** Aprovado

---

## 1. Visão Geral

O LABI-JFCE (Laboratório de Inovação da Justiça Federal do Ceará) precisa de uma metodologia estruturada para criar produtos digitais — apps, serviços, SaaS, MVPs — que atendam às necessidades dos servidores, magistrados e cidadãos do judiciário federal.

A metodologia combina:
- **Método Akita** (anti-vibe-coding, TDD como rede de segurança, CLAUDE.md como memória, desapego)
- **Classificador de Complexidade** de 3 níveis (MVP, Produto Interno, Sistema Crítico)
- **Compliance judicial** (CNJ 332/2020, LGPD) integrado a cada fase
- **XP adaptado para IA** (pair programming com IA, sprints semanais)

## 2. Abordagem Escolhida

**Método Akita Adaptado** com elementos do classificador de complexidade:

- Dev é arquiteto, IA é piloto
- Testes são rede de segurança, não burocracia
- CLAUDE.md como memória persistente entre sessões
- Pipeline de 9 fases com rigor adaptável ao nível de complexidade
- Sprint semanal com papéis fixos (PO → QA → Tech Lead → DevOps → Retrospectiva)

## 3. Pipeline de 9 Fases

| # | Fase | Entregável | Agente |
|---|------|-----------|--------|
| 1 | Ideação/Discovery | Relatório de descoberta | descobridor-problemas |
| 2 | Especificação | PRD + Arquitetura | escritor-prd, arquiteto-solucao |
| 3 | Fundação Técnica | AI Jail (Docker), monorepo, CLAUDE.md | - (manual/assistido) |
| 4 | TDD/Codificação | Testes + Código | guardiao-tdd |
| 5 | Otimização | Performance + Segurança | - (manual/assistido) |
| 6 | Interface/UX | Frontend | - (/frontend-design skill) |
| 7 | Deploy/Entrega | Artefatos de produção | preparador-deploy |
| 8 | Validação/Feedback | Testes beta + Feedback | - (manual) |
| 9 | Manutenção/Evolução | Sprints de evolução | - (cíclico) |

## 4. Classificador de Complexidade

| Nível | Tipo | Rigor | Cobertura TDD | Compliance |
|-------|------|-------|---------------|------------|
| 1 | MVP/Validação | Leve | ≥ 60% | LGPD básica |
| 2 | Produto Interno | Intermediário | ≥ 80% | LGPD + CNJ 332 se IA |
| 3 | Sistema Crítico | Rigoroso | ≥ 90% | LGPD + CNJ 332 + Supervisão humana |

## 5. Arquitetura de Agentes

Baseada no padrão de duas camadas (inspirada no Sistema Marmelstein):

- **Camada 1 (Instruções):** Agentes em `.claude/agents/[categoria]/` definem capacidades atômicas
- **Camada 2 (Dados):** Workspace em `workspace/[produto]/` contém dados do produto específico
- **Orquestrador Cego:** Coordena sem executar, injeta caminhos, valida via sinalizadores

### Agentes Criados

| Agente | Categoria | Modelo | Função |
|--------|-----------|--------|--------|
| descobridor-problemas | ideacao | opus | Identifica e estrutura problemas |
| escritor-prd | especificacao | opus | Transforma descobertas em PRDs |
| arquiteto-solucao | especificacao | opus | Projeta arquitetura técnica |
| guardiao-tdd | qualidade | sonnet | Garante disciplina TDD |
| verificador-cnj | compliance | opus | Audita CNJ 332/LGPD |
| revisor-codigo | revisao | sonnet | Code review com foco em IA |
| advogado-diabo | revisao | opus | Questiona decisões e busca riscos |
| preparador-deploy | deploy | sonnet | Valida prontidão para deploy |

### Estrutura XML dos Agentes

Cada agente segue a estrutura:
```
YAML frontmatter → identidade → capacidade → contrato → restricoes →
contingencias → formato_saida → sinalizadores → instrucoes → exemplos
```

## 6. Comandos/Orquestradores

| Comando | Função |
|---------|--------|
| `/pipeline-produto <workspace>` | Pipeline completo de desenvolvimento |
| `/criar-agente <nome>` | Cria novo agente pelo template |

## 7. Documentação

11 documentos de metodologia cobrindo todas as 9 fases, 4 documentos de governança (CNJ 332, LGPD, ética, supervisão humana), 5 templates reutilizáveis, e 2 documentos de referência.

## 8. Fontes

- Transcrição "IA na programação - Vibe Coding" (Fabio Akita)
- Transcrição "Método Fabio Akita para programar com IA"
- Infográfico do Método Akita
- Fluxo para criação de apps (LABI-JFCE)
- Manual da Inteligência Artificial nos Tribunais (222 páginas, CNJ)

## 9. Próximos Passos

1. Invocar `/frontend-design` para design de interface do portal da metodologia
2. Criar plano de implementação detalhado
3. Comitar tudo no GitHub

---

*LABI-JFCE | Design Spec | 2026-03-15*
