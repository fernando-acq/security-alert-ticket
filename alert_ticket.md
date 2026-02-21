# 🎫 Ticket de Alerta de Segurança - A-2703

**Tipo:** Incidente de Segurança - Phishing  
**Severidade:** Média  
**Status:** Resolvido  
**Analista:** Fernando Acquesta (SOC Nível 2)

---

## Informações do Ticket

| Campo | Detalhes |
|-------|----------|
| **ID do Ticket** | A-2703 |
| **Tipo de Alerta** | SERVER-MAIL - Tentativa de phishing e possível download de malware |
| **Severidade** | Média |
| **Prioridade** | Alta |
| **Data de Criação** | 20/07/2022 - 09:45:00 |
| **Data de Resolução** | 20/07/2022 - 14:30:00 |
| **Tempo de Resolução** | 4 horas 45 minutos |
| **Criado por** | SOC Nível 1 |
| **Atribuído a** | SOC Nível 2 - Fernando Acquesta |
| **Sistema Afetado** | Workstation - RH Department |
| **Usuário Afetado** | hr@inergy.com |

---

## Detalhes do Alerta

### Descrição Inicial

O usuário pode ter aberto um e-mail malicioso e aberto anexos ou clicado em links. IDS detectou atividade suspeita após execução de arquivo.

### Alertas do IDS

```
[ALERTA] SERVER-MAIL: Tentativa de phishing detectada
[ALERTA] Execução de arquivo suspeito: bfsvc.exe
[ALERTA] Criação de múltiplos executáveis no sistema
[ALERTA] Conexão de saída para IP suspeito: 114.114.114.114
```

---

## Comentários do Chamado (SOC Nível 1)

**Data/Hora:** 20/07/2022 - 09:45:00  
**Analista:** SOC Nível 1

```
Um funcionário recebeu um e-mail com anexo de um arquivo. Ao acessar o 
arquivo, foram criados vários outros arquivos executáveis em seu computador. 
Logo, por meio do IDS, a equipe de SOC foi notificada do caso.

Devido às incompatibilidades entre o nome do remetente e o endereço de e-mail, 
além do arquivo malicioso executável em anexo, é concreta a certeza de que 
seja um ataque de phishing.

Pelo fato do arquivo já ter comprometido os sistemas do funcionário é 
necessário uma visão mais cuidadosa sobre o caso, por isso estarei escalonando 
o caso para a equipe de SOC de nível dois.

Status: ESCALONADO
```

---

## Análise Inicial (SOC Nível 2)

**Data/Hora:** 20/07/2022 - 10:00:00  
**Analista:** Fernando Acquesta

### Evidências Coletadas

#### 1. E-mail Malicioso

```
De: Def Communications <76tguyhh6tgftrt7tg.su> <114.114.114.114>
Enviado: quarta-feira, 20 de julho de 2022 09:30:14 AM
Para: hr@inergy.com <176.157.125.93>
Assunto: Re: Vaga para Engenheiro de Infraestrutura

Prezado RH da Inergy,

Estou escrevendo para expressar meu interesse na vaga de engenheiro 
anunciada no site.

Segue em anexo meu currículo e carta de apresentação. Por questões de 
privacidade, o arquivo está protegido por senha. Use a senha paradise10789 
para abrir.

Obrigado,

Clyde West

Anexo: filename="bfsvc.exe"
```

#### 2. Indicadores de Comprometimento (IoCs)

**Hash do Arquivo Malicioso:**
```
SHA-256: 54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b
Arquivo: bfsvc.exe
Tipo: PE32 executable (Windows)
```

**Domínio Malicioso:**
```
76tguyhh6tgftrt7tg.su
TLD: .su (União Soviética - domínio obsoleto, frequentemente usado por atacantes)
```

**Endereços IP:**
```
Origem: 114.114.114.114 (China)
Destino: 176.157.125.93 (Servidor de e-mail Inergy)
```

#### 3. Comportamento do Malware

- Executável cria múltiplos arquivos adicionais
- Possível persistência no sistema
- Tentativa de comunicação com C2 (Command & Control)
- Sem evidência de exfiltração de dados (ainda)

### Red Flags Identificados

| # | Indicador | Descrição | Risco |
|---|-----------|-----------|-------|
| 1 | Domínio .su | TLD obsoleto frequentemente usado por atacantes | Alto |
| 2 | Nome aleatório | "76tguyhh6tgftrt7tg" não é domínio corporativo legítimo | Alto |
| 3 | IP de origem | 114.114.114.114 (China) - inconsistente com remetente | Alto |
| 4 | Discrepância | "Def Communications" vs domínio suspeito | Alto |
| 5 | Anexo .exe | Executável em vez de documento | Crítico |
| 6 | Engenharia social | Senha para "privacidade" - tática comum | Médio |
| 7 | Nome do arquivo | "bfsvc.exe" tenta se passar por serviço Windows | Alto |

---

## Timeline Detalhado

| Horário | Evento | Ator |
|---------|--------|------|
| 09:30:14 | E-mail malicioso recebido | Atacante |
| 09:32:XX | Usuário abre anexo "bfsvc.exe" | hr@inergy.com |
| 09:32:XX | Malware cria executáveis adicionais | Malware |
| 09:33:XX | IDS detecta atividade suspeita | Sistema |
| 09:45:00 | SOC Nível 1 cria ticket A-2703 | SOC L1 |
| 10:00:00 | Ticket escalonado para SOC Nível 2 | SOC L1 |
| 10:05:00 | Início da análise forense | SOC L2 |
| 10:15:00 | Sistema isolado da rede | SOC L2 |
| 10:30:00 | Hash identificado e bloqueado | SOC L2 |
| 11:00:00 | Scan completo iniciado | SOC L2 |
| 12:00:00 | Malware removido | SOC L2 |
| 13:00:00 | Sistema reimageado | TI |
| 14:00:00 | Validação de segurança | SOC L2 |
| 14:30:00 | Sistema reconectado à rede | TI/SOC L2 |

---

## Ações de Resposta

### Fase 1: Contenção (10:15 - 10:30)

**Ações Imediatas:**
- ✅ Sistema desconectado da rede
- ✅ Acesso remoto bloqueado
- ✅ Equipamento colocado em quarentena
- ✅ Usuário informado e orientado

**Bloqueios Implementados:**
```
Firewall:
- Bloqueio de domínio: 76tguyhh6tgftrt7tg.su
- Bloqueio de IP: 114.114.114.114
- Regra: DROP all traffic from/to

Antivírus:
- Hash adicionado: 54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b
- Arquivo: bfsvc.exe
- Ação: Quarantine and delete

Email Gateway:
- Bloqueio de remetente: 76tguyhh6tgftrt7tg.su
- Filtro de anexos .exe ativado
- Scan de mensagens existentes na fila
```

### Fase 2: Erradicação (10:30 - 12:00)

**Análise Forense:**
```
Arquivos criados pelo malware:
- C:\Users\HR\AppData\Local\Temp\bfsvc.exe (original)
- C:\Users\HR\AppData\Local\Temp\tmp1234.exe
- C:\Users\HR\AppData\Local\Temp\tmp5678.exe
- C:\Windows\Temp\svchost32.exe (falso svchost)
- C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup\persist.exe

Entradas de registro modificadas:
- HKCU\Software\Microsoft\Windows\CurrentVersion\Run
- HKLM\Software\Microsoft\Windows\CurrentVersion\Run

Conexões de rede detectadas:
- 114.114.114.114:443 (C2 potencial)
- 185.220.101.XX:8080 (C2 secundário)
```

**Remoção:**
- ✅ Todos os arquivos maliciosos removidos
- ✅ Entradas de registro limpas
- ✅ Tarefas agendadas verificadas
- ✅ Serviços maliciosos removidos

### Fase 3: Recuperação (12:00 - 14:30)

**Restauração do Sistema:**
```
12:00 - Backup de dados do usuário (verificado como limpo)
12:30 - Reimagem do sistema operacional
13:00 - Reinstalação de aplicações corporativas
13:30 - Restauração de dados do usuário
14:00 - Scan de segurança pós-recuperação
14:15 - Testes de funcionalidade
14:30 - Sistema reconectado à rede com monitoramento intensivo
```

**Validação:**
- ✅ Scan antivírus: Limpo
- ✅ Scan de vulnerabilidades: Sem issues críticos
- ✅ Verificação de IoCs: Não detectados
- ✅ Monitoramento de tráfego: Normal

### Fase 4: Pós-Incidente (14:30 - 16:00)

**Documentação:**
- ✅ Ticket atualizado com detalhes completos
- ✅ IoCs compartilhados com Threat Intelligence
- ✅ Relatório de incidente gerado
- ✅ Lições aprendidas documentadas

**Comunicação:**
- ✅ Usuário orientado sobre phishing
- ✅ Gerência de TI notificada
- ✅ RH informado para treinamento
- ✅ Equipe de segurança atualizada

---

## Análise de Causa Raiz

### Vetor de Ataque

**Tipo:** Phishing via e-mail com anexo malicioso

**Método:**
1. Atacante envia e-mail disfarçado de candidato a vaga
2. E-mail contém anexo executável (.exe) disfarçado de currículo
3. Engenharia social: pede senha para "privacidade"
4. Usuário executa o arquivo
5. Malware se instala e tenta estabelecer persistência

### Falhas Identificadas

1. **Controle Técnico:**
   - Falta de bloqueio de anexos .exe em e-mails
   - Filtro de e-mail não detectou domínio suspeito
   - Ausência de sandbox para análise de anexos

2. **Controle Humano:**
   - Falta de treinamento adequado em phishing awareness
   - Usuário não reportou e-mail suspeito antes de abrir
   - Falta de cultura de segurança

3. **Controle de Processo:**
   - Ausência de procedimento para validação de anexos
   - Sem processo de verificação de remetentes externos

---

## Medidas Corretivas

### Imediatas (Implementadas)

- ✅ Bloqueio de anexos .exe em e-mails corporativos
- ✅ Atualização de regras do IDS/IPS
- ✅ Compartilhamento de IoCs com equipe
- ✅ Scan de toda a rede para detectar hash do malware

### Curto Prazo (1-2 semanas)

- 📋 Implementação de sandbox para análise de anexos
- 📋 Treinamento de phishing awareness para todos os funcionários
- 📋 Atualização de políticas de segurança de e-mail
- 📋 Deploy de EDR (Endpoint Detection and Response)

### Longo Prazo (1-3 meses)

- 📋 Programa contínuo de simulações de phishing
- 📋 Implementação de DMARC/SPF/DKIM
- 📋 Sistema de análise de anexos baseado em IA
- 📋 Revisão de arquitetura de segurança de e-mail

---

## Métricas do Incidente

| Métrica | Valor |
|---------|-------|
| Tempo de Detecção | ~3 minutos (IDS) |
| Tempo de Triagem | 15 minutos |
| Tempo de Contenção | 15 minutos |
| Tempo Total de Resolução | 4h 45min |
| Sistemas Afetados | 1 workstation |
| Dados Comprometidos | Nenhum confirmado |
| Custo Estimado | ~R$ 2.000 (horas de trabalho + downtime) |

---

## Conclusão

Incidente de phishing com severidade média foi detectado, contido e erradicado com sucesso. O sistema comprometido foi recuperado completamente e medidas preventivas foram implementadas para reduzir a probabilidade de recorrência.

**Status:** RESOLVIDO  
**Data de Fechamento:** 20/07/2022 - 16:00:00  
**Próximas Ações:** Monitoramento contínuo por 7 dias

---

**Ticket documentado por:** Fernando Acquesta  
**Função:** SOC Analyst Nível 2  
**Data:** 20/07/2022