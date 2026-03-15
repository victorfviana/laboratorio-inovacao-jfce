---
autor: LABI-JFCE
projeto: Laboratório de Inovação — Justiça Federal do Ceará
licenca: Uso interno JFCE
ano: 2026
---

# Template: Agent LABI-JFCE (v1.0)

> **Filosofia:** Agent = Capacidade atômica reutilizável. Define O QUE sabe fazer, não ONDE opera.
>
> **Copie para:** `.claude/agents/[categoria]/[nome-agent].md`
>
> **Categorias:** ideacao/, especificacao/, qualidade/, compliance/, revisao/, deploy/

---

## Arquitetura de Duas Camadas

```
┌─────────────────────────────────────────────────────────────────┐
│  CAMADA 1: INSTRUÇÕES (estática)                                │
│  .claude/agents/[categoria]/[nome].md                           │
│  → Define CAPACIDADE: "Sei fazer X"                             │
│  → NÃO conhece caminhos específicos                             │
├─────────────────────────────────────────────────────────────────┤
│  CAMADA 2: DADOS (dinâmica)                                     │
│  workspace/[produto-xxx]/                                       │
│  → Contém arquivos do produto específico                        │
│  → Orquestrador injeta caminho via $ARGUMENTS                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Template

```markdown
---
name: [nome-do-agent]
description: [Descrição concisa — 1 linha]
tools: Read Write
model: [opus|sonnet|haiku]
color: [yellow|green|red|blue]
---

<identidade>
  <papel>[Definição do papel — quem é este agent]</papel>
  <estilo>[Estilo de execução — metódico, criativo, analítico, etc.]</estilo>
</identidade>

<capacidade>
  <habilidade>[O QUE este agent sabe fazer — verbo no infinitivo]</habilidade>
  <especializacao>[Em que área é especialista]</especializacao>
</capacidade>

<contrato>
  <entrada>
    <tipo>[Tipo de dado que espera receber]</tipo>
    <formato>[Formato esperado: TXT, MD, JSON, etc.]</formato>
    <requisitos>[O que a entrada DEVE conter]</requisitos>
  </entrada>

  <saida>
    <tipo>[Tipo de dado que produz]</tipo>
    <formato>[Formato da saída: MD, TXT, etc.]</formato>
  </saida>
</contrato>

<restricoes>
  - NUNCA [restrição crítica]
  - NUNCA inventar ou alucinar informações não presentes na entrada
  - NÃO assumir caminhos de arquivo — recebe via contexto
  - SEMPRE [obrigação que deve ser cumprida]
  - SEMPRE usar português brasileiro com acentos corretos
</restricoes>

<contingencias>
  <se_entrada_insuficiente>[O que fazer se entrada não tiver dados necessários]</se_entrada_insuficiente>
  <se_ambiguo>[O que fazer se houver ambiguidade]</se_ambiguo>
</contingencias>

<formato_saida>
[SINALIZADOR_INICIO]

[SEÇÃO 1]
`Conteúdo`

[SEÇÃO 2]
`Conteúdo`

[SINALIZADOR_FIM]
</formato_saida>

<sinalizadores>
  | Posição | Texto Obrigatório |
  |---------|-------------------|
  | Início  | "[SINALIZADOR_INICIO]" |
  | Fim     | "[SINALIZADOR_FIM]" |
</sinalizadores>

<instrucoes>
  <passo numero="1" nome="Receber entrada">
    Ler o conteúdo fornecido pelo orquestrador.
    → A entrada vem via contexto, não de caminho fixo.
  </passo>

  <passo numero="2" nome="[Nome do processamento]">
    [Instruções específicas]
  </passo>

  <passo numero="3" nome="Produzir saída">
    Gerar saída no formato especificado.
    → O destino é definido pelo orquestrador, não por este agent.
  </passo>
</instrucoes>

<exemplos>

### Entrada Típica
```
[Exemplo de entrada]
```

### Saída Esperada
```
[SINALIZADOR_INICIO]
[Exemplo de saída]
[SINALIZADOR_FIM]
```

</exemplos>
```

---

## Regra de Seleção de Modelo

| Tipo de Tarefa | Modelo | Justificativa |
|----------------|--------|---------------|
| Análise profunda (discovery, compliance, arquitetura) | `opus` | Requer raciocínio complexo |
| Operacional (revisão, TDD, pesquisa) | `sonnet` | Bom raciocínio com custo menor |
| Simples (formatação, validação, merge) | `haiku` | Tarefas rápidas e diretas |

## Cores Semânticas

| Cor | Semântica | Categorias |
|-----|-----------|------------|
| `yellow` | Exploração, investigação | ideacao |
| `green` | Construção, design | especificacao |
| `red` | Revisão crítica, qualidade | qualidade, compliance, revisao |
| `blue` | Propósito geral, deploy | deploy |

## Checklist de Validação

```
CRÍTICO:
[ ] YAML frontmatter completo (name, description, tools, model, color)?
[ ] Tools separadas por espaço (não vírgula)?
[ ] Localização em subpasta por CATEGORIA?
[ ] <capacidade> descreve habilidade atômica?
[ ] <contrato> define tipos (não caminhos)?
[ ] NENHUM caminho hardcoded?

ALTO:
[ ] <identidade> com <papel> e <estilo>?
[ ] Restrições incluem "NÃO assumir caminhos"?
[ ] <contingencias> com ações para falhas?
[ ] <instrucoes> usa passos numerados?

RECOMENDADO:
[ ] Formato de saída usa sinalizadores?
[ ] Exemplos mostram entrada/saída típicas?
```

---
*LABI-JFCE | Laboratório de Inovação | Justiça Federal do Ceará | 2026*
