---
name: airline-route-maps
description: Draw airline route maps with airlinemapper — network maps, new-route announcements, hub-and-spoke charts, range circles. Use when the user asks for a route map, a map of flights or an airline network, or a map image for slides, a report or social media.
---

# Airline route maps with airlinemapper

The airlinemapper tools draw publication-quality route maps from a plain list of routes.

## Workflow

1. **Resolve airports.** If the user gives city or airport names, call `search_airports` to get IATA codes. For many codes at once, `lookup_airports` returns coordinates, country and continent.
2. **Read the guide once.** Before styling anything beyond a plain list of routes, call `get_map_guide`. It documents the full plan format: styling commands, projections, extents, legends, range circles, region highlights and label placement.
3. **Draw.** Call `create_map` with one route per line in `route_list` (for example `LHR-JFK`). It returns a preview image and a link to the exact map in the airlinemapper editor.
4. **Refine.** Call `update_map` with the returned `map_id` instead of starting over. Look at each preview and fix what's wrong before moving on.
5. **Present.** When the map is final, call `show_map` once with its `map_id`. Apps that support it show the user a map card with Export and an "Open in airlinemapper" button. Never call it for drafts.
6. **Export.** When the user wants a file, call `export_map`, then `get_export` for the png, jpeg, pdf, svg or pptx download.

Use `measure_routes` when the user asks about distances, headings or connection circuity.

## Always

- Give the user the editor link. They can fine-tune labels or export from there.
- If a tool says the free limit is reached, or asks the user to sign in, tell them to sign in with the `connect_account` tool. Their own plan's limits then apply.
