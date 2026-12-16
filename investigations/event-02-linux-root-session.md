# Evento 02 - Linux Root Session

## 01 - Identificação

- Fonte: Ubuntu Server.
- Tecnologia: journald / PAM.
- Programa: `su`.
- Wazuh Rule ID: `5501`.
- Severidade Wazuh: 3.
- Agente: `srv2195688`, ID `000`.
- Data/hora: 2026-12-12 02:25:39 UTC.

## 02 - Características técnicas

**Evento analisado:**

- Programa: `su`.
- PID: `242252`.
- Usuário de destino: `root`.
- UID de destino: `0`.
- UID de origem informado: `0`.
- Resultado: sessão aberta.

Trecho do registro:

`pam_unix(su-l:session): session opened for user root(uid=0) by (uid=0)`

## 03 - Contexto de segurança

O evento registra a abertura de uma sessão para o usuário root por meio do PAM.

O campo `by (uid=0)` indica que o processo solicitante já estava associado ao UID 0.

Isso não identifica a pessoa ou o processo que iniciou originalmente a sequência de ações.

## 04 - Investigação

**Objetivo:** verificar se a abertura da sessão root estava relacionada a uma atividade administrativa esperada.

**Evidências:**
- Registro de abertura de sessão PAM.
- Usuário de destino: root.
- UID de origem: 0.
- Atividades administrativas realizadas pelo usuário no período.

**Análise:**

Foi informado que havia atividade administrativa sendo realizada no servidor durante o período do evento.

Essa informação fortalece a hipótese de legitimidade.

Entretanto, o registro isolado não permite identificar a origem exata da sessão nem estabelecer uma correlação definitiva com uma ação administrativa específica.

## 05 - Classificação e tratamento

- Classificação preliminar: provavelmente legítimo.
- Prioridade operacional: baixa.
- MITRE ATT&CK: a regra nativa do Wazuh associa o evento à técnica T1078 — Valid Accounts. Essa associação não comprova abuso de credenciais.
- Ação recomendada: correlacionar com registros de sudo, SSH e outras atividades administrativas próximas ao horário.

## 06 - Conclusão

O evento apresenta características compatíveis com uma atividade administrativa legítima.

A confirmação contextual fornecida pelo operador reforça essa hipótese, mas não foi possível reconstruir a origem exata da sessão root a partir do registro disponível.

## 07 - Evidência
<img width="1917" height="1077" alt="Root log Wazuh Triagem" src="https://github.com/user-attachments/assets/ed365b5e-2911-4bb5-bec7-0789a09f16ef" />
