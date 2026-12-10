# Wazuh SOC Lab

Laboratório prático de monitoramento, detecção e investigação de eventos de segurança utilizando Wazuh, Sysmon, Windows 11 e Ubuntu Server.

## Objetivo

Implementar um ambiente centralizado de monitoramento de endpoints, permitindo coletar e analisar eventos de segurança, identificar comportamentos suspeitos, criar regras de detecção e documentar investigações.

O projeto simula atividades de um SOC (Security Operations Center), com foco em monitoramento, análise de alertas e investigação de eventos.

## Arquitetura

- **VPS Ubuntu Server:** hospeda o Wazuh All-in-One e fornece eventos Linux por meio do systemd-journald.
- **Wazuh Manager:** processamento de eventos, decodificação e aplicação de regras.
- **Wazuh Indexer:** armazenamento e indexação de alertas.
- **Wazuh Dashboard:** visualização e investigação.
- **Windows 11:** endpoint monitorado.
- **Sysmon:** geração de telemetria detalhada do Windows.
- **Wazuh Agent:** coleta e encaminhamento dos eventos Windows.
- **systemd-journald:** fonte de eventos Linux coletados localmente.
- **MITRE ATT&CK:** referência para classificação de técnicas observadas.

<img width="1266" height="706" alt="Arquitetura" src="https://github.com/user-attachments/assets/f61abf10-d1b4-43af-9b49-5238e6ac4b14" />

Consulte a documentação detalhada em [`docs/architecture.md`](docs/architecture.md).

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

**Observação:** a instalação foi validada no Ubuntu 26.04 LTS, mas essa combinação de versão deve ser considerada experimental em relação à matriz oficial de suporte do Wazuh 4.14.

## Escopo

- Coleta e análise de eventos Windows e Linux.
- Monitoramento de autenticação, sessões privilegiadas e execução de processos.
- Monitoramento de eventos de firewall.
- Identificação de comportamentos suspeitos.
- Criação e validação de regras de detecção.
- Investigação de alertas.
- Documentação de casos investigativos.
- Mapeamento de comportamentos para MITRE ATT&CK, quando aplicável.

## Detecções implementadas

| Origem | Detecção | Resultado |
|---|---|---|
| Windows / Sysmon | Evento de criação de processo (Event ID 1) | Recebimento e processamento validados |
| Linux / SSH | Eventos de autenticação e sessão | Alertas nativos validados |
| Linux / sudo | Sessões privilegiadas e execução de comandos | Alertas nativos validados |
| Linux / UFW | Bloqueio de conexões | Regra personalizada `100201` validada |

## Investigações

Investigações controladas serão documentadas com hipótese, evidências, análise, severidade, conclusão e mapeamento MITRE ATT&CK quando aplicável.

1. A definir
2. A definir
3. A definir

## Progresso do projeto

### Infraestrutura e preparação

- [x] Provisionamento da VPS Ubuntu Server
- [x] Hardening inicial do servidor
- [x] Configuração de firewall e acesso SSH
- [x] Documentação do hardening
- [x] Documentação da arquitetura

### Implantação do Wazuh

- [x] Instalação All-in-One do Wazuh 4.14
- [x] Inicialização e validação dos serviços principais
- [x] Acesso ao Wazuh Dashboard pelo Windows
- [x] Verificação inicial de recursos e serviços

### Monitoramento Windows

- [x] Instalação do Wazuh Agent no Windows 11
- [x] Instalação e configuração do Sysmon
- [x] Configuração da coleta do canal Sysmon/Operational
- [x] Validação do recebimento de eventos Sysmon no Wazuh
- [x] Identificação do processamento do Sysmon Event ID 1

### Monitoramento Linux

- [x] Validação do systemd-journald
- [x] Validação da coleta local por meio do Wazuh Logcollector
- [x] Validação de eventos SSH
- [x] Validação de eventos sudo
- [x] Validação da coleta de eventos UFW
- [x] Criação da regra personalizada UFW `100201`
- [x] Teste da regra com `wazuh-logtest`
- [x] Confirmação de alerta real em `alerts.json`

### Detecção e investigação

- [x] Criação e validação de uma regra personalizada
- [ ] Criação e validação de detecções adicionais
- [ ] Primeira investigação documentada
- [ ] Segunda investigação documentada
- [ ] Terceira investigação documentada
- [ ] Correlação e classificação dos eventos investigados

### Documentação e entrega

- [x] Documentação inicial da arquitetura
- [x] Documentação do hardening
- [ ] Documentação completa das regras personalizadas
- [ ] Organização final das evidências e screenshots
- [ ] Revisão final do README e documentação
- [ ] Preparação de demonstração técnica do laboratório

## Estrutura do projeto

```text
wazuh-soc-lab/
├── configs/
│   ├── sysmon/
│   └── wazuh/
├── docs/
│   ├── architecture.md
│   ├── hardening.md
│   └── linux-monitoring.md
|   └── windows-telemetry.md
|   └── wazuh-installation.md
├── investigations/
├── evidence/
│   ├── infrastructure/
│   ├── linux/
│   └── windows/
└── README.md
```

A estrutura poderá ser ajustada conforme a evolução do laboratório.

## Decisões técnicas

- Wazuh All-in-One para centralizar os componentes do SIEM.
- Wazuh Agent para monitoramento do endpoint Windows.
- Journald para coleta local dos eventos Linux.
- Regras personalizadas mantidas em `local_rules.xml`.
- Archives desabilitados para evitar armazenamento indiscriminado de eventos não alertados.

## Tecnologias

Ubuntu Server · Wazuh 4.14 · Sysmon 15.22 · Windows 11 · systemd-journald · SSH · UFW · Fail2ban · MITRE ATT&CK · GitHub
