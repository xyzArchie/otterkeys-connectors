# Otterkeys AI connectors

Official connection manifests for the hosted Otterkeys MCP server. Research UK properties and historic sales, compare market and local evidence, and organise a saved shortlist. The source services and account data remain hosted at Otterkeys. The connector performs no local execution and includes no credentials.

## Connect

- MCP endpoint: `https://otterkeys.com/mcp` (Streamable HTTP).
- Authentication: OAuth with your own Otterkeys account. Free signup is available. Follow your client’s authentication prompts.
- Gemini CLI: `gemini extensions install https://github.com/xyzArchie/otterkeys-connectors` then use `/mcp auth otterkeys` if prompted.
- Grok Build: this package provides an HTTP MCP server configuration. It can also be connected manually at https://grok.com/connectors. The marketplace listing requires review.

## Evidence and support

Otterkeys checks public sources and buyer-provided facts. It does not provide a live listing feed, send offers or initiate purchases. Coverage varies by source.

- [MCP documentation](https://otterkeys.com/docs/mcp)
- [Sources and coverage](https://otterkeys.com/sources)
- [Support](https://otterkeys.com/support)
- [Privacy](https://otterkeys.com/privacy) and [Terms](https://otterkeys.com/terms)

Developer contact: api@otterkeys.com.

The connector configuration files are distributed under the [connector configuration license](LICENSE). Otterkeys is an independently operated service; this repository belongs to its developer.
