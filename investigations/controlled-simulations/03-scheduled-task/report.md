# Simulação 03 - Scheduled Task Creation & Removal

## 1. Objetivo

Investigar a criação de uma tarefa agendada no Windows, identificando o processo responsável, o usuário executor e os registros gerados pelo sistema.

A atividade foi realizada de maneira controlada, utilizando uma tarefa inofensiva, com posterior remoção.

**Técnica MITRE ATT&CK:** T1053.005 — Scheduled Task.

## 2. Ambiente

- Sistema operacional: Windows 11
- SIEM: Wazuh 4.14
- Telemetria de endpoint: Sysmon 15.22
- Agente: Windows11-Lab
- Usuário: `OLAVO\olavo`

## 3. Execução

Foi executado o seguinte comando no PowerShell:

```powershell
schtasks /create /tn "SOC-Lab-Test" /tr "cmd.exe /c echo SOC-Lab-Test" /sc once /st 23:59 /f
```

A tarefa foi criada com sucesso e posteriormente consultada por meio de:

```powershell
schtasks /query /tn "SOC-Lab-Test" /v /fo list
```

A consulta confirmou que a tarefa estava registrada no Agendador de Tarefas.

## 4. Evidências coletadas

### 4.1. Windows Security — Event ID 4688

**Regra Wazuh:** 67027  
**Nível:** 3  
**Descrição:** A process was created.

Campos relevantes:

| Campo | Valor |
|---|---|
| Processo criado | `schtasks.exe` |
| PID criado | `23816` |
| Processo pai | `powershell.exe` |
| PID do processo pai | `14780` |
| Usuário | `OLAVO\olavo` |
| Logon ID | `0xadf35b4` |
| Integridade | Medium |
| Token de elevação | Limited (3) |

Linha de comando:

```text
"C:\WINDOWS\system32\schtasks.exe" /create /tn SOC-Lab-Test /tr "cmd.exe /c echo SOC-Lab-Test" /sc once /st 23:59 /f
```

O evento demonstra que o processo `schtasks.exe` foi iniciado pelo PowerShell para criar a tarefa especificada.

### 4.2. Sysmon — Event ID 1

**Regra personalizada:** 100101  
**Nível:** 5  
**Descrição:** Sysmon Event 1 - Process.

Campos relevantes:

| Campo | Valor |
|---|---|
| Processo | `schtasks.exe` |
| PID | `23816` |
| Processo pai | `powershell.exe` |
| PID do processo pai | `14780` |
| Usuário | `Olavo\olavo` |
| Integridade | Medium |
| Diretório atual | `C:\Users\olavo\` |
| Empresa | Microsoft Corporation |
| SHA256 | `020F91505129B8CCB2375D9967503C6F05C1C800F7094A7B7F74D37C9D5C185E` |

O Sysmon complementou o evento 4688 com informações sobre o executável, hash, processo pai e contexto de execução.

### 4.3. Correlação entre eventos

Os dois registros foram correlacionados por meio de:

- PID do processo: `23816`.
- Usuário executor: `olavo`.
- Logon ID: `0xadf35b4`.
- Processo pai: PowerShell.
- Horário de execução: aproximadamente `2026-12-17 01:21:03 UTC`.

A correspondência entre os campos confirma que ambos representam a mesma execução de `schtasks.exe`.

## 5. Análise

A atividade observada corresponde à criação de uma tarefa agendada por meio do utilitário nativo do Windows.

O usuário executou o comando em contexto de integridade Medium, utilizando um token de elevação limitado.

A tarefa foi configurada para executar:

```text
cmd.exe /c echo SOC-Lab-Test
```

A ação era inofensiva e serviu exclusivamente para validar a telemetria do laboratório.

A consulta posterior confirmou que a tarefa estava registrada. Após a investigação, ela foi removida.

### Limitação identificada

O evento Security 4698, responsável por registrar especificamente a criação de tarefas agendadas, não foi encontrado no Wazuh nem na consulta direta ao log Security.

Por isso, a investigação utilizou:

- Security 4688: criação do processo e linha de comando.
- Sysmon Event ID 1: informações detalhadas do processo.
- Consulta `schtasks /query`: confirmação do registro da tarefa.

A configuração da auditoria responsável pelo evento 4698 ficará para uma etapa futura de melhoria da coleta.

## 6. MITRE ATT&CK

| Técnica | Descrição | Relação com a atividade |
|---|---|---|
| T1053.005 | Scheduled Task | Criação de tarefa agendada no Windows. |

A técnica foi utilizada como referência para classificar o comportamento observado. Sua presença não indica, por si só, atividade maliciosa.

## 7. Resultado

- [x] Criação controlada da tarefa.
- [x] Coleta do evento Security 4688.
- [x] Coleta do Sysmon Event ID 1.
- [x] Correlação dos processos e contexto de execução.
- [x] Confirmação da tarefa por consulta ao Agendador.
- [x] Remoção da tarefa.
- [ ] Coleta do Security Event ID 4698 — pendente para etapa futura.

## 8. Conclusão

A simulação demonstrou a capacidade do laboratório Wazuh de monitorar a criação de processos relacionados ao gerenciamento de tarefas agendadas no Windows.

A combinação dos eventos Security 4688 e Sysmon Event ID 1 permitiu identificar o processo responsável, usuário, linha de comando, processo pai e contexto de execução.

Apesar da ausência do evento 4698, foi possível investigar e confirmar a atividade por meio de fontes complementares.

A simulação também evidenciou uma oportunidade de melhoria na política de auditoria do Windows, que será tratada posteriormente.
