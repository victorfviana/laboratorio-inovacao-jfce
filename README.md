# LABI-JFCE: Metodologia de Desenvolvimento de Produtos

**Laboratório de Inovação da Justiça Federal do Ceará**

Uma metodologia estruturada para o desenvolvimento de soluções inovadoras (apps, serviços, MVPs, SaaS) no âmbito da Justiça Federal, combinando o Método Akita (disciplina, TDD, arquitetura-first) com compliance judicial (Resolução CNJ 332/2020, LGPD).

---

## Filosofia Central

> O desenvolvedor é o arquiteto. A IA é o piloto. Os testes são a rede de segurança.

Esta metodologia é uma abordagem **anti-vibe-coding** que prioriza **disciplina sobre intuição**. Não se trata de jogar prompts para a IA e aceitar o que vier. Trata-se de engenharia de software rigorosa, potencializada por IA como par de programação.

---

## Ciclo de Vida do Produto

```mermaid
graph LR
    A[1. Ideação] --> B[2. Especificação]
    B --> C[3. Fundação Técnica]
    C --> D[4. TDD e Codificação]
    D --> E[5. Otimização]
    E --> F[6. Interface e UX]
    F --> G[7. Deploy e Entrega]
    G --> H[8. Validação e Feedback]
    H --> I[9. Manutenção e Evolução]
    H -.->|Novas features| D
    I -.->|Evolução| B
```

| Fase | Descrição | Duração Estimada |
|------|-----------|------------------|
| 1. Ideação e Discovery | Identificar o problema, brainstorming com IA, análise de viabilidade | 1-2 dias |
| 2. Especificação | PRD, modelagem de domínio, arquitetura, CLAUDE.md, protótipos | 1-3 dias |
| 3. Fundação Técnica | AI Jail (Docker), monorepo, configuração de ambiente, ferramentas de qualidade | 1 dia |
| 4. TDD e Codificação | Testes primeiro, depois implementação com IA como pair programmer | 2-5 dias |
| 5. Otimização | Performance, segurança, refatoração, auditoria LGPD | 1-2 dias |
| 6. Interface e UX | Frontend, bot, API, dashboard -- conforme o público-alvo | 1-3 dias |
| 7. Deploy e Entrega | CI/CD, staging, produção, monitoramento | 1 dia |
| 8. Validação e Feedback | Testes com usuários reais, coleta de feedback estruturado | 1-2 semanas |
| 9. Manutenção e Evolução | Bug fixes, atualizações de segurança, novas features | Contínuo |

---

## Classificador de Complexidade

Cada projeto é classificado no início para determinar o rigor aplicado em cada fase.

| Critério | Nível 1: MVP/Validação | Nível 2: Produto Interno | Nível 3: Sistema Crítico |
|----------|------------------------|--------------------------|--------------------------|
| **Objetivo** | Validar uma ideia rapidamente | Solução interna para servidores | Sistema que lida com dados processuais |
| **Dados sensíveis** | Não | Possivelmente | Sim |
| **Usuários** | Equipe interna | Servidores da JFCE | Magistrados, partes, público |
| **TDD** | Recomendado | Obrigatório | Obrigatório + cobertura mínima 80% |
| **Compliance CNJ** | Checklist simplificado | Checklist completo | Checklist + auditoria externa |
| **LGPD** | Verificação básica | Verificação completa | Verificação + DPO review |
| **Supervisão humana** | Review-on-exception | Review-before-publish | Full review obrigatório |
| **CI/CD** | Opcional | Obrigatório | Obrigatório + staging |
| **Segurança** | Básica | Scan de vulnerabilidades | Scan + auditoria + pentest |

---

## Estrutura do Repositório

```
laboratorio-inovacao-jfce/
├── README.md                          # Este arquivo
├── docs/
│   ├── metodologia/                   # As 9 fases da metodologia
│   │   ├── 00-visao-geral.md         # Visão geral e filosofia
│   │   ├── 01-ideacao-discovery.md   # Fase 1: Ideação
│   │   ├── 02-especificacao.md       # Fase 2: Especificação
│   │   ├── 03-fundacao-tecnica.md    # Fase 3: Fundação Técnica
│   │   ├── 04-tdd-codificacao.md     # Fase 4: TDD e Codificação
│   │   ├── 05-otimizacao.md          # Fase 5: Otimização
│   │   ├── 06-interface-ux.md        # Fase 6: Interface e UX
│   │   ├── 07-deploy-entrega.md      # Fase 7: Deploy
│   │   ├── 08-validacao-feedback.md  # Fase 8: Validação
│   │   └── 09-manutencao-evolucao.md # Fase 9: Manutenção
│   ├── governanca/                    # Framework de governança
│   │   ├── compliance-cnj-332.md     # Resolução CNJ 332/2020
│   │   ├── lgpd-protecao-dados.md    # LGPD e proteção de dados
│   │   ├── etica-ia-judiciario.md    # Ética no uso de IA
│   │   └── supervisao-humana.md      # Protocolo de supervisão
│   ├── templates/                     # Templates reutilizáveis
│   │   ├── prd-template.md           # Product Requirements Document
│   │   ├── spec-tecnica-template.md  # Especificação técnica
│   │   ├── claude-md-template.md     # Template para CLAUDE.md
│   │   ├── checklist-pre-deploy.md   # Checklist pré-deploy
│   │   └── retrospectiva-template.md # Retrospectiva de sprint
│   └── referencias/                   # Material de referência
│       ├── metodo-akita-sintese.md   # Síntese do Método Akita
│       ├── manual-ia-tribunais-sintese.md # Síntese do Manual IA
│       └── ferramentas-recomendadas.md    # Catálogo de ferramentas
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── novo-produto.md            # Template para propostas
│       └── bug-report.md             # Template para bugs
└── exemplos/
    └── projeto-modelo/
        └── CLAUDE.md                  # Exemplo de CLAUDE.md
```

---

## Como Começar

1. **Leia a visão geral** em `docs/metodologia/00-visao-geral.md`
2. **Identifique um problema** a ser resolvido
3. **Abra uma issue** usando o template "Novo Produto"
4. **Classifique a complexidade** (Nível 1, 2 ou 3)
5. **Siga as fases** sequencialmente, usando os templates disponíveis
6. **Use o CLAUDE.md de exemplo** como referência para seus projetos

---

## Referências Fundamentais

| Fonte | Contribuição para a Metodologia |
|-------|---------------------------------|
| **Método Akita** (Fábio Akita) | Disciplina, TDD como rede de segurança, arquitetura-first, AI Jail, CLAUDE.md, XP adaptado |
| **Manual da IA Generativa nos Tribunais** (Irving W. C. Holanda, ESMAT 2025) | Compliance CNJ 332/2020, ética, LGPD, supervisão humana, engenharia de prompts judicial |
| **Extreme Programming (XP)** | Pair programming (dev + IA), small releases, TDD, integração contínua |
| **Fluxo de Criação de Apps** | Pipeline de validação rápida: ideia, PRD, protótipo, build, deploy, feedback |

---

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).

---

*Desenvolvido pelo Laboratório de Inovação da Justiça Federal do Ceará (LABI-JFCE)*
