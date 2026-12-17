# Investigação 02 - System & Account Discovery

**Projeto:** Laboratório SOC com Wazuh, Sysmon e Windows  
**Data da simulação:** 17/12/2026  
**Endpoint:** Windows11-Lab  
**Sistema de monitoramento:** Wazuh 4.14  
**Classificação:** Atividade legítima e controlada  
**Resultado:** Simulação validada

---

## 1. Objetivo

Validar a capacidade do ambiente de monitorar atividades de descoberta de informações em um endpoint Windows.

A simulação teve como objetivo identificar a execução de comandos utilizados para consultar informações do usuário, do computador e do sistema operacional, além de verificar a capacidade de correlacionar eventos provenientes do Windows Security e do Sysmon.

As atividades foram relacionadas às técnicas de descoberta do MITRE ATT&CK.

## 2. Procedimento executado

Foram executados três comandos no PowerShell do Windows 11, em uma sessão normal de usuário, sem elevação de privilégios.

### Comando 1 - Identificação do usuário

```powershell
whoami
```

Utilizado para identificar o usuário associado à sessão atual.

### Comando 2 - Identificação do computador

```powershell
hostname
```

Utilizado para obter o nome do computador.

### Comando 3 - Informações do sistema

```powershell
systeminfo
```

Utilizado para consultar informações do sistema operacional e da configuração do computador.

As três atividades foram executadas intencionalmente no endpoint de laboratório.

## 3. Evidências coletadas

Foram selecionados quatro eventos para documentar a investigação:

- Um Security Event ID 4688, referente à criação da instância do PowerShell.
- Três Sysmon Event ID 1, referentes à criação dos executáveis `whoami.exe`, `hostname.exe` e `systeminfo.exe`.

### 3.1. Windows Security - Event ID 4688

**Fonte:** Windows Security  
**Provedor:** Microsoft-Windows-Security-Auditing  
**Regra Wazuh:** `67027`  
**Nível:** 3  
**Descrição:** A process was created.

O evento registrou a criação de uma instância do PowerShell pelo Windows Terminal.

Principais informações:

| Campo | Valor |
|---|---|
| Processo criado | `powershell.exe` |
| PID do processo criado | `27732` (0x6c54) |
| Processo criador | `WindowsTerminal.exe` |
| PID do processo criador | `13304` (0x3458) |
| Usuário | `OLAVO\olavo` |
| Logon ID | `0xadf35b4` |
| Tipo de elevação | TokenElevationTypeLimited (3) |
| Integridade | Medium |
| Horário do evento (UTC) | `00:55:43.778` |

O evento confirma que o PowerShell foi iniciado pelo Windows Terminal no contexto do usuário `OLAVO\olavo`.

O token limitado e o nível de integridade Medium são consistentes com a execução em uma sessão normal, sem elevação de privilégios.

### 3.2. Sysmon Event ID 1 - whoami.exe

**Fonte:** Microsoft-Windows-Sysmon/Operational  
**Regra Wazuh:** `100101`  
**Nível:** 5

| Campo | Valor |
|---|---|
| Processo | `whoami.exe` |
| PID | `25436` |
| PID do processo pai | `27732` |
| Usuário | `Olavo\olavo` |
| Integridade | Medium |
| Caminho | `C:\Windows\System32\whoami.exe` |
| Horário do evento (UTC) | `00:55:48.474` |

O evento registrou a criação de `whoami.exe`, iniciado pelo PowerShell.

O executável apresenta caminho e metadados compatíveis com um componente legítimo do Windows.

### 3.3. Sysmon Event ID 1 - hostname.exe

**Fonte:** Microsoft-Windows-Sysmon/Operational  
**Regra Wazuh:** `100101`  
**Nível:** 5

| Campo | Valor |
|---|---|
| Processo | `HOSTNAME.EXE` |
| PID | `18784` |
| PID do processo pai | `27732` |
| Usuário | `Olavo\olavo` |
| Integridade | Medium |
| Caminho | `C:\Windows\System32\HOSTNAME.EXE` |
| Horário do evento (UTC) | `00:55:50.122` |

O evento registrou a criação de `hostname.exe`, também iniciado pela mesma instância do PowerShell.

### 3.4. Sysmon Event ID 1 - systeminfo.exe

**Fonte:** Microsoft-Windows-Sysmon/Operational  
**Regra Wazuh:** `100101`  
**Nível:** 5

| Campo | Valor |
|---|---|
| Processo | `systeminfo.exe` |
| PID | `8344` |
| PID do processo pai | `27732` |
| Usuário | `Olavo\olavo` |
| Integridade | Medium |
| Caminho | `C:\Windows\System32\systeminfo.exe` |
| Horário do evento (UTC) | `00:55:52.080` |

O evento registrou a criação de `systeminfo.exe`, responsável pela consulta de informações do sistema operacional.

## 4. Correlação dos eventos

A análise conjunta dos registros permitiu reconstruir a relação entre o PowerShell e os três executáveis iniciados durante a simulação.

| Processo | PID | PID do processo pai | Fonte |
|---|---:|---:|---|
| WindowsTerminal.exe | 13304 | — | Security 4688 |
| powershell.exe | 27732 | 13304 | Security 4688 |
| whoami.exe | 25436 | 27732 | Sysmon Event ID 1 |
| hostname.exe | 18784 | 27732 | Sysmon Event ID 1 |
| systeminfo.exe | 8344 | 27732 | Sysmon Event ID 1 |

O Security Event ID 4688 identificou a criação do PowerShell com PID `27732`.

Nos três eventos Sysmon, o campo `parentProcessId` apresentou exatamente o mesmo valor: `27732`.

Além da correspondência dos PIDs, foi identificada uma correspondência no identificador da sessão de logon:

- Security 4688: `subjectLogonId = 0xadf35b4`.
- Sysmon: `logonId = 0xadf35b4`.

Os horários também apresentam uma sequência consistente com a execução planejada.

Essa correlação demonstra que os três executáveis foram iniciados pela mesma instância do PowerShell, dentro do mesmo contexto de usuário.

**Observação:** a reconstrução foi realizada manualmente por meio da análise dos eventos no Wazuh. Não representa uma correlação automática implementada por uma regra de detecção.

## 5. Análise técnica

A atividade observada é compatível com uma sequência de descoberta de informações em um endpoint Windows.

O comando `whoami` permitiu identificar o contexto de usuário da sessão.

O comando `hostname` permitiu obter a identificação do computador.

O comando `systeminfo` permitiu consultar informações detalhadas do sistema operacional e do hardware.

A utilização conjunta dos eventos do Windows Security e do Sysmon possibilitou identificar tanto a criação do processo PowerShell quanto os executáveis iniciados por ele.

Todos os processos analisados estavam associados ao usuário `Olavo\olavo`, com nível de integridade Medium.

Os executáveis estavam localizados no diretório padrão `C:\Windows\System32\`, com metadados identificando a Microsoft como fabricante.

### Limitações da evidência

- O Sysmon Event ID 1 registra a criação de processos, não o resultado completo dos comandos executados.
- Os eventos apresentados não contêm a saída produzida por `whoami`, `hostname` ou `systeminfo`.
- O evento Security 4688 selecionado registra a criação do PowerShell, enquanto os três eventos Sysmon registram os executáveis iniciados por ele.
- A regra personalizada `100101` identifica criação de processos pelo Sysmon Event ID 1 de forma abrangente, não exclusivamente atividades de descoberta.
- A presença de comandos de descoberta não representa, isoladamente, evidência de comprometimento.

## 6. MITRE ATT&CK

As atividades foram relacionadas às seguintes técnicas:

| Técnica | Nome | Evidência |
|---|---|---|
| T1033 | System Owner/User Discovery | Execução de `whoami.exe` |
| T1082 | System Information Discovery | Execução de `systeminfo.exe` |

O comando `hostname` também contribuiu para a identificação do ambiente, mas não foi atribuído isoladamente a uma técnica específica nesta investigação.

As técnicas foram utilizadas como referência para classificar os comportamentos simulados, não como indicação de atividade maliciosa confirmada.

## 7. Resultado da validação

| Item | Resultado |
|---|---|
| Execução de whoami | Validada |
| Execução de hostname | Validada |
| Execução de systeminfo | Validada |
| Coleta dos três eventos Sysmon Event ID 1 | Validada |
| Coleta do Security Event ID 4688 | Validada |
| Regra personalizada 100101 | Acionada |
| Regra nativa 67027 | Acionada |
| Correlação por PID | Validada |
| Correlação por Logon ID | Validada |
| Reconstrução da relação entre processos | Validada |

## 8. Conclusão

A segunda simulação foi concluída com sucesso.

O ambiente Wazuh recebeu e processou eventos provenientes do Windows Security e do Sysmon, permitindo identificar atividades de descoberta de informações no endpoint Windows.

A análise dos registros possibilitou reconstruir a relação entre o Windows Terminal, a instância do PowerShell e os três executáveis utilizados durante a simulação.

A correspondência entre os identificadores de processo (PID), os identificadores de sessão (Logon ID) e os horários dos eventos demonstrou a possibilidade de correlacionar diferentes fontes de telemetria durante uma investigação.
Não foram identificadas evidências de atividade maliciosa nessa simulação controlada.
