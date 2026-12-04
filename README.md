# airlinemapper

Draw publication-quality airline route maps from Claude Code or Codex. Describe a network, or paste routes like `LHR-JFK`, and get a map you can refine, open in the airlinemapper editor, or export to PNG, JPEG, PDF, SVG or PowerPoint.

The plugin adds:

- **The airlinemapper connector** (`https://www.airlinemapper.com/api/mcp`): tools to search airports, draw and update maps, measure routes and export files.
- **The `airline-route-maps` skill**: tells the agent how to use those tools well.

## Install

Claude Code:

```
claude plugin marketplace add leitmotif-systems/airlinemapper-plugins
claude plugin install airlinemapper@airlinemapper
```

Codex:

```
codex plugin marketplace add leitmotif-systems/airlinemapper-plugins
codex plugin add airlinemapper@airlinemapper
```

Claude (desktop and web), ChatGPT and other MCP clients: add the server URL `https://www.airlinemapper.com/api/mcp` as a custom connector. Step-by-step setup for each client is at https://www.airlinemapper.com/agents.

The server is also published to the official MCP Registry as `com.airlinemapper/mcp` (see [`server.json`](server.json)).

Microsoft Copilot Studio and Microsoft 365 Copilot: see [microsoft/](microsoft/README.md).

## Sign in

Maps work without an account, with a watermark and shared free limits. To use your own airlinemapper plan, sign in when your agent asks, or ask it to run `connect_account`.

## Links

- Website: https://www.airlinemapper.com/agents
- Privacy: https://www.airlinemapper.com/privacy
- Terms: https://www.airlinemapper.com/terms
- Support: open an issue in this repository
- Maintainers: [publishing to directories](PUBLISHING.md)
