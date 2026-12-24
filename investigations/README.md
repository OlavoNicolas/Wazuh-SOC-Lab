# Initial Alert Triage - Wazuh SOC Lab

## 1. Objetivo

Documentar três exercícios iniciais de triagem de alertas utilizando Wazuh, Sysmon, journald, PAM e UFW.

As análises têm como objetivo identificar o comportamento registrado, interpretar as evidências disponíveis, avaliar o contexto e estabelecer uma classificação preliminar.

Estes exercícios não representam necessariamente incidentes de segurança confirmados.

## 2. Ambiente

- SIEM: Wazuh 4.14
- Endpoint Windows: Windows 11 + Sysmon 15.22 + Wazuh Agent
- Servidor Linux: Ubuntu Server 26.04 LTS
- Coleta Linux: systemd-journald
- Firewall: UFW
- Regras personalizadas: `local_rules.xml`

## 3. Exercícios documentados

| Exercício | Evento analisado | Classificação |
|---|---|---|
| 01 | Sysmon Event ID 1 — PowerShell | Atividade aparentemente legítima |
| 02 | PAM — abertura de sessão para root | Atividade aparentemente legítima |
| 03 | UFW — conexão de entrada bloqueada | Tráfego externo suspeito bloqueado |

As classificações refletem as evidências disponíveis durante cada exercício e não representam conclusões definitivas sobre a segurança do ambiente.

## 4. Metodologia

Cada relatório considera, conforme a disponibilidade dos registros:

- Identificação do alerta e da regra associada.
- Origem e contexto do evento.
- Evidências técnicas relevantes.
- Interpretação do comportamento observado.
- Avaliação de legitimidade e suspeição.
- Classificação preliminar e conclusão.
- Limitações da análise.

## 5. Considerações finais

Os três exercícios demonstram diferentes situações que podem ser encontradas durante a triagem de alertas em um ambiente SOC:

1. Criação de processo no Windows.
2. Abertura de sessão privilegiada no Linux.
3. Bloqueio de tráfego de rede pelo firewall.

As análises reforçam a importância de interpretar o contexto, correlacionar evidências e evitar classificar automaticamente todo alerta como incidente.

**Limitações gerais:** as conclusões estão restritas aos registros e informações disponíveis durante os exercícios. Não representam uma investigação forense completa nem comprovam ausência de outras atividades suspeitas no ambiente.
