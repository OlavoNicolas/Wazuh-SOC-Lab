## Validação da integração Windows → Wazuh

### Objetivo

Validar o fluxo de coleta e processamento de eventos de segurança gerados no endpoint Windows 11 por meio do Sysmon e encaminhados ao Wazuh.

### Componentes

- Windows 11
- Sysmon 15.22
- Wazuh Agent
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

### Configuração de coleta

O Wazuh Agent foi configurado para monitorar o canal:

`Microsoft-Windows-Sysmon/Operational`

Utilizando o formato de coleta:

`eventchannel`

### Teste realizado

Foi executada uma atividade controlada de criação de processo utilizando o Notepad (`notepad.exe`).

O Sysmon registrou a atividade por meio do Event ID 1 (Process Create).

### Validações realizadas

- Evento identificado no Windows Event Viewer.
- Coleta do evento pelo Wazuh Agent.
- Recebimento e interpretação do evento pelo Wazuh.
- Identificação do campo `data.win.system.eventID`, com valor `1`.
- Análise do comportamento das regras nativas associadas ao evento.

### Resultado

A integração de telemetria Sysmon com o Wazuh foi validada.

O teste demonstrou a capacidade de coletar e interpretar eventos de criação de processos no endpoint Windows.

### Próximas atividades

- Desenvolvimento de regras personalizadas.
- Seleção de eventos relevantes para geração de alertas.
- Validação de detecções no Wazuh Dashboard.
- Investigações baseadas em evidências.

**Observação:** o armazenamento de todos os eventos via Wazuh Archives permanece desabilitado. O laboratório prioriza a geração seletiva de alertas por meio de regras.
