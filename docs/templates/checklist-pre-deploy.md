# Checklist Pré-Deploy

**Produto**: [Nome]
**Versão**: [X.Y.Z]
**Data**: [YYYY-MM-DD]
**Responsável**: [Nome]
**Nível de complexidade**: [1 / 2 / 3]

---

## Testes

- [ ] Todos os testes unitários passando
- [ ] Todos os testes de integração passando
- [ ] Cobertura acima do threshold (Nível 1: 60%, Nível 2: 80%, Nível 3: 90%)
- [ ] Nenhum teste ignorado/skipped sem justificativa
- [ ] Testes de regressão executados

## Segurança

- [ ] Scan de vulnerabilidades executado (resultado limpo)
- [ ] Auditoria de dependências executada (sem vulnerabilidades críticas)
- [ ] Nenhum secret/chave no código-fonte
- [ ] Inputs do usuário sanitizados
- [ ] Queries parametrizadas (sem SQL injection)
- [ ] HTTPS configurado
- [ ] Rate limiting configurado (endpoints públicos)
- [ ] CORS configurado restritivamente

## Qualidade de Código

- [ ] Linter passando sem erros
- [ ] Formatter aplicado
- [ ] Nenhum TODO/FIXME crítico no código
- [ ] Code review aprovado (Nível 2: 1 revisor, Nível 3: 2 revisores)
- [ ] Sem console.log/print em código de produção

## Documentação

- [ ] CLAUDE.md atualizado com estado atual
- [ ] README atualizado
- [ ] API documentada (endpoints, payloads)
- [ ] CHANGELOG atualizado
- [ ] Variáveis de ambiente documentadas

## Infraestrutura

- [ ] Ambiente de staging testado
- [ ] Plano de rollback documentado
- [ ] Monitoramento configurado (health check)
- [ ] Backups automatizados
- [ ] Logs configurados (sem dados pessoais)
- [ ] SSL/TLS configurado

## Compliance (Nível 2 e 3)

- [ ] Checklist CNJ 332/2020 verificado
- [ ] Dados pessoais criptografados (at rest e in transit)
- [ ] Controle de acesso implementado (RBAC)
- [ ] Trilha de auditoria funcional
- [ ] Supervisão humana definida e implementada
- [ ] Disclosure de uso de IA visível

## Compliance Adicional (Nível 3)

- [ ] DPO (Encarregado de Dados) consultado
- [ ] Avaliação de impacto em Direitos Fundamentais
- [ ] Dados hospedados em território brasileiro
- [ ] Pentest realizado
- [ ] Relatório de Impacto (RIPD) elaborado
- [ ] Revisão jurídica aprovada

## Aprovações

| Papel | Nome | Data | Assinatura |
|-------|------|------|-----------|
| Tech Lead | | | [ ] |
| Domain Expert | | | [ ] |
| Compliance (Nível 2/3) | | | [ ] |
| DPO (Nível 3) | | | [ ] |

---

**Deploy autorizado**: [ ] Sim / [ ] Não

**Observações**: [Notas adicionais]
