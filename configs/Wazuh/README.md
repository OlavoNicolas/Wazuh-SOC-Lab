# Wazuh - Custom Detection Rules

## Objetivo

Este diretório contém as regras personalizadas desenvolvidas para o laboratório SOC com Wazuh.

As regras complementam as detecções nativas da plataforma, permitindo identificar e gerar alertas específicos para atividades observadas nos endpoints Windows e Linux.

As regras são centralizadas no arquivo `local_rules.xml`, localizado originalmente em:

`/var/ossec/etc/rules/local_rules.xml`

## Regras implementadas

### 1. Sysmon - Process Creation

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

Regra testada e validada no ambiente do laboratório, com geração de alertas reais no Wazuh.

**Limitação conhecida:**

A regra é abrangente e pode gerar muitos alertas, pois identifica eventos de criação de processos sem distinguir, por si só, atividades legítimas de comportamentos suspeitos.

---

### 2. Windows - PowerShell EncodedCommand

| Propriedade | Valor |
|---|---|
| Rule ID | `100102` |
| Nível | 7 |
| Origem | Windows 11 |
| Fonte | Sysmon |
| Event ID | 1 - Process Create |
| Regra de referência | `92057` |
| MITRE ATT&CK | `T1059.001` - PowerShell |

**Descrição:**

Identifica a execução do PowerShell utilizando os parâmetros `-EncodedCommand` ou `-enc`.

A regra utiliza duas condições:

- `win.eventdata.image`: verifica se o executável corresponde a `powershell.exe`.
- `win.eventdata.commandLine`: verifica a presença do parâmetro `-enc` ou `-EncodedCommand`.

As expressões regulares utilizam PCRE2 e não diferenciam letras maiúsculas de minúsculas.

As duas condições precisam ser satisfeitas para que o alerta seja gerado.

**Objetivo de monitoramento:**

Identificar uma forma de execução do PowerShell que merece atenção durante uma investigação de segurança.

O uso de comandos codificados pode ser observado em atividades maliciosas, mas também pode ocorrer em scripts administrativos e operações legítimas.

**Validação:**

- Teste positivo realizado com execução de PowerShell utilizando `-EncodedCommand`.
- Alerta real confirmado no Wazuh.
- Regra `100102` acionada com nível 7.
- Teste negativo realizado com execução normal do PowerShell, sem o parâmetro codificado.
- A execução normal não acionou a regra `100102`.

**Limitações conhecidas:**

- A regra identifica o uso do parâmetro, não o conteúdo ou a intenção do comando.
- Um comando codificado não representa necessariamente atividade maliciosa.
- A regra não identifica todas as formas possíveis de execução suspeita do PowerShell.
- O alerta precisa ser analisado considerando usuário, processo pai, linha de comando, contexto e demais eventos disponíveis.

**Interpretação:**

A regra representa uma detecção comportamental específica, não uma confirmação de comprometimento.

---

### 3. UFW - Blocked Network Connection

| Propriedade | Valor |
|---|---|
| Rule ID | `100201` |
| Nível | 5 |
| Origem | Ubuntu Server |
| Fonte | systemd-journald / kernel |
| Decoder | `kernel` |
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

---

## Severidade

As regras possuem níveis diferentes, conforme sua finalidade:

| Regra | Nível | Finalidade |
|---|---:|---|
| `100101` | 5 | Monitoramento abrangente de criação de processos |
| `100102` | 7 | Identificação de PowerShell com comando codificado |
| `100201` | 5 | Monitoramento de conexões bloqueadas pelo UFW |

Os níveis representam a classificação configurada para essas detecções no laboratório. Não devem ser interpretados isoladamente como uma medida definitiva da gravidade de um incidente.

A severidade deve ser analisada considerando o contexto, a frequência, a origem e os demais elementos do evento.

Um evento de criação de processo, o uso de `EncodedCommand` ou um bloqueio de firewall, isoladamente, não comprova atividade maliciosa.

## Validação das regras

As regras personalizadas foram desenvolvidas e testadas utilizando o `wazuh-logtest`.

Após a validação, o serviço Wazuh Manager foi reiniciado quando necessário, e a geração de alertas foi conferida em:

`/var/ossec/logs/alerts/alerts.json`

A validação da regra `100102` também incluiu testes positivos e negativos com eventos reais do Windows.

## Considerações

- As regras nativas do Wazuh não foram modificadas.
- As regras personalizadas estão centralizadas em `local_rules.xml`.
- Os IDs personalizados utilizam a faixa `100xxx`.
- O armazenamento de archives permanece desabilitado.
- As detecções foram validadas no ambiente controlado do laboratório.
- As regras poderão ser aprimoradas conforme o desenvolvimento de novas investigações.

---

<img width="1917" height="1077" alt="Regra 102 local" src="https://github.com/user-attachments/assets/a4886f8a-4eee-4f11-9769-7c1924d829e7" />


**Escopo:** Windows Endpoint Monitoring · Linux Monitoring · Custom Detection Rules · PowerShell Monitoring · MITRE ATT&CK
