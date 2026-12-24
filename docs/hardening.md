# Hardening da VPS

## 1. Objetivo

Documentar as medidas iniciais de segurança aplicadas ao servidor Linux responsável por hospedar a infraestrutura central do laboratório SOC com Wazuh.

O objetivo é reduzir a superfície de ataque, restringir acessos administrativos, proteger os serviços expostos e estabelecer uma configuração inicial segura para a operação do SIEM.

## 2. Controle de acesso

Foram adotadas as seguintes medidas:

- Criação de um usuário administrativo dedicado: `labSocOlavo`.
- Utilização de `sudo` para execução de operações privilegiadas.
- Configuração de autenticação SSH por chave Ed25519.
- Desabilitação do login SSH direto do usuário `root`.
- Desabilitação da autenticação SSH por senha após a validação do acesso por chave.
- Proteção da chave privada SSH, mantida no ambiente local.

Essas medidas reduzem a exposição de credenciais e evitam o uso direto da conta administrativa principal do sistema.

## 3. Controle de rede

Foram configuradas duas camadas de proteção de rede:

- UFW no sistema operacional, com política padrão de bloqueio de conexões de entrada.
- Firewall disponibilizado pela Hostinger, com regras complementares de acesso.

As portas necessárias à operação do laboratório foram liberadas conforme sua finalidade:

| Porta | Protocolo | Finalidade |
|---|---|---|
| 443 | TCP | Acesso ao Wazuh Dashboard |
| 1514 | TCP | Comunicação dos agentes com o Wazuh Manager |
| 1515 | TCP | Registro e enrollment de agentes |

As portas administrativas e internas dos componentes do Wazuh, como as utilizadas pelo Indexer e pela API, não devem ficar expostas publicamente sem necessidade.

O acesso às portas liberadas deve ser restringido por origem sempre que possível.

## 4. Proteção do sistema operacional

Foram realizadas as seguintes configurações:

- Instalação e configuração do Fail2ban para proteção contra tentativas repetidas de autenticação.
- Instalação e configuração do `unattended-upgrades` para automatização de atualizações de segurança.
- Instalação de ferramentas administrativas, incluindo OpenSSH, curl, wget, nano e htop.
- Aplicação de atualizações periódicas do sistema operacional.

O objetivo é manter o ambiente atualizado e reduzir riscos associados a vulnerabilidades conhecidas.

## 5. Backup e recuperação

A estratégia de recuperação da infraestrutura contempla:

- Backups semanais disponibilizados pela Hostinger.
- Snapshot da VPS após a conclusão das configurações iniciais de hardening.

Esses mecanismos permitem recuperar o ambiente em situações de falha ou necessidade de restauração.

**Nota:** manter a afirmação sobre o snapshot como realizado somente se sua criação tiver sido efetivamente confirmada no painel da Hostinger.

## 6. Segurança da conta do provedor

Foram adotadas medidas de proteção para a conta utilizada na administração da VPS:

- Ativação da autenticação de dois fatores (2FA) na conta Hostinger.
- Utilização de senha forte e exclusiva.
- Armazenamento seguro dos códigos de recuperação.

## 7. Validação

Foram realizadas verificações para avaliar a aplicação das medidas de hardening:

- Estado do UFW e suas regras de entrada.
- Parâmetros efetivos de configuração do SSH.
- Estado do serviço Fail2ban e da proteção SSH.
- Configuração do mecanismo de atualizações automáticas.
- Disponibilidade de memória, armazenamento e processamento.
- Acessibilidade dos serviços necessários ao funcionamento do laboratório.

As verificações permitiram confirmar o funcionamento dos controles básicos de segurança e a disponibilidade dos recursos da VPS para hospedar o ambiente SOC.

## 8. Relação com a infraestrutura Wazuh

Após a preparação da VPS, foi realizada a implantação do Wazuh All-in-One, reunindo os seguintes componentes no servidor:

- Wazuh Manager.
- Wazuh Indexer.
- Wazuh Dashboard.
- Filebeat.

A comunicação com o endpoint Windows 11 ocorre por meio das portas destinadas aos agentes, enquanto os eventos locais do Ubuntu são coletados diretamente pelo Wazuh Logcollector a partir do journald.

## 9. Considerações finais

O hardening representa a camada inicial de proteção da infraestrutura do laboratório. As medidas adotadas reduzem a exposição dos serviços, fortalecem o controle de acesso administrativo e estabelecem uma base para a operação do ambiente de monitoramento.

As configurações poderão ser revisadas e aprimoradas conforme a evolução do laboratório e a identificação de novas necessidades de segurança.
