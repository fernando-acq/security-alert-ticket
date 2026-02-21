# 📖 Playbook de Resposta a Phishing

Procedimento padrão para resposta a incidentes de phishing no SOC.

---

## Visão Geral

**Objetivo:** Fornecer guia estruturado para detectar, analisar, conter e erradicar ameaças de phishing.

**Escopo:** Ataques de phishing via e-mail com ou sem anexos maliciosos.

**Tempo de Resposta Alvo:**
- Detecção: < 5 minutos
- Triagem inicial: < 15 minutos
- Contenção: < 30 minutos
- Erradicação: < 4 horas

---

## Fase 1: Detecção e Triagem

### 1.1 Identificação do Alerta

**Fontes de Alerta:**
- IDS/IPS
- Email Gateway
- Antivírus/EDR
- Reportes de usuários
- SIEM

**Indicadores Iniciais:**
- E-mail com anexo suspeito
- Links maliciosos
- Domínio desconhecido/suspeito
- Erros de gramática/formatação
- Senso de urgência excessivo

### 1.2 Triagem Inicial (SOC Nível 1)

**Checklist de Triagem:**

- [ ] Verificar remetente do e-mail
- [ ] Analisar domínio de origem
- [ ] Verificar headers do e-mail
- [ ] Identificar anexos ou links
- [ ] Verificar se outros usuários receberam o mesmo e-mail
- [ ] Consultar Threat Intelligence

**Classificação de Severidade:**

| Severidade | Critérios |
|------------|-----------|
| **Baixa** | E-mail suspeito sem ação do usuário |
| **Média** | Usuário clicou em link ou abriu anexo |
| **Alta** | Malware executado ou credenciais inseridas |
| **Crítica** | Propagação lateral ou exfiltração confirmada |

### 1.3 Decisão de Escalonamento

**Escalar para Nível 2 se:**
- Malware foi executado
- Credenciais foram comprometidas
- Múltiplos usuários afetados
- Dados sensíveis em risco
- Propagação lateral detectada

---

## Fase 2: Análise (SOC Nível 2)

### 2.1 Análise do E-mail

**Headers a Verificar:**
```
Return-Path: Endereço real do remetente
From: Remetente exibido (pode ser falso)
Reply-To: Para onde vão as respostas
Received: Servidores por onde passou
SPF/DKIM/DMARC: Autenticação de e-mail
X-Originating-IP: IP de origem
```

**Red Flags Comuns:**
- Domínio similar mas incorreto (typosquatting)
- TLD suspeito (.su, .tk, .ml, .ga)
- IP de origem em país inesperado
- Falha em SPF/DKIM/DMARC
- Discrepância entre From e Return-Path

### 2.2 Análise de Anexos

**Se houver anexo:**

```bash
# Verificar tipo de arquivo
file anexo.exe

# Calcular hash
sha256sum anexo.exe

# Consultar VirusTotal
curl --request POST \
  --url 'https://www.virustotal.com/api/v3/files' \
  --header 'x-apikey: YOUR_API_KEY' \
  --form 'file=@anexo.exe'
```

**Tipos Suspeitos:**
- .exe, .scr, .bat, .cmd
- .js, .vbs, .ps1
- .zip, .rar (com arquivos executáveis)
- Documentos com macros (.docm, .xlsm)

### 2.3 Análise de Links

**Verificação de URL:**

```python
# Expandir URL encurtada
import requests
url = requests.head('http://bit.ly/xxxxx', allow_redirects=True)
print(url.url)

# Verificar reputação
# - URLhaus
# - VirusTotal
# - Google Safe Browsing
```

**Red Flags em URLs:**
- Domínio diferente do texto exibido
- HTTPS com certificado inválido
- Parâmetros suspeitos (?token=, ?auth=)
- Redirecionamentos múltiplos

### 2.4 Identificar IoCs

**Coletar:**
- Hash de arquivos (SHA-256)
- Domínios maliciosos
- IPs de origem/destino
- URLs maliciosas
- Mutex/Registry keys (se malware executado)

---

## Fase 3: Contenção

### 3.1 Contenção Imediata

**Se malware foi executado:**

1. **Isolar sistema:**
   ```bash
   # Desconectar da rede
   ipconfig /release  # Windows
   # ou
   ifconfig eth0 down  # Linux
   ```

2. **Bloquear conta do usuário:**
   ```powershell
   Disable-ADAccount -Identity username
   ```

3. **Revogar tokens/sessões ativas:**
   - Office 365
   - VPN
   - Outras aplicações corporativas

### 3.2 Contenção de E-mail

**Ações no Email Gateway:**

```
1. Bloquear remetente
2. Quarentenar e-mails similares
3. Remover de todas as caixas de entrada
4. Atualizar regras de filtro
```

**Script exemplo (Office 365):**
```powershell
# Buscar e deletar e-mails maliciosos
Search-Mailbox -Identity * -SearchQuery 'From:attacker@malicious.su' -DeleteContent -Force
```

### 3.3 Bloqueios de Rede

**Firewall:**
```bash
# Bloquear domínio malicioso
iptables -A OUTPUT -d malicious-domain.su -j DROP

# Bloquear IP
iptables -A OUTPUT -d 114.114.114.114 -j DROP
```

**DNS:**
```
# Adicionar ao sinkhole/blackhole
malicious-domain.su. IN A 0.0.0.0
```

---

## Fase 4: Erradicação

### 4.1 Remoção de Malware

**Scan Completo:**
```powershell
# Windows Defender
Start-MpScan -ScanType FullScan

# Ou ferramentas especializadas
# - Malwarebytes
# - Kaspersky Rescue Disk
# - Sophos Bootable Anti-Virus
```

**Remoção Manual (se necessário):**
```powershell
# Parar processos maliciosos
Stop-Process -Name malware.exe -Force

# Remover arquivos
Remove-Item -Path "C:\Path\To\Malware\*" -Recurse -Force

# Limpar registro
Remove-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "Malware"

# Remover tarefas agendadas
Unregister-ScheduledTask -TaskName "MaliciousTask" -Confirm:$false
```

### 4.2 Verificação de Persistência

**Locais a Verificar:**
```
Registry Run Keys:
- HKCU\Software\Microsoft\Windows\CurrentVersion\Run
- HKLM\Software\Microsoft\Windows\CurrentVersion\Run

Startup Folders:
- C:\Users\*\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
- C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup

Scheduled Tasks:
- Task Scheduler Library

Services:
- Services.msc
- sc query
```

---

## Fase 5: Recuperação

### 5.1 Restauração do Sistema

**Opções:**

**A) Limpeza (se leve):**
- Remoção de malware
- Scan completo
- Atualização de patches
- Validação de segurança

**B) Reimagem (recomendado se malware executado):**
```
1. Backup de dados do usuário (verificar se limpos)
2. Reimagem do sistema operacional
3. Reinstalação de aplicações
4. Restauração de dados
5. Scan de segurança pós-recuperação
```

### 5.2 Validação

**Checklist:**
- [ ] Scan antivírus: Limpo
- [ ] Scan de vulnerabilidades: OK
- [ ] Verificação de IoCs: Não detectados
- [ ] Logs do sistema: Normais
- [ ] Tráfego de rede: Normal
- [ ] Permissões de arquivos: OK

### 5.3 Reconexão

1. Monitoramento intensivo habilitado
2. Reconexão gradual à rede
3. Teste de funcionalidades
4. Observação por 7 dias

---

## Fase 6: Pós-Incidente

### 6.1 Documentação

**Criar:**
- Ticket detalhado do incidente
- Timeline de eventos
- IoCs identificados
- Ações tomadas
- Lições aprendidas

### 6.2 Comunicação

**Notificar:**
- Gerência de TI
- Gerência do departamento afetado
- Usuário afetado
- Equipe de segurança
- Compliance (se necessário)

### 6.3 Medidas Preventivas

**Curto Prazo:**
- Atualizar regras de filtro de e-mail
- Compartilhar IoCs com equipe
- Atualizar assinaturas de antivírus
- Bloquear domínios/IPs maliciosos

**Médio Prazo:**
- Treinamento de phishing awareness
- Simulações de phishing
- Revisão de políticas de e-mail
- Implementação de controles adicionais

**Longo Prazo:**
- Programa contínuo de conscientização
- Implementação de sandboxing
- Deploy de soluções anti-phishing avançadas
- Melhoria contínua de processos

---

## Ferramentas e Recursos

### Análise de E-mail

- **MXToolbox:** Análise de headers
- **Message Header Analyzer:** Microsoft
- **PhishTool:** Análise de phishing
- **EmailRep:** Reputação de e-mails

### Análise de Malware

- **VirusTotal:** Análise de hash/arquivos
- **Hybrid Analysis:** Sandbox online
- **ANY.RUN:** Sandbox interativo
- **Joe Sandbox:** Análise detalhada

### Threat Intelligence

- **URLhaus:** URLs maliciosas
- **AbuseIPDB:** Reputação de IPs
- **PhishTank:** Database de phishing
- **MISP:** Compartilhamento de IoCs

### Automação

```python
# Exemplo de verificação automatizada
import requests

def check_url_virustotal(url, api_key):
    headers = {'x-apikey': api_key}
    params = {'url': url}
    response = requests.post(
        'https://www.virustotal.com/api/v3/urls',
        headers=headers,
        data=params
    )
    return response.json()

def check_hash_virustotal(file_hash, api_key):
    headers = {'x-apikey': api_key}
    response = requests.get(
        f'https://www.virustotal.com/api/v3/files/{file_hash}',
        headers=headers
    )
    return response.json()
```

---

## Métricas e KPIs

### Indicadores de Performance

| Métrica | Alvo | Medição |
|---------|------|---------|
| Tempo de Detecção | < 5 min | Timestamp do alerta |
| Tempo de Triagem | < 15 min | Tempo até classificação |
| Tempo de Contenção | < 30 min | Até isolamento |
| Tempo Total de Resolução | < 4 horas | Até reconexão |
| Taxa de Falsos Positivos | < 10% | Alertas vs incidentes reais |

### Relatórios

**Frequência:** Mensal

**Incluir:**
- Total de incidentes de phishing
- Severidade dos incidentes
- Tempo médio de resposta
- Medidas preventivas implementadas
- Tendências e padrões

---

## Anexos

### A. Template de E-mail para Usuários

```
Assunto: [ALERTA DE SEGURANÇA] Possível E-mail de Phishing

Prezado(a) [Nome],

Identificamos um e-mail suspeito que você recebeu recentemente. Por 
precaução, isolamos temporariamente seu computador da rede para 
investigação.

E-mail suspeito:
- De: [remetente]
- Assunto: [assunto]
- Data: [data]

Por favor, NÃO:
- Abrir anexos deste e-mail
- Clicar em links
- Responder ao e-mail
- Fornecer credenciais

Em caso de dúvidas, entre em contato com o SOC: soc@empresa.com

Atenciosamente,
Equipe de Segurança da Informação
```

### B. Checklist Rápido

**Resposta Rápida a Phishing:**
- [ ] Isolar sistema afetado
- [ ] Coletar evidências (e-mail, anexos, logs)
- [ ] Identificar IoCs (hash, domínios, IPs)
- [ ] Bloquear IoCs (firewall, e-mail gateway, AV)
- [ ] Scan do sistema
- [ ] Remover malware (se presente)
- [ ] Restaurar sistema
- [ ] Validar segurança
- [ ] Reconectar com monitoramento
- [ ] Documentar incidente
- [ ] Implementar medidas preventivas

---

**Playbook elaborado por:** Fernando Acquesta  
**Versão:** 1.0  
**Data:** Janeiro 2025  
**Próxima Revisão:** Julho 2025