# Fase 3: Fundação Técnica

**Duração estimada**: 1 dia
**Objetivo**: Preparar toda a infraestrutura técnica antes de escrever qualquer código de negócio.

---

## Propósito

Nenhum código de feature é escrito nesta fase. O foco é construir a base sólida sobre a qual tudo será construído: ambiente isolado, repositório estruturado, ferramentas de qualidade configuradas, e CLAUDE.md detalhado.

---

## Processo

### 1. AI Jail -- Isolamento do Ambiente

Executar agentes de IA dentro de containers Docker para segurança:

**Por que isolar:**
- Prevenir acesso indevido ao sistema de arquivos da máquina
- Evitar vazamento acidental de dados sensíveis
- Proteger contra comandos destrutivos (`rm -rf /`, vazamento de chaves)
- Manter o princípio de menor privilégio

**Setup básico:**

```dockerfile
# Dockerfile.dev
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    curl git nodejs npm python3 \
    && rm -rf /var/lib/apt/lists/*

# Instalar Claude Code
RUN npm install -g @anthropic-ai/claude-code

WORKDIR /workspace
```

```yaml
# docker-compose.dev.yml
services:
  dev:
    build:
      context: .
      dockerfile: Dockerfile.dev
    volumes:
      - ./:/workspace
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
    # Sem acesso à rede do host
    network_mode: bridge
```

**Permission Model do Claude Code:**
- Manter o modo de permissões ativo
- Sempre revisar antes de aprovar comandos
- Nunca conceder "full access"

### 2. Estrutura do Repositório (Monorepo)

Criar a estrutura do monorepo conforme definido na Fase 2:

```
projeto/
├── CLAUDE.md              # Memória do projeto para IA
├── README.md              # Documentação geral
├── docker-compose.yml     # Orquestração de serviços
├── .github/
│   └── workflows/
│       └── ci.yml         # Pipeline CI/CD
├── apps/
│   ├── web/               # Frontend
│   ├── api/               # Backend/API
│   └── bot/               # Bot (se aplicável)
├── packages/
│   └── shared/            # Código compartilhado
├── scripts/
│   └── setup.sh           # Script de setup
└── tests/
    ├── unit/              # Testes unitários
    └── integration/       # Testes de integração
```

**Benefícios do monorepo para IA:**
1. **Contexto compartilhado**: A IA enxerga todos os serviços
2. **Refatoração multi-serviço**: Renomear um campo em todos os serviços de uma vez
3. **Testes cruzados**: Testes de integração entre serviços

### 3. Configuração de Ambiente

**Variáveis de ambiente:**
```env
# .env.example (NUNCA comitar o .env real)
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname
REDIS_URL=redis://localhost:6379
API_KEY=your_api_key_here
NODE_ENV=development
```

**Docker Compose para serviços:**
```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: projeto_dev
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

### 4. Dependências Externas

Documentar e configurar todas as dependências:

| Dependência | Propósito | Configuração |
|-------------|-----------|-------------|
| Banco de dados | Persistência | Docker Compose |
| Cache (Redis) | Performance | Docker Compose |
| APIs de terceiros | Integrações | Chaves no .env |
| IA (Claude API) | Funcionalidades IA | API key segura |

### 5. CLAUDE.md Detalhado

Expandir o CLAUDE.md criado na Fase 2 com informações técnicas de implementação:

- Adicionar comandos de setup (`npm install`, `docker-compose up`, etc.)
- Documentar como rodar cada serviço individualmente
- Adicionar seção de troubleshooting
- Detalhar a estrutura de diretórios real (não apenas a planejada)

### 6. Ferramentas de Qualidade

Configurar antes de qualquer código:

**Linter e Formatter:**
```json
// .eslintrc.json (exemplo para Node.js)
{
  "extends": ["eslint:recommended"],
  "rules": {
    "no-unused-vars": "error",
    "no-console": "warn"
  }
}
```

**Pre-commit hooks (Git):**
```bash
# .husky/pre-commit
npm run lint
npm run test
```

**Scanner de segurança:**
- Node.js: `npm audit`
- Ruby: Brakeman + Bundle Audit
- Python: Bandit + Safety
- Go: `govulncheck`

**Cobertura de testes:**
- Configurar ferramenta de cobertura desde o início
- Definir threshold mínimo (recomendado: 80% para Nível 2/3)

---

## Checklist de Conclusão

- [ ] Container Docker configurado e funcionando (AI Jail)
- [ ] Repositório monorepo criado com estrutura definida
- [ ] Docker Compose com todos os serviços de infraestrutura
- [ ] `.env.example` documentado (`.env` real no `.gitignore`)
- [ ] Dependências externas configuradas e testadas
- [ ] CLAUDE.md atualizado com informações de setup
- [ ] Linter configurado e funcionando
- [ ] Formatter configurado e funcionando
- [ ] Pre-commit hooks instalados
- [ ] Scanner de segurança configurado
- [ ] Ferramenta de cobertura de testes configurada
- [ ] `.gitignore` completo (incluindo `.env`, `node_modules`, etc.)
- [ ] Primeiro commit realizado: "chore: setup inicial do projeto"

---

## Próxima Fase

Com a fundação técnica pronta, avançar para a [Fase 4: TDD e Codificação](04-tdd-codificacao.md).
