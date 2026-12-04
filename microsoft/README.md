# airlinemapper in Microsoft Copilot

How people who only have Microsoft's AI tools use airlinemapper, and what is in this folder.

airlinemapper is a remote MCP server at `https://www.airlinemapper.com/api/mcp`. Microsoft's agent products all reach MCP servers the same way underneath (Power Platform connectors with OAuth), so one server works in all of them.

## For customers today: add it yourself in Copilot Studio

Anyone who can build an agent in Copilot Studio can add airlinemapper now, without waiting for a Microsoft listing:

1. Open your agent in [Copilot Studio](https://copilotstudio.microsoft.com), go to **Tools**, select **Add a tool**, then **New tool**, then **Model Context Protocol**.
2. Server name `airlinemapper`, description `Draws airline route maps from IATA route lists and exports them`, server URL `https://www.airlinemapper.com/api/mcp`.
3. Authentication: **OAuth 2.0**, type **Dynamic discovery**. Select **Create**.
4. **Add tool**, **Create a new connection**, sign in with your airlinemapper account and allow access, then **Add to agent**.
5. Publish the agent to Microsoft Teams and Microsoft 365 Copilot from the agent's **Channels** page if people should use it there.

Copilot Studio needs generative orchestration turned on (the default for new agents). Your organization's data policies govern MCP tools like any connector, so an admin may need to allow it.

Microsoft 365 Copilot agents built with the Microsoft 365 Agents Toolkit can use the same URL: **Add an Action**, **Start with an MCP Server**, authentication **OAuth (with dynamic registration)**.

## Getting listed in the Microsoft 365 Copilot store

[`m365-store/`](m365-store) is the app package for the Microsoft 365 and Copilot store. This is the listing that people in Microsoft 365 Copilot and Teams see, which matters for organizations that only allow store apps. It signs in through an OAuth client registered in the Teams Developer Portal. Its README covers the steps before upload and the review.

## Getting listed: Microsoft MCP server certification

Certified MCP servers appear in Copilot Studio's tool catalog and Microsoft Foundry for every organization, with publisher attribution, so customers pick airlinemapper from a list instead of typing a URL.

[`mcp-certification/`](mcp-certification) is the submission package for Microsoft's current process ([docs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-certification)):

| File | What |
| --- | --- |
| `manifest.json` | Microsoft 365 app manifest 1.30 with an `agentConnectors` remote MCP server. Its Key Vault URI is a placeholder. |
| `mcptools.json` | The server's `tools/list`, generated from the live tool definitions. Regenerate it when tools change. |
| `intro.md` | Description, tools, sign-in, known issues. |
| `Color.png`, `Outline.png` | 192×192 color icon and 32×32 white outline icon. |

The certification service signs in with a fixed client ID and secret from an Azure Key Vault and does not send PKCE, so it needs a dedicated client (see the steps below).

[`copilot-studio-connector/`](copilot-studio-connector) is the same server as a Power Platform custom connector (OpenAPI with `x-ms-agentic-protocol: mcp-streamable-1.0`). It serves the legacy connector-based certification, open until the end of 2026, and organizations that prefer to import a connector into their own environment.

## Publisher steps (airlinemapper team)

1. Ship the server change that accepts Microsoft's sign-in (Copilot Studio and Microsoft 365 Copilot callbacks, client secrets) and turn on the public connector launch, which opens dynamic registration.
2. Partner Center: a seller account with completed business verification, enrolled in the Microsoft 365 and Copilot program.
3. Make the certification client on production: `manage.py agent_oauth_client create --name "airlinemapper (Microsoft certified)" --without-pkce --redirect-uri https://global.consent.azure-apim.net/redirect`. Keep the printed secret.
4. Azure: create a Key Vault with secrets `ClientId`, `ClientSecret`, `AuthorizationUrl` (`https://www.airlinemapper.com/oauth/authorize`), `TokenUrl` and `RefreshUrl` (`https://www.airlinemapper.com/api/oauth/token`), and `Scopes` (`maps templates exports`). Give service principal `8e91e74f-afe9-41cd-8c3f-17a9562a74ea` the Key Vault Secrets User role. Put the vault URI in `manifest.json`.
5. Zip the `mcp-certification` folder's contents and send the [MCP server certification intake form](https://forms.cloud.microsoft/pages/responsepage.aspx?id=v4j5cvGGr0GRqy180BHbR9r8NB1yEjBHvyRFUGv3hYVUQUc3WkpTSDNYSzFTRTNXRThBMUtFWkwyMi4u&route=shorturl). Microsoft replies with next steps; capacity is limited during the preview.
6. When Microsoft reports the callback its service uses, add it: `manage.py agent_oauth_client add-redirect --client-id <id> --redirect-uri <callback>`.
