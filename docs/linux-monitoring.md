# Linux Monitoring - Ubuntu Server + Wazuh

## 1. Objetivo

Integrar o Ubuntu Server ao monitoramento do Wazuh, validando a coleta e análise de eventos relacionados à autenticação, privilégios administrativos e firewall.

## 2. Arquitetura da coleta

O Wazuh Manager está instalado no mesmo servidor Ubuntu que atua como fonte dos eventos.

A coleta é realizada pelo Wazuh Logcollector, utilizando o systemd-journald por meio da configuração `localfile`:

```xml
<localfile>
  <log_format>journald</log_format>
  <location>journald</location>
</localfile>
```

Não foi necessário utilizar encaminhamento Syslog externo, pois o Logcollector consegue consultar diretamente o journald local.

## 3. Fontes de eventos validadas

| Fonte | Eventos observados |
|---|---|
| SSH | Autenticação e eventos de sessão |
| sudo | Abertura e encerramento de sessões privilegiadas e execução de comandos |
| UFW | Registros de conexões bloqueadas |

## 4. Regras e detecções

### Regras nativas

Foram identificados alertas nativos relacionados a eventos de SSH e sudo.

### Regra personalizada — UFW

- ID: `100201`
- Nível: `5`
- Condição: evento decodificado como `kernel` contendo `UFW BLOCK`.
- Descrição: `UFW: blocked network connection.`

A regra foi testada com `wazuh-logtest`, aplicada no `local_rules.xml` e validada pela geração de um alerta real em `alerts.json`.

**Limitação conhecida:** a regra identifica o bloqueio, mas ainda não extrai os endereços IP e as portas como campos estruturados.

## 5. Decisões técnicas

- Utilização do journald para coleta local.
- Manutenção dos arquivos nativos do Wazuh sem alterações.
- Regras personalizadas centralizadas em `local_rules.xml`.
- Archives mantidos desabilitados para evitar armazenamento indiscriminado de eventos que não geram alertas.

## 6. Resultado

A coleta e a geração de alertas foram validadas para eventos de SSH, sudo e UFW no Ubuntu Server.

Esta etapa estabelece a base de monitoramento Linux para as investigações de segurança que serão documentadas posteriormente.
