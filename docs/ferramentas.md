# Ferramentas

MCP for ManyChat expõe 34 ferramentas.

### 1. `manychat_page_info_get`
**Input**: `account` (opcional)

Mostra a conta do ManyChat ligada a esta chave: nome, ID, plano (Pro ou não), fuso e canais.

### 2. `manychat_tag_create`
**Input**: `name`, `account` (opcional)

Cria uma tag na conta.

### 3. `manychat_tag_list`
**Input**: `account` (opcional)

Lista as tags da conta com ID e nome.

### 4. `manychat_tag_delete`
**Input**: `tag_id`, `account` (opcional), `tag_ids` (opcional)

APAGA a tag da conta e a tira de TODOS os contatos que a têm.

### 5. `manychat_tag_delete_by_name`
**Input**: `tag_name`, `account` (opcional)

APAGA a tag da conta pelo nome e a tira de TODOS os contatos que a têm.

### 6. `manychat_widget_list_legacy`
**Input**: `account` (opcional)

Versão antiga da lista de growth tools, mantida pelo ManyChat por compatibilidade.

### 7. `manychat_custom_field_create`
**Input**: `caption`, `type`, `description` (opcional), `account` (opcional)

Cria um campo personalizado de contato.

### 8. `manychat_growth_tool_list`
**Input**: `account` (opcional)

Lista as growth tools da conta (links, QR codes, widgets e gatilhos de entrada) com ID, nome e tipo.

### 9. `manychat_flow_list`
**Input**: `account` (opcional)

Lista as automações (flows) da conta com nome, ID (flow_ns) e pasta, mais as pastas.

### 10. `manychat_custom_field_list`
**Input**: `account` (opcional)

Lista os campos personalizados de contato (ID, nome, tipo e descrição).

### 11. `manychat_otn_topic_list`
**Input**: `account` (opcional)

Lista os tópicos de notificação única (OTN) do Messenger cadastrados na conta.

### 12. `manychat_bot_field_list`
**Input**: `account` (opcional)

Lista os campos da conta (bot fields), que guardam um valor único para a conta inteira, com o valor atual.

### 13. `manychat_bot_field_create`
**Input**: `name`, `type`, `description` (opcional), `value` (opcional), `account` (opcional)

Cria um campo da conta (bot field), com valor inicial opcional.

### 14. `manychat_bot_field_set`
**Input**: `field_id`, `field_value`, `account` (opcional), `field_ids` (opcional)

Grava o valor de um campo da conta pelo ID.

### 15. `manychat_bot_field_set_by_name`
**Input**: `field_name`, `field_value`, `account` (opcional)

Grava o valor de um campo da conta pelo nome.

### 16. `manychat_bot_field_set_many`
**Input**: `fields`, `account` (opcional)

Grava até 20 campos da conta de uma vez.

### 17. `manychat_send_content`
**Input**: `subscriber_id`, `data`, `message_tag` (opcional), `otn_topic_name` (opcional), `account` (opcional), `subscriber_ids` (opcional)

ENVIA MENSAGEM REAL ao contato no canal dele (Instagram, Messenger, WhatsApp etc.).

### 18. `manychat_send_flow`
**Input**: `subscriber_id`, `flow_ns`, `account` (opcional), `subscriber_ids` (opcional)

ENVIA MENSAGEM REAL ao contato no canal dele (Instagram, Messenger, WhatsApp etc.).

### 19. `manychat_subscriber_get`
**Input**: `subscriber_id`, `account` (opcional), `subscriber_ids` (opcional)

Mostra um contato pelo ID: nome, e-mail, telefone, @ do Instagram, data de inscrição (subscribed), última interação, tags e campos personalizados.

### 20. `manychat_subscriber_find_by_name`
**Input**: `name`, `account` (opcional)

Busca contatos pelo nome completo.

### 21. `manychat_subscriber_find_by_custom_field`
**Input**: `field_id`, `field_value`, `account` (opcional), `field_ids` (opcional)

Busca contatos pelo valor de um campo personalizado de texto ou número.

### 22. `manychat_subscriber_find_by_email_or_phone`
**Input**: `email` (opcional), `phone` (opcional), `account` (opcional)

Busca um contato pelo e-mail OU pelo telefone (formato +5511999999999).

### 23. `manychat_subscriber_tag_add`
**Input**: `subscriber_id`, `tag_id`, `account` (opcional), `subscriber_ids` (opcional), `tag_ids` (opcional)

Põe uma tag (pelo ID) em um contato.

### 24. `manychat_subscriber_tag_add_by_name`
**Input**: `subscriber_id`, `tag_name`, `account` (opcional), `subscriber_ids` (opcional)

Põe uma tag (pelo nome) em um contato.

### 25. `manychat_subscriber_tag_remove`
**Input**: `subscriber_id`, `tag_id`, `account` (opcional), `subscriber_ids` (opcional), `tag_ids` (opcional)

Tira uma tag (pelo ID) de um contato.

### 26. `manychat_subscriber_tag_remove_by_name`
**Input**: `subscriber_id`, `tag_name`, `account` (opcional), `subscriber_ids` (opcional)

Tira uma tag (pelo nome) de um contato.

### 27. `manychat_subscriber_field_set`
**Input**: `subscriber_id`, `field_id`, `field_value`, `account` (opcional), `subscriber_ids` (opcional), `field_ids` (opcional)

Grava o valor de um campo personalizado (pelo ID) em um contato.

### 28. `manychat_subscriber_field_set_many`
**Input**: `subscriber_id`, `fields`, `account` (opcional), `subscriber_ids` (opcional)

Grava até 20 campos personalizados em um contato de uma vez.

### 29. `manychat_subscriber_field_set_by_name`
**Input**: `subscriber_id`, `field_name`, `field_value`, `account` (opcional), `subscriber_ids` (opcional)

Grava o valor de um campo personalizado (pelo nome) em um contato.

### 30. `manychat_subscriber_verify_signed_request`
**Input**: `subscriber_id`, `signed_request`, `account` (opcional), `subscriber_ids` (opcional)

Marca o contato como verificado a partir de um signed_request recebido do ManyChat.

### 31. `manychat_subscriber_create`
**Input**: `first_name` (opcional), `last_name` (opcional), `phone` (opcional), `whatsapp_phone` (opcional), `email` (opcional), `gender` (opcional), `has_opt_in_sms` (opcional), `has_opt_in_email` (opcional), `consent_phrase` (opcional), `account` (opcional)

Cria um contato. Precisa de telefone, WhatsApp ou e-mail; com e-mail, informe has_opt_in_email; com telefone, has_opt_in_sms (e consent_phrase se for true).

### 32. `manychat_subscriber_update`
**Input**: `subscriber_id`, `first_name` (opcional), `last_name` (opcional), `phone` (opcional), `email` (opcional), `gender` (opcional), `has_opt_in_sms` (opcional), `has_opt_in_email` (opcional), `consent_phrase` (opcional), `account` (opcional), `subscriber_ids` (opcional)

Atualiza nome, telefone, e-mail, gênero e consentimentos de um contato.

### 33. `manychat_template_single_use_link_create`
**Input**: `template_id`, `account` (opcional), `template_ids` (opcional)

Gera um link de instalação de uso único para um template seu do ManyChat.

### 34. `manychat_list_accounts`
**Input**: nenhum input

Lista as contas conectadas neste MCP (id, email, label).

## Prompts de exemplo

```
Acha o contato Maria Souza no ManyChat e põe a tag lead-quente
Quais tags e campos personalizados eu tenho no ManyChat? Aponte os que parecem repetidos
Manda o fluxo de boas-vindas para o contato com e-mail joao@exemplo.com. Me pergunte antes de enviar
Lista as minhas growth tools e as automações do ManyChat
```
