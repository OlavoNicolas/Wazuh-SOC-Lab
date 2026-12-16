# Evento 03 - UFW Blocked Network Connection

## 01 - Identificação

- Fonte: Ubuntu Server.
- Tecnologia: journald / UFW.
- Wazuh Rule ID: `100201`.
- Severidade Wazuh: 5.
- Agente: `srv2195688`, ID `000`.
- Data/hora: 2026-12-12 22:06:06 UTC.

## 02 - Características técnicas

**Tráfego analisado:**

- Ação: BLOCK.
- Interface de entrada: `eth0`.
- IP de origem: `45.133.173.70`.
- IP de destino: endereço público do servidor.
- Protocolo: TCP.
- Porta de origem: `32627`.
- Porta de destino: `19132`.
- Flag TCP: SYN.

## 03 - Contexto de segurança

O evento registra o bloqueio de um pacote TCP SYN pelo UFW.

A porta de destino 19132 não corresponde a um serviço que deveria receber conexões externas neste ambiente.

O pacote foi bloqueado pelo firewall, não havendo evidência neste registro de que uma conexão TCP tenha sido estabelecida.

## 04 - Investigação

**Objetivo:** avaliar a natureza do tráfego recebido e consultar a reputação do endereço IP de origem.

**Evidências:**
- Registro do UFW.
- IP de origem.
- Porta de destino.
- Protocolo e flag TCP.
- Resultado da consulta de reputação no VirusTotal.

**Análise:**

O registro demonstra uma tentativa de comunicação TCP recebida na porta 19132, bloqueada pelo UFW.

A reputação do IP foi consultada no VirusTotal. Foram observadas as seguintes classificações entre os fornecedores apresentados:

- 3 classificações Malicious.
- 2 classificações Phishing.
- 4 classificações Suspicious.
- 1 classificação Clean.

Esses resultados aumentam a suspeita sobre a origem do tráfego, mas não comprovam que a atividade observada tenha sido uma varredura direcionada ou uma tentativa de comprometimento do servidor.

A reputação de um IP é um indicador contextual e pode variar entre fornecedores e ao longo do tempo.

Não foram apresentadas evidências de recorrência específica desse IP ou de comprometimento do servidor.

## 05 - Classificação e tratamento

- Classificação: tráfego externo não solicitado, bloqueado pelo firewall, com indicador de origem suspeito.
- Prioridade operacional: baixa, com monitoramento.
- MITRE ATT&CK: não atribuído, pois um único pacote SYN não comprova reconhecimento de serviços.
- Ação recomendada: manter o bloqueio existente e monitorar novas ocorrências, comparando IPs de origem, portas e frequência.

## 06 - Conclusão

O evento demonstra que o UFW bloqueou uma comunicação TCP direcionada a uma porta sem serviço externo esperado.

A consulta ao VirusTotal revelou classificações suspeitas para o IP de origem, aumentando a relevância do indicador.
Apesar disso, não existem evidências suficientes para confirmar uma atividade maliciosa direcionada ou um incidente de segurança.

O bloqueio foi realizado com sucesso pelo firewall.

## 07 - Evidência
<img width="1917" height="1077" alt="UFW log Wazuh Triagem" src="https://github.com/user-attachments/assets/f017163e-d90a-43c5-a3a4-f8c22bbbb4ff" />

<img width="1917" height="1078" alt="Captura de tela 2026-12-16 201613" src="https://github.com/user-attachments/assets/ff63acb3-4431-4f3b-b4b6-472e907666de" />

