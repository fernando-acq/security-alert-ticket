# 🚨 Security Alert Ticket - Phishing Incident Response

Documentação completa de resposta a incidente de phishing com análise forense, contenção de malware e mitigação de ameaças.
> **Nota:** O cenário do incidente documentado abaixo é baseado em um exercício prático do Google Cybersecurity Professional Certificate. A análise, documentação técnica e estruturação seguindo o NIST Incident Response Framework foram desenvolvidas por mim.

## 📋 Descrição

Este projeto demonstra a resposta profissional a um incidente de segurança cibernética envolvendo um ataque de phishing que comprometeu o sistema de um funcionário. Atuando como parte da equipe de **SOC Nível 2**, foram realizadas ações de contenção imediata, análise forense detalhada e implementação de medidas preventivas.

O incidente foi identificado pelo **IDS (Intrusion Detection System)** após a execução de arquivo malicioso pelo usuário, caracterizando tentativa de **SERVER-MAIL** e download de malware. O hash do arquivo foi utilizado como **IoC (Indicator of Compromise)** primário para identificação e erradicação completa da ameaça.

## 🎯 Objetivos do Projeto

- Documentar resposta estruturada a incidente de phishing
- Demonstrar análise forense de malware
- Aplicar procedimentos de contenção e erradicação
- Implementar medidas preventivas e lições aprendidas
- Seguir boas práticas de SOC e Incident Response

## 🛠️ Tecnologias e Conceitos

- **SOC Operations** (Security Operations Center)
- **IDS** (Intrusion Detection System)
- **IoC Analysis** (Indicators of Compromise)
- **Phishing Detection** e análise
- **Malware Forensics** (análise de hash)
- **Incident Response** e documentação
- **Threat Intelligence**

## 📁 Estrutura do Projeto

```
security-alert-ticket/
│
├── README.md                    # Documentação do projeto
├── alert_ticket.md              # Ticket completo do incidente
├── forensic_analysis.md         # Análise forense detalhada
└── phishing_playbook.md         # Playbook de resposta a phishing
```

## 🚨 Resumo do Incidente

### Informações do Ticket

| Campo | Valor |
|-------|-------|
| **ID do Ticket** | A-2703 |
| **Tipo de Alerta** | SERVER-MAIL - Tentativa de phishing e possível download de malware |
| **Severidade** | Média |
| **Status** | Escalonado para SOC Nível 2 |
| **Data** | 20 de julho de 2022, 09:30:14 |

### Linha do Tempo

```
09:30:14 - E-mail malicioso recebido pelo funcionário
09:3X:XX - Usuário abre anexo "bfsvc.exe"
09:3X:XX - Arquivo malicioso cria executáveis adicionais
09:3X:XX - IDS detecta atividade suspeita
09:4X:XX - SOC Nível 1 cria ticket A-2703
10:XX:XX - Escalonamento para SOC Nível 2
10:XX:XX - Início da contenção e análise forense
```

### Vetor de Ataque

**Tipo:** Phishing via e-mail com anexo malicioso

**Indicadores:**
- Incompatibilidade entre nome do remetente e endereço de e-mail
- Domínio suspeito (.su - Rússia)
- Endereço IP de origem suspeito (114.114.114.114)
- Arquivo executável (.exe) disfarçado de documento
- Engenharia social (vaga de emprego + senha)

## 🔍 Análise do E-mail Malicioso

### Cabeçalho do E-mail

```
De: Def Communications <76tguyhh6tgftrt7tg.su> <114.114.114.114>
Para: hr@inergy.com <176.157.125.93>
Data: 20/07/2022 09:30:14
Assunto: Re: Vaga para Engenheiro de Infraestrutura
Anexo: bfsvc.exe
```

### Red Flags Identificados

1. ✅ **Domínio suspeito:** `.su` (União Soviética - domínio obsoleto)
2. ✅ **Nome aleatório:** `76tguyhh6tgftrt7tg` (não é domínio corporativo)
3. ✅ **IP de origem:** `114.114.114.114` (China - inconsistente com remetente)
4. ✅ **Discrepância:** "Def Communications" vs domínio `.su`
5. ✅ **Anexo executável:** `.exe` em vez de documento (.pdf, .docx)
6. ✅ **Engenharia social:** Senha para "privacidade" (paradise10789)
7. ✅ **Nome do arquivo:** `bfsvc.exe` (tenta se passar por serviço legítimo)

## 🔐 IoC (Indicators of Compromise)

### IoC Primário

**Hash SHA-256 do Malware:**
```
54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b
```

### IoCs Secundários

**Domínio:**
- `76tguyhh6tgftrt7tg.su`

**Endereços IP:**
- `114.114.114.114` (origem do e-mail)
- `176.157.125.93` (destinatário comprometido)

**Arquivo:**
- Nome: `bfsvc.exe`
- Tipo: Executável Windows
- Comportamento: Cria múltiplos executáveis adicionais

## 📊 Análise de Severidade

### Classificação: Média

**Fatores de Risco:**
- ✅ Sistema comprometido
- ✅ Execução de malware confirmada
- ✅ Possível persistência no sistema
- ❌ Sem evidência de exfiltração de dados (ainda)
- ❌ Contenção em andamento

**Justificativa:**
- Impacto limitado a um único sistema
- Detectado rapidamente pelo IDS
- Sem propagação lateral confirmada
- Possibilidade de contenção efetiva

## 🛡️ Ações de Resposta

### Fase 1: Contenção

1. **Isolamento do sistema comprometido**
   - Desconexão da rede
   - Bloqueio de acesso remoto
   - Quarentena do equipamento

2. **Bloqueio de IoCs**
   - Hash do malware adicionado ao antivírus
   - Domínio bloqueado no firewall
   - IP de origem bloqueado no gateway

### Fase 2: Erradicação

1. **Remoção do malware**
   - Scan completo com antivírus atualizado
   - Remoção manual de arquivos criados
   - Limpeza de registros do Windows

2. **Verificação de persistência**
   - Análise de startup entries
   - Verificação de scheduled tasks
   - Inspeção de serviços do sistema

### Fase 3: Recuperação

1. **Restauração do sistema**
   - Backup limpo ou reimagem
   - Reinstalação de aplicações
   - Restauração de dados verificados

2. **Validação**
   - Scan de segurança pós-recuperação
   - Monitoramento intensivo
   - Reconexão gradual à rede

### Fase 4: Lições Aprendidas

1. **Medidas preventivas**
   - Treinamento de phishing awareness
   - Bloqueio de anexos .exe em e-mails
   - Filtros de e-mail aprimorados

2. **Melhorias**
   - Atualização de playbooks
   - Revisão de políticas de segurança
   - Implementação de sandboxing

## 📈 Impacto e Consequências

### Impacto Técnico

- Sistema comprometido: 1 workstation
- Malware executado: Sim
- Propagação lateral: Não detectada
- Dados exfiltrados: Não confirmado

### Impacto nos Negócios

- Downtime: ~4 horas (contenção + recuperação)
- Produtividade: 1 funcionário afetado
- Dados: Sem perda confirmada
- Reputação: Incidente interno, sem exposição

## 🔒 Aplicações em Cibersegurança

Este projeto demonstra competências essenciais para:

- **SOC Analyst:** Triagem e análise de alertas de segurança
- **Incident Responder:** Contenção e erradicação de ameaças
- **Threat Analyst:** Análise de IoCs e TTPs
- **Security Engineer:** Implementação de controles preventivos
- **Forensic Analyst:** Análise forense de malware

## 📚 Conceitos Aplicados

- Análise de e-mails de phishing
- Identificação de IoCs (hash, domínios, IPs)
- Resposta a incidentes (NIST Framework)
- Análise forense básica
- Documentação técnica de incidentes
- Procedimentos de SOC
- Comunicação técnica clara

## 🎓 Metodologia

### Framework de Resposta

Baseado no **NIST Incident Response Framework:**

1. **Preparation** (Preparação)
2. **Detection & Analysis** (Detecção e Análise)
3. **Containment, Eradication & Recovery** (Contenção, Erradicação e Recuperação)
4. **Post-Incident Activity** (Atividades Pós-Incidente)

### Processo de Documentação

- Ticket de alerta estruturado
- Timeline detalhado de eventos
- IoCs documentados
- Ações de resposta registradas
- Lições aprendidas capturadas

## 💡 Lições Aprendidas

### O Que Funcionou Bem

✅ IDS detectou atividade maliciosa rapidamente  
✅ Processo de escalonamento eficiente  
✅ Contenção realizada antes de propagação  
✅ IoCs identificados e documentados  

### Oportunidades de Melhoria

⚠️ Treinamento de usuários (phishing awareness)  
⚠️ Bloqueio de anexos executáveis em e-mails  
⚠️ Implementação de sandbox para análise de anexos  
⚠️ EDR (Endpoint Detection and Response) mais robusto  

## 🤝 Contribuições

Sugestões e melhorias são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

## 👤 Autor

**Fernando Acquesta**
- GitHub: [@fernando-acq](https://github.com/fernando-acq)
- LinkedIn: [Fernando Acquesta](https://www.linkedin.com/in/fernando-acquesta-cybersecurity)

---

⭐ Se este projeto ajudou você a entender melhor resposta a incidentes de phishing e operações de SOC, considere dar uma estrela no repositório!
