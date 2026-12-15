# Country / Utility / Region Pages Handoff

Generated from live Bunny CDN feeds. Catalogs in `disasterdb/power-outage-data-sources` are coverage notes, not a page list.

## Goal
Good pages for every country, utility and region that has a **live clean feed**. Do not create pages from catalog coverage alone (for example Germany, NZ and Chile have catalogs or mentions but no live feed). Priorities: [catalogs/SOURCES_STATUS_AUDIT_2026-12-15.md](https://github.com/disasterdb/power-outage-data-sources/blob/main/catalogs/SOURCES_STATUS_AUDIT_2026-12-15.md).

## Sources
- Catalogs: https://github.com/disasterdb/power-outage-data-sources
- Live data: `https://geocolour.b-cdn.net/poweroutage/outages-summary.json`, `outages-latest.json` (`rankings.json` does not exist; `outages-latest.geojson` is stale)

## Page patterns
- `/outages/[country]`: country overview (customers affected, active outages, top utilities)
- `/utility/[slug]`: utility page (live path; not `/outages/[country]/[utility]`)
- `/outages/[country]/[region]`: region/province/state breakdown
- Cross-links to live map, GridFeed deltas, and rankings

## Status
Live (Dec 15): 16 country pages, 73 region pages, 91 utility pages, all prerendered in GeoScobie/poweroutagemaplive_hub.

Staging batch 1 (hub PR #29, on `next`): utility meta descriptions fixed, singular grammar, proper region names for IT-BZ (South Tyrol), ES-AS (Asturias) and US-MULTI (Multiple states), "Data temporarily unavailable" for failed utility feeds.

Next: deepen pages for clean live feeds (Powercor, Western Power, Endeavour, e-distribucion, E-Redes, e-distribuzione, Entergy Texas, Copel, Elvia, BKW). Skip blocked or scrape-only sources (Energex 403, CEMIG caveats, German scrape-only).
