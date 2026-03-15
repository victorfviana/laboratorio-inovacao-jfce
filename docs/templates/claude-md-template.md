# CLAUDE.md Template

> Este arquivo é a "memória" do projeto para agentes de IA. Quanto mais detalhado, melhores os resultados. Referência: o CLAUDE.md do projeto Acts do Akita tem 702 linhas.

---

```markdown
# [Nome do Projeto]

## Visão Geral

[Descrição do projeto em 2-3 parágrafos. O que faz, para quem, por quê.]

## Arquitetura

### Serviços

| Serviço | Responsabilidade | Porta | Linguagem |
|---------|-----------------|-------|-----------|
| web | Frontend da aplicação | 3000 | TypeScript/Next.js |
| api | Backend/API REST | 8080 | Go |
| worker | Processamento assíncrono | - | Go |

### Comunicação entre Serviços

- web -> api: HTTP REST (JSON)
- api -> worker: Fila (Redis/SQS)
- api -> db: SQL (PostgreSQL)

### Diagrama

[Descrever ou incluir diagrama ASCII da arquitetura]

## Stack Tecnológica

| Tecnologia | Versão | Uso |
|-----------|--------|-----|
| Next.js | 15.x | Frontend, SSR |
| Go | 1.22 | Backend API |
| PostgreSQL | 16 | Banco de dados principal |
| Redis | 7 | Cache e filas |
| Docker | 25 | Containerização |
| Tailwind CSS | 4.x | Estilização |
| shadcn/ui | latest | Componentes UI |

## Estrutura de Diretórios

```
projeto/
├── CLAUDE.md                    # Este arquivo
├── docker-compose.yml           # Orquestração de serviços
├── apps/
│   ├── web/                     # Frontend Next.js
│   │   ├── src/
│   │   │   ├── app/            # App Router (pages)
│   │   │   ├── components/     # Componentes React
│   │   │   │   ├── ui/        # Componentes base (shadcn)
│   │   │   │   └── features/  # Componentes de feature
│   │   │   ├── lib/           # Utilitários e helpers
│   │   │   ├── hooks/         # React hooks customizados
│   │   │   └── types/         # TypeScript types
│   │   ├── tests/
│   │   └── package.json
│   └── api/                     # Backend Go
│       ├── cmd/
│       │   └── server/         # Entrypoint
│       ├── internal/
│       │   ├── handlers/       # HTTP handlers
│       │   ├── services/       # Lógica de negócio
│       │   ├── models/         # Modelos de dados
│       │   ├── repository/     # Acesso a dados
│       │   └── middleware/     # Middlewares HTTP
│       ├── tests/
│       └── go.mod
├── packages/
│   └── shared/                  # Tipos e utilidades compartilhadas
├── migrations/                  # Migrations do banco de dados
├── scripts/
│   ├── setup.sh                # Setup do ambiente
│   └── seed.sh                 # Seed de dados
└── .github/
    └── workflows/
        └── ci.yml              # Pipeline CI/CD
```

## Variáveis de Ambiente

| Variável | Descrição | Padrão Dev | Obrigatória |
|----------|-----------|-----------|-------------|
| DATABASE_URL | String de conexão PostgreSQL | postgresql://dev:dev@localhost:5432/projeto_dev | Sim |
| REDIS_URL | String de conexão Redis | redis://localhost:6379 | Sim |
| API_SECRET | Secret para assinar JWTs | dev-secret-change-in-prod | Sim |
| API_PORT | Porta do servidor API | 8080 | Não |
| NODE_ENV | Ambiente do Next.js | development | Sim |
| LOG_LEVEL | Nível de log | debug | Não |

## Convenções de Código

### Go (Backend)

- Seguir o padrão da standard library
- Nomes de pacotes em lowercase, sem underscores
- Erros sempre tratados explicitamente (nunca _ = err)
- Interfaces pequenas (1-3 métodos)
- Testes no mesmo pacote (_test.go)

### TypeScript (Frontend)

- Componentes em PascalCase: `UserProfile.tsx`
- Hooks em camelCase com prefixo "use": `useAuth.ts`
- Types/Interfaces em PascalCase: `type UserData = {...}`
- Server Components por padrão, Client Components com "use client"
- Props definidas com TypeScript interfaces

### CSS

- Tailwind CSS para estilização
- Classes utilitárias inline
- Componentes shadcn/ui para elementos base
- Sem CSS modules ou styled-components

## Convenções de Teste

### Framework

- Go: `testing` + `testify/assert`
- Frontend: Jest + React Testing Library

### Como Rodar

```bash
# Todos os testes
make test

# Testes do backend
cd apps/api && go test ./...

# Testes do frontend
cd apps/web && npm test

# Com cobertura
cd apps/api && go test -cover ./...
cd apps/web && npm test -- --coverage
```

### Cobertura Mínima

- Backend: 80%
- Frontend: 70%

### Padrão

- Cada feature deve ter testes ANTES da implementação (TDD)
- Testes unitários para lógica de negócio
- Testes de integração para handlers/endpoints
- Nomes descritivos: `TestBusca_DeveRetornarResultadosOrdenados`

## Convenções de Git

### Commits

Formato: Conventional Commits

```
tipo(escopo): descrição curta

Corpo opcional explicando o porquê.
```

Tipos: feat, fix, test, refactor, docs, chore, ci

### Branches

- `main`: produção
- `develop`: desenvolvimento
- `feature/nome-da-feature`: features
- `fix/nome-do-fix`: correções
- `hotfix/nome`: correções urgentes em produção

### Pull Requests

- Título segue formato de commit
- Descrição inclui: O que, Por que, Como testar
- Requer pelo menos 1 review
- CI deve estar verde

## Comandos Comuns

```bash
# Setup inicial
make setup          # ou ./scripts/setup.sh

# Desenvolvimento
make dev            # Sobe todos os serviços
make dev-api        # Sobe só o backend
make dev-web        # Sobe só o frontend

# Testes
make test           # Roda todos os testes
make test-api       # Testes do backend
make test-web       # Testes do frontend
make test-coverage  # Testes com cobertura

# Qualidade
make lint           # Roda linter
make format         # Formata código
make security       # Scan de segurança

# Banco de dados
make db-migrate     # Roda migrations
make db-seed        # Popula com dados de teste
make db-reset       # Reseta o banco

# Deploy
make build          # Build de produção
make deploy-staging # Deploy para staging
make deploy-prod    # Deploy para produção
```

## IMPORTANTE

### O que a IA NUNCA deve fazer

- NUNCA expor dados pessoais em logs, responses ou erros
- NUNCA hardcodar secrets ou API keys no código
- NUNCA aceitar input do usuário sem sanitização
- NUNCA fazer queries SQL sem parametrização
- NUNCA comitar arquivos .env ou credentials
- NUNCA pular testes ao implementar features

### Restrições de Compliance

- Dados pessoais devem ser criptografados no banco
- Toda comunicação externa deve usar HTTPS
- Logs não podem conter CPF, nome completo ou dados financeiros
- Acessos devem ser registrados em trilha de auditoria

### Problemas Conhecidos

- [Descrever edge cases, bugs conhecidos, limitações]

### Decisões Importantes

- [Registrar decisões arquiteturais importantes e o motivo]
```
