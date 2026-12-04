# airlinemapper

airlinemapper draws publication-quality airline route maps. Give your agent a list of routes as IATA airport pairs (for example `LHR-JFK`), or describe a network in words, and it returns a finished map with labels, styling, a projection that fits the network, and optional legends, range circles and highlighted regions. Every map opens in the airlinemapper editor for fine-tuning, and exports to PNG, JPEG, PDF, SVG or PowerPoint.

## Publisher

Leitmotif Systems LLC

## Prerequisites

An airlinemapper account (https://www.airlinemapper.com). Maps are drawn with the features of the account's plan: Pro and Enterprise plans add curved and straight route styles, the finest detail, no watermark, links that do not expire, and every export format up to 600 DPI.

## Supported tools

- `get_map_guide`: the full map plan format (styling commands, projections, extents, legends, range circles, region highlights, label placement).
- `search_airports`: find IATA codes by code, city, airport name or country.
- `lookup_airports`: coordinates, country and continent for many IATA codes at once.
- `measure_routes`: great-circle distances, headings and connection circuity.
- `list_templates`: house and organization templates a new map can start from.
- `create_map`: draw a map from a route list and styling; returns a preview image, an editor link and a map ID.
- `update_map`: refine a map by its map ID.
- `show_map`: present the final map to the user.
- `export_map`: queue the final file (PNG, JPEG, PDF, SVG or PPTX) at a chosen DPI.
- `get_export`: check an export and get its download link.

## Obtaining credentials

Sign in with your airlinemapper account when the agent first connects. The sign-in page lists what the agent can do (create and edit maps, use your templates, export maps); it cannot see billing, change the account or manage the team. Connected agents can be disconnected at any time in My Profile, Agent access.

## Getting started

Ask the agent, for example: "Draw a route map of Emirates' flights from Dubai to Europe", or paste routes one per line (`DXB-LHR`, `DXB-CDG`, ...) and ask for a map. The agent returns a preview and a link to the editor; ask for changes, then for an export.

## Known issues and limitations

- Routes use IATA airport codes. Airports without an IATA code cannot be drawn.
- Map previews are images; open the editor link to move labels by hand.
- Exports run in the background: `export_map` returns an export ID and `get_export` returns the download link when the file is ready (seconds for PNG, up to a few minutes for large SVG or PDF files).
- Plan limits apply: features a plan does not include are drawn the plan's way with a warning.

## Support

contact@airlinemapper.com
