# US Minimum Wage by Address and Date

[![US Minimum Wage by Address and Date MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/us-minimum-wage/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/us-minimum-wage)

Legal US minimum wage and tipped wage for any address, city, county or state on any date. Sourced.

**Endpoint:** `https://us-minimum-wage.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** none
**About:** https://us-minimum-wage.nerolabs.workers.dev/docs
**Privacy:** https://us-minimum-wage.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | Lists coverage (how many states, counties and cities), the date the data was last checked, and related Nero Labs Rules servers. |
| `get_minimum_wage` | Returns the legal hourly minimum wage that applies at a US location on a date: the highest of the federal, state, county and city rates, which jurisdiction sets it, the minimum cash wage for tipped workers, special industry rates (for example California fas... |
| `list_upcoming_minimum_wage_changes` | Lists every scheduled or announced minimum wage change (state, county and city) in a date window, soonest first, with the new rate and source. |

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http us-minimum-wage https://us-minimum-wage.nerolabs.workers.dev/mcp`
- **Cline:** add `"us-minimum-wage": { "type": "streamableHttp", "url": "https://us-minimum-wage.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/us-minimum-wage-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "us-minimum-wage": { "type": "http", "url": "https://us-minimum-wage.nerolabs.workers.dev/mcp" } } }
```

This repository holds the listing only (README, server.json and the Gemini CLI extension manifest). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
