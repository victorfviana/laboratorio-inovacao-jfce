# PRD -- Product Requirements Document

## Informações Gerais

| Campo | Valor |
|-------|-------|
| **Produto** | [Nome do produto] |
| **Autor** | [Seu nome] |
| **Data** | [YYYY-MM-DD] |
| **Versão** | 1.0 |
| **Classificação** | [Nível 1 / Nível 2 / Nível 3] |
| **Status** | [Rascunho / Em revisão / Aprovado] |

---

## 1. Problema

### 1.1 Descrição do Problema
[Descreva o problema que este produto resolve. Seja específico: quem sofre, como, com que frequência.]

### 1.2 Quem é Afetado
[Servidores? Magistrados? Cidadãos? Quantos aproximadamente?]

### 1.3 Solução Atual (Workaround)
[Como o problema é resolvido hoje? Qual o custo/tempo gasto?]

### 1.4 Impacto de NÃO Resolver
[O que acontece se este problema não for resolvido?]

---

## 2. Solução Proposta

### 2.1 Descrição
[Descrição de alto nível da solução. O que o produto faz?]

### 2.2 Proposta de Valor
[Por que esta solução é melhor que a atual? Quanto tempo/recurso economiza?]

---

## 3. Público-Alvo

| Persona | Descrição | Necessidade Principal |
|---------|-----------|----------------------|
| [Persona 1] | [Descrição] | [Necessidade] |
| [Persona 2] | [Descrição] | [Necessidade] |

---

## 4. Requisitos Funcionais

| ID | Descrição | Prioridade | Critério de Aceite |
|----|-----------|------------|-------------------|
| RF-01 | [Descrição do requisito] | Must-have | [Como validar que funciona] |
| RF-02 | [Descrição do requisito] | Should-have | [Como validar] |
| RF-03 | [Descrição do requisito] | Nice-to-have | [Como validar] |

---

## 5. Requisitos Não-Funcionais

| ID | Categoria | Descrição | Threshold |
|----|-----------|-----------|-----------|
| RNF-01 | Performance | [Ex: Tempo de resposta] | [Ex: < 2 segundos] |
| RNF-02 | Segurança | [Ex: Autenticação] | [Ex: 2FA obrigatório] |
| RNF-03 | Acessibilidade | [Ex: WCAG] | [Ex: Nível AA] |
| RNF-04 | Disponibilidade | [Ex: Uptime] | [Ex: 99.5%] |
| RNF-05 | Compliance | [Ex: LGPD] | [Ex: Dados criptografados] |

---

## 6. Classificação de Complexidade

| Critério | Avaliação |
|----------|-----------|
| Lida com dados pessoais sensíveis? | [Sim/Não] |
| Usuários finais incluem magistrados/público? | [Sim/Não] |
| Impacto de falha é alto? | [Sim/Não] |
| Requer compliance reforçado? | [Sim/Não] |
| **Classificação Final** | **[Nível 1 / 2 / 3]** |

---

## 7. Restrições e Premissas

### Restrições
- [Ex: Deve funcionar sem acesso à internet]
- [Ex: Orçamento máximo de R$ X]

### Premissas
- [Ex: Servidores têm acesso a navegadores modernos]
- [Ex: Dados processuais estão disponíveis via API interna]

---

## 8. Métricas de Sucesso

| Métrica | Meta | Como Medir |
|---------|------|-----------|
| [Ex: Tempo economizado] | [Ex: 50% redução] | [Ex: Antes/depois em amostra] |
| [Ex: Adoção] | [Ex: 80% dos servidores] | [Ex: Analytics de uso] |
| [Ex: Satisfação] | [Ex: NPS >= 8] | [Ex: Pesquisa pós-uso] |

---

## 9. Cronograma Estimado

Baseado no desafio de 7 dias do Método Akita:

| Fase | Duração | Datas |
|------|---------|-------|
| Especificação (CLAUDE.md, arquitetura) | 1-2 dias | [__/__] a [__/__] |
| Fundação técnica (Docker, monorepo) | 1 dia | [__/__] |
| TDD (testes primeiro) | 1-2 dias | [__/__] a [__/__] |
| Codificação (features) | 1-2 dias | [__/__] a [__/__] |
| Otimização e refatoração | 1 dia | [__/__] |
| Interface | 1 dia | [__/__] |
| Deploy e CI/CD | 1 dia | [__/__] |

---

## 10. Aprovações

| Papel | Nome | Data | Aprovado? |
|-------|------|------|-----------|
| Product Owner | [Nome] | [Data] | [ ] |
| Tech Lead | [Nome] | [Data] | [ ] |
| Compliance (Nível 2/3) | [Nome] | [Data] | [ ] |
