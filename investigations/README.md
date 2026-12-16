# Initial Alert Triage - Wazuh SOC Lab

## Objetivo

Documentar três exercícios iniciais de triagem de alertas utilizando Wazuh, Sysmon, journald, PAM e UFW.

As análises têm como objetivo identificar o comportamento registrado, interpretar as evidências disponíveis, avaliar o contexto e estabelecer uma classificação preliminar.

Estes exercícios não representam necessariamente incidentes de segurança confirmados.

## Ambiente

- SIEM: Wazuh 4.14
- Endpoint Windows: Windows 11 + Sysmon 15.22 + Wazuh Agent
- Servidor Linux: Ubuntu Server 26.04 LTS
- Coleta Linux: journald
- Firewall: UFW
- Regras personalizadas: `local_rules.xml`

## Considerações finais

Os três exercícios demonstram diferentes situações que podem ser encontradas durante a triagem de alertas em um ambiente SOC:

1. Criação de processo no Windows.
2. Abertura de sessão privilegiada no Linux.
3. Bloqueio de tráfego de rede pelo firewall.

As análises reforçam a importância de interpretar o contexto, correlacionar evidências e evitar classificar automaticamente todo alerta como incidente.

**Limitações gerais:** as conclusões estão restritas aos registros e informações disponíveis durante os exercícios. Não representam uma investigação forense completa nem comprovam ausência de outras atividades suspeitas no ambiente.
