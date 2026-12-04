# Publishing airlinemapper to directories

Where airlinemapper is listed, and how to release a new version to each. Steps marked
**account** need the airlinemapper owner's own login; nothing here can be done from CI.

| Directory | What is listed | Source of truth |
| --- | --- | --- |
| Official MCP Registry (`registry.modelcontextprotocol.io`) | The remote server `com.airlinemapper/mcp` | `server.json` in this repository |
| Anthropic directory: MCP connector | The remote server, as a connector in Claude | The developer portal at claude.ai/directory/manage |
| Anthropic directory: plugin bundle | `plugins/airlinemapper` (connector + skill) | This repository's `main` branch |
| OpenAI plugin directory (Codex / ChatGPT) | `plugins/airlinemapper` | OpenAI's submission portal |

The MCP Registry feeds other catalogs (for example PulseMCP and GitHub's MCP registry), so a
registry entry is what makes the server discoverable outside Claude and ChatGPT.

## Official MCP Registry

The server name `com.airlinemapper/mcp` is in the `com.airlinemapper` namespace, which the
registry only accepts from whoever proves control of `airlinemapper.com` (DNS or HTTP proof).

First time (**account**: DNS for airlinemapper.com):

```bash
# 1. Install the publisher CLI: https://github.com/modelcontextprotocol/registry/releases
#    (macOS: brew install mcp-publisher)

# 2. Make a signing key. Keep key.pem private, out of every repository.
openssl genpkey -algorithm Ed25519 -out key.pem   # macOS: use OpenSSL 3 (brew install openssl@3)
PUBLIC_KEY="$(openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"
echo "airlinemapper.com. IN TXT \"v=MCPv1; k=ed25519; p=${PUBLIC_KEY}\""

# 3. Add that TXT record on the apex (airlinemapper.com, not a subdomain), wait for it to
#    propagate, then log in and publish from this repository's root:
MCP_PRIVATE_KEY="$(openssl pkey -in key.pem -noout -text | sed -n '/priv:/,/pub:/p' | sed '1d;$d' | tr -d ' :\n')" \
  mcp-publisher login dns --domain airlinemapper.com
mcp-publisher publish
```

Check it: `curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=com.airlinemapper"`.

New version: raise `version` in `server.json` (keep it equal to `SERVER_INFO["version"]` in the
backend's `api/mcp/protocol.py`), log in again and run `mcp-publisher publish`. A registry
version cannot be edited or reused once published.

## Anthropic directory

Docs: https://claude.com/docs/directory/publish. Any paid Claude plan can submit.

Make two submissions from the same organization, then pair them in the portal:

1. **MCP connector**: the server URL `https://www.airlinemapper.com/api/mcp`. The portal reads
   the tools and their annotations from the server. airlinemapper returns an interactive map
   card, so it counts as an MCP App and needs 3 to 5 PNG screenshots, at least 1000px wide,
   cropped to the card without the prompt, each with the prompt that produced it.
2. **Plugin bundle**: this repository, plugin folder `plugins/airlinemapper`, branch `main`.
   Select **Validate** first and fix anything marked Blocking. Later commits to `main` are
   picked up and scanned automatically; raise `version` in `plugin.json` with each release.

## OpenAI plugin directory (ChatGPT and Codex)

Docs: https://developers.openai.com/plugins/deploy/submission. One listing serves ChatGPT and
Codex. Submit at https://platform.openai.com/plugins (**account**: an organization with
completed individual or business verification, in a project without EU data residency).

1. **Create plugin → With MCP**, server URL `https://www.airlinemapper.com/api/mcp`.
2. Verify the domain: the portal gives a token to serve as plain text at
   `https://www.airlinemapper.com/.well-known/openai-apps-challenge`.
3. Listing: the values in `plugins/airlinemapper/.codex-plugin/plugin.json` (`interface`).
4. Review details: exactly 5 positive and 3 negative test prompts, a demo video link, and a
   reviewer login that works without MFA or emailed codes (entered in the portal, never in a file).
5. After approval, select **Publish plugin**. Tool changes on the server are picked up by
   OpenAI's daily rescan; listing or skill changes need a new review.

## Plugin manifests

`plugins/airlinemapper/.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` share
`name`, `version` and `description`. Change them together.

Keep images and fonts out of `plugins/airlinemapper`. The Anthropic directory's automated policy
check refuses a plugin with images it can't check, and neither client needs one: the listing icon
comes from the connector listing in the Anthropic portal and is uploaded in OpenAI's portal.
