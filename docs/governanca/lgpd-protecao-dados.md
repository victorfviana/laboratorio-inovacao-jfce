# LGPD e Proteção de Dados no Desenvolvimento de Produtos

## Princípios da LGPD Aplicáveis

| Princípio | Descrição | Aplicação no LABI-JFCE |
|-----------|-----------|------------------------|
| **Finalidade** | Tratamento para propósitos legítimos e específicos | Dados processados apenas para a finalidade declarada do produto |
| **Adequação** | Compatibilidade com as finalidades informadas | Não coletar dados além do necessário |
| **Necessidade** | Limitação ao mínimo necessário | Minimização de dados |
| **Transparência** | Informações claras sobre o tratamento | Usuários informados sobre uso de IA |
| **Segurança** | Medidas técnicas e administrativas | Criptografia, controle de acesso, auditoria |
| **Prevenção** | Medidas para prevenir danos | TDD, AI Jail, scanners de segurança |
| **Não discriminação** | Impossibilidade de tratamento discriminatório | Testes de viés, revisão ética |
| **Responsabilização** | Demonstração de conformidade | Documentação, logs, relatórios |

---

## Classificação de Dados no Judiciário

| Categoria | Exemplos | Nível de Proteção | Pode Enviar para IA Externa? |
|-----------|----------|-------------------|------------------------------|
| **Dados públicos** | Número do processo, movimentações públicas | Básico | Sim, com cautela |
| **Dados restritos** | Dados funcionais de servidores | Elevado | Anonimizados apenas |
| **Dados sensíveis** | Dados de partes, informações financeiras | Alto | Nunca |
| **Segredo de justiça** | Processos sigilosos, menores | Máximo | Nunca |

---

## Regras para Uso de IA com Dados Judiciais

### O que NUNCA fazer

1. **NUNCA** inserir dados pessoais em ferramentas de IA externas
2. **NUNCA** processar dados em segredo de justiça com IA sem protocolo específico
3. **NUNCA** armazenar dados pessoais em texto plano
4. **NUNCA** logar dados pessoais em arquivos de log
5. **NUNCA** transmitir dados pessoais sem criptografia

### O que SEMPRE fazer

1. **SEMPRE** anonimizar dados antes de processamento por IA
2. **SEMPRE** usar modelos locais para dados sensíveis quando possível
3. **SEMPRE** criptografar dados pessoais (at rest e in transit)
4. **SEMPRE** implementar controle de acesso (RBAC)
5. **SEMPRE** manter logs de auditoria
6. **SEMPRE** documentar o tratamento de dados no CLAUDE.md

---

## Requisitos Técnicos

### Criptografia

| Tipo | Requisito | Implementação |
|------|-----------|---------------|
| **At Rest** | Dados criptografados no banco | AES-256, pgcrypto |
| **In Transit** | Toda comunicação criptografada | TLS 1.3, HTTPS |
| **Backups** | Backups criptografados | Criptografia no nível do backup |

### Controle de Acesso

- Autenticação forte (senha + 2FA para sistemas críticos)
- Autorização por papel (RBAC)
- Princípio de menor privilégio
- Sessões com timeout automático

### Soberania de Dados (Nível 3)

- Dados devem permanecer em território brasileiro
- AWS (sa-east-1), Azure (Brazil South), GCP (southamerica-east1)
- Para máxima segurança: infraestrutura on-premise da JFCE

---

## Checklist LGPD por Produto

- [ ] Mapeamento de dados pessoais tratados
- [ ] Base legal para tratamento identificada
- [ ] Criptografia at rest e in transit implementada
- [ ] Controle de acesso implementado (RBAC)
- [ ] Logs de auditoria configurados
- [ ] Política de retenção definida
- [ ] Mecanismo de exclusão implementado
- [ ] Dados hospedados no Brasil (Nível 3)
- [ ] Procedimento de incidente documentado
- [ ] DPO consultado (Nível 3)
