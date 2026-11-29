### Monitoramento de Endpoint Windows

Foi implementada a coleta de telemetria de segurança de um endpoint Windows 11 utilizando Sysmon e Wazuh Agent.

**Componentes utilizados:**
- Windows 11
- Sysmon 15.22
- Configuração XML baseada no projeto SwiftOnSecurity
- Wazuh Agent
- Wazuh Manager e Dashboard

**Implementações realizadas:**
- Instalação e configuração do Sysmon.
- Monitoramento de eventos do Windows por meio do canal `Microsoft-Windows-Sysmon/Operational`.
- Configuração do Wazuh Agent para coletar eventos utilizando `eventchannel`.
- Validação da geração de eventos Sysmon no Event Viewer.
- Teste controlado de criação de processo utilizando o Notepad (Sysmon Event ID 1).

**Resultado:** geração e coleta inicial de telemetria Sysmon validadas. A implementação de regras personalizadas e investigações de segurança permanece em desenvolvimento.
