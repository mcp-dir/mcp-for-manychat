# MCP for ManyChat (official API, beta)

### Your ManyChat, through the official API, inside Claude, ChatGPT and AI agents

> ⚠️ Independent connector by MCP.AI, not affiliated with, sponsored or endorsed by ManyChat. ManyChat is a trademark of ManyChat, Inc., named only to identify the platform.

Connect your ManyChat account to Claude, ChatGPT, Cursor or your own agent through ManyChat's official API, with your own API key (ManyChat Pro). Your agent finds and tags contacts, updates fields, triggers a flow for a contact and reviews tags, custom fields, growth tools and automations. Several accounts per workspace, built for agencies. Sending and deleting ask for your confirmation. Hosted: one URL, nothing to install. Beta.

- 👤 **Contacts**: find by ID, name, email, phone or a custom field value; create and update
- 🏷️ **Tags**: list, create, add to or remove from a contact, delete (with confirmation)
- 🧩 **Fields**: custom and bot fields, create and set up to 20 at once
- ⚡ **Flows**: list automations and folders, trigger a flow for one contact (with confirmation)
- 📈 **Growth tools** and one-time notification topics
- 👥 **Multiple accounts** with nicknames, for agencies
- 🌐 **Mirrored REST API** for your backend, on top of MCP

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for ManyChat` and **URL** `https://api.mcp.ai/p_manychat`.

### Cursor

[➕ Install MCP for ManyChat in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=manychat&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9tYW55Y2hhdCJ9)

### VS Code (Copilot Chat)

[➕ Install MCP for ManyChat in VS Code](vscode:mcp/install?name=manychat&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_manychat%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_manychat
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Find the contact Maria Souza in ManyChat and add the tag hot-lead
Which tags and custom fields do I have in ManyChat? Point out the ones that look duplicated
Send the welcome flow to the contact with email john@example.com. Ask me before sending
List my ManyChat growth tools and automations
```

---

## 34 tools available

| Tool | Description |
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

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Billed per connected account. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this a ManyChat product?**
No. It's an independent MCP.AI connector that uses ManyChat's official API with your own account's API key. No affiliation, sponsorship or endorsement by ManyChat.

**Do I need ManyChat Pro?**
Yes. ManyChat's API is only available on the Pro plan.

**Can it tell whether a flow is paused or show its run history?**
No. ManyChat's official API does not expose flow status, Instagram comment-trigger keywords or run/error history, and it does not list every contact by tag or period (search is one contact at a time).

**How much does it cost?**
Free trial of 10 calls or 24 hours. Then US$ 5.90 a month per connected ManyChat account (R$ 29,90 in Brazil).

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [manychat@mcp.ai](mailto:manychat@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-manychat/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_manychat` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
