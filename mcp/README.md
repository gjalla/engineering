# gjalla MCP server manifest

This folder hosts the `server.json` manifest for the **gjalla MCP server**, published to the [official MCP Registry](https://registry.modelcontextprotocol.io/) and crawled by downstream MCP directories.

## Install

This surfaces gjalla's remote MCP server. Point your MCP client at:

```
https://gjalla.io/mcp/stream
```

**Sign in with your browser (recommended).** Add the URL with no headers, and your client opens a gjalla sign-in page. In Claude Code:

```bash
claude mcp add --transport http gjalla https://gjalla.io/mcp/stream
```

Then run `/mcp` and choose gjalla to sign in.

**Use an API key.** If your client can't open a browser, [create a key](https://gjalla.io/team?to=/account) and send it as `Authorization: Bearer <key>`. If your config reads the key from a variable, set that variable wherever the agent runs. Variables on your own computer aren't available in a cloud session.

Connection failing? See [Key not set](https://gjalla.io/docs/mcp/#key-not-set).

## Source

The MCP server is hosted in the gjalla web service (proprietary). This repo holds the public manifest, skills, and integration docs.

- Website: https://gjalla.io
- Docs: https://gjalla.io/docs
