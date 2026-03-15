# Fase 7: Deploy e Entrega

**Duração estimada**: 1 dia
**Objetivo**: Construir a esteira de CI/CD e realizar o deploy em produção.

---

## Propósito

O deploy não é "subir para o servidor". É construir uma esteira automatizada que garante que apenas código validado, testado e seguro chega à produção.

---

## Processo

### 1. Pipeline CI (Integração Contínua)

Configurar GitHub Actions (ou equivalente) com as seguintes etapas:

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Lint
        run: npm run lint

      - name: Format check
        run: npm run format:check

      - name: Security scan
        run: npm audit --production

      - name: Unit tests
        run: npm test -- --coverage

      - name: Integration tests
        run: npm run test:integration

      - name: Coverage threshold
        run: |
          # Verificar cobertura mínima
          npx nyc check-coverage --lines 80
```

**Etapas obrigatórias por nível:**

| Etapa | Nível 1 | Nível 2 | Nível 3 |
|-------|---------|---------|---------|
| Linter | Sim | Sim | Sim |
| Formatter | Sim | Sim | Sim |
| Testes unitários | Sim | Sim | Sim |
| Testes de integração | Opcional | Sim | Sim |
| Scan de segurança | Opcional | Sim | Sim |
| Auditoria de dependências | Opcional | Sim | Sim |
| Cobertura mínima | Não | 80% | 90% |
| Scan de vulnerabilidades | Não | Sim | Sim |
| Review obrigatório | Não | 1 revisor | 2 revisores |

### 2. Pipeline CD (Entrega Contínua)

```yaml
  deploy-staging:
    needs: quality
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to staging
        run: |
          # Deploy para ambiente de staging

  deploy-production:
    needs: quality
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: |
          # Deploy para produção
```

### 3. Opções de Hospedagem

| Plataforma | Tipo | Melhor Para | Consideração JFCE |
|------------|------|-------------|-------------------|
| **Vercel** | PaaS | Frontend (Next.js, React) | Dados fora do Brasil |
| **Cloudflare Pages** | PaaS | Sites estáticos, PWAs | CDN global |
| **Coolify** | Self-hosted | Controle total, dados no Brasil | Recomendado para Nível 3 |
| **VPS (Digital Ocean, AWS)** | IaaS | Backend, APIs, bancos | Escolher região São Paulo |
| **Infraestrutura JFCE** | On-premise | Sistemas críticos com dados processuais | Máxima segurança |

**Para Nível 3 (Sistema Crítico)**: Preferir hospedagem no Brasil ou on-premise para garantir soberania de dados conforme LGPD.

### 4. Configuração de Produção

- [ ] Domínio configurado com SSL (HTTPS obrigatório)
- [ ] Variáveis de ambiente de produção configuradas (nunca hardcoded)
- [ ] Logs configurados (sem dados pessoais nos logs)
- [ ] Backup automatizado do banco de dados
- [ ] Health check endpoint para monitoramento

### 5. Estratégia de Rollback

Documentar como reverter em caso de problemas:

1. Deploy via container: reverter para a imagem anterior
2. Deploy via Git: `git revert` no commit problemático, novo deploy
3. Banco de dados: migrations reversíveis, backups pré-deploy

### 6. Monitoramento Básico

Configurar alertas para:

- Aplicação offline (health check falha)
- Tempo de resposta acima do threshold
- Erros 5xx em produção
- Uso de disco/memória acima de 80%

---

## Checklist Pré-Deploy

Usar o template completo em `docs/templates/checklist-pre-deploy.md`.

Resumo:

- [ ] Todos os testes passando
- [ ] Scan de segurança limpo
- [ ] Code review aprovado
- [ ] CLAUDE.md atualizado
- [ ] Variáveis de ambiente configuradas
- [ ] Rollback plan documentado
- [ ] Monitoramento configurado
- [ ] Para Nível 2/3: compliance CNJ verificado
- [ ] Para Nível 3: aprovação de DPO (dados pessoais)

---

## Próxima Fase

Com o produto em produção, avançar para a [Fase 8: Validação e Feedback](08-validacao-feedback.md).
