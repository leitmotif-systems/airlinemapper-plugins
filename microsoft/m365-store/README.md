# Microsoft 365 Copilot store package

The app package for the Microsoft 365 and Copilot store (Partner Center offer type "Microsoft 365 and Copilot App or Agent"). Once it's listed, people find airlinemapper under **Get agents** / **Apps** in Microsoft 365 Copilot and Teams. If their organization allows store apps, they don't need IT to add a custom server.

| File | What |
| --- | --- |
| `manifest.json` | Microsoft 365 app manifest 1.30. It declares one `agentConnectors` entry for the remote MCP server at `https://www.airlinemapper.com/api/mcp`. |
| `mcptools.json` | The server's `tools/list`, the same file as in `../mcp-certification`. Copilot Cowork still requires it. |
| `Color.png`, `Outline.png` | 192×192 color icon and 32×32 white outline icon. |

It differs from `../mcp-certification` in its app ID and in how it signs in. Here it uses `DynamicClientRegistration`, the same automatic registration Copilot Studio uses. Microsoft registers its own OAuth client at `https://www.airlinemapper.com/api/oauth/register` and gets a client secret, so there are no keys to manage. The certification package uses an Azure Key Vault instead.

## Before upload

1. Replace `REPLACE-WITH-DCR-REFERENCE-ID` with the reference ID Microsoft returns when the DCR configuration is registered for this app. Microsoft's docs point to the Microsoft 365 Agents Toolkit or Work IQ Dev Tools (`wiqd agent add action --mcp-auth-type oauth-dynamic`) for this, because the Teams Developer Portal doesn't support DCR yet ([DCR for plugins](https://learn.microsoft.com/plugins/plugin-authentication-dynamic-client-registration)).
2. Validate the package in the Teams Developer Portal (**Apps**, **Import app**, **Validate**). Then test it in the publisher's own tenant with **Upload a custom app**.
3. Zip the four files at the root of the archive, with no folder inside, and upload the zip to the Partner Center offer.

## Store review notes

Reviewers need a working account. Give them a test airlinemapper login in the offer's certification notes. Sign-in goes through the airlinemapper consent page, which names the Microsoft client ("Microsoft 365 Copilot" or "Microsoft Copilot Studio").

Microsoft's docs say store review usually takes 4 to 6 weeks, often over more than one round. The offer can only be published once the Partner Center account has completed business verification.
