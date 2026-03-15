# Compliance com a Resolucao CNJ 332/2020

**Documento de Governanca -- LABI-JFCE**
**Laboratorio de Inovacao da Justica Federal do Ceara**

**Versao:** 1.0
**Data:** 15 de marco de 2026
**Classificacao:** Documento Interno -- Uso Institucional

---

## Sumario

1. [Introducao](#1-introducao)
2. [Visao Geral da Resolucao CNJ n. 332/2020](#2-visao-geral-da-resolucao-cnj-n-3322020)
3. [Artigos Fundamentais](#3-artigos-fundamentais)
4. [Lacuna Regulatoria: IA Generativa](#4-lacuna-regulatoria-ia-generativa)
5. [Framework de Riscos do CNJ](#5-framework-de-riscos-do-cnj)
6. [Mitigacao de Riscos pela Metodologia LABI-JFCE](#6-mitigacao-de-riscos-pela-metodologia-labi-jfce)
7. [Precedente PCA-CNJ](#7-precedente-pca-cnj)
8. [Checklist de Compliance por Produto](#8-checklist-de-compliance-por-produto)
9. [Pontos de Verificacao por Fase da Metodologia](#9-pontos-de-verificacao-por-fase-da-metodologia)
10. [Mapeamento: Requisitos CNJ x Fases da Metodologia](#10-mapeamento-requisitos-cnj-x-fases-da-metodologia)
11. [Disposicoes Finais](#11-disposicoes-finais)

---

## 1. Introducao

O presente documento estabelece as diretrizes de conformidade do Laboratorio de Inovacao da Justica Federal do Ceara (LABI-JFCE) com a Resolucao n. 332/2020 do Conselho Nacional de Justica (CNJ), que dispoe sobre a etica, a transparencia e a governanca na producao e no uso de Inteligencia Artificial no ambito do Poder Judiciario.

Todos os produtos, prototipos e solucoes desenvolvidos pelo LABI-JFCE devem observar integralmente os requisitos desta resolucao, adaptados ao contexto da Inteligencia Artificial Generativa (IA-GEN), conforme detalhado neste documento.

---

## 2. Visao Geral da Resolucao CNJ n. 332/2020

A Resolucao CNJ n. 332/2020 constitui o principal marco regulatorio para o uso de Inteligencia Artificial no Poder Judiciario brasileiro. Seus objetivos fundamentais sao:

- **Garantir a etica** na concepcao, desenvolvimento, implantacao e uso de sistemas de IA no Judiciario;
- **Assegurar a transparencia** dos modelos e algoritmos utilizados em ferramentas de apoio a decisao judicial;
- **Preservar a governanca** sobre os processos automatizados, mantendo a centralidade da atuacao humana;
- **Proteger direitos fundamentais** dos jurisdicionados frente a decisoes automatizadas ou apoiadas por IA;
- **Estabelecer responsabilidades** claras sobre os resultados gerados por sistemas de IA.

A resolucao aplica-se a todos os orgaos do Poder Judiciario e abrange desde sistemas de automacao processual ate ferramentas de apoio a decisao judicial.

---

## 3. Artigos Fundamentais

### 3.1 Art. 4 -- Compatibilidade com Direitos Fundamentais

O Art. 4 da Resolucao determina que os modelos de Inteligencia Artificial devem ser **compativeis com os direitos fundamentais** assegurados pela Constituicao da Republica Federativa do Brasil de 1988.

**Implicacoes para o LABI-JFCE:**

- Todo produto deve ser avaliado quanto ao seu impacto sobre direitos fundamentais antes da implantacao;
- Devem ser considerados especialmente: dignidade da pessoa humana (Art. 1, III, CRFB), igualdade (Art. 5, caput), devido processo legal (Art. 5, LIV), contraditorio e ampla defesa (Art. 5, LV);
- Produtos que possam restringir ou afetar direitos fundamentais devem passar por avaliacao de impacto especifica.

### 3.2 Art. 5 -- Seguranca Juridica

O Art. 5 exige que os sistemas de IA promovam a **seguranca juridica**, assegurando previsibilidade e estabilidade nas relacoes juridicas.

**Implicacoes para o LABI-JFCE:**

- Os resultados gerados por ferramentas de IA devem ser **reprodutiveis** e **rastreaveis**;
- As fontes juridicas utilizadas pelo modelo devem ser **verificaveis** e **atualizadas**;
- E vedada a geracao de jurisprudencia ficticia ou a citacao de precedentes inexistentes;
- Os parametros de configuracao do modelo devem ser documentados e controlados.

### 3.3 Art. 6 -- Dados Pessoais Sensiveis

O Art. 6 estabelece restricoes especificas ao tratamento de **dados pessoais sensiveis** por sistemas de IA no Judiciario.

**Implicacoes para o LABI-JFCE:**

- E vedado o envio de dados pessoais sensiveis a modelos de IA externos (APIs de terceiros);
- Dados que revelem origem racial ou etnica, conviccao religiosa, opiniao politica, filiacao sindical, dados referentes a saude, vida sexual ou dados geneticos devem ser anonimizados antes de qualquer processamento por IA;
- O tratamento de dados pessoais sensiveis por IA deve observar integralmente a Lei Geral de Protecao de Dados (LGPD -- Lei n. 13.709/2018);
- Processos sob segredo de justica exigem cautelas adicionais.

---

## 4. Lacuna Regulatoria: IA Generativa

### 4.1 Contexto

A Resolucao CNJ n. 332/2020 foi elaborada em um contexto de **IA tradicional** (modelos preditivos, classificadores, sistemas baseados em regras), anterior a popularizacao dos modelos de Inteligencia Artificial Generativa (IA-GEN), como os grandes modelos de linguagem (LLMs).

A IA Generativa apresenta desafios que nao foram integralmente contemplados pela resolucao original:

| Aspecto | IA Tradicional (332/2020) | IA Generativa (LLMs) |
|---------|--------------------------|----------------------|
| Previsibilidade | Alta -- resultados deterministicos | Baixa -- resultados probabilisticos |
| Transparencia | Modelo auditavel | Modelo de "caixa-preta" com bilhoes de parametros |
| Controle de fontes | Fontes definidas no treinamento | Fontes difusas, risco de "alucinacao" |
| Dados de entrada | Estruturados e controlados | Texto livre, risco de insercao indevida de dados |
| Geracao de conteudo | Classificacao/predicao | Criacao de texto, codigo, analises |

### 4.2 Abordagem do LABI-JFCE

O LABI-JFCE adota uma abordagem de **interpretacao extensiva e proativa** da Resolucao 332/2020, aplicando seus principios ao contexto da IA Generativa com as seguintes medidas adicionais:

1. **Supervisao humana obrigatoria** em todos os niveis de uso de IA-GEN (vide Protocolo de Supervisao Humana);
2. **Verificacao de fontes** obrigatoria para qualquer conteudo juridico gerado por IA;
3. **Proibicao expressa** de submissao de dados pessoais a ferramentas de IA externas;
4. **Documentacao de prompts** e parametros utilizados em cada interacao;
5. **Avaliacao de alucinacoes** como item obrigatorio em todas as revisoes de output;
6. **Aplicacao do principio da precaucao** em situacoes de incerteza regulatoria.

---

## 5. Framework de Riscos do CNJ

A Resolucao 332/2020 e documentos complementares do CNJ identificam quatro categorias fundamentais de risco no uso de IA pelo Judiciario:

### 5.1 (i) Risco de Erro

Refere-se a possibilidade de a IA produzir resultados **incorretos, imprecisos ou desatualizados**, afetando a qualidade da prestacao jurisdicional.

**Manifestacoes no contexto de IA-GEN:**
- Alucinacoes: geracao de jurisprudencia, legislacao ou doutrina inexistentes;
- Desatualizacao: referencias a normas revogadas ou jurisprudencia superada;
- Interpretacoes equivocadas de dispositivos legais;
- Erros factuais em analises de casos concretos.

### 5.2 (ii) Risco de Discriminacao

Refere-se a possibilidade de a IA **reproduzir ou amplificar vieses** presentes nos dados de treinamento, resultando em tratamento desigual e injusto.

**Manifestacoes no contexto de IA-GEN:**
- Vieses de genero em analises de direito de familia ou trabalhista;
- Vieses raciais em analises de direito penal ou previdenciario;
- Vieses socioeconomicos na avaliacao de casos envolvendo populacoes vulneraveis;
- Reproducao de estereotipos presentes na base de treinamento.

### 5.3 (iii) Risco de Privacidade

Refere-se a possibilidade de **exposicao indevida de dados pessoais** ou protegidos por sigilo judicial, especialmente quando utilizadas ferramentas de IA de terceiros.

**Manifestacoes no contexto de IA-GEN:**
- Insercao inadvertida de dados pessoais em prompts enviados a APIs externas;
- Retencao de dados sensiveis nos modelos de IA;
- Vazamento de informacoes protegidas por segredo de justica;
- Uso de dados judiciais para treinamento de modelos sem autorizacao.

### 5.4 (iv) Risco de Transparencia/Opacidade

Refere-se a dificuldade de **compreender e explicar** os processos decisorios dos sistemas de IA, comprometendo o direito ao contraditorio e a ampla defesa.

**Manifestacoes no contexto de IA-GEN:**
- Impossibilidade de reproduzir exatamente o mesmo output para o mesmo input;
- Dificuldade de explicar a cadeia de raciocinio do modelo;
- Ausencia de rastreabilidade das fontes utilizadas;
- Opacidade dos criterios que levaram a uma determinada sugestao ou analise.

---

## 6. Mitigacao de Riscos pela Metodologia LABI-JFCE

A metodologia do LABI-JFCE incorpora mecanismos especificos de mitigacao para cada categoria de risco identificada pelo CNJ:

### 6.1 Mitigacao do Risco de Erro

| Medida | Descricao | Fase da Metodologia |
|--------|-----------|---------------------|
| Verificacao cruzada de fontes | Todo conteudo juridico gerado por IA deve ser verificado contra fontes primarias | Desenvolvimento / Validacao |
| Testes com especialistas | Servidores e magistrados validam a acuracia do conteudo | Validacao |
| Atualizacao de bases | Manutencao de bases legislativas e jurisprudenciais atualizadas | Sustentacao |
| Revisao humana obrigatoria | Nenhum output de IA-GEN e publicado sem revisao humana | Todas as fases |
| Documentacao de limitacoes | Cada produto documenta explicitamente suas limitacoes | Documentacao |

### 6.2 Mitigacao do Risco de Discriminacao

| Medida | Descricao | Fase da Metodologia |
|--------|-----------|---------------------|
| Avaliacao de vieses | Testes especificos para identificar vieses nos outputs | Validacao |
| Diversidade nos testes | Casos de teste que contemplem diversas demografias | Validacao |
| Revisao por equipe diversa | Composicao diversa na equipe de revisao | Todas as fases |
| Monitoramento continuo | Acompanhamento pos-implantacao para deteccao de vieses | Sustentacao |
| Canal de denuncia | Mecanismo para reporte de outputs discriminatorios | Sustentacao |

### 6.3 Mitigacao do Risco de Privacidade

| Medida | Descricao | Fase da Metodologia |
|--------|-----------|---------------------|
| Anonimizacao obrigatoria | Dados pessoais removidos antes do envio a IA | Todas as fases |
| Proibicao de dados em IA externa | Dados pessoais nunca sao enviados a APIs de terceiros | Todas as fases |
| Modelos locais para dados sensiveis | Uso de modelos on-premise quando necessario tratar dados sensiveis | Desenvolvimento |
| Soberania de dados | Dados permanecem em territorio nacional | Infraestrutura |
| Registro de acesso | Log de todas as interacoes com ferramentas de IA | Todas as fases |

### 6.4 Mitigacao do Risco de Transparencia/Opacidade

| Medida | Descricao | Fase da Metodologia |
|--------|-----------|---------------------|
| Documentacao de prompts | Registro de todos os prompts e parametros utilizados | Todas as fases |
| Trilha de auditoria | Registro completo do processo decisorio apoiado por IA | Todas as fases |
| Explicabilidade | Capacidade de explicar como a IA chegou ao resultado | Desenvolvimento / Validacao |
| Disclosure obrigatorio | Indicacao clara quando conteudo foi gerado ou apoiado por IA | Todas as fases |
| Publicacao de metodologia | Metodologia e criterios publicamente acessiveis | Documentacao |

---

## 7. Precedente PCA-CNJ

### 7.1 Contexto do Precedente

O Procedimento de Controle Administrativo (PCA) junto ao CNJ que analisou o caso de magistrado que utilizou o ChatGPT como ferramenta auxiliar na elaboracao de decisoes judiciais constitui um importante precedente para a atuacao do LABI-JFCE.

### 7.2 Conclusao do CNJ

O CNJ considerou **aceitavel** o uso de ferramentas de IA Generativa (como o ChatGPT) por magistrados, **desde que observadas as seguintes condicoes**:

1. **Supervisao humana integral**: o magistrado deve ler, compreender e validar integralmente o conteudo gerado pela IA;
2. **Responsabilidade do magistrado**: a responsabilidade pela decisao permanece integralmente com o magistrado, independentemente do uso de IA;
3. **Vedacao de delegacao decisoria**: a IA nao substitui o julgamento humano, atuando exclusivamente como ferramenta de apoio;
4. **Protecao de dados**: dados pessoais e informacoes protegidas por sigilo nao devem ser inseridos em ferramentas externas.

### 7.3 Implicacoes para o LABI-JFCE

Este precedente:

- **Valida** a abordagem do LABI-JFCE de desenvolver ferramentas de IA-GEN para apoio a atividade judicial;
- **Reforca** a obrigatoriedade de supervisao humana em todos os niveis;
- **Estabelece** parametros minimos de conformidade que devem ser incorporados a todos os produtos;
- **Confirma** que o uso responsavel de IA-GEN no Judiciario e possivel e desejavel, desde que observadas as cautelas necessarias.

---

## 8. Checklist de Compliance por Produto

Todo produto desenvolvido pelo LABI-JFCE deve ser avaliado conforme o checklist abaixo antes de sua implantacao:

### 8.1 Compatibilidade com Direitos Fundamentais (Art. 4)

- [ ] O produto foi avaliado quanto ao impacto sobre a dignidade da pessoa humana
- [ ] O produto preserva o direito ao devido processo legal
- [ ] O produto respeita o contraditorio e a ampla defesa
- [ ] O produto nao restringe indevidamente a igualdade de tratamento
- [ ] Foi realizada avaliacao de impacto em direitos fundamentais
- [ ] A avaliacao foi documentada e arquivada

### 8.2 Seguranca Juridica (Art. 5)

- [ ] Os resultados do produto sao verificaveis contra fontes primarias
- [ ] As fontes juridicas utilizadas sao atualizadas e confiaveis
- [ ] O produto nao gera jurisprudencia ficticia
- [ ] Os parametros de configuracao estao documentados
- [ ] Existe mecanismo de verificacao de atualizacao legislativa
- [ ] Os outputs sao rastreaveis e auditaveis

### 8.3 Protecao de Dados Sensiveis (Art. 6)

- [ ] O produto nao envia dados pessoais sensiveis a servicos externos
- [ ] Existe mecanismo de anonimizacao/pseudonimizacao implementado
- [ ] O tratamento de dados esta em conformidade com a LGPD
- [ ] Processos sob segredo de justica recebem tratamento diferenciado
- [ ] Existe politica de retencao e exclusao de dados
- [ ] Os logs de acesso estao implementados e funcionais

### 8.4 Supervisao Humana

- [ ] O nivel de supervisao humana adequado foi definido (Level 1, 2 ou 3)
- [ ] Os revisores foram designados e capacitados
- [ ] O fluxo de aprovacao esta implementado
- [ ] Existe procedimento de escalacao para outputs questionaveis
- [ ] A trilha de auditoria esta funcional
- [ ] Os requisitos de treinamento para supervisores foram cumpridos

### 8.5 Transparencia e Explicabilidade

- [ ] E possivel explicar como o produto chega aos seus resultados
- [ ] Existe disclosure claro sobre o uso de IA
- [ ] Os prompts e parametros utilizados estao documentados
- [ ] A metodologia e acessivel aos interessados
- [ ] Existe mecanismo de feedback para usuarios

---

## 9. Pontos de Verificacao por Fase da Metodologia

### 9.1 Fase de Ideacao e Descoberta

| Ponto de Verificacao | Responsavel | Evidencia |
|-----------------------|-------------|-----------|
| Avaliacao preliminar de impacto em direitos fundamentais | Lider do projeto | Documento de avaliacao assinado |
| Classificacao de dados envolvidos | Responsavel por dados | Matriz de classificacao |
| Definicao do nivel de supervisao humana | Comite de governanca | Ata de reuniao |
| Identificacao de riscos do CNJ aplicaveis | Lider do projeto | Matriz de riscos |

### 9.2 Fase de Desenvolvimento e Prototipacao

| Ponto de Verificacao | Responsavel | Evidencia |
|-----------------------|-------------|-----------|
| Implementacao de mecanismos de anonimizacao | Equipe tecnica | Codigo-fonte e testes |
| Implementacao de trilha de auditoria | Equipe tecnica | Logs funcionais |
| Implementacao de controles de acesso | Equipe tecnica | Matriz de permissoes |
| Documentacao de prompts e parametros | Equipe tecnica | Repositorio de prompts |

### 9.3 Fase de Validacao e Testes

| Ponto de Verificacao | Responsavel | Evidencia |
|-----------------------|-------------|-----------|
| Testes de acuracia com especialistas juridicos | Equipe de validacao | Relatorio de testes |
| Testes de vieses e discriminacao | Equipe de validacao | Relatorio de vieses |
| Verificacao de alucinacoes | Revisor juridico | Laudo de verificacao |
| Teste de protecao de dados | Equipe de seguranca | Relatorio de pentest |

### 9.4 Fase de Implantacao

| Ponto de Verificacao | Responsavel | Evidencia |
|-----------------------|-------------|-----------|
| Checklist de compliance completo e aprovado | Comite de governanca | Checklist assinado |
| Treinamento de supervisores realizado | Coordenacao LABI | Certificados de treinamento |
| Fluxos de supervisao humana operacionais | Lider do projeto | Evidencia de fluxo funcional |
| Disclosure de uso de IA implementado | Equipe tecnica | Interface com aviso visivel |

### 9.5 Fase de Sustentacao

| Ponto de Verificacao | Responsavel | Evidencia |
|-----------------------|-------------|-----------|
| Monitoramento continuo de desempenho e vieses | Equipe de sustentacao | Dashboards e relatorios |
| Atualizacao de bases legislativas e jurisprudenciais | Equipe juridica | Registro de atualizacoes |
| Revisao periodica de conformidade | Comite de governanca | Relatorio semestral |
| Atendimento a incidentes de privacidade | Equipe de seguranca | Registro de incidentes |

---

## 10. Mapeamento: Requisitos CNJ x Fases da Metodologia

| Requisito CNJ | Art. | Fase: Ideacao | Fase: Desenvolvimento | Fase: Validacao | Fase: Implantacao | Fase: Sustentacao |
|---------------|------|:---:|:---:|:---:|:---:|:---:|
| Compatibilidade com direitos fundamentais | Art. 4 | Avaliacao de impacto | Implementacao de salvaguardas | Testes de impacto | Checklist final | Monitoramento |
| Seguranca juridica | Art. 5 | Definicao de fontes | Verificacao de fontes | Testes de acuracia | Validacao juridica | Atualizacao de bases |
| Protecao de dados sensiveis | Art. 6 | Classificacao de dados | Anonimizacao | Pentest | Controles de acesso | Monitoramento de incidentes |
| Transparencia | Art. 7 | Planejamento de disclosure | Trilha de auditoria | Testes de explicabilidade | Disclosure implementado | Relatorios periodicos |
| Supervisao humana | Art. 8 | Definicao de niveis | Fluxos de aprovacao | Validacao de fluxos | Treinamento | Auditoria de supervisao |
| Nao discriminacao | Art. 9 | Avaliacao de vieses potenciais | Testes de diversidade | Avaliacao de vieses | Monitoramento inicial | Monitoramento continuo |
| Auditabilidade | Art. 10 | Requisitos de log | Implementacao de logs | Verificacao de logs | Ativacao de auditoria | Revisao de logs |

---

## 11. Disposicoes Finais

### 11.1 Revisao do Documento

Este documento deve ser revisado:

- **Semestralmente**, pelo Comite de Governanca do LABI-JFCE;
- **Extraordinariamente**, quando houver alteracao na Resolucao CNJ 332/2020 ou publicacao de nova regulamentacao sobre IA no Judiciario;
- **A qualquer tempo**, por solicitacao fundamentada de qualquer membro do LABI-JFCE.

### 11.2 Documentos Correlatos

- LGPD e Protecao de Dados no Desenvolvimento de Produtos
- Etica no Uso de IA no Judiciario
- Protocolo de Supervisao Humana
- Manual de IA nos Tribunais (CNJ)
- Resolucao CNJ n. 332/2020

### 11.3 Vigencia

Este documento entra em vigor na data de sua aprovacao pelo Comite de Governanca do LABI-JFCE.

---

**Elaborado por:** LABI-JFCE -- Laboratorio de Inovacao da Justica Federal do Ceara
**Aprovacao:** Comite de Governanca do LABI-JFCE
