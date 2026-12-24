# Wazuh SOC Lab

Laboratório prático de monitoramento, detecção e investigação de eventos de segurança utilizando Wazuh, Sysmon, Windows 11 e Ubuntu Server.

## Objetivo

Implementar um ambiente centralizado de monitoramento de endpoints, permitindo coletar e analisar eventos de segurança, identificar comportamentos suspeitos, criar regras de detecção e documentar investigações.

O projeto simula atividades de um SOC (Security Operations Center), com foco em monitoramento, análise de alertas, correlação de eventos e investigação de atividades suspeitas.

## Arquitetura

- **VPS Ubuntu Server:** hospeda o Wazuh All-in-One e fornece eventos Linux por meio do systemd-journald.
- **Wazuh Manager:** processamento de eventos, decodificação e aplicação de regras.
- **Wazuh Indexer:** armazenamento e indexação de alertas.
- **Wazuh Dashboard:** visualização e investigação.
- **Windows 11:** endpoint monitorado.
- **Sysmon:** geração de telemetria detalhada do Windows.
- **Wazuh Agent:** coleta e encaminhamento dos eventos Windows.
- **systemd-journald:** fonte de eventos Linux coletados localmente pelo Wazuh Logcollector.
- **MITRE ATT&CK:** referência para classificação dos comportamentos observados.

<img width="1266" height="706" alt="Arquitetura" src="https://github.com/user-attachments/assets/f61abf10-d1b4-43af-9b49-5238e6ac4b14" />

Consulte a [documentação detalhada da arquitetura](docs/architecture.md).

## Ambiente

| Componente | Configuração |
|---|---|
| VPS | Hostinger |
| Sistema operacional | Ubuntu Server 26.04 LTS |
| Recursos provisionados | 2 vCPU, 8 GB RAM, 100 GB NVMe |
| Implantação | Wazuh All-in-One 4.14 |
| Endpoint | Windows 11 |
| Telemetria Windows | Sysmon 15.22 |
| Coleta Windows | Wazuh Agent |
| Coleta Linux | systemd-journald + Wazuh Logcollector |

**Observação sobre compatibilidade:** a instalação foi realizada e validada no Ubuntu Server 26.04 LTS. Entretanto, essa combinação deve ser considerada experimental em relação à matriz oficial de sistemas operacionais suportados pelo Wazuh 4.14. A validação inicial não comprova suporte oficial nem estabilidade de longo prazo.

## Escopo

- Coleta e análise de eventos Windows e Linux.
- Monitoramento de autenticação, sessões privilegiadas e execução de processos.
- Monitoramento de eventos de firewall.
- Identificação de comportamentos potencialmente suspeitos.
- Criação e validação de regras de detecção.
- Investigação e correlação de alertas.
- Execução de simulações controladas.
- Documentação de casos investigativos.
- Mapeamento de comportamentos para MITRE ATT&CK, quando aplicável.

## Detecções implementadas

| Origem | Detecção | Resultado |
|---|---|---|
| Windows / Sysmon | Criação de processos (Event ID 1) | Regra personalizada `100101` validada |
| Windows / Security | Criação de processos (Event ID 4688) | Regra nativa `67027` validada |
| Windows / Sysmon | PowerShell com parâmetro `EncodedCommand` | Regra personalizada `100102` validada |
| Linux / SSH | Eventos de autenticação e sessão | Alertas nativos validados |
| Linux / sudo | Sessões privilegiadas e execução de comandos | Alertas nativos validados |
| Linux / UFW | Bloqueio de conexões | Regra personalizada `100201` validada |

As regras personalizadas são mantidas em `local_rules.xml`, sem alterações nos arquivos de regras nativas do Wazuh.

A regra `100101` identifica eventos de criação de processos do Sysmon de forma abrangente. A regra `100102` identifica execuções do PowerShell com os parâmetros `-enc` ou `-EncodedCommand`, conforme as condições configuradas. A regra `100201` identifica registros de bloqueio do UFW.

## Investigações

As investigações são documentadas com objetivo, evidências, análise, correlação de eventos, limitações, conclusão e mapeamento MITRE ATT&CK quando aplicável.

### Triagem inicial de alertas

1. [Evento 01 — PowerShell Process Creation](investigations/event-01-powershell-process.md).
2. [Evento 02 — Linux Root Session](investigations/event-02-linux-root-session.md).
3. [Evento 03 — UFW Blocked Network Connection](investigations/event-03-ufw-blocked-connection.md).

As três análises demonstram a importância de interpretar o contexto dos alertas e evitar classificações precipitadas de incidentes.

### Simulações controladas

1. [PowerShell Execution](investigations/controlled-simulations/01-powershell-execution/report.md): execução de comandos e correlação entre Security 4688 e Sysmon Event ID 1.
2. [System & Account Discovery](investigations/controlled-simulations/02-system-account-discovery/report.md): identificação de informações do usuário e do sistema, com análise de `whoami.exe`, `hostname.exe` e `systeminfo.exe`.
3. [Scheduled Task Creation & Removal](investigations/controlled-simulations/03-scheduled-task/report.md): criação e remoção controlada de tarefa agendada, com análise de Security 4688 e Sysmon Event ID 1.

**Limitação da terceira simulação:** o Security Event ID 4698 não foi recebido. A criação da tarefa foi confirmada pela consulta ao Agendador de Tarefas e investigada por meio dos eventos de criação de processos disponíveis. A configuração da auditoria e da coleta desse evento será avaliada em uma etapa futura.

## Progresso do projeto

### Infraestrutura e preparação

- [x] Provisionamento da VPS Ubuntu Server.
- [x] Hardening inicial do servidor.
- [x] Configuração de firewall e acesso SSH.
- [x] Documentação do hardening.
- [x] Documentação da arquitetura.

### Implantação do Wazuh

- [x] Instalação All-in-One do Wazuh 4.14.
- [x] Inicialização e validação dos serviços principais.
- [x] Acesso ao Wazuh Dashboard pelo Windows.
- [x] Verificação inicial de recursos e serviços.

### Monitoramento Windows

- [x] Instalação do Wazuh Agent no Windows 11.
- [x] Instalação e configuração do Sysmon.
- [x] Configuração da coleta do canal Sysmon/Operational.
- [x] Validação do recebimento de eventos Sysmon no Wazuh.
- [x] Identificação do processamento do Sysmon Event ID 1.
- [x] Validação de eventos Security 4688.

### Monitoramento Linux

- [x] Validação do systemd-journald.
- [x] Validação da coleta local por meio do Wazuh Logcollector.
- [x] Validação de eventos SSH.
- [x] Validação de eventos sudo.
- [x] Validação da coleta de eventos UFW.
- [x] Criação da regra personalizada UFW `100201`.
- [x] Teste da regra com `wazuh-logtest`.
- [x] Confirmação de alerta real em `alerts.json`.

### Detecção e investigação

- [x] Criação e validação da regra personalizada Sysmon `100101`.
- [x] Validação de regras nativas para eventos Windows.
- [x] Criação e validação da regra específica PowerShell `100102`.
- [x] Teste positivo com `-EncodedCommand`.
- [x] Teste negativo com execução normal do PowerShell.
- [x] Análise inicial de possíveis falsos positivos.
- [x] Três triagens iniciais de alertas documentadas.
- [x] Simulação 01 — PowerShell Execution.
- [x] Simulação 02 — System & Account Discovery.
- [x] Simulação 03 — Scheduled Task Creation & Removal.
- [x] Correlação de eventos Windows Security e Sysmon nas simulações.

### Documentação e entrega

- [x] Documentação da arquitetura.
- [x] Documentação do hardening.
- [x] Documentação da instalação do Wazuh.
- [x] Documentação do monitoramento Windows e Linux.
- [x] Documentação das três triagens iniciais.
- [x] Documentação das três simulações controladas.
- [x] Organização das evidências e screenshots.
- [x] Documentação das regras personalizadas.

## Estrutura do projeto

```text
wazuh-soc-lab/
├── configs/
│   ├── sysmon/
│   └── wazuh/
│       ├── local_rules.xml
│       └── README.md
├── docs/
│   ├── architecture.md
│   ├── hardening.md
│   ├── linux-monitoring.md
│   ├── windows-telemetry.md
│   └── wazuh-installation.md
├── investigations/
│   ├── event-01-powershell-process.md
│   ├── event-02-linux-root-session.md
│   ├── event-03-ufw-blocked-connection.md
│   └── controlled-simulations/
│       ├── 01-powershell-execution/
│       ├── 02-system-account-discovery/
│       └── 03-scheduled-task/
├── evidence/
│   ├── infrastructure/
│   ├── linux/
│   └── windows/
└── README.md
```

A estrutura representa a organização dos arquivos do projeto e poderá ser ajustada conforme sua evolução.

## Decisões técnicas

- Wazuh All-in-One para centralizar os componentes do SIEM.
- Wazuh Agent para monitoramento do endpoint Windows.
- systemd-journald para coleta local dos eventos Linux.
- Regras personalizadas mantidas em `local_rules.xml`.
- Archives desabilitados para evitar o armazenamento indiscriminado de eventos que não geram alertas.
- Simulações realizadas em ambiente próprio e controlado.
- MITRE ATT&CK utilizado como referência de classificação comportamental.

A desativação dos Archives não significa que todos os eventos deixem de ser coletados; significa que o laboratório prioriza o armazenamento e a análise dos alertas gerados pelas regras configuradas.

## Próximas etapas

- Realizar revisão final de segurança do repositório.
- Preparar uma demonstração técnica do laboratório.
- Avaliar melhorias na política de auditoria e na coleta do Windows, incluindo o evento 4698.
- Desenvolver atividades de Threat Hunting após a conclusão e consolidação do escopo inicial.

## Tecnologias

Ubuntu Server · Wazuh 4.14 · Sysmon 15.22 · Windows 11 · systemd-journald · SSH · UFW · Fail2ban · MITRE ATT&CK · GitHub
