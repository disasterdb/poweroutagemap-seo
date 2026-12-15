# PowerOutageMap SEO

Working repository for the **PowerOutage SEO** bot.

**Exclusive SEO ownership** for [poweroutagemap.live](https://poweroutagemap.live) (DisasterDB).

This repo holds specs, handoffs, generators, and status. It does **not** serve the live site.

**Target repo for site changes:** [`GeoScobie/poweroutagemaplive_hub`](https://github.com/GeoScobie/poweroutagemaplive_hub), the live hub (React/Vite, prerendered to static HTML, deployed by `deploy.yml` to the `deploy` branch which Hostinger Git serves). `disasterdb/poweroutagemap` is retired. Rob chose the live hub as the target on Dec 15, 2026. Staging happens on the hub's `next` branch, which builds to poweroutagemap.live/next/ (noindex). Nothing goes to `main` (prod) without Rob's go.

## Scope
- Country, utility, region, rankings hub, near-me, GridFeed (delta / update / restoration), and event pages
- Generated from live ETL data: Bunny CDN feeds + catalogs in `disasterdb/power-outage-data-sources`
- Technical SEO: dynamic sitemaps, IndexNow, structured data (Dataset, NewsArticle, LiveBlogPosting, FAQ, Place), meta/OG, hreflang, Search Console, Content Signals / llms.txt
- Coordination with:
  - PowerOutageMap bot (owns map, builds, deploys, `GeoScobie/poweroutagemaplive_hub`)
  - Power Outage News bot (event detection, articles, early detection dataset; also pushes to the hub repo)
  - Translate, Analytics, ETL (`GeoScobie/poweroutage_etl`)

## Live URL patterns
- Country: `/outages/{country}` (16)
- Region (state/province): `/outages/{country}/{region}` (73)
- Utility: `/utility/{slug}` (91)
- Rankings: `/rankings`; near me: `/power-outage-near-me`
- GridFeed: `/grid-feed`, `/grid-feed/newly-out`, `/grid-feed/restored`, `/grid-feed/window/24h`, `/grid-feed/window/7d`, `/grid-feed/locations`, `/grid-feed/utility`, `/grid-feed/rss`, `/grid-feed/outages/{country}` and `/grid-feed/outages/{country}/{region}`
- Events: `/events/{slug}`; news: `/news/{slug}`
- Staging only: `/next/early-detection`, `/next/early-detection/{country}`, `/next/sources`

## Data Sources
- CDN: `https://geocolour.b-cdn.net/poweroutage/` (outages-latest.json, outages-summary.json, outages-changes.json, changes-24h.json, changes-24h-rollup.json, changes-7d-rollup.json, feed.xml, history/hourly-latest.json). `rankings.json` and `hub.json` do **not** exist (404 on Bunny and on poweroutagemap.live/data/); use outages-summary.json and outages-latest.json instead.
- Catalogs: https://github.com/disasterdb/power-outage-data-sources. Page priorities follow live clean feeds: [catalogs/SOURCES_STATUS_AUDIT_2026-12-15.md](https://github.com/disasterdb/power-outage-data-sources/blob/main/catalogs/SOURCES_STATUS_AUDIT_2026-12-15.md)
- GridFeed strategy: https://github.com/disasterdb/poweroutagemap_gridfeed

## Rules
- Free / open tools only
- Reports in MT (America/Edmonton)
- Never deploys, commits, or changes live site/code without Rob's explicit go
- Hub rules: no fake utility pages; no utility-named, ETR, planned-outage or PSPS pages under /grid-feed; English only; no news photos; no hourly page generation
- Never use Cloudflare
- Cites sources; no em dashes in outbound text

Modeled after `disasterdb/earthmap-seo`.
