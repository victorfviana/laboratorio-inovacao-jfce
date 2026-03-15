# Catálogo de Ferramentas Recomendadas

## IA para Código

| Ferramenta | Tipo | Recomendação | Observações |
|-----------|------|-------------|-------------|
| **Claude Code** | Agente CLI | Principal | Melhor tool calling, permission model, CLAUDE.md nativo |
| **Codex** (OpenAI) | Agente CLI | Complementar | Bom para experimentos e "pensar fora da caixa" |
| **Cursor** | IDE com IA | Alternativa | Paradigma anterior ao CLI, mas funcional |
| **Antigravity** (Google) | Agente | Alternativa | Incluso no pacote Google |

## Modelos de IA

| Modelo | Provedor | Uso Recomendado |
|--------|----------|----------------|
| **Claude Opus 4.6** | Anthropic | Tarefas complexas, arquitetura, raciocínio |
| **Claude Sonnet 4.6** | Anthropic | Codificação diária, pair programming |
| **GPT 5.x** | OpenAI | Alternativa, experimentos |
| **Qwen 3** | Alibaba | Modelos locais (7B-30B), dados sensíveis |

## Prototipação

| Ferramenta | Uso | Grátis? |
|-----------|-----|---------|
| **Figma** | Design de interfaces, mockups | Sim (básico) |
| **Stitch** (Google) | Geração de telas com IA a partir de texto | Sim |

## Build com IA (Nível 1/MVPs)

| Ferramenta | Tipo | Melhor Para |
|-----------|------|-------------|
| **Lovable** | Web builder com IA | Sites e apps web rápidos |
| **Replit** | IDE online com IA | Protótipos, mobile |
| **Flutterflow** | Builder visual | Apps mobile |

## Versionamento

| Ferramenta | Uso |
|-----------|-----|
| **GitHub** | Repositórios, Issues, PRs, CI/CD, Projects |

## Deploy

| Plataforma | Tipo | Melhor Para | Dados no Brasil? |
|------------|------|-------------|:-:|
| **Vercel** | PaaS | Frontend Next.js/React | Não |
| **Cloudflare Pages** | PaaS | Sites estáticos, PWAs | Não (CDN global) |
| **GitHub Pages** | PaaS | Sites estáticos simples | Não |
| **Coolify** | Self-hosted | Controle total | Sim (sua VPS) |
| **VPS (Digital Ocean)** | IaaS | Backend, APIs, bancos | Sim (escolher região) |
| **AWS (sa-east-1)** | IaaS | Tudo, região São Paulo | Sim |
| **Kamal** | Deploy tool | Deploy automatizado Rails | Depende do servidor |

## CI/CD

| Ferramenta | Uso |
|-----------|-----|
| **GitHub Actions** | Pipeline de CI/CD integrado ao GitHub |

## Containerização

| Ferramenta | Uso |
|-----------|-----|
| **Docker** | Containerização de serviços e AI Jail |
| **Docker Compose** | Orquestração local de múltiplos serviços |

## Segurança

| Ferramenta | Stack | Função |
|-----------|-------|--------|
| **npm audit** | Node.js | Auditoria de dependências |
| **Brakeman** | Ruby | Scanner de segurança estático |
| **Bundle Audit** | Ruby | Auditoria de gems |
| **Bandit** | Python | Scanner de segurança |
| **govulncheck** | Go | Verificação de vulnerabilidades |

## Qualidade de Código

| Ferramenta | Stack | Função |
|-----------|-------|--------|
| **ESLint** | JavaScript/TypeScript | Linter |
| **Prettier** | JavaScript/TypeScript | Formatter |
| **RuboCop** | Ruby | Linter + formatter |
| **golangci-lint** | Go | Linter |
| **Ruff** | Python | Linter + formatter |

## Domínios

| Registrador | Tipo |
|------------|------|
| **Registro.br** | Domínios .com.br |
| **GoDaddy** | Domínios internacionais |

## Testes

| Ferramenta | Stack | Tipo |
|-----------|-------|------|
| **Jest** | JavaScript/TypeScript | Testes unitários e integração |
| **React Testing Library** | React | Testes de componentes |
| **Playwright** | Qualquer | Testes E2E |
| **Go testing** | Go | Testes nativos |
| **testify** | Go | Assertions e mocks |
| **RSpec** | Ruby | Testes BDD |

## Frontend

| Ferramenta | Uso |
|-----------|-----|
| **Tailwind CSS** | Framework CSS utilitário |
| **shadcn/ui** | Componentes React reutilizáveis |
| **Radix UI** | Primitivos de componentes acessíveis |
| **Recharts** | Gráficos para React |
