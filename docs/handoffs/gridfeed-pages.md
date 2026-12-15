# GridFeed Pages Handoff

**Source strategy:** [disasterdb/poweroutagemap_gridfeed](https://github.com/disasterdb/poweroutagemap_gridfeed)

Grid Feed answers “what just changed, and is power coming back?”  
The map answers “who is still out?” Those two intents do not share titles.

**Data:** `https://geocolour.b-cdn.net/poweroutage/outages-changes.json`

Live paths are under `/grid-feed/` (GeoScobie/poweroutagemaplive_hub). Most of these pages are already live (96 sitemap URLs).

## Pages
- `/grid-feed/newly-out`: New power outages right now
- `/grid-feed/restored`: Power restored today
- `/grid-feed/window/24h`: Power outage updates in the last 24 hours
- `/grid-feed/window/7d`: Power outage updates this week
- `/grid-feed/locations`: Power outage updates by county and region
- `/grid-feed/outages/[country]` and `/grid-feed/outages/[country]/[region]` (live). Place pages `/grid-feed/outages/[country]/[region]/[place]` not built (404); needs place-name cleanup first
- `/grid-feed/rss` (HTML page linking the Bunny `feed.xml`)
- `/grid-feed/cycles` and cycle pages (not built, 404)

Cross-link to the live map. Do not rank these for “power outage map” (owned by poweroutage.us).

## Not yet
- Social digests for large deltas (~8–10k customers)
- IndexNow full integration
- Multilingual (PT then ES)

## Rules
- No utility-named, ETR, planned-outage or PSPS pages under /grid-feed.
- Next SEO step: link country, region and utility pages to the matching /grid-feed/outages/... page.
