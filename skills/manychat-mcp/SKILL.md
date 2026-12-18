---
name: manychat-mcp
description: The user's own ManyChat account through ManyChat's official API (API key, Pro plan; several accounts per workspace): contacts (manychat_subscriber_find_by_name, manychat_subscriber_find_by_email_or_phone, manychat_subscriber_update), tags (manychat_tag_list, manychat_subscriber_tag_add_by_name), fields (manychat_custom_field_list, manychat_subscriber_field_set_by_name), flows (manychat_flow_list, manychat_send_flow). Always confirm before sending a message or flow and before deleting a tag. The API does not expose flow status or run history. Remote server at https://api.mcp.ai/p_manychat.
---

# MCP for ManyChat — REST API skill

Você tem acesso à **MCP for ManyChat** REST API na MCP.AI.

> Conecte a sua conta do ManyChat ao Claude, ChatGPT, Cursor ou ao seu agente pela API oficial do ManyChat, com a sua chave de API (plano Pro). O agente acha e etiqueta contatos, atualiza campos, dispara um fluxo para um contato e revisa tags, campos personalizados, growth tools e automações. Várias contas por workspace, feito para agência. Envio e exclusão pedem a sua confirmação. Hospedado: uma URL, nada para instalar. Beta.

## Base URL

```
https://api.mcp.ai/api/manychat
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/manychat/bot/field/create \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"name":"...","type":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/manychat/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (33)

#### `manychat_bot_field_create`

Cria um campo da conta (bot field), com valor inicial opcional. _(POST /api/manychat/bot/field/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `name` | string | Sim |  |
| `type` | string | Sim | Value from list: text, number, date, datetime, boolean |
| `description` | string | Não |  |
| `value` | string | Não | string, integer or boolean (see method description for setBotField) |

#### `manychat_bot_field_list`

Lista os campos da conta (bot fields), que guardam um valor único para a conta inteira, com o valor atual. _(POST /api/manychat/bot/field/list)_

#### `manychat_bot_field_set`

Grava o valor de um campo da conta pelo ID. _(POST /api/manychat/bot/field/set)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `field_id` | integer | Sim |  |
| `field_value` | string | Sim | string, integer or boolean (see method description) |

#### `manychat_bot_field_set_by_name`

Grava o valor de um campo da conta pelo nome. _(POST /api/manychat/bot/field/set/by/name)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `field_name` | string | Sim |  |
| `field_value` | string | Sim | string, integer or boolean (see method description) |

#### `manychat_bot_field_set_many`

Grava até 20 campos da conta de uma vez. _(POST /api/manychat/bot/field/set/many)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `fields` | object[] | Sim | Até 20 campos. Em cada item, use field_id OU field_name (não os dois) e field_value. |

#### `manychat_custom_field_create`

Cria um campo personalizado de contato. _(POST /api/manychat/custom/field/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `caption` | string | Sim |  |
| `type` | string | Sim | Value from list: text, number, date, datetime, boolean |
| `description` | string | Não |  |

#### `manychat_custom_field_list`

Lista os campos personalizados de contato (ID, nome, tipo e descrição). _(POST /api/manychat/custom/field/list)_

#### `manychat_flow_list`

Lista as automações (flows) da conta com nome, ID (flow_ns) e pasta, mais as pastas. _(POST /api/manychat/flow/list)_

#### `manychat_growth_tool_list`

Lista as growth tools da conta (links, QR codes, widgets e gatilhos de entrada) com ID, nome e tipo. _(POST /api/manychat/growth/tool/list)_

#### `manychat_otn_topic_list`

Lista os tópicos de notificação única (OTN) do Messenger cadastrados na conta. _(POST /api/manychat/otn/topic/list)_

#### `manychat_page_info_get`

Mostra a conta do ManyChat ligada a esta chave: nome, ID, plano (Pro ou não), fuso e canais. _(POST /api/manychat/page/info/get)_

#### `manychat_send_content`

ENVIA MENSAGEM REAL ao contato no canal dele (Instagram, Messenger, WhatsApp etc.). _(POST /api/manychat/send/content)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `data` | object | Sim | Conteúdo no formato Dynamic Block v2 (https://manychat.github.io/dynamic_block_docs/), ex.: {"version":"v2","content":{"messages":[{"type":"text","text":"Oi!"}]}}. |
| `message_tag` | string | Não |  |
| `otn_topic_name` | string | Não |  |

#### `manychat_send_flow`

ENVIA MENSAGEM REAL ao contato no canal dele (Instagram, Messenger, WhatsApp etc.). _(POST /api/manychat/send/flow)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `flow_ns` | string | Sim |  |

#### `manychat_subscriber_create`

Cria um contato. Precisa de telefone, WhatsApp ou e-mail; com e-mail, informe has_opt_in_email; com telefone, has_opt_in_sms (e consent_phrase se for true). _(POST /api/manychat/subscriber/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `first_name` | string | Não | First Name |
| `last_name` | string | Não | Last Name |
| `phone` | string | Não | Phone Number is required if Email and Whatsapp Phone properties are empty |
| `whatsapp_phone` | string | Não | Whatsapp Phone Number is required if Email and Phone Number properties are empty |
| `email` | string | Não | Email is required if Phone Number and Whatsapp Phone properties are empty |
| `gender` | string | Não | Gender |
| `has_opt_in_sms` | boolean | Não | Has opt-in SMS is required if property Phone Number is not empty |
| `has_opt_in_email` | boolean | Não | Has opt-in Email is required if property Email is not empty |
| `consent_phrase` | string | Não | Consent phrase is required if property `has_opt_in_sms` equal true |

#### `manychat_subscriber_field_set`

Grava o valor de um campo personalizado (pelo ID) em um contato. _(POST /api/manychat/subscriber/field/set)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `field_id` | integer | Sim |  |
| `field_value` | string | Sim | string, integer or boolean (see method description) |

#### `manychat_subscriber_field_set_by_name`

Grava o valor de um campo personalizado (pelo nome) em um contato. _(POST /api/manychat/subscriber/field/set/by/name)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `field_name` | string | Sim | not case sensitive |
| `field_value` | string | Sim | string, integer or boolean (see method description) |

#### `manychat_subscriber_field_set_many`

Grava até 20 campos personalizados em um contato de uma vez. _(POST /api/manychat/subscriber/field/set/many)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `fields` | object[] | Sim | Até 20 campos. Em cada item, use field_id OU field_name (não os dois) e field_value. |

#### `manychat_subscriber_find_by_custom_field`

Busca contatos pelo valor de um campo personalizado de texto ou número. _(POST /api/manychat/subscriber/find/by/custom/field)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `field_id` | integer | Sim |  |
| `field_value` | string | Sim |  |

#### `manychat_subscriber_find_by_email_or_phone`

Busca um contato pelo e-mail OU pelo telefone (formato +5511999999999). _(POST /api/manychat/subscriber/find/by/email/or/phone)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `email` | string | Não | E-Mail (example: test@manychat.com) |
| `phone` | string | Não | Phone number (example: +15400000000) |

#### `manychat_subscriber_find_by_name`

Busca contatos pelo nome completo. _(POST /api/manychat/subscriber/find/by/name)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `name` | string | Sim |  |

#### `manychat_subscriber_get`

Mostra um contato pelo ID: nome, e-mail, telefone, @ do Instagram, data de inscrição (subscribed), última interação, tags e campos personalizados. _(POST /api/manychat/subscriber/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim | Get subscriber info. |

#### `manychat_subscriber_tag_add`

Põe uma tag (pelo ID) em um contato. _(POST /api/manychat/subscriber/tag/add)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `tag_id` | integer | Sim |  |

#### `manychat_subscriber_tag_add_by_name`

Põe uma tag (pelo nome) em um contato. _(POST /api/manychat/subscriber/tag/add/by/name)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `tag_name` | string | Sim |  |

#### `manychat_subscriber_tag_remove`

Tira uma tag (pelo ID) de um contato. _(POST /api/manychat/subscriber/tag/remove)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `tag_id` | integer | Sim |  |

#### `manychat_subscriber_tag_remove_by_name`

Tira uma tag (pelo nome) de um contato. _(POST /api/manychat/subscriber/tag/remove/by/name)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `tag_name` | string | Sim |  |

#### `manychat_subscriber_update`

Atualiza nome, telefone, e-mail, gênero e consentimentos de um contato. _(POST /api/manychat/subscriber/update)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `first_name` | string | Não | First Name |
| `last_name` | string | Não | Last Name |
| `phone` | string | Não | Phone Number |
| `email` | string | Não | Email |
| `gender` | string | Não | Gender |
| `has_opt_in_sms` | boolean | Não | Has opt-in SMS is required if property Phone Number is not empty |
| `has_opt_in_email` | boolean | Não | Has opt-in Email is required if property Email is not empty |
| `consent_phrase` | string | Não | Consent phrase is required if property Has Opt In SMS equal true |

#### `manychat_subscriber_verify_signed_request`

Marca o contato como verificado a partir de um signed_request recebido do ManyChat. _(POST /api/manychat/subscriber/verify/signed/request)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subscriber_id` | integer | Sim |  |
| `signed_request` | string | Sim |  |

#### `manychat_tag_create`

Cria uma tag na conta. _(POST /api/manychat/tag/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `name` | string | Sim |  |

#### `manychat_tag_delete`

APAGA a tag da conta e a tira de TODOS os contatos que a têm. _(POST /api/manychat/tag/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `tag_id` | integer | Sim |  |

#### `manychat_tag_delete_by_name`

APAGA a tag da conta pelo nome e a tira de TODOS os contatos que a têm. _(POST /api/manychat/tag/delete/by/name)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `tag_name` | string | Sim |  |

#### `manychat_tag_list`

Lista as tags da conta com ID e nome. _(POST /api/manychat/tag/list)_

#### `manychat_template_single_use_link_create`

Gera um link de instalação de uso único para um template seu do ManyChat. _(POST /api/manychat/template/single/use/link/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `template_id` | integer | Sim |  |

#### `manychat_widget_list_legacy`

Versão antiga da lista de growth tools, mantida pelo ManyChat por compatibilidade. _(POST /api/manychat/widget/list/legacy)_

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_manychat` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
