# Fase 8: Validação e Feedback

**Duração estimada**: 1-2 semanas (contínuo)
**Objetivo**: Colocar o produto nas mãos dos usuários reais e coletar feedback estruturado.

---

## Propósito

> Não gaste recurso, tempo ou dinheiro com algo que ninguém quer usar. Valide cedo e com frequência.

O produto não está "pronto" após o deploy. Ele está em validação. Esta fase determina se a solução resolve o problema identificado na Fase 1.

---

## Processo

### 1. Teste Interno (Dia 1-2)

A equipe do laboratório testa o produto:

- Executar todos os fluxos principais
- Testar edge cases conhecidos
- Verificar responsividade e acessibilidade
- Documentar bugs encontrados (via GitHub Issues)

### 2. Beta com Usuários Selecionados (Dia 3-7)

Selecionar um grupo representativo:

| Público | Quantidade Sugerida | Critério de Seleção |
|---------|--------------------:|---------------------|
| Servidores | 5-10 | Diferentes varas/setores |
| Magistrados | 2-3 | Diferentes perfis de uso |
| TI | 2-3 | Avaliação técnica |

**Instruções para beta testers:**
1. Apresentar o produto e seu propósito
2. Deixar usar livremente (sem guiar)
3. Observar dificuldades e pontos de confusão
4. Coletar feedback estruturado

### 3. Coleta de Feedback

**Canais de feedback:**

| Canal | Tipo de Feedback | Ferramenta |
|-------|-----------------|------------|
| Formulário in-app | Satisfação, sugestões | Formulário integrado |
| Entrevistas | Qualitativo, profundo | Reunião 1:1 (15-30min) |
| GitHub Issues | Bugs, melhorias técnicas | Template de bug report |
| Analytics | Quantitativo, comportamento | Métricas de uso básicas |

**Perguntas estruturadas para feedback:**

1. O produto resolve o problema que você tinha?
2. Quanto tempo você economiza comparado ao processo anterior?
3. O que foi confuso ou difícil de usar?
4. O que está faltando?
5. Você usaria isso no seu dia a dia?
6. De 1 a 10, qual a probabilidade de recomendar para um colega?

### 4. Ciclo de Iteração

```mermaid
graph LR
    F[Feedback] --> P[Priorizar]
    P --> H[Novas histórias]
    H --> T[TDD - Fase 4]
    T --> D[Deploy]
    D --> F
```

1. Compilar todo o feedback recebido
2. Categorizar: bugs, melhorias, novas features
3. Priorizar por impacto e esforço
4. Criar novas histórias de usuário
5. Retornar à Fase 4 (TDD) para implementar
6. Deploy incremental (small releases -- princípio XP)

### 5. Critérios de Validação

O produto é considerado validado quando:

| Critério | Threshold |
|----------|-----------|
| Resolve o problema original | Sim (confirmado por usuários) |
| Adoção pelos usuários | >60% dos beta testers usam regularmente |
| Satisfação | NPS >= 7 |
| Bugs críticos | Zero em produção |
| Performance | Tempo de resposta < 2s |

Se os critérios NÃO forem atingidos:
- Analisar o feedback para entender o porquê
- Pivotar a solução se necessário (voltar à Fase 1)
- Ou iterar com melhorias incrementais (Fase 4)

---

## Checklist de Conclusão

- [ ] Teste interno completo, bugs críticos corrigidos
- [ ] Beta com usuários reais realizado
- [ ] Feedback coletado e documentado
- [ ] Priorização de melhorias definida
- [ ] Critérios de validação avaliados
- [ ] Decisão tomada: seguir, iterar, ou pivotar
- [ ] Retrospectiva realizada (`docs/templates/retrospectiva-template.md`)

---

## Próxima Fase

Com o produto validado, avançar para a [Fase 9: Manutenção e Evolução](09-manutencao-evolucao.md).
