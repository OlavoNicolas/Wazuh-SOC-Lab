# Arquitetura do Laboratório SOC

## 1. Visão geral

O projeto consiste na implementação de um laboratório de monitoramento, detecção e investigação de eventos de segurança utilizando Wazuh, Sysmon, Windows 11 e Ubuntu Server.

O objetivo é construir um ambiente centralizado para coleta, análise e investigação de eventos, simulando atividades comuns de um SOC (Security Operations Center).

A infraestrutura utiliza uma VPS Linux como servidor central do Wazuh e também como fonte de eventos do próprio sistema operacional. Um endpoint Windows 11 complementa o ambiente, permitindo monitorar atividades de processos e eventos de segurança.

O laboratório contempla a coleta de telemetria, aplicação de regras de detecção, análise de alertas, investigações e simulações controladas, com referência ao framework MITRE ATT&CK quando aplicável.

## 2. Componentes da arquitetura

| Componente | Tecnologia | Responsabilidade |
|---|---|---|
| Servidor central | Ubuntu Server 26.04 LTS | Hospedar o Wazuh e fornecer eventos do próprio sistema |
| SIEM | Wazuh Manager | Receber eventos, realizar decodificação e aplicar regras de detecção |
| Coleta Linux | Wazuh Logcollector + systemd-journald | Coletar eventos locais do Ubuntu |
| Armazenamento | Wazuh Indexer | Armazenar e indexar os alertas |
| Interface | Wazuh Dashboard | Consultar, visualizar e investigar alertas |
| Processamento complementar | Filebeat | Encaminhar alertas do Wazuh para o Indexer |
| Endpoint | Windows 11 | Sistema monitorado |
| Telemetria Windows | Sysmon | Registrar atividades detalhadas do Windows |
| Coleta Windows | Wazuh Agent | Coletar e encaminhar eventos ao servidor central |
| Detecção personalizada | Wazuh Rules | Criar e ajustar regras específicas do laboratório |
| Framework | MITRE ATT&CK | Classificar comportamentos e técnicas observadas |
| Documentação | GitHub | Registrar configurações, regras, evidências e investigações |

## 3. Infraestrutura

### Servidor central — VPS

- Provedor: Hostinger
- Sistema operacional: Ubuntu Server 26.04 LTS
- Processamento: 2 vCPU
- Memória provisionada: 8 GB RAM
- Armazenamento provisionado: 100 GB NVMe
- Implantação: Wazuh All-in-One 4.14

Os componentes centrais do Wazuh estão instalados na mesma VPS:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Filebeat

O servidor também é utilizado como fonte de eventos Linux, incluindo registros de autenticação, execução de comandos privilegiados e firewall.

**Observação:** a implantação foi realizada no Ubuntu 26.04 LTS e validada no ambiente do laboratório. A compatibilidade com essa versão deve ser considerada experimental, não sendo presumida como suporte oficial do Wazuh 4.14.

### Endpoint monitorado — Windows

- Sistema operacional: Windows 11
- Sysmon 15.22
- Wazuh Agent
- Canal monitorado: `Microsoft-Windows-Sysmon/Operational`

O Sysmon registra atividades do endpoint, enquanto o Wazuh Agent coleta os eventos configurados e os encaminha ao servidor central.

## 4. Fluxos de coleta e processamento

### 4.1. Windows

1. O Sysmon registra atividades relevantes do sistema.
2. Os eventos são armazenados no Windows Event Log.
3. O Wazuh Agent coleta o canal Sysmon configurado.
4. O Agent encaminha os eventos ao Wazuh Manager.
5. O Manager realiza a decodificação e aplica as regras correspondentes.
6. Os eventos que correspondem a regras geradoras de alertas são registrados.
7. O Filebeat encaminha os alertas ao Wazuh Indexer.
8. O Wazuh Dashboard permite consultar e investigar os alertas.

### 4.2. Ubuntu Server

1. O Ubuntu registra eventos do sistema por meio do systemd-journald.
2. O Wazuh Logcollector realiza a coleta local utilizando o formato `journald`.
3. Os eventos são encaminhados internamente ao processamento do Wazuh Manager.
4. O Manager realiza a decodificação e aplica regras nativas e personalizadas.
5. Os eventos que correspondem a regras geradoras de alertas são registrados.
6. O Filebeat encaminha os alertas ao Wazuh Indexer.
7. O Wazuh Dashboard permite consultar e investigar os alertas.

A coleta local foi configurada por meio do seguinte bloco em `/var/ossec/etc/ossec.conf`:

```xml
<localfile>
  <log_format>journald</log_format>
  <location>journald</location>
</localfile>
```

Como o Wazuh Manager está instalado no mesmo servidor que fornece os eventos, não foi necessário utilizar um agente adicional ou encaminhamento Syslog para essa coleta local.

### 4.3. Fontes Linux validadas

| Fonte | Eventos observados | Resultado |
|---|---|---|
| SSH | Autenticação e eventos de sessão | Coleta e alertas nativos validados |
| sudo | Sessões privilegiadas e execução de comandos | Coleta e alertas nativos validados |
| UFW | Conexões bloqueadas pelo firewall | Coleta e regra personalizada validadas |

## 5. Detecções implementadas

As regras personalizadas foram centralizadas no arquivo `local_rules.xml`, sem alterações diretas nas regras nativas do Wazuh.

| Rule ID | Origem | Descrição | Nível |
|---|---|---|---:|
| `100101` | Windows / Sysmon | Monitoramento de criação de processos (Event ID 1) | 5 |
| `100102` | Windows / Sysmon | Execução do PowerShell com `-EncodedCommand` ou `-enc` | 7 |
| `100201` | Ubuntu / UFW | Identificação de conexões bloqueadas pelo firewall | 5 |

### 5.1. Regra 100101 — Sysmon Process Creation

Utiliza a regra nativa `61603` como referência para identificar eventos de criação de processos.

A descrição do alerta apresenta informações sobre executável, usuário e processo pai.

É uma regra abrangente, destinada ao monitoramento de criação de processos e ao fornecimento de contexto para investigações.

### 5.2. Regra 100102 — PowerShell EncodedCommand

Utiliza a regra nativa `92057` como referência e verifica duas condições:

- O caminho do executável corresponde a `powershell.exe`.
- A linha de comando contém `-enc` ou `-EncodedCommand`.

A detecção foi validada com um comando codificado benigno, gerando alerta real de nível 7.

Também foi realizado teste negativo com execução normal do PowerShell, sem o parâmetro codificado, que não acionou a regra.

Mapeamento MITRE ATT&CK: `T1059.001` — PowerShell.

O uso de comandos codificados não representa necessariamente atividade maliciosa. A regra identifica um comportamento que merece análise contextual.

### 5.3. Regra 100201 — UFW Blocked Network Connection

Utiliza o decoder `kernel` e a correspondência `UFW BLOCK` para identificar conexões bloqueadas pelo firewall.

A regra foi validada com `wazuh-logtest` e com a confirmação de alertas reais no arquivo `alerts.json`.

A implementação identifica o bloqueio, mas não extrai endereços IP e portas como campos estruturados.

### 5.4. Regras nativas

Além das regras personalizadas, foram validadas detecções nativas do Wazuh:

- Regra `67027`: criação de processos por meio do Windows Security Event ID 4688.
- Regras nativas de autenticação SSH e sessões privilegiadas no Linux.

As regras nativas complementam as detecções personalizadas e permitem observar diferentes fontes de telemetria.

## 6. Representação da arquitetura

```mermaid
flowchart TD
    subgraph UBUNTU["Ubuntu Server - VPS"]
        A["Ubuntu Server"]
        B["systemd-journald"]
        C["Wazuh Logcollector"]

        A --> B --> C
    end

    subgraph WINDOWS["Windows 11 - Endpoint"]
        D["Windows 11"]
        E["Sysmon"]
        F["Windows Event Logs"]
        G["Wazuh Agent"]

        D --> E --> F --> G
    end

    subgraph WAZUH["Wazuh All-in-One"]
        H["Wazuh Manager"]
        I["Decoders"]
        J["Native and Custom Rules"]
        K["Alerts JSON"]
        L["Filebeat"]

        H --> I --> J --> K --> L
    end

    subgraph SIEM["Armazenamento e Visualização"]
        M["Wazuh Indexer"]
        N["Wazuh Dashboard"]

        M --> N
    end

    subgraph SOC["Security Operations Center"]
        O["Analista SOC"]
        P["Investigação e análise"]
        Q["MITRE ATT&CK"]

        O --> N
        N --> P --> Q
    end

    C -->|"Eventos Linux"| H
    G -->|"Eventos Windows"| H
    L --> M
```

## 7. Segurança da infraestrutura

Antes e durante a implantação do Wazuh, foram realizadas medidas de hardening na VPS:

- Autenticação SSH por chave Ed25519.
- Desabilitação do login SSH direto do root.
- Desabilitação da autenticação SSH por senha.
- Criação de usuário administrativo dedicado.
- Utilização de sudo e princípio do menor privilégio.
- Configuração do UFW e firewall do provedor.
- Instalação e configuração do Fail2ban.
- Atualizações automáticas de segurança.
- Autenticação de dois fatores na conta do provedor.
- Snapshot inicial e planejamento de backups periódicos.

As portas de comunicação foram liberadas conforme a necessidade dos componentes, evitando exposição desnecessária de serviços.

Portas principais utilizadas:

| Porta | Serviço |
|---|---|
| 443/TCP | Wazuh Dashboard |
| 1514/TCP | Comunicação dos agentes |
| 1515/TCP | Registro de agentes |

A exposição dos serviços administrativos e de armazenamento foi evitada.

## 8. Decisões técnicas

- Implantação Wazuh All-in-One para simplificar a infraestrutura do laboratório.
- Utilização do Wazuh Agent para coleta de eventos Windows.
- Utilização direta do systemd-journald para coleta local Linux.
- Utilização de regras nativas e personalizadas para análise dos eventos.
- Manutenção das regras nativas do Wazuh sem alterações diretas.
- Centralização das regras personalizadas em `local_rules.xml`.
- Manutenção do armazenamento de archives desabilitado, evitando a retenção indiscriminada de eventos que não geram alertas.
- Realização de simulações em ambiente próprio e controlado.
- Utilização do MITRE ATT&CK como referência de classificação comportamental, sem tratar o mapeamento como confirmação de atividade maliciosa.

## 9. Investigações realizadas

O laboratório contempla três triagens iniciais e três simulações controladas, documentadas individualmente.

### 9.1. Triagem inicial de alertas

1. **PowerShell no Windows:** análise de evento de criação de processo, considerando usuário, processo pai e nível de integridade.
2. **Sessão privilegiada no Ubuntu Server:** análise de evento PAM relacionado à abertura de sessão `su` para root.
3. **Conexão bloqueada pelo UFW:** análise de tráfego de entrada bloqueado, considerando endereço IP de origem, porta de destino e reputação externa da origem.

### 9.2. Simulações controladas

1. **PowerShell Execution:** execução controlada de comandos e correlação entre Windows Security 4688 e Sysmon Event ID 1.
2. **System & Account Discovery:** identificação de informações do usuário e do sistema, com análise de `whoami.exe`, `hostname.exe` e `systeminfo.exe`.
3. **Scheduled Task Creation & Removal:** criação e remoção controlada de tarefa agendada, com análise de Windows Security 4688 e Sysmon Event ID 1.

**Limitação observada na terceira simulação:** o Security Event ID 4698 não foi recebido pelo Wazuh. A criação da tarefa foi confirmada por consulta ao Agendador de Tarefas e investigada utilizando os eventos de criação de processo disponíveis. A auditoria específica não foi ampliada nesta etapa do laboratório.

As investigações consideraram contexto, evidências, correlação de eventos, classificação e conclusão, com mapeamento MITRE ATT&CK quando aplicável.

## 10. Estado da implementação

### Concluído

- Provisionamento e preparação da VPS.
- Hardening inicial do Ubuntu Server.
- Configuração de acesso administrativo e firewall.
- Instalação do Wazuh All-in-One 4.14.
- Validação dos serviços principais do Wazuh.
- Instalação e configuração do Sysmon no Windows 11.
- Instalação e integração do Wazuh Agent.
- Coleta e validação de eventos Sysmon no Wazuh.
- Validação de eventos Windows Security 4688.
- Validação da coleta Linux por meio do journald.
- Validação de eventos de SSH e sudo.
- Criação e validação das regras personalizadas `100101`, `100102` e `100201`.
- Validação de regras nativas do Wazuh.
- Testes positivos e negativos da regra PowerShell `100102`.
- Realização e documentação das três triagens iniciais.
- Realização e documentação das três simulações controladas.
- Correlação de eventos Windows Security e Sysmon.
- Documentação inicial da arquitetura e do hardening.

### Finalização do projeto

- Revisão e consolidação das evidências no GitHub.
- Revisão dos relatórios investigativos.
- Revisão final da documentação.
- Preparação da demonstração técnica do laboratório.

## 11. Tecnologias

Ubuntu Server · Wazuh 4.14 · Wazuh Agent · Wazuh Indexer · Wazuh Dashboard · Filebeat · Sysmon 15.22 · Windows 11 · systemd-journald · SSH · UFW · Fail2ban · MITRE ATT&CK · GitHub
