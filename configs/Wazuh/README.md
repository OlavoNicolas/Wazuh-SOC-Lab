# Wazuh — Custom Detection Rules

## Objetivo

Este diretório contém as regras personalizadas desenvolvidas para o laboratório SOC com Wazuh.

As regras complementam as detecções nativas da plataforma, permitindo identificar e gerar alertas específicos para atividades observadas nos endpoints Windows e Linux.

As regras são centralizadas no arquivo `local_rules.xml`, localizado originalmente em:

`/var/ossec/etc/rules/local_rules.xml`

## Regras implementadas

### 1. Sysmon — Process Creation

| Propriedade | Valor |
|---|---|
| Rule ID | `100101` |
| Nível | 5 |
| Origem | Windows 11 |
| Fonte | Sysmon |
| Event ID | 1 - Process Create |
| Regra de referência | `61603` |

**Descrição:**

Identifica eventos de criação de processos registrados pelo Sysmon, utilizando a regra nativa `61603` como referência.

A descrição do alerta apresenta informações sobre:

- Executável iniciado (`image`).
- Usuário associado ao processo (`user`).
- Processo pai (`parentImage`).

**Objetivo de monitoramento:**

Permitir a visualização de atividades de criação de processos no endpoint Windows, fornecendo informações úteis para análise e investigação.

**Validação:**

Regra testada e validada no ambiente do laboratório, com geração de alerta no Wazuh.

### 2. UFW — Blocked Network Connection

| Propriedade | Valor |
|---|---|
| Rule ID | `100201` |
| Nível | 5 |
| Origem | Ubuntu Server |
| Fonte | systemd-journald / kernel |
| Condição | `UFW BLOCK` |

**Descrição:**

Identifica eventos do kernel relacionados a conexões bloqueadas pelo UFW.

A regra utiliza:

- Decoder: `kernel`.
- Correspondência: `UFW BLOCK`.

**Objetivo de monitoramento:**

Gerar alertas para tentativas de conexão bloqueadas pelo firewall do servidor, permitindo acompanhar eventos relevantes de tráfego de rede.

**Validação:**

- Regra testada com `wazuh-logtest`.
- Processamento confirmado na fase 3.
- Geração de alerta real confirmada em `alerts.json`.

**Limitação conhecida:**

A regra identifica o bloqueio, mas ainda não extrai endereços IP, portas de origem ou destino como campos estruturados.

## Severidade

As duas regras utilizam nível 5.

Esse nível representa a classificação configurada para essas detecções no laboratório. A severidade deve ser interpretada considerando o contexto, a frequência, a origem e os demais elementos do evento.

Um evento de criação de processo ou um bloqueio de firewall, isoladamente, não comprova atividade maliciosa.

## Validação das regras

As regras personalizadas foram desenvolvidas e testadas utilizando o `wazuh-logtest`.

Após a validação, o serviço Wazuh Manager foi reiniciado quando necessário, e a geração de alertas foi conferida em:

`/var/ossec/logs/alerts/alerts.json`

## Considerações

- As regras nativas do Wazuh não foram modificadas.
- As regras personalizadas estão centralizadas em `local_rules.xml`.
- Os IDs personalizados utilizam a faixa `100xxx`.
- O armazenamento de archives permanece desabilitado.
- As regras poderão ser aprimoradas conforme o desenvolvimento das investigações do laboratório.

---

Escopo: Windows Endpoint Monitoring · Linux Monitoring · Custom Detection Rules
