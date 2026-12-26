<div align="center">
  <a href="https://otterkeys.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.png">
      <img src="assets/logo-light.png" width="104" height="104" alt="Otterkeys logo">
    </picture>
  </a>
  <h1>Otterkeys</h1>
  <p><strong>Find a home that fits.</strong></p>
  <p>UK property research, inside the AI assistant you already use.</p>
  <p>
    <a href="https://otterkeys.com"><strong>Visit Otterkeys</strong></a> ·
    <a href="https://otterkeys.com/docs/mcp">Documentation</a> ·
    <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=com.otterkeys%2Fproperty-research&amp;version=latest">MCP Registry</a> ·
    <a href="https://otterkeys.com/support">Support</a>
  </p>
  <p>Remote MCP · OAuth · Free account available</p>
</div>

---

## Research with your AI

Otterkeys connects your AI assistant to UK property data and public-record evidence. Ask questions in natural language and organise the homes you are considering in a shared shortlist.

| Explore | What you can do |
| --- | --- |
| **Homes and prices** | Investigate historic sales and compare property prices. |
| **Property checks** | Research a specific address using available public sources and the details you provide. |
| **Local areas** | Compare neighbourhoods, transport connections and local amenities. |
| **Your shortlist** | Save properties, retrieve your shortlist and compare potential homes. |
| **Purchase budget** | Explore buying costs and affordability scenarios. |

## Get connected

1. [Create a free Otterkeys account](https://otterkeys.com).
2. Add the remote MCP server in your AI client's connector settings.
3. Sign in to Otterkeys when your client prompts you to authorize the connection.

**MCP server URL**

```text
https://otterkeys.com/mcp
```

| Server details | |
| --- | --- |
| MCP Registry name | `com.otterkeys/property-research` |
| Transport | Streamable HTTP |
| Authentication | OAuth |
| Registry entry | [View official listing ↗](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.otterkeys%2Fproperty-research&version=latest) |

### Client setup

#### ChatGPT

For manual custom MCP setup in ChatGPT, use the real-data endpoint below and choose OAuth. The public directory listing is still undergoing preparation for review.

```text
https://otterkeys.com/mcp/chatgpt
```


<details>
<summary><strong>Gemini CLI</strong></summary>

Install the extension from this repository:

```sh
gemini extensions install https://github.com/xyzArchie/otterkeys-connectors
```

If authentication is requested, run this inside Gemini CLI:

```text
/mcp auth otterkeys
```

</details>

<details>
<summary><strong>Grok Build</strong></summary>

This repository includes a Grok plugin manifest and remote MCP configuration. The marketplace submission is awaiting review. You can also connect the server manually in [Grok connector settings](https://grok.com/connectors).

</details>

<details>
<summary><strong>Other MCP-compatible assistants</strong></summary>

Use the server URL above with a client that supports remote Streamable HTTP MCP and OAuth. See the [MCP connection guide](https://otterkeys.com/docs/mcp) for setup details.

</details>

## Try asking

> Find recent sold prices around this postcode and explain how they compare with the asking price.

> Compare local transport connections and amenities near these two properties.

> Save these homes to my shortlist and help me compare their trade-offs.

## Data, privacy and support

Otterkeys uses public sources and buyer-provided details. Coverage varies by source. Live property listing feeds, offers and purchases are outside the service's current capabilities.

- [Sources and coverage](https://otterkeys.com/sources)
- [Privacy policy](https://otterkeys.com/privacy) and [Terms](https://otterkeys.com/terms)
- [Plans and pricing](https://otterkeys.com/pricing)
- [Help and contact](https://otterkeys.com/support) · [support@otterkeys.com](mailto:support@otterkeys.com)

## About this repository

This is the official connector configuration repository for the independently operated, hosted Otterkeys service. It contains connection manifests and brand assets. The connectors require no local execution or embedded credentials.

| File | Purpose |
| --- | --- |
| [`server.json`](server.json) | Official MCP Registry manifest |
| [`gemini-extension.json`](gemini-extension.json) | Gemini CLI extension |
| [`.grok-plugin/plugin.json`](.grok-plugin/plugin.json) | Grok plugin manifest |
| [`.mcp.json`](.mcp.json) | Remote MCP configuration |

Connector configurations are distributed under the [connector configuration license](LICENSE).

---

<div align="center">
  <strong>Otterkeys</strong><br>
  <a href="https://otterkeys.com">otterkeys.com</a> · <a href="mailto:hello@otterkeys.com">General enquiries</a> · <a href="mailto:api@otterkeys.com">Developer enquiries</a>
</div>
