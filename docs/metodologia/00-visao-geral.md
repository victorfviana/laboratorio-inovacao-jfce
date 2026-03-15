# Visão Geral da Metodologia LABI-JFCE

## Filosofia

Esta metodologia nasce da convergência de três pilares:

1. **Método Akita** -- Disciplina sobre intuição. O desenvolvedor define a arquitetura, a IA executa, e os testes garantem a integridade.
2. **Compliance Judicial** -- Todo produto deve respeitar a Resolução CNJ 332/2020, a LGPD, e os princípios éticos do uso de IA no Judiciário.
3. **Validação Rápida** -- Não gastar tempo, recurso ou dinheiro com algo que ninguém vai usar. Validar cedo e com frequência.

### Anti-Vibe-Coding

O termo "vibe coding" refere-se à prática de jogar prompts para a IA, aceitar o código gerado sem revisar, e programar por intuição. Esta metodologia é o oposto direto:

- Cada decisão de arquitetura é deliberada e documentada
- Cada feature tem testes escritos ANTES da implementação
- A IA é tratada como um programador júnior talentoso que precisa de supervisão sênior
- O CLAUDE.md funciona como a "memória" do projeto -- tudo que a IA precisa saber está documentado

### A Metáfora do Esqueleto

> O desenvolvedor entrega o esqueleto. A IA preenche com os órgãos.

Isso significa que o dev define: arquitetura, stack, estrutura de diretórios, convenções, padrões, regras de negócio, e limites. A IA implementa dentro desses limites, sempre validada por testes automatizados.

---

## As 9 Fases

```mermaid
graph TD
    subgraph "Planejamento"
        F1[1. Ideação e Discovery]
        F2[2. Especificação]
    end
    subgraph "Preparação"
        F3[3. Fundação Técnica]
    end
    subgraph "Construção"
        F4[4. TDD e Codificação]
        F5[5. Otimização]
        F6[6. Interface e UX]
    end
    subgraph "Entrega"
        F7[7. Deploy e Entrega]
        F8[8. Validação e Feedback]
    end
    subgraph "Sustentação"
        F9[9. Manutenção e Evolução]
    end

    F1 --> F2 --> F3 --> F4 --> F5 --> F6 --> F7 --> F8 --> F9
    F8 -.->|Novas features| F4
    F9 -.->|Evolução maior| F2
```

### Fase 1: Ideação e Discovery (1-2 dias)
Identificação do problema, brainstorming com IA, análise de viabilidade, e classificação de complexidade (Nível 1/2/3).

### Fase 2: Especificação (1-3 dias)
PRD (Product Requirements Document), modelagem de domínio, decisões de arquitetura, criação do CLAUDE.md, prototipação visual, e definição de histórias de usuário.

### Fase 3: Fundação Técnica (1 dia)
AI Jail (containerização Docker), setup do monorepo, configuração de ambiente, dependências externas, ferramentas de qualidade (linter, formatter, scanner de segurança).

### Fase 4: TDD e Codificação (2-5 dias)
Escrever testes primeiro (Red), implementar features com IA (Green), refatorar (Refactor). A IA como pair programmer no modelo XP: dev pensa, IA escreve.

### Fase 5: Otimização (1-2 dias)
Análise de performance, refatoração, auditoria de segurança, revisão de arquitetura, setup de jobs/filas, verificação LGPD.

### Fase 6: Interface e UX (1-3 dias)
Construção da interface de saída (frontend web, bot Discord, CLI, API, mobile, dashboard). A interface depende do público-alvo.

### Fase 7: Deploy e Entrega (1 dia)
Pipeline CI/CD (validadores, testes automatizados, scanners de segurança), configuração de servidor de produção, domínio, SSL, monitoramento.

### Fase 8: Validação e Feedback (1-2 semanas)
Testes internos, beta com servidores/magistrados, coleta de feedback estruturado, iteração.

### Fase 9: Manutenção e Evolução (contínuo)
Bug fixes, atualizações de segurança, novas features (retornando ao ciclo TDD), gestão de débito técnico.

---

## Extreme Programming Adaptado para IA

A metodologia adapta os princípios do XP (Extreme Programming) para o contexto de pair programming com IA:

| Princípio XP | Adaptação para IA |
|--------------|-------------------|
| **Pair Programming** | Dev pensa + IA escreve (via Claude Code no terminal) |
| **TDD** | Testes escritos antes de qualquer feature -- rede de segurança contra alucinações da IA |
| **Small Releases** | Commits frequentes com mensagens descritivas, features incrementais |
| **Continuous Integration** | Pre-commit hooks (linter, formatter, testes), CI pipeline no GitHub Actions |
| **Refactoring** | Sessões dedicadas de refatoração (Fase 5 e sprints semanais) |
| **Simple Design** | YAGNI -- não construir o que não foi pedido |
| **Collective Code Ownership** | CLAUDE.md como documentação viva acessível a todos (humanos e IA) |

### O Ciclo XP com IA

```
Planejamento → Design → Teste → Codificação → Revisão
     ↑                                            |
     └────────────────────────────────────────────┘
```

1. **Planejamento**: Definir o que será construído (histórias de usuário)
2. **Design**: Definir como será construído (arquitetura, CLAUDE.md)
3. **Teste**: Escrever os testes ANTES do código
4. **Codificação**: IA implementa, dev supervisiona
5. **Revisão**: Revisar, refatorar, atualizar CLAUDE.md

---

## Build to Earn vs Build to Learn

Conceito do Akita que distingue dois tipos de projeto:

| Aspecto | Build to Earn | Build to Learn |
|---------|---------------|----------------|
| **Objetivo** | Gerar valor/resultado para a JFCE | Aprendizado e experimentação da equipe |
| **Risco tolerável** | Baixo | Alto |
| **Tecnologias** | Estáveis e conhecidas | Novas, experimentais |
| **TDD** | Obrigatório | Recomendado |
| **Compliance** | Total | Simplificado |
| **Deploy** | Produção com CI/CD | Staging/local |

No contexto da JFCE:
- **Build to Earn**: Produtos que serão usados por servidores e magistrados no dia a dia
- **Build to Learn**: Protótipos e POCs para explorar novas tecnologias e abordagens

---

## Modelo de Sprint para Manutenção

Adaptado do modelo Akita para sprints semanais de manutenção e evolução:

| Dia | Papel | Atividades |
|-----|-------|------------|
| **Segunda** | PO (Product Owner) | Definir e priorizar features, criar histórias, implementar (~10 stories/dia) |
| **Terça** | QA (Quality Assurance) | Testes integrados, testes de regressão, validação de features |
| **Quarta** | Tech Lead | Refatoração, qualidade de código, pagamento de débito técnico |
| **Quinta** | DevOps | Deploy, staging, produção, monitoramento |
| **Sexta** | Pós-produção | Correção de bugs reportados, feedback de usuários |

---

## Pilares Técnicos

### CLAUDE.md como Memória do Projeto

O arquivo CLAUDE.md é o documento central que a IA consulta a cada sessão. Deve conter:

- Visão geral da arquitetura
- Stack tecnológica completa com versões
- Estrutura de diretórios detalhada
- Variáveis de ambiente
- Convenções de código e nomenclatura
- Convenções de teste
- Convenções de Git (commits, branches, PRs)
- Comandos comuns (build, test, lint, deploy)
- Problemas conhecidos e edge cases
- Restrições críticas (o que a IA NUNCA deve fazer)

Referência: O CLAUDE.md do projeto Acts do Akita tem 702 linhas.

### Monorepo

Benefícios no contexto de IA:

1. **Contexto compartilhado**: A IA enxerga todos os serviços e entende como se comunicam
2. **Refatoração multi-serviço**: Mudanças que afetam vários serviços são feitas de uma vez
3. **Testes cruzados**: Testes de integração entre serviços no mesmo repositório

### AI Jail (Isolamento)

Executar agentes de IA dentro de containers Docker para:

- Limitar acesso ao sistema de arquivos
- Prevenir vazamento de dados
- Proteger contra execução acidental de comandos destrutivos
- Manter o permission model do Claude Code ativo

---

## Integração com Compliance

Cada fase da metodologia tem pontos de verificação de compliance:

| Fase | Verificação de Compliance |
|------|--------------------------|
| 1. Ideação | Classificação de complexidade determina rigor de compliance |
| 2. Especificação | Identificar dados LGPD-sensíveis, requisitos CNJ |
| 3. Fundação | AI Jail configurado, dados sensíveis nunca em IA externa |
| 4. TDD | Testes incluem cenários de proteção de dados |
| 5. Otimização | Auditoria de segurança, scan de vulnerabilidades |
| 6. Interface | Acessibilidade, não expor dados sensíveis na UI |
| 7. Deploy | Dados em território nacional, SSL, logs de auditoria |
| 8. Validação | Supervisão humana conforme nível de criticidade |
| 9. Manutenção | Atualizações de compliance com novas resoluções |

---

## Ganhos Esperados

Com base nos resultados documentados do Método Akita:

- **Produtividade**: Ganhos de 3x a 10x em relação ao desenvolvimento tradicional
- **Qualidade**: Cobertura de testes como rede de segurança elimina bugs antes do deploy
- **Velocidade**: Projetos que levariam meses podem ser entregues em semanas
- **Segurança**: AI Jail + TDD + scanners eliminam classes inteiras de vulnerabilidades
- **Compliance**: Verificações integradas em cada fase garantem conformidade contínua
