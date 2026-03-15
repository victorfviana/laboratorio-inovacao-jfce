# Especificação Técnica: [Nome do Produto]

**Data**: [YYYY-MM-DD]
**Autor**: [Nome]
**Versão**: 1.0

---

## 1. Visão Geral da Arquitetura

[Descreva a arquitetura de alto nível. Diagrama mermaid recomendado.]

```mermaid
graph TD
    A[Frontend] --> B[API Gateway]
    B --> C[Serviço 1]
    B --> D[Serviço 2]
    C --> E[(Banco de Dados)]
    D --> E
```

---

## 2. Stack Tecnológica

| Camada | Tecnologia | Versão | Justificativa |
|--------|-----------|--------|---------------|
| Frontend | [Ex: Next.js] | [Ex: 15.x] | [Por quê?] |
| Backend | [Ex: Go] | [Ex: 1.22] | [Por quê?] |
| Banco de dados | [Ex: PostgreSQL] | [Ex: 16] | [Por quê?] |
| Cache | [Ex: Redis] | [Ex: 7] | [Por quê?] |
| Infraestrutura | [Ex: Docker] | [Ex: 25] | [Por quê?] |

---

## 3. Modelagem de Domínio

### Entidades

| Entidade | Atributos | Relacionamentos |
|----------|-----------|-----------------|
| [Entidade 1] | id, nome, ... | has_many [Entidade 2] |
| [Entidade 2] | id, tipo, ... | belongs_to [Entidade 1] |

### Regras de Negócio

1. [RN-01]: [Descrição da regra]
2. [RN-02]: [Descrição da regra]

---

## 4. API Design

### Endpoints

| Método | Rota | Descrição | Autenticação |
|--------|------|-----------|-------------|
| GET | /api/v1/[recurso] | Listar | Sim |
| GET | /api/v1/[recurso]/:id | Detalhar | Sim |
| POST | /api/v1/[recurso] | Criar | Sim |
| PUT | /api/v1/[recurso]/:id | Atualizar | Sim |
| DELETE | /api/v1/[recurso]/:id | Remover | Sim + Admin |

---

## 5. Estrutura de Diretórios

```
projeto/
├── CLAUDE.md
├── docker-compose.yml
├── apps/
│   ├── web/              # Frontend
│   │   ├── src/
│   │   ├── tests/
│   │   └── package.json
│   └── api/              # Backend
│       ├── cmd/
│       ├── internal/
│       ├── tests/
│       └── go.mod
├── packages/
│   └── shared/           # Código compartilhado
└── scripts/
    └── setup.sh
```

---

## 6. Variáveis de Ambiente

| Variável | Descrição | Exemplo | Obrigatória |
|----------|-----------|---------|-------------|
| DATABASE_URL | Conexão com PostgreSQL | postgresql://... | Sim |
| REDIS_URL | Conexão com Redis | redis://localhost:6379 | Sim |
| API_SECRET | Secret para JWT | [gerado] | Sim |
| NODE_ENV | Ambiente | development | Sim |

---

## 7. Decisões de Arquitetura (ADRs)

### ADR-001: [Título da decisão]
- **Status**: Aceita
- **Contexto**: [Situação que levou à decisão]
- **Decisão**: [O que foi decidido]
- **Consequências**: [Impactos positivos e negativos]

---

## 8. Requisitos de Segurança

- [ ] Autenticação via [JWT/Session/OAuth]
- [ ] Autorização por papel (RBAC)
- [ ] Dados sensíveis criptografados (AES-256)
- [ ] HTTPS obrigatório
- [ ] Rate limiting em endpoints públicos
- [ ] Proteção contra SQL injection (queries parametrizadas)
- [ ] Proteção contra XSS (sanitização de inputs)
- [ ] CORS configurado restritivamente

---

## 9. Estratégia de Testes

| Tipo | Framework | Cobertura Alvo | O que Testa |
|------|-----------|---------------|-------------|
| Unitário | [Jest/testing] | 80% | Funções isoladas, regras de negócio |
| Integração | [Supertest/httptest] | Endpoints | Fluxos entre serviços |
| E2E | [Playwright/Cypress] | Fluxos críticos | Jornadas do usuário |

---

## 10. Plano de Deploy

| Ambiente | URL | Quando Deploya | Aprovação |
|----------|-----|---------------|-----------|
| Development | localhost | Automático | Nenhuma |
| Staging | staging.[dominio] | Push em develop | CI verde |
| Produção | [dominio] | Push em main | CI verde + review |
