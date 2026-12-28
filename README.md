# Postcard Please: an MCP server that mails real postcards

![Three printed postcards: a giraffe toasting with a hedgehog, a pair of cherries and a sloth with a cup of coffee](images/cover.jpg)

Ask your AI assistant for a postcard. It designs the card with you, you pay, and we print it and mail it. Worldwide, €3.95 in total, printing and postage included.

```
https://postcardplease.com/mcp
```

It is a remote server (streamable HTTP). No login, no API key, nothing to install.

**[Add to Claude in one click](https://claude.ai/directory/postcard-please)** · [Website](https://postcardplease.com) · [Make a card without an assistant](https://postcardplease.com/#chat) · [Help](https://postcardplease.com/en/help)

## Try it

Connect the server and send something like this:

> Make a real postcard for my grandmother. She turns 90 and loves her cat. Show me the design before anything is ordered.

> A dark blue card for Sam, who passed all exams. With a giraffe and a tiny friend.

> Make a postcard from this photo, with "Wish you were here" on it.

<img src="images/from-chat-to-card.jpg" width="560" alt="A chat message asking for a dark blue card with a giraffe, and the postcard that came out of it">

## How it works

1. **You ask.** One sentence about the person is enough to start.
2. **Your assistant designs.** You see the card the way it will be printed. Change it as often as you like, for free.
3. **You add the message and the address.** No postcode? In most countries we look it up.
4. **You pay on our page.** You see the card once more, accept the terms and pay.
5. **We print and mail it.** Your assistant can tell you the status and the expected day.

**Your assistant can't spend money.** It makes a draft and gives you a payment link. Nothing is printed until you pay. Changed your mind? Up to one hour after payment you can cancel for a full refund.

## Connect

### Claude

[Add Postcard Please](https://claude.ai/directory/postcard-please) from the directory.

### Claude Code

```bash
claude mcp add --transport http postcard-please https://postcardplease.com/mcp
```

### Cursor

In `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "postcard-please": {
      "url": "https://postcardplease.com/mcp"
    }
  }
}
```

### VS Code

In `.vscode/mcp.json`:

```json
{
  "servers": {
    "postcard-please": {
      "type": "http",
      "url": "https://postcardplease.com/mcp"
    }
  }
}
```

### Other assistants

Add a custom connector or custom MCP server with the address above, and choose no authentication.

| Assistant | Where to add it |
|---|---|
| ChatGPT | On the web: Plugins › + › Add custom MCP server. Not every plan has this. |
| Grok | [grok.com/connectors](https://grok.com/connectors) › New Connector › Custom |
| Mistral | Connectors › Add Connector › Custom MCP Connector |
| Muse | Ask: "Create a custom connector for the MCP server https://postcardplease.com/mcp, no login needed" |
| Perplexity | Plugins › Add custom › Add MCP connector › Remote. Not every plan has this. |
| Gemini | Settings › Connected Apps › Custom apps. US only, in English. |

These menus change now and then. [Our website](https://postcardplease.com/postcard-mcp-server) has the current steps.

## Tools

| Tool | What it does |
|---|---|
| `create_postcard` | Makes a draft and shows a preview |
| `edit_postcard_design` | Changes something on the front and keeps the rest |
| `paint_picture` | Paints any picture on the front, from a short script the assistant writes |
| `add_picture` | Adds a photo, logo or illustration, up to 8 per card |
| `arrange_photos` | Puts the photos in a layout |
| `show_choices` | Shows other colors or lettering as small cards |
| `restyle_postcard` | Applies a color set or lettering to the whole front |
| `set_postcard_details` | Saves the names, the message and the address |
| `get_postcard` | Returns the preview, the details and the status |
| `cancel_postcard` | Cancels a paid card within one hour, with a full refund |
| `search_drawings` | Finds drawings and example cards |
| `get_design_guide` | Explains the canvas, the layers and what prints well |
| `get_service_info` | Returns countries, delivery times, prices and terms |

In clients that support MCP Apps, the card appears in the chat and you can turn it around.

![Nine postcard designs in several languages](images/designs.jpg)

## Test it without paying

Drafts are free and are deleted after 7 days. This lists the tools:

```bash
curl -s https://postcardplease.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

And this makes a draft. `view_url` in the answer opens the card in your browser:

```bash
curl -s https://postcardplease.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"create_postcard","arguments":{"text":"You did it, Sam!","drawing":{"who":"cat","in":"car","eyes":"sunglasses"},"palette":"Sand"}}}'
```

## Good to know

- **The card:** A6 landscape (148 × 105 mm), printed on both sides, sent without an envelope.
- **The message:** up to 600 characters, in handwriting or another font.
- **Countries:** almost everywhere. `get_service_info` lists the few places where the mail does not run right now.
- **Delivery:** about 3 working days in the Netherlands, 5 to 11 in most of the EU, and 6 to 19 in most other countries. This is an estimate, not a guarantee.
- **One card per order.** For several people, each card has its own payment. That way a person looks at every card before it is printed.
- **Privacy:** names, message and address are used to make, deliver and support the card. We don't sell them, use them for advertising or train AI with them. [Read more](https://postcardplease.com/en/privacy).

<img src="images/front-and-back.jpg" width="560" alt="The front of a postcard with a dog reading a diary, and the back with a message and an address">

## For developers and registries

- MCP Registry: `com.postcardplease/postcard-please`
- [Server card](https://postcardplease.com/.well-known/mcp/server-card.json)
- [Full description for language models](https://postcardplease.com/llms.txt)
- [Agent skill: send a postcard](https://postcardplease.com/.well-known/agent-skills/send-a-postcard/SKILL.md)
- [Server status](https://postcardplease.com/mcp/status)

This repository holds the documentation. The server itself runs at postcardplease.com and is not open source.

## Questions

Email [help@postcardplease.com](mailto:help@postcardplease.com). Please don't put names, addresses or order details in a GitHub issue: everyone can read those.
