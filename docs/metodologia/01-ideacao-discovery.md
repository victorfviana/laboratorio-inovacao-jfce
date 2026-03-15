# Fase 1: Ideação e Discovery

**Duração estimada**: 1-2 dias
**Objetivo**: Transformar problemas reais em ideias de produto bem definidas e classificadas por complexidade.

---

## Propósito

Antes de escrever qualquer linha de código, é preciso entender profundamente o problema. Esta fase usa IA como ferramenta de brainstorming para expandir a visão sobre o problema, identificar pontos cegos e gerar alternativas.

---

## Processo

### 1. Identificação do Problema

**Como identificar problemas que merecem uma solução:**

- Conversas com servidores e magistrados sobre dificuldades do dia a dia
- Observação de processos manuais repetitivos
- Análise de gargalos operacionais (tempo de tramitação, retrabalho)
- Demandas recorrentes da administração
- Oportunidades de automação identificadas em reuniões

**Perguntas orientadoras:**

| Pergunta | Propósito |
|----------|-----------|
| Qual problema está sendo resolvido? | Foco no problema, não na solução |
| Quem sofre com esse problema? | Identificar público-alvo |
| Como é resolvido hoje? | Entender o workaround atual |
| Qual o impacto de NÃO resolver? | Avaliar urgência e importância |
| Com que frequência ocorre? | Dimensionar o escopo |

### 2. Brainstorming com IA

Abrir uma sessão com Claude/ChatGPT e conversar sobre a ideia:

1. Descrever o problema em linguagem natural
2. Pedir para a IA identificar pontos que você não considerou
3. Explorar problemas adjacentes
4. Perguntar sobre o público-alvo e suas necessidades
5. Gerar alternativas de solução
6. Pedir para a IA questionar suas premissas

**Princípio**: Fazer a IA produzir o máximo de informação possível antes de convergir para uma solução.

### 3. Análise de Viabilidade

Avaliar a ideia em três dimensões:

| Dimensão | Perguntas | Critério |
|----------|-----------|----------|
| **Técnica** | É possível construir com as tecnologias disponíveis? A equipe tem capacidade? | Viável com recursos atuais |
| **Legal** | Há restrições da Resolução CNJ 332/2020? Envolve dados LGPD-sensíveis? | Compatível com regulamentação |
| **Recursos** | Quanto tempo e pessoas são necessários? Há orçamento? | Dentro das possibilidades do laboratório |

### 4. Classificação de Complexidade

Com base na análise de viabilidade, classificar o projeto:

| Critério | Nível 1: MVP | Nível 2: Produto Interno | Nível 3: Sistema Crítico |
|----------|-------------|--------------------------|--------------------------|
| Dados sensíveis | Não | Possivelmente | Sim |
| Usuários finais | Equipe interna | Servidores JFCE | Magistrados/público |
| Impacto de falha | Baixo | Médio | Alto |
| Regulamentação | Mínima | CNJ 332 | CNJ 332 + LGPD rigorosa |
| Exemplo | Dashboard interno de métricas | Sistema de gestão de tarefas | Busca de jurisprudência com IA |

---

## Outputs desta Fase

- [ ] **Problem Statement**: Documento de 1-2 parágrafos descrevendo o problema, quem é afetado e o impacto
- [ ] **Ideia inicial**: Descrição da solução proposta com alternativas consideradas
- [ ] **Classificação de complexidade**: Nível 1, 2 ou 3 com justificativa
- [ ] **Análise de viabilidade**: Técnica, legal, recursos
- [ ] **Issue no GitHub**: Criada usando o template "Novo Produto"

---

## Ferramentas

| Ferramenta | Uso |
|------------|-----|
| Claude / ChatGPT | Brainstorming, expansão de ideias, análise de alternativas |
| Miro / FigJam | Mapeamento visual de problemas e fluxos |
| GitHub Issues | Registro formal da proposta |

---

## Critérios de Conclusão

Esta fase está concluída quando:

1. O problema está claramente definido e documentado
2. A solução proposta foi validada pela equipe
3. A complexidade foi classificada
4. A viabilidade foi confirmada nas três dimensões
5. Uma issue foi criada no repositório

---

## Próxima Fase

Com o problema definido e a complexidade classificada, avançar para a [Fase 2: Especificação](02-especificacao.md).
