# Fase 5: Otimização e Refatoração

**Duração estimada**: 1-2 dias
**Objetivo**: Melhorar performance, segurança e qualidade do código após as features estarem funcionando.

---

## Propósito

Na Fase 4, o foco é fazer funcionar. Na Fase 5, o foco é fazer funcionar **bem**. Não otimize prematuramente durante a codificação -- esta fase existe especificamente para isso.

---

## Processo

### 1. Análise de Performance

Identificar gargalos:

- Queries lentas ao banco de dados (usar EXPLAIN ANALYZE)
- Endpoints com tempo de resposta alto
- Chamadas de API externas que bloqueiam o fluxo
- Renderização lenta no frontend
- Consumo excessivo de memória

**Ação**: Instruir a IA a analisar o código e identificar pontos de otimização com base em métricas reais, não suposições.

### 2. Refatoração

Melhorar a estrutura sem alterar o comportamento:

| Problema | Ação |
|----------|------|
| Arquivo muito grande (>300 linhas) | Quebrar em módulos menores |
| Código duplicado | Extrair para função/serviço compartilhado |
| Função com muitas responsabilidades | Aplicar Single Responsibility Principle |
| Nomes pouco claros | Renomear para expressar intenção |
| Dependências desnecessárias | Remover imports e pacotes não utilizados |

**Regra**: Após cada refatoração, rodar todos os testes. Se qualquer teste quebrar, a refatoração está errada.

### 3. Auditoria de Segurança

Executar scanners automatizados:

| Stack | Ferramenta | Comando |
|-------|-----------|---------|
| Node.js | npm audit | `npm audit --production` |
| Ruby | Brakeman + Bundle Audit | `brakeman -q && bundle audit` |
| Python | Bandit + Safety | `bandit -r . && safety check` |
| Go | govulncheck | `govulncheck ./...` |

Verificar manualmente:
- [ ] SQL injection: todas as queries são parametrizadas?
- [ ] XSS: inputs do usuário são sanitizados?
- [ ] CSRF: tokens implementados em formulários?
- [ ] Autenticação: senhas hasheadas com bcrypt/argon2?
- [ ] Autorização: cada endpoint verifica permissões?
- [ ] Secrets: nenhuma chave hardcoded no código?

### 4. Revisão de Arquitetura

Comparar a implementação com a especificação:

- O código segue a arquitetura definida no CLAUDE.md?
- Houve drift arquitetural (desvio do planejado)?
- As decisões de arquitetura da Fase 2 ainda fazem sentido?

Se houve desvio, atualizar o CLAUDE.md para refletir a realidade.

### 5. Setup de Jobs e Filas

Para processamento assíncrono:

- Identificar operações que não precisam ser síncronas (envio de emails, geração de relatórios, processamento de documentos)
- Configurar sistema de filas (Active Job, Bull, Celery, etc.)
- Implementar retry e dead letter queues
- Adicionar testes para os jobs

### 6. Estratégia de Cache

Onde aplicável:

- Cache de queries frequentes (Redis)
- Cache de respostas de API (HTTP caching)
- Cache de assets estáticos (CDN)

### 7. Verificação LGPD

Revisão específica de proteção de dados:

- [ ] Dados pessoais criptografados no banco (at rest)
- [ ] Comunicações criptografadas (TLS/SSL)
- [ ] Logs não contêm dados pessoais
- [ ] Existe mecanismo para exclusão de dados (direito ao esquecimento)
- [ ] Existe registro de atividades de tratamento
- [ ] Dados são retidos apenas pelo tempo necessário

---

## Checklist de Conclusão

- [ ] Gargalos de performance identificados e resolvidos
- [ ] Código refatorado, arquivos grandes quebrados
- [ ] Auditoria de segurança executada (scanner limpo)
- [ ] Revisão manual de segurança completa
- [ ] Arquitetura alinhada com CLAUDE.md (ou CLAUDE.md atualizado)
- [ ] Jobs/filas configurados para operações assíncronas
- [ ] Cache implementado onde necessário
- [ ] Verificação LGPD completa
- [ ] Todos os testes continuam passando após otimizações

---

## Próxima Fase

Com o código otimizado e seguro, avançar para a [Fase 6: Interface e UX](06-interface-ux.md).
