# Fase 4: TDD e Codificação

**Duração estimada**: 2-5 dias
**Objetivo**: Escrever testes PRIMEIRO, depois implementar features com IA como pair programmer.

---

## Filosofia

> TDD é mais importante COM IA, não menos. Sem teste, cada mudança é uma aposta. Com 1300+ testes como rede de segurança, você pode confiar nas modificações da IA.

No vibe coding, erros só aparecem em produção. Com TDD, erros são eliminados antes do primeiro commit.

---

## O Ciclo Red-Green-Refactor

```mermaid
graph LR
    R[RED: Escrever teste que falha] --> G[GREEN: IA implementa para passar]
    G --> RF[REFACTOR: Limpar mantendo verde]
    RF --> R
```

### Red: Escrever o Teste Primeiro

1. Escolher uma história de usuário do backlog
2. Instruir a IA: "Escreva APENAS os testes para esta feature. NÃO implemente a feature."
3. Usar mocks para componentes que ainda não existem
4. Rodar os testes -- devem todos **falhar** (Red)

```
Prompt exemplo:
"Preciso de testes para a feature de busca de jurisprudência.
Cenários:
- Busca por termo retorna resultados ordenados por relevância
- Busca sem resultados retorna lista vazia com mensagem
- Busca com caracteres especiais é sanitizada
- Paginação funciona com 20 resultados por página
Escreva APENAS os testes. NÃO implemente a lógica de busca."
```

### Green: IA Implementa

1. Instruir a IA: "Agora implemente o código necessário para fazer todos os testes passarem."
2. A IA escreve o código de produção
3. Rodar os testes -- devem todos **passar** (Green)
4. Se algum teste falha: explicar o erro para a IA, não tocar no código manualmente

### Refactor: Limpar

1. Com todos os testes verdes, refatorar o código
2. Renomear variáveis, extrair funções, simplificar lógica
3. Rodar testes após cada mudança -- devem continuar verdes
4. Atualizar CLAUDE.md se necessário

---

## Pair Programming com IA (XP Adaptado)

| Papel | Quem | Responsabilidade |
|-------|------|------------------|
| **Quem pensa** | Desenvolvedor | Decisões de arquitetura, revisão, aprovação |
| **Quem escreve** | IA (Claude Code) | Geração de código, testes, refatoração |

### Regras do Pair Programming

1. **Use Claude Code no terminal** para acesso ao sistema de arquivos do projeto
2. **Mantenha o CLAUDE.md atualizado** com cada decisão e correção
3. **Quando a IA alucinar**: NÃO toque no código manualmente. Explique o erro e deixe a IA corrigir (conceito de "desapego" do Akita)
4. **Documente as correções** no CLAUDE.md para que a IA não repita o erro
5. **Interrompa a IA** quando ela entender errado. Corrija o rumo antes que vá longe demais

### O Conceito de Desapego

> Toda vez que a IA gerar algo errado, você NÃO pode colocar a mão no código. Você precisa explicar o erro para ela, e dessa forma ela é treinada a não repetir.

Isso é contraintuitivo para programadores experientes, mas fundamental para:
- Treinar a IA (via CLAUDE.md) a entender as convenções do projeto
- Manter consistência no estilo do código
- Evitar a tentação de "fazer na mão" e abandonar o processo

---

## Regras de Qualidade

### Commits

- **Nunca aceitar código sem teste**
- **Rodar todos os testes antes de cada commit**
- **Mensagens descritivas** (não "bug fix" ou "update")
- **Formato**: `tipo(escopo): descrição` (Conventional Commits)

```
feat(busca): implementar busca por relevância com paginação
test(busca): adicionar cenários de busca com caracteres especiais
fix(auth): corrigir validação de token expirado
refactor(api): extrair service de notificações do controller
```

### Pre-commit Hooks

Configurar hooks que rodam automaticamente:

```bash
# Antes de cada commit:
1. Linter (código limpo)
2. Formatter (código formatado)
3. Testes unitários (tudo passando)
4. Scan de segurança (sem vulnerabilidades)
```

Se qualquer etapa falhar, o commit é bloqueado.

### Cobertura de Testes

| Nível de Complexidade | Cobertura Mínima |
|----------------------|------------------|
| Nível 1 (MVP) | 60% |
| Nível 2 (Produto Interno) | 80% |
| Nível 3 (Sistema Crítico) | 90% |

---

## Adaptação por Nível de Complexidade

### Nível 1 (MVP/Validação)

- TDD recomendado mas não obrigatório
- Foco em testes das funcionalidades core
- Pode usar abordagem mais ágil: prototipar com IA, depois adicionar testes
- Aceitar cobertura menor em código de interface

### Nível 2 (Produto Interno)

- TDD obrigatório para toda lógica de negócio
- Testes de integração para endpoints da API
- Cobertura mínima de 80%
- Code review antes de merge

### Nível 3 (Sistema Crítico)

- TDD obrigatório para TODO o código
- Testes de integração completos
- Testes de segurança (sanitização, autenticação, autorização)
- Testes de compliance (dados LGPD-sensíveis tratados corretamente)
- Cobertura mínima de 90%
- Code review + aprovação de dois revisores

---

## Checkpoint de Compliance

Durante a codificação, verificar continuamente:

- [ ] Dados pessoais NUNCA são logados em texto plano
- [ ] Autenticação e autorização implementadas corretamente
- [ ] Dados sensíveis são criptografados (at rest e in transit)
- [ ] Nenhum dado processual é enviado para APIs externas de IA
- [ ] Supervisão humana está implementada conforme o nível de criticidade
- [ ] Testes incluem cenários de proteção de dados

---

## Checklist de Conclusão

- [ ] Todas as histórias de usuário implementadas
- [ ] Todos os testes passando (100% green)
- [ ] Cobertura de testes acima do threshold definido
- [ ] Pre-commit hooks funcionando
- [ ] CLAUDE.md atualizado com todas as decisões e correções
- [ ] Nenhum TODO/FIXME crítico no código
- [ ] Commits com mensagens descritivas no formato Conventional Commits

---

## Próxima Fase

Com features implementadas e testes verdes, avançar para a [Fase 5: Otimização](05-otimizacao.md).
