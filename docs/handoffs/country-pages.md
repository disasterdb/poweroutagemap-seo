# Country / Utility / Region Pages Handoff

Generated from catalogs in `disasterdb/power-outage-data-sources` + live Bunny CDN feeds.

## Goal
Dynamic pages for every country, major utility, and key region that has outage data or catalog coverage.

## Sources
- Catalogs: https://github.com/disasterdb/power-outage-data-sources
- Live data: `https://geocolour.b-cdn.net/poweroutage/outages-summary.json`, `outages-latest.geojson`, `rankings.json`

## Page patterns
- `/outages/[country]` — country overview (customers affected, active outages, top utilities)
- `/outages/[country]/[utility]` — utility-specific view
- `/outages/[country]/[region]` — region/province/state breakdown
- Cross-links to live map, GridFeed deltas, and rankings

## Status
Catalogs ready for AR, BR, CL, FR, DE, IT, ES, CH, Scandinavia, TX, and more.  
Generate from live summary counts so pages stay fresh.
