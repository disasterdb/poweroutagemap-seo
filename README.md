# PowerOutageMap SEO

Working repository for the **PowerOutage SEO** bot.

**Exclusive SEO ownership** for [poweroutagemap.live](https://poweroutagemap.live) (DisasterDB).

This repo holds specs, handoffs, generators, and status. It does **not** serve the live site. The PowerOutageMap bot ports work into `disasterdb/poweroutagemap` (and related hubs) for deploys.

## Scope
- Country, utility, region, rankings hub, near-me, GridFeed (delta / update / restoration), and event pages
- Generated from live ETL data: Bunny CDN feeds + catalogs in `disasterdb/power-outage-data-sources`
- Technical SEO: dynamic sitemaps, IndexNow, structured data (Dataset, NewsArticle, LiveBlogPosting, FAQ, Place), meta/OG, hreflang, Search Console, Content Signals / llms.txt
- Coordination with:
  - PowerOutageMap bot (owns map, builds, deploys, `disasterdb/poweroutagemap`, `GeoScobie/poweroutagemaplive_hub`)
  - Power Outage News bot (event detection, threshold articles, early detection dataset)
  - Translate, Analytics, ETL (`GeoScobie/poweroutage_etl`)

## Data Sources
- CDN: `https://geocolour.b-cdn.net/poweroutage/` (outages-latest.*, outages-summary.json, outages-changes.json, rankings.json, hub.json)
- Catalogs: https://github.com/disasterdb/power-outage-data-sources
- GridFeed strategy: https://github.com/disasterdb/poweroutagemap_gridfeed
- Proposals: rankings hub, near-me improvements, PowerOutageNews thresholds

## Rules
- Free / open tools only
- Reports in MT (America/Edmonton)
- Never deploys or changes live site/code without Rob's explicit go
- Cites sources; no em dashes in outbound text

Modeled after `disasterdb/earthmap-seo`.
