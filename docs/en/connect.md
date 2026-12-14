[Overview](../../README.md) · [User guide](README.md) · [简体中文](../zh/connect.md)

# Connect Claude Desktop and Codex

Try the example first. **You can organize local projects without setting up MCP.** MCP is the connection that lets a chat client use AgentFerry tools.

1. Go to **Agents → Connect assistants → Try example**. The built-in Spring Bookshop example lets you change assistants and preview a handoff without sending it.
2. Return to connections and choose **Set up** beside the assistant. Set up each client separately.
3. Select **Copy settings**. Add just the `agentferry` entry and preserve existing services. Keep the complete configuration file private.

![Separate setup and connection status for Claude Desktop and Codex](../images/en/connect.png)

| Client | Where to add the entry |
|---|---|
| Claude Desktop | Open the configuration under Settings → Developer. Add the entry inside the existing `mcpServers` object. |
| Codex | Add a local service in MCP settings. If editing the configuration directly, keep just one `[mcp_servers.agentferry]` section. |

4. Save and choose **Settings saved**. Quit and reopen the assistant, then start a new chat. In AgentFerry, visit **Settings → Check connection**.
5. Ask “Use AgentFerry to open the Spring Bookshop example.” Once it opens, try [handing off in chat](chat.md).

**No connection detected?** Ask the client to list the AgentFerry tools and check again. Status can change when the client closes. If you moved the app, copy its settings again. To disconnect, disable or remove only the `agentferry` entry in that client.

A connected assistant can request project names, chat titles, progress, rules and skills. Its provider may process tool results. Sharing a summary or changing data requires local confirmation.

---

[← Hand off work from Claude to Codex](handoff.md) · [User guide](README.md) · [Send a handoff from chat →](chat.md)
