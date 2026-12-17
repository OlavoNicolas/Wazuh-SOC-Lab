# Investigação 01 - Execução controlada de comandos PowerShell

**Projeto:** Laboratório SOC com Wazuh, Sysmon e Windows  
**Data da simulação:** 16/12/2026  
**Endpoint:** Windows11-Lab  
**Sistema de monitoramento:** Wazuh 4.14  
**Classificação:** Atividade legítima e controlada  
**Resultado:** Simulação validada

---

## 1. Objetivo

Validar a capacidade do ambiente de monitorar a criação de processos no Windows, identificar a execução de comandos por meio do PowerShell e correlacionar eventos provenientes de diferentes fontes de telemetria.

A simulação também teve como objetivo verificar a geração de alertas pelas regras nativas do Wazuh e pela regra personalizada `100101`.

## 2. Procedimento executado

Foi executado, em uma sessão normal do PowerShell do Windows 11, sem elevação de privilégios, o seguinte comando:

```powershell
Start-Process -FilePath "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe" -ArgumentList '-NoProfile -Command "Get-Date; whoami; hostname"'
```

O comando iniciou uma segunda instância do PowerShell, que executou uma sequência de comandos para consultar a data e hora, identificar o usuário atual e obter o nome do computador.

A atividade foi realizada intencionalmente no próprio endpoint de laboratório.

## 3. Evidências coletadas

Foram selecionados dois eventos para documentar a investigação.

### 3.1. Security Event ID 4688 - Criação de processo

**Fonte:** Windows Security  
**Provedor:** Microsoft-Windows-Security-Auditing  
**Regra Wazuh:** `67027`  
**Nível:** 3  
**Descrição:** A process was created.

O evento registrou a criação de uma segunda instância do PowerShell.

Principais informações:

| Campo | Valor |
|---|---|
| Processo criado | `powershell.exe` |
| Caminho | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` |
| PID do novo processo | `13208` |
| PID do processo criador | `24300` |
| Usuário | `OLAVO\olavo` |
| Integridade | Medium |
| Linha de comando | `-NoProfile -Command "Get-Date; whoami; hostname"` |
| Horário do evento (UTC) | `23:34:05.034` |

O campo `newProcessId` corresponde ao PID do processo criado. Já o campo `processId` representa o PID do processo responsável pela criação.

O evento confirma a criação do segundo PowerShell e registra a linha de comando utilizada.

### 3.2. Sysmon Event ID 1 - Criação de processo

**Fonte:** Microsoft-Windows-Sysmon/Operational  
**Regra Wazuh:** `100101`  
**Nível:** 5  
**Descrição:** Sysmon Event 1 - Process Create.

O evento registrou a criação do processo `hostname.exe`, iniciado pela segunda instância do PowerShell.

Principais informações:

| Campo | Valor |
|---|---|
| Processo | `HOSTNAME.EXE` |
| Caminho | `C:\Windows\System32\HOSTNAME.EXE` |
| PID | `27948` |
| Processo pai | `powershell.exe` |
| PID do processo pai | `13208` |
| Usuário | `Olavo\olavo` |
| Integridade | Medium |
| Diretório atual | `C:\Users\olavo\` |
| Horário do evento (UTC) | `23:34:06.545` |

O executável está localizado no diretório padrão do Windows System32. Os metadados apresentados identificam a Microsoft como fabricante.

O campo `parentProcessId` permite relacionar esse evento ao processo PowerShell identificado no evento anterior.

## 4. Correlação dos eventos

A análise conjunta dos dois eventos permitiu reconstruir parte da árvore de processos.

| Etapa | Processo | PID | Origem da evidência |
|---|---|---:|---|
| 1 | PowerShell inicial | 24300 | Security 4688 — processo criador |
| 2 | Segundo PowerShell | 13208 | Security 4688 — processo criado |
| 3 | hostname.exe | 27948 | Sysmon Event ID 1 — processo criado |

A correlação foi realizada utilizando os PIDs e os horários dos eventos.

O evento Security 4688 identificou o PowerShell de PID `13208` como processo criado. Em seguida, o Sysmon Event ID 1 registrou `hostname.exe` com `parentProcessId` igual a `13208`.

Essa correspondência confirma que o processo `hostname.exe` foi iniciado pela segunda instância do PowerShell.

A sequência temporal também é consistente: o evento 4688 ocorreu às `23:34:05.034 UTC`, enquanto o evento Sysmon ocorreu às `23:34:06.545 UTC`.

**Observação:** a correlação foi realizada durante a análise dos registros no Wazuh. Isso demonstra correlação manual pelo analista entre diferentes fontes de telemetria, não uma correlação automática entre os eventos.

## 5. Análise técnica

A atividade observada é compatível com a execução controlada de comandos administrativos e informativos por meio do PowerShell.

O Security Event ID 4688 forneceu informações sobre a criação da segunda instância do PowerShell, incluindo a linha de comando e os identificadores dos processos.

O Sysmon Event ID 1 complementou a investigação ao registrar a criação do executável `hostname.exe`, seu processo pai, usuário, caminho e hash SHA256.

Os dois eventos demonstraram como fontes distintas podem ser utilizadas em conjunto para reconstruir relações entre processos.

A execução ocorreu com nível de integridade Medium, consistente com uma sessão normal de usuário, sem evidência de elevação de privilégios nessa atividade.

### Limitações da evidência

- O Sysmon Event ID 1 registra a criação de processos, mas não representa o histórico completo dos comandos executados dentro de uma sessão PowerShell.
- A evidência selecionada não comprova a saída produzida pelos comandos.
- Não foram utilizados os demais eventos encontrados para a documentação, pois os dois registros selecionados foram suficientes para demonstrar a correlação principal.
- A regra personalizada `100101` é abrangente: identifica eventos de criação de processos do Sysmon Event ID 1, não exclusivamente execuções de PowerShell ou atividades maliciosas.

## 6. MITRE ATT&CK

**Tática:** Execution  
**Técnica:** [T1059.001 — Command and Scripting Interpreter: PowerShell](https://attack.mitre.org/techniques/T1059/001/)

A técnica foi utilizada como referência para classificar o comportamento simulado, pois a atividade envolveu a execução de comandos por meio do PowerShell.

Essa classificação descreve o comportamento observado na simulação. Não significa que tenha ocorrido uma atividade maliciosa.

## 7. Resultado da validação

| Item | Resultado |
|---|---|
| Execução da simulação | Validada |
| Coleta do Security Event ID 4688 | Validada |
| Coleta do Sysmon Event ID 1 | Validada |
| Regra nativa Wazuh 67027 | Alerta gerado |
| Regra personalizada 100101 | Alerta gerado |
| Correlação entre processos | Validada |
| Reconstrução parcial da árvore de processos | Validada |

## 8. Conclusão

A primeira simulação foi concluída com sucesso.

O ambiente Wazuh recebeu e processou eventos provenientes do Windows Security e do Sysmon, gerando alertas por meio de uma regra nativa e de uma regra personalizada.

A análise conjunta dos registros permitiu identificar a criação de uma segunda instância do PowerShell e relacioná-la à execução de `hostname.exe` por meio dos identificadores de processo e dos horários dos eventos.

O principal resultado foi validar a coleta de diferentes fontes de telemetria e demonstrar a reconstrução de uma relação entre processos durante uma investigação.

Não foram identificadas evidências de atividade maliciosa nessa simulação controlada.
