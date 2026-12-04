# airlinemapper

airlinemapper draws publication-quality airline route maps. This connector exposes the airlinemapper MCP server to Copilot Studio agents: they can search airports, draw and refine route maps from IATA route lists, measure routes, and export maps to PNG, JPEG, PDF, SVG or PowerPoint.

## Publisher

Leitmotif Systems LLC

## Prerequisites

An airlinemapper account (https://www.airlinemapper.com). Maps are drawn with the features of the account's plan.

## Supported Operations

### InvokeMCP

The airlinemapper MCP server (Streamable HTTP, `x-ms-agentic-protocol: mcp-streamable-1.0`). Its tools are `get_map_guide`, `search_airports`, `lookup_airports`, `measure_routes`, `list_templates`, `create_map`, `update_map`, `show_map`, `export_map` and `get_export`; Copilot Studio lists them after the connection is made.

## Obtaining Credentials

Each user signs in with their airlinemapper account (OAuth 2.0). The consent page lists what the agent can do; it cannot see billing, change the account or manage the team. Users can disconnect it in My Profile, Agent access.

## Getting Started

1. In Copilot Studio, open an agent, go to Tools, select Add a tool, and pick airlinemapper.
2. Create a connection and sign in with your airlinemapper account.
3. Ask the agent: "Draw a route map of Emirates' flights from Dubai to Europe."

## Known Issues and Limitations

- Routes use IATA airport codes; airports without one cannot be drawn.
- Exports run in the background: `export_map` returns an export ID and `get_export` returns the download link when the file is ready.
- Features a plan does not include are drawn the plan's way with a warning.

## Deployment Instructions

Import with the Power Platform CLI: `pac connector create --api-definition-file apiDefinition.swagger.json --api-properties-file apiProperties.json --icon-file icon.png`. Replace `REPLACE_WITH_CLIENT_ID` with a client ID from airlinemapper support, enter the matching client secret when prompted, then send airlinemapper support the connector's redirect URL so it can be added to that client.
