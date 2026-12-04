# Microsoft 365 Copilot store package

The app package for the Microsoft 365 and Copilot store (Partner Center offer type "Microsoft 365 and Copilot App or Agent"). Once it's listed, people find airlinemapper under **Get agents** / **Apps** in Microsoft 365 Copilot and Teams. If their organization allows store apps, they don't need IT to add a custom server.

| File | What |
| --- | --- |
| `manifest.json` | Microsoft 365 app manifest 1.30. It declares one `agentConnectors` entry for the remote MCP server at `https://www.airlinemapper.com/api/mcp`. |
| `mcptools.json` | The server's `tools/list`, the same file as in `../mcp-certification`. Copilot Cowork still requires it. |
| `Color.png`, `Outline.png` | 192×192 color icon and 32×32 white outline icon. |

It differs from `../mcp-certification` in its app ID and in how it signs in. Here it uses `OAuthPluginVault`: an OAuth client registered in the Teams Developer Portal. The Developer Portal doesn't support dynamic client registration yet, so this static registration is the documented route for a store app ([OAuth for plugins](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication-oauth)).

`store-icon-300.png` is the 300×300 marketplace icon for the Partner Center listing. It isn't part of the zip.

## Before upload

1. Make the production client: `manage.py agent_oauth_client create --name "Microsoft 365 Copilot" --redirect-uri https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect`. Keep the printed client ID and secret. Add `--without-pkce` only if the Developer Portal registration can't send PKCE.
2. In the [Teams Developer Portal](https://dev.teams.microsoft.com), go to **Tools** and then **OAuth client registration**, and register a new client:
   - Client ID and secret from step 1.
   - Authorization endpoint `https://www.airlinemapper.com/oauth/authorize`.
   - Token and refresh endpoints `https://www.airlinemapper.com/api/oauth/token`.
   - Scope `maps templates exports`.
   - Set **Any Microsoft 365 organization** and **Any Teams app**. A registration restricted to one app ID returns 404 on every tool call.
3. Replace `REPLACE-WITH-OAUTH-REGISTRATION-ID` in `manifest.json` with the registration ID the portal shows.
4. Validate the package in the Developer Portal (**Apps**, **Import app**, **Validate**). Then test it in the publisher's tenant with **Upload a custom app**.
5. Zip `manifest.json`, `mcptools.json`, `Color.png` and `Outline.png` at the root of the archive, with no folder inside, and upload the zip to the Partner Center offer.

## Store review notes

Reviewers need a working account. Give them a test airlinemapper login in the offer's certification notes. Sign-in goes through the airlinemapper consent page, which names the Microsoft client ("Microsoft 365 Copilot" or "Microsoft Copilot Studio").

Microsoft's docs say store review usually takes 4 to 6 weeks, often over more than one round. The offer can only be published once the Partner Center account has completed business verification.
