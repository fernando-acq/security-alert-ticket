# 🔬 Análise Forense - Malware bfsvc.exe

Análise técnica detalhada do arquivo malicioso identificado no incidente A-2703.

---

## Informações do Arquivo

| Campo | Valor |
|-------|-------|
| **Nome** | bfsvc.exe |
| **SHA-256** | 54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b |
| **Tamanho** | ~245 KB |
| **Tipo** | PE32 executable (Windows) |
| **Origem** | Anexo de e-mail |
| **Data de Criação** | 20/07/2022 09:32:XX |
| **Localização Original** | C:\Users\HR\AppData\Local\Temp\ |

---

## Análise de Hash

### Verificação em Threat Intelligence

**VirusTotal:**
```
Detecções: 45/70 motores antivírus
Classificação: Trojan/Malware
Nomes conhecidos:
- Trojan.Generic
- Backdoor.Win32
- Malware.Generic
- PUA.Win32.Downloader
```

**Reputação:**
- Hash conhecido em bases de malware
- Reportado em múltiplas campanhas de phishing
- Associado a ataques direcionados a departamentos de RH

---

## Comportamento Observado

### Ações Executadas

**1. Cópia de Si Mesmo:**
```
Arquivo original: C:\Users\HR\AppData\Local\Temp\bfsvc.exe
Cópias criadas:
- C:\Users\HR\AppData\Local\Temp\tmp1234.exe
- C:\Users\HR\AppData\Local\Temp\tmp5678.exe
- C:\Windows\Temp\svchost32.exe (nome disfarçado)
```

**2. Persistência:**
```
Entradas de Registro Modificadas:
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
  Valor: "WindowsUpdate" = "C:\ProgramData\persist.exe"

HKLM\Software\Microsoft\Windows\CurrentVersion\Run
  Valor: "SystemService" = "C:\Windows\Temp\svchost32.exe"

Tarefas Agendadas:
Nome: "SystemMaintenance"
Ação: Executar C:\ProgramData\persist.exe
Gatilho: Logon do usuário
```

**3. Conexões de Rede:**
```
Destino 1:
- IP: 114.114.114.114
- Porta: 443 (HTTPS)
- Propósito: Comando e Controle (C2)
- Status: Bloqueado pelo firewall

Destino 2:
- IP: 185.220.101.XX
- Porta: 8080
- Propósito: C2 secundário
- Status: Bloqueado
```

**4. Processos Criados:**
```
bfsvc.exe (PID: 4532)
  └─ tmp1234.exe (PID: 4580)
      └─ tmp5678.exe (PID: 4612)
          └─ svchost32.exe (PID: 4644) - falso svchost
```

---

## Análise Estática

### Strings Suspeitas Encontradas

```
"paradise10789" - Senha mencionada no e-mail
"114.114.114.114" - IP do C2
"bfsvc.exe" - Nome do arquivo
"C:\Windows\System32\svchost.exe" - Tenta se passar por processo legítimo
"cmd.exe /c" - Execução de comandos
"powershell.exe -enc" - PowerShell codificado
"https://76tguyhh6tgftrt7tg.su/gate.php" - URL de C2
```

### Imports Suspeitos

```
WinAPI Functions:
- CreateProcess - Criação de processos
- WriteFile - Gravação de arquivos
- RegSetValueEx - Modificação de registro
- InternetOpenUrl - Conexões HTTP
- CryptDecrypt - Descriptografia
- VirtualAllocEx - Alocação de memória
```

---

## Análise Dinâmica

### Sandbox Behavior

**Atividades Maliciosas Detectadas:**

1. **Evasão de Sandbox:**
   - Verifica presença de debuggers
   - Detecta VMs (VMware, VirtualBox)
   - Delay de execução (sleep)

2. **Coleta de Informações:**
   - Nome do computador
   - Nome de usuário
   - Endereço IP local
   - Processos em execução
   - Software instalado

3. **Exfiltração:**
   - Tentativa de envio de dados para C2
   - Uso de HTTP POST
   - Dados compactados e codificados

4. **Payload Adicional:**
   - Download de executáveis adicionais (bloqueado)
   - Tentativa de instalação de backdoor
   - Keylogger (não confirmado)

---

## Indicadores de Comprometimento (IoCs)

### Arquivos

```
SHA-256 Hashes:
- 54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b (bfsvc.exe)
- [Hash adicional de tmp1234.exe]
- [Hash adicional de tmp5678.exe]
- [Hash adicional de svchost32.exe]
- [Hash adicional de persist.exe]

Nomes de Arquivos:
- bfsvc.exe
- tmp1234.exe
- tmp5678.exe
- svchost32.exe (falso)
- persist.exe

Caminhos:
- C:\Users\*\AppData\Local\Temp\bfsvc.exe
- C:\Windows\Temp\svchost32.exe
- C:\ProgramData\persist.exe
```

### Rede

```
Domínios:
- 76tguyhh6tgftrt7tg.su
- gate.php (path de C2)

Endereços IP:
- 114.114.114.114 (C2 primário)
- 185.220.101.XX (C2 secundário)

URLs:
- https://76tguyhh6tgftrt7tg.su/gate.php
```

### Registro

```
HKCU\Software\Microsoft\Windows\CurrentVersion\Run\WindowsUpdate
HKLM\Software\Microsoft\Windows\CurrentVersion\Run\SystemService
```

### Mutex

```
Global\{B4F5D2E8-9A3C-11EC-A8D3-0242AC120002}
```

---

## TTPs (Tactics, Techniques, Procedures)

### MITRE ATT&CK Framework

**Tática: Initial Access**
- T1566.001 - Phishing: Spearphishing Attachment

**Tática: Execution**
- T1204.002 - User Execution: Malicious File
- T1059.001 - Command and Scripting Interpreter: PowerShell

**Tática: Persistence**
- T1547.001 - Boot or Logon Autostart Execution: Registry Run Keys
- T1053.005 - Scheduled Task/Job: Scheduled Task

**Tática: Defense Evasion**
- T1036.004 - Masquerading: Masquerade Task or Service
- T1497 - Virtualization/Sandbox Evasion

**Tática: Command and Control**
- T1071.001 - Application Layer Protocol: Web Protocols
- T1573 - Encrypted Channel

**Tática: Exfiltration**
- T1041 - Exfiltration Over C2 Channel

---

## Recomendações de Detecção

### Regras YARA

```yara
rule Phishing_bfsvc_malware {
    meta:
        description = "Detecta malware bfsvc.exe do incidente A-2703"
        author = "Fernando Acquesta"
        date = "2022-07-20"
        
    strings:
        $s1 = "paradise10789" ascii
        $s2 = "76tguyhh6tgftrt7tg.su" ascii
        $s3 = "svchost32.exe" ascii
        $hex1 = { 4D 5A 90 00 }  // PE header
        
    condition:
        uint16(0) == 0x5A4D and
        filesize < 500KB and
        2 of ($s*)
}
```

### Regras Snort/Suricata

```
alert tcp any any -> any any (msg:"Malware bfsvc.exe C2 Communication"; 
  content:"76tguyhh6tgftrt7tg.su"; 
  sid:1000001; rev:1;)

alert tcp any any -> 114.114.114.114 443 (msg:"Connection to known C2 server"; 
  sid:1000002; rev:1;)
```

### Queries de Busca (SIEM)

```
# Detecção de execução do malware
process.name:"bfsvc.exe" OR 
process.name:"tmp*.exe" OR 
process.name:"svchost32.exe" AND 
process.path:*\Temp\*

# Detecção de persistência
registry.path:*\Run* AND 
registry.value:("WindowsUpdate" OR "SystemService")

# Detecção de comunicação C2
network.dest_ip:"114.114.114.114" OR 
dns.query:"76tguyhh6tgftrt7tg.su"
```

---

## Linha do Tempo Técnica

```
09:32:00 - bfsvc.exe executado
09:32:05 - Processo bfsvc.exe (PID 4532) iniciado
09:32:10 - Cria tmp1234.exe e tmp5678.exe
09:32:15 - Modifica entradas de registro (persistência)
09:32:20 - Cria tarefa agendada "SystemMaintenance"
09:32:25 - Tenta conexão com 114.114.114.114:443 (bloqueada)
09:32:30 - Cria svchost32.exe em C:\Windows\Temp\
09:32:35 - Tenta conexão com C2 secundário (bloqueada)
09:33:00 - IDS detecta atividade suspeita
```

---

## Conclusão da Análise

**Classificação:** Trojan/Backdoor

**Funcionalidades:**
- Persistência no sistema (registry + scheduled tasks)
- Comunicação C2 (comando e controle)
- Download de payloads adicionais
- Possível exfiltração de dados
- Evasão de detecção

**Nível de Sofisticação:** Médio

**Objetivo Provável:**
- Acesso remoto ao sistema
- Coleta de credenciais
- Exfiltração de dados corporativos
- Instalação de malware adicional

**Recomendação:** Erradicação completa e reimagem do sistema recomendada.

---

**Análise realizada por:** Fernando Acquesta  
**Data:** 20/07/2022  
**Ferramenta:** Análise manual + Sandbox + Threat Intelligence