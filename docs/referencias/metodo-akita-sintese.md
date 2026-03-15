# Síntese do Método Akita

## Origem

O "Método Akita" é uma abordagem de desenvolvimento de software com IA cunhada por Fábio Akita (Akita on Rails), programador com mais de 20 anos de experiência, reconhecido na comunidade Ruby on Rails brasileira. A metodologia foi apresentada em lives, artigos em seu blog (akitaonrails.com) e discussões com a comunidade em fevereiro de 2026.

**Fonte principal**: Artigo "Zero após produção em uma semana: como usar IA em projetos de verdade" + live com Davin (Mano de Rivin) e Lucas Montano.

---

## Filosofia Central

> O desenvolvedor é o arquiteto. A IA é o piloto. Os testes são a rede de segurança.

O Método Akita é uma abordagem **anti-vibe-coding** que prioriza **disciplina sobre intuição**. Ao contrário do vibe coding (jogar prompts e aceitar o resultado), o Akita propõe engenharia de software rigorosa potencializada por IA.

### O Mito do One-Shot Prompt

Akita rejeita a ideia de que um único prompt pode gerar um sistema completo. O "crie um SaaS em 10 minutos" é um mito. Desenvolvimento real exige planejamento, testes e iteração.

### A Metáfora do Esqueleto

> O dev entrega o esqueleto. A IA preenche com os órgãos.

O desenvolvedor define: arquitetura, stack, estrutura, convenções, regras de negócio. A IA implementa dentro desses limites.

---

## Conceitos-Chave

### 1. Arquitetura e Domínio Primeiro

Antes de qualquer código, definir:
- Stack tecnológica completa
- Estrutura do monorepo
- Serviços e suas responsabilidades
- Decisões de arquitetura documentadas
- Tudo registrado no CLAUDE.md

### 2. TDD como Rede de Segurança

- Primeiro prompt: escrever os testes
- Exigir que a IA escreva testes ANTES de features
- Referência: projeto Acts do Akita tem 1.323 testes
- "TDD é mais importante COM IA, não menos"
- Sem teste, cada mudança é uma aposta

### 3. AI Jail (Isolamento)

- Rodar agentes de IA dentro de containers Docker
- Limitar acesso ao sistema de arquivos
- Manter o permission model do Claude Code ativo
- Nunca conceder "full access"

### 4. CLAUDE.md como Memória

- O CLAUDE.md é a "memória" do projeto
- O do projeto Acts tem 702 linhas
- Cobre: arquitetura, stack, estrutura, variáveis, convenções, comandos, restrições
- A IA consulta este arquivo a cada sessão
- Documentar TUDO: decisões, correções, edge cases

### 5. Monorepo

Benefícios no contexto de IA:
- Contexto compartilhado (IA enxerga todos os serviços)
- Refatoração multi-serviço
- Testes de integração cruzados

### 6. Extreme Programming (XP) Adaptado

- Pair programming: dev pensa + IA escreve
- Small releases: commits frequentes
- TDD: testes antes de código
- Integração contínua: CI/CD com validadores

### 7. Desapego do Código

- Quando a IA erra: NÃO toque no código manualmente
- Explique o erro para a IA e deixe ela corrigir
- Documente a correção no CLAUDE.md
- Isso "treina" a IA a não repetir o erro na sessão

---

## O Desafio de 7 Dias

Imersão proposta por Akita para experimentar o método:

| Dia | Foco | Atividades |
|-----|------|-----------|
| **1** | AI Jail | Configurar ambiente Docker isolado, segurança |
| **2** | Fundação | Planejar arquitetura, documentar tudo no CLAUDE.md, configurar ambiente |
| **3** | TDD | Escrever todos os testes antes de qualquer feature |
| **4** | Codificação | Implementar features que fazem os testes passarem |
| **5** | Otimização | Performance, refatoração, jobs, cache |
| **6** | Interface | Construir a interface de saída (web, bot, CLI, API) |
| **7** | Deploy | Configurar CI/CD, validadores, scanner de segurança, deploy |

---

## Modelo de Sprint (Manutenção)

| Dia | Papel | Atividades |
|-----|-------|-----------|
| **Segunda** | PO | Definir e priorizar features (~10 stories/dia) |
| **Terça** | QA | Testes integrados, regressão |
| **Quarta** | Tech Lead | Refatoração, qualidade, débito técnico |
| **Quinta** | DevOps | Deploy, staging, produção |
| **Sexta** | Pós-produção | Correção de bugs, feedback |

---

## Build to Earn vs Build to Learn

| Aspecto | Build to Earn | Build to Learn |
|---------|---------------|----------------|
| **Objetivo** | Gerar renda/resultado | Aprendizado/evolução |
| **Risco** | Baixo (é seu trabalho) | Alto (é para aprender) |
| **Tecnologias** | Estáveis, conhecidas | Novas, experimentais |
| **Onde experimentar IA** | Com cautela | Totalmente |

---

## Resultados Documentados

- **Produtividade**: Ganhos de 3x a 10x
- **Projetos**: 7 projetos em ~6 semanas (16h/dia, 7 dias/semana)
- **Escala**: Cada projeto com ~200 user stories e 20.000-40.000 linhas de código
- **Qualidade**: 100% cobertura de testes, auditoria de segurança, LGPD compliance
- **Stack**: Ruby on Rails (Turbo Streams, Stimulus, Hotwire), Rust/Tauri, Hugo
- **Deploy**: Kamal (deploy automático)

---

## Referências

- Blog: akitaonrails.com
- Artigo: "Zero após produção em uma semana"
- Live com Davin e Lucas Montano (26/02/2026)
- Canal YouTube: Akita on Rails
