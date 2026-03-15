# Fase 9: Manutenção e Evolução

**Duração**: Contínua (ciclo de vida do produto)
**Objetivo**: Manter o produto saudável, seguro e em evolução constante.

---

## Propósito

O deploy não é o fim. É o início de um ciclo contínuo de manutenção, evolução e melhoria. Esta fase garante que o produto continue relevante, seguro e funcional.

---

## Atividades Contínuas

### 1. Bug Fixes e Hotfixes

- Sempre com testes primeiro (TDD mesmo para correções)
- Hotfixes: branch direto de `main`, merge de volta após correção
- Documentar a causa raiz no commit e no CLAUDE.md

### 2. Atualizações de Segurança

Frequência: **semanal** para scan, **imediata** para vulnerabilidades críticas

- Rodar `npm audit` / equivalente semanalmente
- Atualizar dependências com vulnerabilidades conhecidas
- Revisar novas CVEs relevantes para a stack

### 3. Evolução de Features

Novas funcionalidades seguem o ciclo completo da metodologia:

```
Nova demanda → Fase 1 (mini) → Fase 2 (mini) → Fase 4 (TDD) → Fase 5 → Deploy
```

Para features menores, as fases de ideação e especificação podem ser simplificadas, mas TDD é sempre obrigatório.

### 4. Monitoramento

Verificar regularmente:

- Disponibilidade (uptime)
- Tempo de resposta
- Erros em produção
- Uso de recursos (CPU, memória, disco)
- Adoção pelos usuários

### 5. Atualizações de Compliance

Acompanhar mudanças regulatórias:

- Novas resoluções do CNJ
- Atualizações da LGPD
- Recomendações do Comitê de IA do CNJ
- Novas diretrizes da JFCE

### 6. Documentação Viva

Manter atualizados:

- CLAUDE.md (refletir o estado real do projeto)
- PRD (novas features, features removidas)
- README (instruções de setup e uso)
- Changelog (registro de mudanças por versão)

### 7. Gestão de Débito Técnico

Sessões regulares de refatoração:

- Identificar código que ficou complexo demais
- Pagar débito técnico antes que acumule "juros"
- Com IA, débito técnico pode ser pago imediatamente -- não deixe acumular

---

## Modelo de Sprint Semanal

Adaptado do modelo Akita para manutenção contínua:

| Dia | Papel | Atividades |
|-----|-------|------------|
| **Segunda** | Product Owner | Priorizar backlog, definir features da semana, criar histórias |
| **Terça** | QA | Testes de regressão, testes de novas features, validação |
| **Quarta** | Tech Lead | Refatoração, code review, pagamento de débito técnico |
| **Quinta** | DevOps | Deploy para staging/produção, monitoramento, infraestrutura |
| **Sexta** | Pós-produção | Correção de bugs reportados, feedback de usuários, retrospectiva |

### Capacidade Estimada

Com IA como pair programmer:
- ~10 histórias de usuário por dia (features menores)
- ~2-3 features médias por dia
- ~1 feature grande por dia

### Retrospectiva Semanal

Toda sexta-feira, usando o template `docs/templates/retrospectiva-template.md`:

- O que funcionou bem esta semana?
- O que não funcionou?
- Lições aprendidas com a IA
- Ações de melhoria para a próxima semana

---

## Versionamento

Usar Semantic Versioning (SemVer):

```
MAJOR.MINOR.PATCH

Exemplo: 1.3.7

MAJOR: Mudanças incompatíveis (breaking changes)
MINOR: Novas funcionalidades (backwards compatible)
PATCH: Correções de bugs
```

### Changelog

Manter um CHANGELOG.md no repositório:

```markdown
## [1.2.0] - 2026-04-01
### Adicionado
- Busca por relevância com paginação
- Filtro por tribunal de origem

### Corrigido
- Erro de encoding em nomes com acentos

### Alterado
- Performance da query de busca (2x mais rápido)
```

---

## Critérios de Aposentadoria

Quando considerar desativar um produto:

- Adoção caiu abaixo de 10% dos usuários ativos
- Custo de manutenção supera o valor entregue
- Existe uma solução melhor (interna ou externa)
- Regulamentação proíbe o uso continuado
- Tecnologia base chegou ao fim de vida (EOL)

**Processo de aposentadoria:**
1. Comunicar usuários com antecedência (mínimo 30 dias)
2. Exportar dados dos usuários
3. Documentar lições aprendidas
4. Arquivar repositório (não deletar)

---

## Checklist Contínuo

**Semanal:**
- [ ] Scan de segurança executado
- [ ] Dependências atualizadas
- [ ] Bugs reportados triados
- [ ] Retrospectiva realizada

**Mensal:**
- [ ] Revisão de métricas de adoção
- [ ] Revisão de performance
- [ ] Verificação de compliance
- [ ] CLAUDE.md revisado e atualizado

**Trimestral:**
- [ ] Revisão estratégica do produto
- [ ] Avaliação de débito técnico acumulado
- [ ] Verificação de novas regulamentações
- [ ] Decisão: continuar, evoluir, ou aposentar
