# Evento 01 - PowerShell Process Creation

## 01 - Identificação

- Fonte: Windows 11.
- Tecnologia: Sysmon.
- Event ID: 1 — Process Create.
- Wazuh Rule ID: `100101`.
- Severidade Wazuh: 5.
- Agente: Windows11-Lab.
- Data/hora: 2026-12-12 22:11:45 UTC.

## 02 - Características técnicas

**Processo analisado:**

- Executável: `powershell.exe`.
- Caminho: `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`.
- Versão: Windows PowerShell 5.1.
- Usuário: `Olavo\olavo`.
- PID: `21196`.
- Processo pai: `WindowsTerminal.exe`.
- PID do processo pai: `11404`.
- Linha de comando: caminho do executável, sem argumentos adicionais.
- Nível de integridade: `High`.

## 03 - Contexto de segurança

O evento registra a criação de um processo PowerShell iniciado pelo Windows Terminal.

O executável está no diretório padrão do Windows PowerShell e os metadados apresentados são compatíveis com um componente legítimo da Microsoft.

O nível de integridade `High` indica que o processo possui um token de integridade elevado, o que merece validação contextual.

## 04 - Investigação

**Objetivo:** avaliar se a criação do processo corresponde a uma atividade administrativa ou a uma execução potencialmente suspeita.

**Evidências:**
- Caminho do executável.
- Usuário responsável.
- Processo pai.
- Linha de comando.
- Nível de integridade.

**Análise:**

A relação entre `WindowsTerminal.exe` e `powershell.exe` é compatível com a abertura de uma sessão PowerShell pelo Terminal.

A linha de comando apresentada não contém parâmetros adicionais que indiquem execução de scripts ou comandos suspeitos.

Entretanto, o Event ID 1 registra a criação do processo, não o conteúdo dos comandos executados posteriormente.

A confirmação de que o Terminal foi aberto manualmente e de que a elevação era esperada ainda é necessária.

## 05 - Classificação e tratamento

- Classificação preliminar: aparentemente legítimo.
- Prioridade operacional: baixa, condicionada à confirmação do contexto.
- MITRE ATT&CK: não atribuído.
- Ação recomendada: confirmar a origem da sessão e se a execução com integridade elevada era esperada.

## 06 - Conclusão

O evento apresenta características compatíveis com a abertura de uma sessão PowerShell pelo Windows Terminal.

O caminho do executável e a relação entre processo pai e processo filho são compatíveis com uma execução legítima.

O nível de integridade High indica um contexto de execução elevado, que merece validação conforme a atividade esperada do usuário.

Não foram identificados indicadores suficientes para classificar o evento como malicioso.

## 07 - Evidência
<img width="1917" height="1077" alt="Sysmon_event1 Wazuh log triagem" src="https://github.com/user-attachments/assets/3459c9e7-922d-4710-b605-ef2c42971190" />
