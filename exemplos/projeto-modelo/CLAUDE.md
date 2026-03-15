# CLAUDE.md — JurisBusca JFCE

> Arquivo de memória do projeto para Claude Code. Deve ser atualizado a cada sessão.
> Baseado no Método Akita: CLAUDE.md é a memória persistente entre sessões.

---

## Contexto do Projeto

**Nome:** JurisBusca
**Descrição:** Motor de busca inteligente de jurisprudência para a Justiça Federal do Ceará
**Nível de Complexidade:** Nível 2 (Produto Interno)
**Equipe:** LABI-JFCE
**Início:** 2026-03-10
**Status:** Em desenvolvimento (Sprint 2)

---

## Problema que Resolve

Servidores e magistrados gastam em média 45 minutos por pesquisa de jurisprudência, consultando múltiplos sistemas (PJe, CJF, BNP) manualmente. JurisBusca unifica essas fontes em uma interface única com busca semântica.

---

## Comandos de Desenvolvimento

### Setup

```bash
# Clonar e configurar ambiente
git clone https://github.com/labi-jfce/jurisbusca.git
cd jurisbusca
docker compose up -d  # Sobe PostgreSQL + Redis

# Instalar dependências
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Configurar ambiente
cp .env.example .env
# Editar .env com credenciais locais
```

### Testes (TDD — SEMPRE rodar antes de implementar)

```bash
# Rodar todos os testes
pytest

# Testes com cobertura
pytest --cov=src --cov-report=html

# Testes de um módulo específico
pytest tests/test_busca_semantica.py -v

# Testes de integração (requer Docker)
pytest tests/integration/ -v --timeout=30
```

### Lint e Formatação

```bash
ruff check src/
ruff format src/
mypy src/
```

### Servidor de Desenvolvimento

```bash
uvicorn src.main:app --reload --port 8000
```

---

## Arquitetura

```
jurisbusca/
├── src/
│   ├── main.py              # FastAPI app entry point
│   ├── api/
│   │   ├── routes/           # Endpoints REST
│   │   └── deps.py           # Dependências (auth, db)
│   ├── core/
│   │   ├── config.py         # Settings via pydantic-settings
│   │   └── security.py       # Auth JFCE (SSO)
│   ├── domain/
│   │   ├── models/           # Entidades de domínio
│   │   └── services/         # Lógica de negócio
│   ├── infra/
│   │   ├── database/         # SQLAlchemy + migrations
│   │   ├── cache/            # Redis
│   │   └── connectors/       # PJe, CJF, BNP
│   └── search/
│       ├── engine.py         # Motor de busca unificado
│       ├── semantic.py       # Busca semântica (embeddings)
│       └── ranking.py        # Rankeamento de resultados
├── tests/
│   ├── unit/
│   ├── integration/
│   └── conftest.py           # Fixtures compartilhadas
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── requirements-dev.txt
```

### Decisões Arquiteturais (ADRs)

| ADR | Decisão | Motivo |
|-----|---------|--------|
| ADR-001 | FastAPI | Async nativo, OpenAPI automático, tipagem forte |
| ADR-002 | PostgreSQL + pgvector | Busca vetorial nativa para semântica |
| ADR-003 | Redis para cache | Resultados de busca em fontes externas são cacheados por 1h |
| ADR-004 | Conectores como adaptadores | Cada fonte (PJe, CJF, BNP) é um adaptador isolado |

---

## Convenções

### Código

- **Linguagem:** Python 3.12
- **Estilo:** PEP 8 via Ruff
- **Tipagem:** Tipagem estrita com mypy
- **Nomenclatura:** snake_case para código, kebab-case para arquivos MD
- **Testes:** pytest, fixtures em conftest.py, banco real (não mock)
- **Commits:** Conventional Commits em português

### Branches

- `main` — produção, protegida
- `develop` — integração
- `feat/xxx` — features
- `fix/xxx` — correções
- `hotfix/xxx` — urgências em produção

---

## Compliance

- **CNJ 332/2020:** Não se aplica diretamente (busca, não decisão com IA)
- **LGPD:** Dados de busca são logados anonimizados. Sem dados pessoais em cache.
- **Acessibilidade:** WCAG 2.1 AA para interface web

---

## Estado Atual (atualizar a cada sessão)

### Sprint 2 — Busca Semântica

**Concluído:**
- [x] Conectores PJe e CJF funcionando
- [x] API de busca textual implementada
- [x] Testes unitários: 94% cobertura no core
- [x] Docker compose para dev environment

**Em andamento:**
- [ ] Integração pgvector para busca semântica
- [ ] Geração de embeddings dos documentos indexados
- [ ] Endpoint de busca semântica

**Próximo sprint:**
- [ ] Conector BNP
- [ ] Interface web (a definir: dashboard ou CLI)
- [ ] Cache Redis para resultados de fontes externas

### Bugs Conhecidos

- Conector PJe timeout em buscas > 1000 resultados (issue #14)
- Encoding incorreto em documentos anteriores a 2015 (issue #18)

### Dívida Técnica

- Conector CJF não tem retry/circuit breaker
- Falta .env.example documentado
- Migration inicial não tem rollback

---

## Regras de Ouro

1. **TDD SEMPRE** — Escreva o teste antes. Se o teste não existir, o código não existe.
2. **Desapego** — Não se apegue ao código gerado. Se o teste falhar, reescreva sem culpa.
3. **Banco real nos testes** — NUNCA use mock para PostgreSQL. Use banco de teste real.
4. **Um commit por feature** — Commits atômicos com mensagem descritiva.
5. **CLAUDE.md atualizado** — Atualize o estado atual ao final de cada sessão.

---

*JurisBusca | LABI-JFCE | Nível 2 | Sprint 2 | 2026*
