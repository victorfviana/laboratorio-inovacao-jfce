# Fase 2: Especificação

**Duração estimada**: 1-3 dias (conforme complexidade)
**Objetivo**: Transformar a ideia em uma especificação técnica precisa que servirá de "esqueleto" para a IA preencher.

---

## Propósito

> O dev entrega o esqueleto. A IA preenche com os órgãos.

Esta fase é onde o desenvolvedor exerce sua função mais importante: **tomar decisões de arquitetura e domínio**. Sem essas decisões, a IA criará uma "big ball of mud" -- algo que funciona superficialmente mas não tem estrutura.

---

## Processo

### 1. Elaboração do PRD (Product Requirements Document)

Usar IA para ajudar a gerar o PRD, depois refinar manualmente:

1. Fornecer à IA o Problem Statement da Fase 1
2. Pedir para gerar requisitos funcionais e não-funcionais
3. Revisar criticamente: remover o que é YAGNI (You Ain't Gonna Need It)
4. Definir critérios de aceite para cada requisito
5. Priorizar (must-have, should-have, nice-to-have)

**Template disponível em**: `docs/templates/prd-template.md`

### 2. Modelagem de Domínio

Definir as entidades centrais do sistema:

- Entidades e seus atributos
- Relacionamentos entre entidades
- Regras de negócio
- Fluxos de dados
- Invariantes (regras que NUNCA podem ser violadas)

Exemplo para um sistema de gestão de processos:

```
Processo
├── número (único)
├── classe processual
├── partes[]
├── movimentações[]
└── status

Parte
├── nome
├── tipo (autor, réu, terceiro)
├── advogado
└── documentos[]
```

### 3. Decisões de Arquitetura

Documentar cada decisão técnica com justificativa:

| Decisão | Opções Consideradas | Escolha | Justificativa |
|---------|--------------------:|---------|---------------|
| Linguagem backend | Go, Node.js, Python | Go | Performance, tipagem estática, bom suporte a concorrência |
| Banco de dados | PostgreSQL, SQLite, MongoDB | PostgreSQL | Dados relacionais, robustez, suporte a full-text search |
| Frontend | Next.js, SvelteKit, HTMX | Next.js | Ecossistema maduro, SSR, comunidade ativa |
| Repositório | Monorepo, Multi-repo | Monorepo | Contexto compartilhado para IA, refatoração multi-serviço |

### 4. Criação do CLAUDE.md

O CLAUDE.md é o documento mais importante do projeto. É a "memória" que a IA consulta a cada sessão.

**Deve conter (referência: Akita usa 702 linhas):**

- Visão geral da arquitetura
- Stack tecnológica completa com versões
- Descrição de cada serviço e sua responsabilidade
- Todas as variáveis de ambiente
- Estrutura de diretórios detalhada
- Convenções de código (nomenclatura, padrões, organização)
- Convenções de teste (framework, como rodar, cobertura mínima)
- Convenções de Git (formato de commit, branches, PRs)
- Comandos comuns (build, test, lint, deploy)
- Restrições críticas (o que a IA NUNCA deve fazer)
- Problemas conhecidos e edge cases

**Template disponível em**: `docs/templates/claude-md-template.md`
**Exemplo completo em**: `exemplos/projeto-modelo/CLAUDE.md`

### 5. Prototipação Visual

Para projetos com interface visual:

1. Usar Stitch (Google) ou Figma para criar mockups das telas
2. Partir do PRD para gerar protótipos com IA
3. Validar com stakeholders (servidores, magistrados)
4. Iterar até aprovação

Para projetos sem interface visual (APIs, bots, CLIs):

1. Documentar a interface de entrada/saída
2. Definir formato das respostas
3. Criar exemplos de uso

### 6. Definição de Histórias de Usuário

Escrever histórias no formato:

```
Como [persona],
Quero [ação],
Para que [benefício].

Critérios de aceite:
- [ ] Critério 1
- [ ] Critério 2
```

Meta: ~10-20 histórias para um MVP, priorizadas por valor.

---

## Checkpoint de Compliance

Antes de avançar para a Fase 3, verificar:

- [ ] **LGPD**: Quais dados pessoais serão tratados? Como serão protegidos?
- [ ] **CNJ 332/2020**: O produto é compatível com os requisitos de transparência e auditabilidade?
- [ ] **Dados sensíveis**: Se o projeto lida com dados processuais, definir estratégia de anonimização
- [ ] **Supervisão humana**: Definir o nível de supervisão necessário (conforme classificação de complexidade)

---

## Outputs desta Fase

- [ ] **PRD completo** com requisitos funcionais, não-funcionais, e critérios de aceite
- [ ] **Modelo de domínio** com entidades, relacionamentos e regras de negócio
- [ ] **Decisões de arquitetura** documentadas com justificativas
- [ ] **CLAUDE.md** inicial do projeto (será expandido nas fases seguintes)
- [ ] **Protótipos visuais** ou documentação de interface
- [ ] **Histórias de usuário** priorizadas
- [ ] **Checkpoint de compliance** verificado

---

## Próxima Fase

Com a especificação completa e o CLAUDE.md criado, avançar para a [Fase 3: Fundação Técnica](03-fundacao-tecnica.md).
