# GridFeed Pages Handoff

**Source strategy:** [disasterdb/poweroutagemap_gridfeed](https://github.com/disasterdb/poweroutagemap_gridfeed)

Grid Feed answers “what just changed, and is power coming back?”  
The map answers “who is still out?” Those two intents do not share titles.

**Data:** `https://geocolour.b-cdn.net/poweroutage/outages-changes.json`

## Pages
- `/newly-out` — New power outages right now
- `/restored` — Power restored today
- `/window/24h` — Power outage updates in the last 24 hours
- `/window/7d` — Power outage updates this week
- `/locations` — Power outage updates by county and region
- `/outages/[country]` and place pages
- `/rss` and `/feed.xml`
- `/cycles` and cycle pages (14-day retention)

Cross-link to the live map. Do not rank these for “power outage map” (owned by poweroutage.us).

## Not yet
- Social digests for large deltas (~8–10k customers)
- IndexNow full integration
- Multilingual (PT then ES)
