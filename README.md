# claude-skill-logistics-and-delivery-routes

A [Claude and agent skill](https://agentskills.io/specification) for logistics and delivery route planning, powered by the [Google Maps Directions API](https://apify.com/johnvc/google-maps-directions-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Turns a list of lanes into a table of distances and travel times. Each lookup covers one origin and destination pair (a depot to a stop, a technician to a job site, a store to a customer) and returns distance, ETA, a per-mode travel-time summary, and turn-by-turn steps as JSON. Use it to build a drive-time matrix, pick the nearest depot, size a service area, bracket a dispatch window with depart-at and arrive-by runs, or refresh every corridor you watch on a schedule.

## Install

```bash
npx skills add johnisanerd/claude-skill-logistics-and-delivery-routes
```

The skill lives in the `apify-logistics-and-delivery-routes/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Maps Directions API](https://apify.com/johnvc/google-maps-directions-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per route lookup, MCP-ready)
- Companion skill: [claude-skill-google-maps-directions-api](https://github.com/johnisanerd/claude-skill-google-maps-directions-api)
