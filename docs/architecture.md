# Arquitetura do Laboratório SOC

## 1. Visão geral

O projeto consiste na implementação de um laboratório de monitoramento, detecção e investigação de eventos de segurança utilizando Wazuh, Sysmon, Windows 11 e Ubuntu Server.

O objetivo é construir um ambiente centralizado para coleta, análise e investigação de eventos, simulando atividades comuns de um ambiente SOC (Security Operations Center).

A infraestrutura utiliza uma VPS Linux como servidor central do Wazuh e também como fonte de eventos do próprio sistema operacional. Um endpoint Windows 11 complementa o ambiente, permitindo monitorar atividades de processos e eventos de segurança.

O laboratório contempla a coleta de telemetria, aplicação de regras de detecção, análise de alertas e documentação de investigações, com referência ao framework MITRE ATT&CK quando aplicável.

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
| Framework | MITRE ATT&CK | Classificar comportamentos e técnicas de ataque |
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

Como o Wazuh Manager está instalado no mesmo servidor que fornece os eventos, não foi necessário utilizar um agente adicional ou encaminhamento Syslog para essa coleta local.

### 4.3. Fontes Linux validadas

| Fonte | Eventos observados | Resultado |
|---|---|---|
| SSH | Autenticação e eventos de sessão | Coleta e alertas nativos validados |
| sudo | Sessões privilegiadas e execução de comandos | Coleta e alertas nativos validados |
| UFW | Conexões bloqueadas pelo firewall | Coleta e regra personalizada validadas |

## 5. Representação da arquitetura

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

## 6. Segurança da infraestrutura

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
- Criação de snapshot inicial e planejamento de backups periódicos.

As portas de comunicação foram liberadas conforme a necessidade dos componentes, evitando exposição desnecessária de serviços.

Portas principais utilizadas:

| Porta | Serviço |
|---|---|
| 443/TCP | Wazuh Dashboard |
| 1514/TCP | Comunicação dos agentes |
| 1515/TCP | Registro de agentes |

A exposição dos serviços administrativos e de armazenamento foi evitada.

## 7. Decisões técnicas

- Implantação Wazuh All-in-One para simplificar a infraestrutura do laboratório.
- Utilização do Wazuh Agent para coleta de eventos Windows.
- Utilização direta do systemd-journald para coleta local Linux.
- Utilização de regras nativas e personalizadas para análise dos eventos.
- Manutenção das regras nativas do Wazuh sem alterações diretas.
- Centralização das regras personalizadas em `local_rules.xml`.
- Manutenção do armazenamento de archives desabilitado, evitando a retenção indiscriminada de eventos que não geram alertas.

## 8. Objetivos técnicos

- Centralizar eventos de segurança de endpoints.
- Monitorar atividades de autenticação e execução de processos.
- Identificar comportamentos suspeitos.
- Analisar e correlacionar eventos.
- Criar e ajustar regras de detecção.
- Investigar alertas e documentar evidências.
- Relacionar comportamentos observados às técnicas MITRE ATT&CK.

## 9. Escopo das investigações

Serão documentadas três investigações controladas, contendo:

- Contexto e objetivo.
- Hipótese investigativa.
- Evidências coletadas.
- Análise dos eventos.
- Classificação de severidade.
- Técnica MITRE ATT&CK relacionada, quando aplicável.
- Correlação de horários, usuários, endereços IP e processos, quando disponíveis.
- Conclusão e ações recomendadas.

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
- Validação da coleta Linux por meio do journald.
- Validação de eventos de SSH e sudo.
- Criação e validação da regra personalizada UFW `100201`.
- Validação de alertas reais no ambiente.
- Documentação inicial da arquitetura e do hardening.

### Em andamento / Pendente

- Consolidação das evidências e configurações no GitHub.
- Realização e documentação de três investigações.
- Criação e validação de detecções adicionais.
- Revisão final e preparação da demonstração do laboratório.

## 11. Tecnologias

Ubuntu Server · Wazuh 4.14 · Wazuh Agent · Wazuh Indexer · Wazuh Dashboard · Filebeat · Sysmon 15.22 · Windows 11 · systemd-journald · SSH · UFW · Fail2ban · MITRE ATT&CK · GitHub
