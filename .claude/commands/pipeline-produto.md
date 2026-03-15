---
name: pipeline-produto
description: Pipeline completo de desenvolvimento de produto — da descoberta ao deploy
tools: Read Write Glob Grep Bash Agent
model: opus
---

# Pipeline de Desenvolvimento de Produto — LABI-JFCE

> **Uso:** `/pipeline-produto <caminho-do-workspace>`
>
> **Exemplo:** `/pipeline-produto workspace/relatorio-jf`

Este orquestrador executa o pipeline completo de desenvolvimento de produto do Laboratório de Inovação da JFCE, coordenando agentes especializados em sequência.

## Filosofia

**Orquestrador Cego:** Este comando coordena sem executar. Calcula contexto, injeta caminhos e valida outputs via sinalizadores. Os agentes fazem o trabalho real.

## Pré-requisitos

O workspace deve conter ao menos um dos seguintes:
- `problema.md` — Relato do problema a resolver (inicia da Fase 1)
- `descoberta.md` — Relatório de descoberta já feito (inicia da Fase 2)
- `prd.md` — PRD aprovado (inicia da Fase 3)

## Fases do Pipeline

```
Fase 1: DESCOBERTA     → descobridor-problemas    → descoberta.md
Fase 2: ESPECIFICAÇÃO  → escritor-prd             → prd.md
                       → arquiteto-solucao         → arquitetura.md
Fase 3: VALIDAÇÃO      → advogado-diabo           → questionamentos.md
                       → verificador-cnj           → compliance.md
Fase 4: FUNDAÇÃO       → guardiao-tdd             → testes/
Fase 5: REVISÃO        → revisor-codigo           → review.md
Fase 6: DEPLOY         → preparador-deploy        → deploy-report.md
```

## Execução

<instrucoes>
  <passo numero="1" nome="Validar workspace">
    Verificar que $ARGUMENTS é um caminho válido.
    Ler conteúdo do workspace para determinar fase de início.
    → Se tem `problema.md` → iniciar Fase 1.
    → Se tem `descoberta.md` → iniciar Fase 2.
    → Se tem `prd.md` → iniciar Fase 3.
    → Se nenhum → ERRO: "Workspace deve conter problema.md, descoberta.md ou prd.md"
  </passo>

  <passo numero="2" nome="Fase 1 — Descoberta" condicao="Se iniciando da Fase 1">
    <subagente tipo="DESCOBERTA">
      <instrucao>Read .claude/agents/ideacao/descobridor-problemas.md</instrucao>
      <entrada>Read $ARGUMENTS/problema.md</entrada>
      <saida>Write $ARGUMENTS/descoberta.md</saida>
      <validacao>Output contém [DESCOBERTA_INICIO] e [DESCOBERTA_FIM]</validacao>
    </subagente>
  </passo>

  <passo numero="3" nome="Fase 2 — Especificação">
    <subagente tipo="PRD">
      <instrucao>Read .claude/agents/especificacao/escritor-prd.md</instrucao>
      <entrada>Read $ARGUMENTS/descoberta.md</entrada>
      <saida>Write $ARGUMENTS/prd.md</saida>
      <validacao>Output contém [PRD_INICIO] e [PRD_FIM]</validacao>
    </subagente>

    <subagente tipo="ARQUITETURA">
      <instrucao>Read .claude/agents/especificacao/arquiteto-solucao.md</instrucao>
      <entrada>Read $ARGUMENTS/prd.md</entrada>
      <saida>Write $ARGUMENTS/arquitetura.md</saida>
      <validacao>Output contém [ARQUITETURA_INICIO] e [ARQUITETURA_FIM]</validacao>
    </subagente>
  </passo>

  <passo numero="4" nome="Fase 3 — Validação">
    Executar em PARALELO:

    <subagente tipo="ADVOGADO_DIABO">
      <instrucao>Read .claude/agents/revisao/advogado-diabo.md</instrucao>
      <entrada>Read $ARGUMENTS/prd.md E $ARGUMENTS/arquitetura.md</entrada>
      <saida>Write $ARGUMENTS/questionamentos.md</saida>
      <validacao>Output contém [DIABO_INICIO] e [DIABO_FIM]</validacao>
    </subagente>

    <subagente tipo="COMPLIANCE">
      <instrucao>Read .claude/agents/compliance/verificador-cnj.md</instrucao>
      <entrada>Read $ARGUMENTS/prd.md E $ARGUMENTS/arquitetura.md</entrada>
      <saida>Write $ARGUMENTS/compliance.md</saida>
      <validacao>Output contém [COMPLIANCE_INICIO] e [COMPLIANCE_FIM]</validacao>
    </subagente>

    → Se compliance REPROVADO → PARAR pipeline e notificar.
    → Se advogado-diabo confiança BAIXA → PAUSAR para revisão humana.
  </passo>

  <passo numero="5" nome="Fase 4 — Fundação TDD">
    <subagente tipo="TDD">
      <instrucao>Read .claude/agents/qualidade/guardiao-tdd.md</instrucao>
      <entrada>Read $ARGUMENTS/prd.md (requisitos funcionais)</entrada>
      <saida>Write $ARGUMENTS/testes/</saida>
      <validacao>Output contém [TDD_INICIO] e [TDD_FIM]</validacao>
    </subagente>
  </passo>

  <passo numero="6" nome="Fase 5 — Implementação e Revisão">
    Após implementação (manual ou assistida por IA):

    <subagente tipo="REVIEW">
      <instrucao>Read .claude/agents/revisao/revisor-codigo.md</instrucao>
      <entrada>Glob $ARGUMENTS/src/**/*</entrada>
      <saida>Write $ARGUMENTS/review.md</saida>
      <validacao>Output contém [REVIEW_INICIO] e [REVIEW_FIM]</validacao>
    </subagente>

    → Se REPROVADO → retornar para correção.
  </passo>

  <passo numero="7" nome="Fase 6 — Deploy">
    <subagente tipo="DEPLOY">
      <instrucao>Read .claude/agents/deploy/preparador-deploy.md</instrucao>
      <entrada>Read $ARGUMENTS/ (projeto completo)</entrada>
      <saida>Write $ARGUMENTS/deploy-report.md</saida>
      <validacao>Output contém [DEPLOY_INICIO] e [DEPLOY_FIM]</validacao>
    </subagente>

    → Se NÃO PRONTO → listar correções e retornar.
  </passo>

  <passo numero="8" nome="Relatório final">
    Compilar resultados de todas as fases em relatório consolidado.
    → Resumir status de cada fase.
    → Listar decisões pendentes.
    → Recomendar próximos passos.
    → Write $ARGUMENTS/relatorio-pipeline.md
  </passo>
</instrucoes>

## Notas

- Cada fase valida o output do agente via sinalizadores antes de prosseguir.
- O pipeline pode ser reiniciado a partir de qualquer fase.
- Outputs de fases anteriores são preservados no workspace.
- O orquestrador NUNCA modifica outputs dos agentes — apenas valida e encaminha.
