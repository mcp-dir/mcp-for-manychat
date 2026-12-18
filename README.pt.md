# MCP for ManyChat

### O seu ManyChat, pela API oficial, dentro do Claude, ChatGPT e agentes de IA

> ⚠️ Conector independente da MCP.AI, sem afiliação, patrocínio nem endosso do ManyChat. ManyChat é marca da ManyChat, Inc., citada só para identificar a plataforma.

Conecte a sua conta do ManyChat ao Claude, ChatGPT, Cursor ou ao seu agente pela API oficial do ManyChat, com a sua chave de API (plano Pro). O agente acha e etiqueta contatos, atualiza campos, dispara um fluxo para um contato e revisa tags, campos personalizados, growth tools e automações. Várias contas por workspace, feito para agência. Envio e exclusão pedem a sua confirmação. Hospedado: uma URL, nada para instalar. Beta.

- 👤 **Contatos**: buscar por ID, nome, e-mail, telefone ou valor de campo; criar e atualizar
- 🏷️ **Tags**: listar, criar, pôr ou tirar de um contato, apagar (com confirmação)
- 🧩 **Campos**: personalizados e da conta, criar e gravar até 20 de uma vez
- ⚡ **Fluxos**: listar automações e pastas, disparar um fluxo para um contato (com confirmação)
- 📈 **Growth tools** e tópicos de notificação única
- 👥 **Várias contas** com apelido, para agências
- 🌐 **API REST espelhada** para o seu backend, além do MCP

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP for ManyChat` e **URL** `https://api.mcp.ai/p_manychat`.

### Cursor

[➕ Instalar MCP for ManyChat no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=manychat&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9tYW55Y2hhdCJ9)

### VS Code (Copilot Chat)

[➕ Instalar MCP for ManyChat no VS Code](vscode:mcp/install?name=manychat&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_manychat%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_manychat
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Acha o contato Maria Souza no ManyChat e põe a tag lead-quente
Quais tags e campos personalizados eu tenho no ManyChat? Aponte os que parecem repetidos
Manda o fluxo de boas-vindas para o contato com e-mail joao@exemplo.com. Me pergunte antes de enviar
Lista as minhas growth tools e as automações do ManyChat
```

---

## 34 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `manychat_page_info_get` | Mostra a conta do ManyChat ligada a esta chave: nome, ID, plano (Pro ou não), fuso e canais. |
| `manychat_tag_create` | Cria uma tag na conta. |
| `manychat_tag_list` | Lista as tags da conta com ID e nome. |
| `manychat_tag_delete` | APAGA a tag da conta e a tira de TODOS os contatos que a têm. |
| `manychat_tag_delete_by_name` | APAGA a tag da conta pelo nome e a tira de TODOS os contatos que a têm. |
| `manychat_widget_list_legacy` | Versão antiga da lista de growth tools, mantida pelo ManyChat por compatibilidade. |
| `manychat_custom_field_create` | Cria um campo personalizado de contato. |
| `manychat_growth_tool_list` | Lista as growth tools da conta (links, QR codes, widgets e gatilhos de entrada) com ID, nome e tipo. |
| `manychat_flow_list` | Lista as automações (flows) da conta com nome, ID (flow_ns) e pasta, mais as pastas. |
| `manychat_custom_field_list` | Lista os campos personalizados de contato (ID, nome, tipo e descrição). |
| `manychat_otn_topic_list` | Lista os tópicos de notificação única (OTN) do Messenger cadastrados na conta. |
| `manychat_bot_field_list` | Lista os campos da conta (bot fields), que guardam um valor único para a conta inteira, com o valor atual. |
| `manychat_bot_field_create` | Cria um campo da conta (bot field), com valor inicial opcional. |
| `manychat_bot_field_set` | Grava o valor de um campo da conta pelo ID. |
| `manychat_bot_field_set_by_name` | Grava o valor de um campo da conta pelo nome. |
| `manychat_bot_field_set_many` | Grava até 20 campos da conta de uma vez. |
| `manychat_send_content` | ENVIA MENSAGEM REAL ao contato no canal dele (Instagram, Messenger, WhatsApp etc.). |
| `manychat_send_flow` | ENVIA MENSAGEM REAL ao contato no canal dele (Instagram, Messenger, WhatsApp etc.). |
| `manychat_subscriber_get` | Mostra um contato pelo ID: nome, e-mail, telefone, @ do Instagram, data de inscrição (subscribed), última interação, tags e campos personalizados. |
| `manychat_subscriber_find_by_name` | Busca contatos pelo nome completo. |
| `manychat_subscriber_find_by_custom_field` | Busca contatos pelo valor de um campo personalizado de texto ou número. |
| `manychat_subscriber_find_by_email_or_phone` | Busca um contato pelo e-mail OU pelo telefone (formato +5511999999999). |
| `manychat_subscriber_tag_add` | Põe uma tag (pelo ID) em um contato. |
| `manychat_subscriber_tag_add_by_name` | Põe uma tag (pelo nome) em um contato. |
| `manychat_subscriber_tag_remove` | Tira uma tag (pelo ID) de um contato. |
| `manychat_subscriber_tag_remove_by_name` | Tira uma tag (pelo nome) de um contato. |
| `manychat_subscriber_field_set` | Grava o valor de um campo personalizado (pelo ID) em um contato. |
| `manychat_subscriber_field_set_many` | Grava até 20 campos personalizados em um contato de uma vez. |
| `manychat_subscriber_field_set_by_name` | Grava o valor de um campo personalizado (pelo nome) em um contato. |
| `manychat_subscriber_verify_signed_request` | Marca o contato como verificado a partir de um signed_request recebido do ManyChat. |
| `manychat_subscriber_create` | Cria um contato. Precisa de telefone, WhatsApp ou e-mail; com e-mail, informe has_opt_in_email; com telefone, has_opt_in_sms (e consent_phrase se for true). |
| `manychat_subscriber_update` | Atualiza nome, telefone, e-mail, gênero e consentimentos de um contato. |
| `manychat_template_single_use_link_create` | Gera um link de instalação de uso único para um template seu do ManyChat. |
| `manychat_list_accounts` | Lista as contas conectadas neste MCP (id, email, label). |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Cobrança por conexão ativa. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**É um produto do ManyChat?**
Não. É um conector independente da MCP.AI que usa a API oficial do ManyChat com a chave de API da sua conta. Sem afiliação, patrocínio nem endosso do ManyChat.

**Preciso do plano Pro?**
Sim. A API do ManyChat só existe no plano Pro.

**Ele mostra se um fluxo está pausado ou o histórico de execuções?**
Não. A API oficial do ManyChat não expõe o estado dos fluxos, as palavras-chave dos gatilhos de comentário do Instagram nem o histórico de execuções e erros, e não lista todos os contatos por tag ou período (a busca é um contato por vez).

**Quanto custa?**
Teste grátis de 10 chamadas ou 24 horas. Depois, R$ 29,90 por mês por conta do ManyChat conectada (US$ 5,90 fora do Brasil).

**O servidor é open source?**
O servidor é proprietário (hospedado). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [manychat@mcp.ai](mailto:manychat@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-manychat/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_manychat` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
