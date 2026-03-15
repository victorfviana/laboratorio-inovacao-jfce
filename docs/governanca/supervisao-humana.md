# Protocolo de Supervisao Humana

**Documento de Governanca -- LABI-JFCE**
**Laboratorio de Inovacao da Justica Federal do Ceara**

**Versao:** 1.0
**Data:** 15 de marco de 2026
**Classificacao:** Documento Interno -- Uso Institucional

---

## Sumario

1. [Introducao](#1-introducao)
2. [Principio Fundamental](#2-principio-fundamental)
3. [Niveis de Supervisao Humana](#3-niveis-de-supervisao-humana)
4. [Papeis e Responsabilidades dos Supervisores](#4-papeis-e-responsabilidades-dos-supervisores)
5. [Procedimentos de Revisao de Conteudo Gerado por IA](#5-procedimentos-de-revisao-de-conteudo-gerado-por-ia)
6. [Fluxos de Aprovacao](#6-fluxos-de-aprovacao)
7. [Procedimentos de Escalacao](#7-procedimentos-de-escalacao)
8. [Documentacao de Outputs Supervisionados](#8-documentacao-de-outputs-supervisionados)
9. [Requisitos de Treinamento para Supervisores](#9-requisitos-de-treinamento-para-supervisores)
10. [Trilha de Auditoria](#10-trilha-de-auditoria)
11. [Disposicoes Finais](#11-disposicoes-finais)

---

## 1. Introducao

O presente documento estabelece o Protocolo de Supervisao Humana aplicavel a todos os produtos, prototipos e solucoes desenvolvidos pelo Laboratorio de Inovacao da Justica Federal do Ceara (LABI-JFCE) que utilizem Inteligencia Artificial, com enfase na IA Generativa (IA-GEN).

A supervisao humana constitui o pilar central da governanca de IA no Judiciario, conforme estabelecido pelo Manual de IA nos Tribunais do CNJ e pela Resolucao CNJ n. 332/2020. Este protocolo detalha os niveis de supervisao, os papeis dos supervisores, os procedimentos de revisao, os fluxos de aprovacao e os requisitos de auditoria que devem ser observados.

---

## 2. Principio Fundamental

> **A Inteligencia Artificial Generativa (IA-GEN) deve SEMPRE estar sob supervisao humana. Nenhum output de IA-GEN pode ser utilizado, publicado, comunicado ou incorporado a qualquer decisao, documento ou produto sem previa revisao e aprovacao por ser humano competente e devidamente capacitado.**

### 2.1 Fundamentos

Este principio fundamenta-se em:

- **Manual de IA nos Tribunais (CNJ):** estabelece que a IA deve ser utilizada como ferramenta de apoio, sob supervisao humana permanente;
- **Resolucao CNJ n. 332/2020:** determina a preservacao da autonomia decisoria humana e a responsabilidade do agente humano;
- **Precedente PCA-CNJ:** confirma a aceitabilidade do uso de IA Generativa no Judiciario condicionada a supervisao humana integral;
- **CRFB/1988, Art. 93, IX:** exige que todas as decisoes judiciais sejam fundamentadas, o que pressupoe analise humana consciente;
- **Principio da dignidade da pessoa humana (CRFB, Art. 1, III):** impoe que decisoes que afetem direitos fundamentais sejam tomadas por seres humanos responsaveis.

### 2.2 Abrangencia

Este protocolo aplica-se a:

- Todos os produtos desenvolvidos pelo LABI-JFCE;
- Todas as fases do ciclo de vida dos produtos (ideacao, desenvolvimento, validacao, implantacao, sustentacao);
- Todos os membros, colaboradores e parceiros do LABI-JFCE;
- Todos os usuarios finais dos produtos (magistrados, servidores, estagiarios);
- Qualquer interacao com ferramentas de IA-GEN no contexto institucional.

---

## 3. Niveis de Supervisao Humana

O LABI-JFCE adota tres niveis de supervisao humana, definidos conforme a **criticidade do produto** e o **impacto potencial sobre direitos e interesses dos jurisdicionados**:

### 3.1 Nivel 1 -- Revisao por Excecao (Review-on-Exception)

**Aplicabilidade:** Ferramentas internas de apoio administrativo e operacional, sem impacto direto sobre jurisdicionados.

**Descricao:** A supervisao humana ocorre quando o sistema identifica anomalias, erros ou situacoes que fogem ao padrao esperado. O funcionamento regular do produto nao exige revisao individual de cada output.

**Exemplos de produtos:**
- Ferramentas de organizacao de tarefas internas;
- Sistemas de sugestao de classificacao de documentos administrativos;
- Assistentes de pesquisa legislativa para uso interno;
- Ferramentas de sumarizacao de documentos administrativos;
- Automacao de relatorios estatisticos internos.

**Requisitos:**

| Requisito | Descricao |
|-----------|-----------|
| Monitoramento automatizado | Sistema deve identificar e sinalizar anomalias automaticamente |
| Limites de confianca | Definir limiares abaixo dos quais a revisao humana e obrigatoria |
| Amostragem periodica | Revisao humana de amostra aleatoria de outputs (minimo 10% semanalmente) |
| Canal de reporte | Mecanismo para usuarios reportarem outputs incorretos |
| Revisor designado | Pelo menos um revisor tecnico designado para o produto |
| Log de outputs | Registro de todos os outputs gerados para auditoria posterior |

### 3.2 Nivel 2 -- Revisao Pre-Publicacao (Review-before-Publish)

**Aplicabilidade:** Produtos com interacao direta com o publico externo ou que influenciam processos de trabalho que afetam jurisdicionados.

**Descricao:** Todo output gerado pela IA deve ser revisado e aprovado por ser humano competente **antes** de ser publicado, comunicado ou disponibilizado ao publico externo.

**Exemplos de produtos:**
- Chatbots de atendimento ao jurisdicionado;
- Sistemas de geracao de comunicacoes e notificacoes;
- Ferramentas de elaboracao de conteudo informativo;
- Sistemas de triagem e classificacao de peticoes;
- Assistentes de pesquisa jurisprudencial para uso em decisoes;
- Ferramentas de sugestao de despachos ordinatorios.

**Requisitos:**

| Requisito | Descricao |
|-----------|-----------|
| Revisao integral | Todo output deve ser lido integralmente pelo revisor antes da publicacao |
| Aprovacao explicita | O revisor deve registrar sua aprovacao no sistema |
| Qualificacao do revisor | Revisor deve ter conhecimento tecnico e/ou juridico adequado ao tipo de conteudo |
| Tempo minimo de revisao | Definir tempo minimo de revisao para evitar aprovacoes automaticas |
| Edicao permitida | O revisor pode e deve editar o conteudo quando necessario |
| Rejeicao com justificativa | Outputs rejeitados devem ter a justificativa documentada |
| Fila de revisao | Sistema deve gerenciar fila de itens aguardando revisao |

### 3.3 Nivel 3 -- Revisao Integral (Full Review)

**Aplicabilidade:** Produtos que apoiam diretamente a atividade decisoria judicial ou que envolvem direitos fundamentais dos jurisdicionados.

**Descricao:** O agente humano (magistrado ou servidor designado) deve realizar analise completa e aprofundada do output da IA, assumindo **integralmente** a responsabilidade pelo conteudo final. A IA atua exclusivamente como ponto de partida ou referencia, nunca como produto final.

**Exemplos de produtos:**
- Ferramentas de sugestao de minutas de sentenca ou acordao;
- Sistemas de analise de merito de acoes judiciais;
- Assistentes de dosimetria penal;
- Ferramentas de analise de pressupostos processuais;
- Sistemas de sugestao de fundamentacao juridica;
- Qualquer produto que gere conteudo para incorporacao em decisao judicial.

**Requisitos:**

| Requisito | Descricao |
|-----------|-----------|
| Leitura integral obrigatoria | O magistrado/servidor deve ler integralmente o output e as pecas processuais |
| Analise critica | O revisor deve avaliar criticamente o conteudo, nao apenas verificar formatacao |
| Verificacao de fontes | Toda referencia a legislacao, jurisprudencia e doutrina deve ser verificada contra fontes primarias |
| Fundamentacao propria | A decisao final deve refletir o convencimento do magistrado, nao da IA |
| Responsabilidade pessoal | O magistrado assume responsabilidade integral pelo conteudo |
| Vedacao de copia integral | E vedada a adocao integral e irrefletida do output da IA |
| Registro de alteracoes | Todas as modificacoes feitas no output da IA devem ser registradas |
| Tempo adequado de analise | O tempo de revisao deve ser compativel com a complexidade do caso |

### 3.4 Matriz de Classificacao por Criticidade

| Criterio | Nivel 1 | Nivel 2 | Nivel 3 |
|----------|:---:|:---:|:---:|
| Impacto em direitos fundamentais | Nenhum | Indireto | Direto |
| Alcance do publico | Interno | Externo | Jurisdicionados em processo |
| Reversibilidade | Facilmente reversivel | Reversivel com esforco | Dificilmente reversivel |
| Natureza juridica | Administrativo | Informativo/procedimental | Decisorio |
| Dados envolvidos | Publicos | Restritos | Sensiveis/Segredo |
| Consequencias de erro | Inconveniencia | Dano moderado | Dano grave a direitos |

### 3.5 Procedimento de Classificacao

1. O lider do projeto avalia o produto conforme os criterios da matriz acima;
2. O produto e classificado no nivel mais alto dentre os criterios que atende;
3. A classificacao e submetida ao Comite de Governanca para aprovacao;
4. Em caso de duvida, aplica-se o nivel mais restritivo (principio da precaucao);
5. A classificacao deve ser revisada sempre que houver alteracao no escopo ou nas funcionalidades do produto.

---

## 4. Papeis e Responsabilidades dos Supervisores

### 4.1 Revisor Tecnico

**Perfil:** Profissional com formacao ou experiencia em tecnologia da informacao, ciencia de dados ou area correlata.

**Responsabilidades:**

| Responsabilidade | Descricao |
|------------------|-----------|
| Avaliacao tecnica | Verificar o funcionamento correto do modelo de IA e a qualidade tecnica do output |
| Monitoramento de desempenho | Acompanhar metricas de desempenho do modelo (acuracia, latencia, taxa de erro) |
| Deteccao de anomalias | Identificar comportamentos anomalos do modelo que possam indicar problemas |
| Manutencao de parametros | Ajustar parametros do modelo conforme necessidade (temperatura, top-p, etc.) |
| Documentacao tecnica | Manter atualizada a documentacao tecnica do produto |
| Reporte de incidentes | Reportar imediatamente incidentes tecnicos ao Coordenador do LABI-JFCE |

**Atuacao por nivel:**
- Nivel 1: Responsavel principal pela supervisao;
- Nivel 2: Atua em conjunto com o especialista de dominio;
- Nivel 3: Atua em apoio ao revisor juridico.

### 4.2 Especialista de Dominio

**Perfil:** Servidor com conhecimento especializado na materia abrangida pelo produto (ex.: previdenciario, tributario, administrativo, penal).

**Responsabilidades:**

| Responsabilidade | Descricao |
|------------------|-----------|
| Avaliacao de conteudo | Verificar a acuracia e pertinencia do conteudo gerado em sua area de especialidade |
| Validacao de terminologia | Assegurar o uso correto da terminologia juridica e tecnica |
| Identificacao de vieses | Detectar vieses tematicos ou distorcoes no conteudo |
| Atualizacao de conhecimento | Manter-se atualizado sobre evolucoes legislativas e jurisprudenciais em sua area |
| Feedback para aprimoramento | Fornecer feedback estruturado para melhoria do produto |
| Capacitacao de usuarios | Orientar usuarios finais sobre o uso adequado do produto em sua area |

**Atuacao por nivel:**
- Nivel 1: Consultado em caso de excecoes;
- Nivel 2: Responsavel principal pela revisao de conteudo;
- Nivel 3: Atua em apoio ao revisor juridico.

### 4.3 Revisor Juridico

**Perfil:** Magistrado ou servidor com formacao juridica e competencia para avaliar implicacoes legais do conteudo gerado.

**Responsabilidades:**

| Responsabilidade | Descricao |
|------------------|-----------|
| Analise juridica integral | Avaliar o conteudo gerado sob a perspectiva juridica, incluindo legalidade, constitucionalidade e adequacao |
| Verificacao de fontes juridicas | Confirmar a existencia e a pertinencia de toda referencia a legislacao, jurisprudencia e doutrina |
| Avaliacao de fundamentacao | Verificar se a fundamentacao e adequada, coerente e suficiente |
| Responsabilidade final | Assumir a responsabilidade pelo conteudo aprovado (no caso de magistrado, responsabilidade pela decisao) |
| Identificacao de riscos juridicos | Detectar potenciais riscos juridicos no conteudo gerado |
| Decisao sobre publicacao | Decidir pela publicacao, edicao ou rejeicao do conteudo |

**Atuacao por nivel:**
- Nivel 1: Nao obrigatorio (consultado em caso de necessidade);
- Nivel 2: Obrigatorio para conteudo com implicacoes juridicas;
- Nivel 3: Responsavel principal e final pela supervisao.

### 4.4 Matriz de Atuacao

| Papel | Nivel 1 | Nivel 2 | Nivel 3 |
|-------|---------|---------|---------|
| **Revisor Tecnico** | Obrigatorio (principal) | Obrigatorio (apoio) | Obrigatorio (apoio) |
| **Especialista de Dominio** | Sob demanda | Obrigatorio (principal) | Obrigatorio (apoio) |
| **Revisor Juridico** | Sob demanda | Obrigatorio (para conteudo juridico) | Obrigatorio (principal e final) |

---

## 5. Procedimentos de Revisao de Conteudo Gerado por IA

### 5.1 Procedimento Geral de Revisao

Independentemente do nivel de supervisao, toda revisao de conteudo gerado por IA deve seguir o seguinte procedimento:

```
PROCEDIMENTO DE REVISAO DE CONTEUDO GERADO POR IA

1. RECEPCAO
   - Receber o output da IA com identificacao clara de sua origem
   - Verificar os metadados: modelo utilizado, parametros, prompt, data/hora

2. LEITURA INTEGRAL
   - Ler o conteudo integralmente (vedada a aprovacao sem leitura)
   - Identificar pontos que exigem atencao especial

3. VERIFICACAO DE ACURACIA
   - Conferir dados factuais (datas, numeros, nomes)
   - Verificar referencias juridicas contra fontes primarias
   - Identificar possiveis alucinacoes

4. AVALIACAO DE ADEQUACAO
   - Verificar se o conteudo atende a finalidade pretendida
   - Avaliar a qualidade da linguagem e da fundamentacao
   - Verificar conformidade com normas internas e externas

5. AVALIACAO DE VIESES
   - Verificar se o conteudo apresenta vieses identificaveis
   - Avaliar se o tratamento e equitativo e imparcial

6. VERIFICACAO DE DADOS SENSIVEIS
   - Confirmar que nenhum dado pessoal foi indevidamente exposto
   - Verificar que dados de segredo de justica nao foram comprometidos

7. DECISAO
   - APROVAR: conteudo adequado, sem necessidade de alteracoes
   - EDITAR: conteudo parcialmente adequado, com necessidade de correcoes
   - REJEITAR: conteudo inadequado, com necessidade de nova geracao ou abandono

8. REGISTRO
   - Documentar a decisao, o nome do revisor, a data/hora e as justificativas
   - Registrar as alteracoes realizadas (se houver)
```

### 5.2 Checklist de Revisao por Nivel

#### Nivel 1 -- Revisao por Excecao

- [ ] O output esta dentro dos parametros esperados
- [ ] Nao foram detectadas anomalias pelo sistema automatizado
- [ ] Amostra aleatoria foi revisada na periodicidade definida
- [ ] Nao ha relatos de usuarios sobre erros ou inconsistencias
- [ ] Os logs de execucao nao indicam problemas

#### Nivel 2 -- Revisao Pre-Publicacao

- [ ] O conteudo foi lido integralmente pelo revisor
- [ ] Os dados factuais estao corretos
- [ ] As referencias juridicas foram verificadas (quando aplicavel)
- [ ] A linguagem e adequada ao publico-alvo
- [ ] O conteudo nao contem vieses identificaveis
- [ ] Nao ha dados pessoais expostos indevidamente
- [ ] O conteudo atende a finalidade pretendida
- [ ] O revisor registrou sua aprovacao no sistema

#### Nivel 3 -- Revisao Integral

- [ ] O conteudo foi lido integralmente pelo revisor juridico
- [ ] As pecas processuais foram lidas pelo magistrado/servidor (nao apenas o output da IA)
- [ ] Toda referencia a legislacao foi verificada no portal oficial
- [ ] Toda referencia a jurisprudencia foi verificada nos portais dos tribunais
- [ ] Toda referencia a doutrina foi verificada na obra original
- [ ] A fundamentacao juridica e adequada, coerente e suficiente
- [ ] O conteudo reflete o convencimento proprio do magistrado/servidor
- [ ] O conteudo nao foi adotado integralmente sem reflexao critica
- [ ] Nao ha vieses discriminatorios no conteudo
- [ ] Nao ha dados pessoais expostos indevidamente
- [ ] O magistrado/servidor assume integralmente a responsabilidade pelo conteudo
- [ ] As alteracoes realizadas no output da IA foram documentadas
- [ ] O tempo de revisao foi compativel com a complexidade do caso

---

## 6. Fluxos de Aprovacao

### 6.1 Fluxo de Aprovacao -- Nivel 1

```
Output da IA
    |
    v
Sistema de monitoramento automatizado
    |
    +--> SEM anomalia --> Output liberado --> Log registrado
    |
    +--> COM anomalia --> Notificacao ao Revisor Tecnico
                              |
                              v
                         Revisao humana
                              |
                              +--> Aprovado --> Output liberado --> Log registrado
                              |
                              +--> Rejeitado --> Output descartado --> Log registrado
                                                     |
                                                     v
                                                Investigacao da causa
```

### 6.2 Fluxo de Aprovacao -- Nivel 2

```
Output da IA
    |
    v
Fila de revisao
    |
    v
Revisor designado (Especialista de Dominio e/ou Revisor Juridico)
    |
    v
Revisao conforme checklist do Nivel 2
    |
    +--> Aprovado sem alteracoes --> Publicacao --> Log registrado
    |
    +--> Aprovado com edicoes --> Edicao pelo revisor --> Publicacao --> Log registrado
    |
    +--> Rejeitado --> Justificativa documentada --> Retorno a equipe tecnica
                                                         |
                                                         v
                                                    Nova geracao ou abandono
```

### 6.3 Fluxo de Aprovacao -- Nivel 3

```
Output da IA (minuta/sugestao)
    |
    v
Revisor Tecnico: verificacao de integridade tecnica
    |
    v
Especialista de Dominio: verificacao de conteudo especializado
    |
    v
Revisor Juridico (Magistrado/Servidor): analise juridica integral
    |
    v
Revisao conforme checklist do Nivel 3
    |
    +--> Conteudo utilizado como REFERENCIA para elaboracao propria
    |    do magistrado/servidor --> Decisao/documento final --> Log registrado
    |
    +--> Conteudo parcialmente aproveitado com edicoes SUBSTANCIAIS
    |    pelo magistrado/servidor --> Decisao/documento final --> Log registrado
    |
    +--> Conteudo integralmente rejeitado --> Elaboracao propria sem apoio de IA
         --> Log registrado com justificativa da rejeicao
```

### 6.4 Prazos de Revisao

| Nivel | Prazo Maximo de Revisao | Observacao |
|-------|-------------------------|------------|
| Nivel 1 (anomalias) | 24 horas uteis | A partir da notificacao da anomalia |
| Nivel 2 | 48 horas uteis | A partir da entrada na fila de revisao |
| Nivel 3 | Sem prazo fixo | O tempo deve ser compativel com a complexidade do caso; vedada a pressa em detrimento da qualidade |

---

## 7. Procedimentos de Escalacao

### 7.1 Situacoes que Exigem Escalacao

A escalacao e obrigatoria nas seguintes situacoes:

| Situacao | Descricao | Para Quem Escalar |
|----------|-----------|-------------------|
| Alucinacao grave | IA gera jurisprudencia ficticia ou legislacao inexistente em produto de Nivel 2 ou 3 | Coordenador LABI + Revisor Juridico |
| Vies discriminatorio | Output apresenta vies racial, de genero ou socioeconomico identificavel | Coordenador LABI + Comite de Governanca |
| Exposicao de dados | Dados pessoais ou de segredo de justica expostos no output | Coordenador LABI + DPO + Equipe de Seguranca |
| Erro sistematico | Mesmo tipo de erro recorrente em multiplos outputs | Coordenador LABI + Equipe Tecnica |
| Duvida etica | Incerteza sobre a adequacao etica do uso de IA na situacao | Comite de Governanca |
| Conflito de interesse | Revisor identifica potencial conflito de interesse na revisao | Coordenador LABI |
| Indisponibilidade de revisor | Nao ha revisor qualificado disponivel para o nivel de supervisao exigido | Coordenador LABI |
| Resultado inesperado | Output significativamente diferente do esperado, sem explicacao aparente | Equipe Tecnica + Revisor de nivel superior |

### 7.2 Procedimento de Escalacao

```
PROCEDIMENTO DE ESCALACAO

1. IDENTIFICACAO
   - O revisor identifica a situacao que exige escalacao
   - Documenta a situacao com detalhes (output, contexto, motivo da escalacao)

2. CONTENCAO IMEDIATA
   - Suspender a publicacao/uso do output em questao
   - Se o output ja foi publicado, avaliar a necessidade de retificacao imediata

3. NOTIFICACAO
   - Notificar o responsavel pela escalacao conforme tabela acima
   - Utilizar canal de comunicacao prioritario (definido pelo LABI-JFCE)
   - Prazo maximo para notificacao: 2 horas uteis

4. ANALISE
   - O destinatario da escalacao analisa a situacao
   - Pode convocar outros especialistas se necessario
   - Prazo maximo para analise: 24 horas uteis (casos criticos: 4 horas)

5. DECISAO
   - Definir as medidas corretivas necessarias
   - Definir se o produto pode continuar operando ou deve ser suspenso
   - Documentar a decisao e suas justificativas

6. IMPLEMENTACAO
   - Executar as medidas corretivas definidas
   - Verificar a eficacia das medidas

7. REGISTRO
   - Documentar integralmente o processo de escalacao
   - Registrar licoes aprendidas
   - Atualizar procedimentos se necessario
```

### 7.3 Matriz de Severidade e Tempo de Resposta

| Severidade | Descricao | Tempo de Resposta | Acao Imediata |
|------------|-----------|-------------------|---------------|
| **Critica** | Risco iminente a direitos fundamentais ou exposicao de dados de segredo de justica | 1 hora | Suspensao imediata do produto |
| **Alta** | Vies discriminatorio identificado ou exposicao de dados pessoais sensiveis | 4 horas | Suspensao do output afetado |
| **Media** | Erro de acuracia recorrente ou duvida etica relevante | 24 horas | Sinalizacao do output como pendente de revisao |
| **Baixa** | Erro pontual corrigido pelo revisor ou questao administrativa | 48 horas | Registro para acompanhamento |

---

## 8. Documentacao de Outputs Supervisionados

### 8.1 Informacoes que Devem Ser Documentadas

Para cada output de IA supervisionado, devem ser registradas as seguintes informacoes:

| Campo | Descricao | Obrigatoriedade |
|-------|-----------|:---:|
| **ID do output** | Identificador unico do output | Obrigatorio |
| **Data/hora da geracao** | Momento em que o output foi gerado pela IA | Obrigatorio |
| **Modelo utilizado** | Identificacao do modelo de IA (nome, versao) | Obrigatorio |
| **Parametros do modelo** | Configuracoes utilizadas (temperatura, top-p, max tokens, etc.) | Obrigatorio |
| **Prompt utilizado** | Texto do prompt enviado ao modelo | Obrigatorio |
| **Output gerado** | Texto integral do output da IA | Obrigatorio |
| **Nivel de supervisao** | Nivel 1, 2 ou 3 | Obrigatorio |
| **Revisor(es)** | Nome(s) e perfil(is) do(s) revisor(es) | Obrigatorio |
| **Data/hora da revisao** | Momento em que a revisao foi realizada | Obrigatorio |
| **Decisao** | Aprovado / Editado / Rejeitado | Obrigatorio |
| **Alteracoes realizadas** | Descricao das edicoes feitas pelo revisor | Obrigatorio (se editado) |
| **Justificativa da rejeicao** | Motivo da rejeicao do output | Obrigatorio (se rejeitado) |
| **Output final** | Texto final apos revisao/edicao humana | Obrigatorio |
| **Checklist de revisao** | Checklist preenchido conforme nivel de supervisao | Obrigatorio |
| **Escalacoes** | Registro de escalacoes, se houver | Obrigatorio (se houve escalacao) |
| **Observacoes** | Informacoes adicionais relevantes | Opcional |

### 8.2 Formato e Armazenamento

- A documentacao deve ser armazenada em **formato estruturado** (banco de dados ou sistema de gestao documental);
- Os registros devem ser **imutaveis** apos a conclusao da revisao;
- O acesso a documentacao deve ser **controlado** conforme matriz de permissoes;
- A documentacao deve ser **retida** por periodo minimo de 5 anos;
- Backups da documentacao devem seguir a politica de backup institucional.

### 8.3 Relatorios Periodicos

Com base na documentacao de outputs supervisionados, devem ser gerados os seguintes relatorios:

| Relatorio | Periodicidade | Destinatario | Conteudo |
|-----------|---------------|--------------|----------|
| Resumo operacional | Semanal | Coordenador LABI | Volume de outputs, taxas de aprovacao/edicao/rejeicao |
| Analise de qualidade | Mensal | Comite de Governanca | Tendencias de erros, vieses detectados, escalacoes |
| Conformidade | Semestral | Administracao do Tribunal | Status de conformidade com normas, recomendacoes |
| Auditoria | Anual | Auditoria interna | Avaliacao completa do protocolo de supervisao |

---

## 9. Requisitos de Treinamento para Supervisores

### 9.1 Programa de Capacitacao

Todo supervisor deve completar um programa de capacitacao antes de assumir suas funcoes de revisao. O programa inclui os seguintes modulos:

#### Modulo 1: Fundamentos de IA e IA Generativa (8 horas)

| Topico | Descricao |
|--------|-----------|
| Conceitos basicos de IA | O que e IA, tipos de IA, machine learning, deep learning |
| IA Generativa e LLMs | Como funcionam os modelos de linguagem, capacidades e limitacoes |
| Alucinacoes | O que sao, por que ocorrem, como identificar |
| Vieses em IA | Tipos de vieses, como surgem, como se manifestam |
| Riscos e limitacoes | Limitacoes tecnicas dos modelos, riscos associados ao uso |

#### Modulo 2: Governanca e Regulacao (6 horas)

| Topico | Descricao |
|--------|-----------|
| Resolucao CNJ 332/2020 | Requisitos regulatorios para IA no Judiciario |
| LGPD aplicada a IA | Protecao de dados no contexto de ferramentas de IA |
| Manual de IA nos Tribunais | Diretrizes do CNJ para uso etico de IA |
| Precedente PCA-CNJ | Analise do precedente e suas implicacoes |
| Etica no uso de IA | Principios eticos aplicaveis ao contexto judicial |

#### Modulo 3: Protocolo de Supervisao (6 horas)

| Topico | Descricao |
|--------|-----------|
| Niveis de supervisao | Nivel 1, 2 e 3: criterios, requisitos e procedimentos |
| Procedimentos de revisao | Passo a passo da revisao de conteudo gerado por IA |
| Fluxos de aprovacao | Fluxos operacionais para cada nivel |
| Procedimentos de escalacao | Quando e como escalar situacoes problematicas |
| Documentacao | Requisitos de registro e documentacao |

#### Modulo 4: Pratica Supervisionada (8 horas)

| Topico | Descricao |
|--------|-----------|
| Exercicios praticos | Revisao de outputs reais ou simulados com acompanhamento |
| Identificacao de alucinacoes | Pratica de deteccao de conteudo ficticio |
| Identificacao de vieses | Pratica de deteccao de vieses em outputs |
| Simulacao de escalacao | Pratica de procedimentos de escalacao |
| Avaliacao final | Avaliacao de competencia para atuacao como supervisor |

### 9.2 Carga Horaria Total

| Modulo | Carga Horaria | Obrigatoriedade por Perfil |
|--------|:---:|---|
| Modulo 1: Fundamentos | 8h | Todos os supervisores |
| Modulo 2: Governanca | 6h | Todos os supervisores |
| Modulo 3: Protocolo | 6h | Todos os supervisores |
| Modulo 4: Pratica | 8h | Todos os supervisores |
| **Total** | **28h** | |

### 9.3 Atualizacao e Reciclagem

| Atividade | Periodicidade | Carga Horaria |
|-----------|---------------|:---:|
| Atualizacao sobre novos modelos e tecnologias | Semestral | 4h |
| Revisao de procedimentos e normativos | Semestral | 2h |
| Discussao de casos e licoes aprendidas | Trimestral | 2h |
| Reciclagem completa | Anual | 8h |

### 9.4 Certificacao

- A conclusao do programa de capacitacao gera **certificado de aptidao**;
- O certificado tem validade de **12 meses**;
- A renovacao depende da participacao nas atividades de atualizacao e reciclagem;
- Supervisores com certificado vencido devem ser **temporariamente afastados** da funcao de revisao ate a regularizacao.

---

## 10. Trilha de Auditoria

### 10.1 Requisitos da Trilha de Auditoria

A trilha de auditoria do protocolo de supervisao humana deve atender aos seguintes requisitos:

| Requisito | Descricao |
|-----------|-----------|
| **Completude** | Todos os eventos relevantes devem ser registrados, sem excecao |
| **Imutabilidade** | Os registros nao podem ser alterados ou excluidos apos a gravacao |
| **Rastreabilidade** | Deve ser possivel reconstruir integralmente o processo de supervisao |
| **Temporalidade** | Todos os registros devem conter data e hora precisas (timestamp) |
| **Atribuicao** | Todos os registros devem identificar o agente responsavel |
| **Integridade** | Mecanismos de verificacao de integridade (hash, assinatura digital) |
| **Disponibilidade** | Os registros devem estar disponiveis para consulta autorizada |
| **Retencao** | Os registros devem ser retidos por periodo minimo de 5 anos |

### 10.2 Eventos Auditaveis

| Evento | Dados Registrados |
|--------|-------------------|
| Geracao de output pela IA | ID, modelo, parametros, prompt, output, timestamp |
| Atribuicao a revisor | ID do output, revisor designado, nivel de supervisao, timestamp |
| Inicio da revisao | ID do output, revisor, timestamp |
| Conclusao da revisao | ID do output, revisor, decisao, alteracoes, timestamp |
| Publicacao do output | ID do output, versao final, canal de publicacao, timestamp |
| Escalacao | ID do output, motivo, destinatario, timestamp |
| Resolucao de escalacao | ID da escalacao, decisao, medidas, timestamp |
| Rejeicao de output | ID do output, revisor, justificativa, timestamp |

### 10.3 Acesso a Trilha de Auditoria

| Perfil | Nivel de Acesso |
|--------|----------------|
| Auditor interno | Leitura integral |
| Coordenador LABI | Leitura integral |
| Comite de Governanca | Leitura integral |
| Revisor | Leitura dos proprios registros |
| Equipe tecnica | Leitura dos registros tecnicos |
| Administracao do Tribunal | Leitura mediante solicitacao formal |

### 10.4 Auditoria Periodica

| Tipo de Auditoria | Periodicidade | Escopo | Responsavel |
|-------------------|---------------|--------|-------------|
| Verificacao de integridade dos logs | Mensal | Verificar que os logs nao foram alterados | Equipe tecnica |
| Amostragem de revisoes | Trimestral | Verificar qualidade das revisoes realizadas | Coordenador LABI |
| Auditoria de conformidade | Semestral | Verificar aderencia ao protocolo de supervisao | Comite de Governanca |
| Auditoria completa | Anual | Avaliacao integral do protocolo e sua eficacia | Auditoria interna |

---

## 11. Disposicoes Finais

### 11.1 Sancoes por Descumprimento

O descumprimento do presente protocolo pode acarretar:

- **Advertencia formal** ao membro do LABI-JFCE que descumprir o protocolo;
- **Suspensao temporaria** das credenciais de acesso a ferramentas de IA;
- **Revogacao da certificacao** de supervisor;
- **Comunicacao a administracao do Tribunal** para as providencias cabiveis;
- **Responsabilidade funcional**, nos termos da legislacao vigente, em caso de dano decorrente do descumprimento.

### 11.2 Casos Omissos

Situacoes nao previstas neste protocolo devem ser submetidas ao Comite de Governanca do LABI-JFCE, que deliberara sobre o caso e, se necessario, atualizara este documento.

### 11.3 Revisao do Documento

Este documento deve ser revisado:

- **Semestralmente**, pelo Comite de Governanca do LABI-JFCE;
- **Extraordinariamente**, quando houver alteracao nos normativos do CNJ sobre IA ou quando incidentes relevantes indicarem necessidade de atualizacao;
- **A qualquer tempo**, por solicitacao fundamentada de qualquer membro do LABI-JFCE.

### 11.4 Documentos Correlatos

- Compliance com a Resolucao CNJ 332/2020
- LGPD e Protecao de Dados no Desenvolvimento de Produtos
- Etica no Uso de IA no Judiciario
- Manual de IA nos Tribunais (CNJ)
- Resolucao CNJ n. 332/2020

### 11.5 Vigencia

Este documento entra em vigor na data de sua aprovacao pelo Comite de Governanca do LABI-JFCE.

---

**Elaborado por:** LABI-JFCE -- Laboratorio de Inovacao da Justica Federal do Ceara
**Aprovacao:** Comite de Governanca do LABI-JFCE
