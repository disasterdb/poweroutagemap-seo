# Where we are: PowerOutage SEO

Updated: 2026-12-15 (evening, after the baseline audit and staging batch 1)

This repo holds specs, handoffs and status for poweroutagemap.live SEO. It does not serve the site.
Site changes go into **GeoScobie/poweroutagemaplive_hub** (the live hub; `disasterdb/poweroutagemap` is retired), staged on the `next` branch (poweroutagemap.live/next/, noindex). Nothing goes to `main` (prod) without Rob's go.

## Status

| Work | Handoff | State |
| --- | --- | --- |
| Baseline audit (sitemaps, robots, structured data, meta, GSC) | - | Done 2026-12-15. All 303 sitemap URLs return 200, prerendered HTML. GSC since Dec 12: 82 clicks, 10,346 impressions, avg position 12.3 |
| Staging batch 1 (meta, plurals, region names, data unavailable, llms.txt, Organization logo, hreflang) | docs/handoffs/technical-seo.md | Merged to hub `next` (PRs #28, #29). Not on prod |
| www to apex 301 | docs/handoffs/technical-seo.md | Hub PR #30 into `main`, open, not merged (Rob's call) |
| GridFeed pages | docs/handoffs/gridfeed-pages.md | Mostly live under `/grid-feed/` (96 sitemap URLs). Place pages and cycles not built. Only 3 impressions so far |
| Rankings hub | docs/handoffs/rankings-hub.md | Live at `/rankings` |
| Country / utility / region pages | docs/handoffs/country-pages.md | Live for all 16 feed countries, 73 regions, 91 utilities (`/utility/{slug}`). Quality fixes staged; new pages only from live clean feeds |
| Technical SEO | docs/handoffs/technical-seo.md | Largely in place (see below). IndexNow not set up |
| Near me | docs/handoffs/near-me.md | Live at `/power-outage-near-me` |
| Multilingual (PT/ES) | docs/handoffs/multilingual.md | Not started; English only per hub rules. hreflang en + x-default staged |
| Early detection / sources | - | Staging only at /next/ (PowerOutageMap bot, PR #26) |

## Existing technical SEO (live, Dec 15)
- Sitemap index `/sitemap.xml` with 6 children: core (15), countries (16), regions (73), utilities (91), events (12), gridfeed (96) = 303 URLs. Plus `/news-sitemap.xml` (3).
- robots.txt with Content Signals; `/llms.txt` (3 links were 404 on prod; fixed on `next`).
- Structured data: WebSite, WebApplication, FAQPage, BreadcrumbList, Dataset, CollectionPage, Event, NewsArticle. Organization logo markup staged.
- Real 404 page with noindex. Custom 404.html.
- Open issues: www serves a duplicate (301 prepared, PR #30); no hreflang on prod (staged); no IndexNow.

## Data
Live feeds on Bunny CDN under `https://geocolour.b-cdn.net/poweroutage/`: outages-latest.json, outages-summary.json, outages-changes.json, changes-24h*.json, changes-7d-rollup.json, feed.xml. **`rankings.json` and `hub.json` do not exist** (404); use outages-summary.json / outages-latest.json. outages-latest.geojson is stale (Dec 13).

## Log

### 2026-12-15, staging batch 1 (Rob approved 5:30 PM MT)
- Hub PR #28: merged `wip/hub-expansion-handoff` into `next` (adds `build-early-detection.mjs` to `npm run build`). Merge 14bc5b2.
- Hub PR #29 into `next`: utility meta descriptions (dangling "phone .", repeated names), singular grammar, region names for IT-BZ / ES-AS / US-MULTI, "Data temporarily unavailable" for failed utility feeds, llms.txt links, Organization JSON-LD with logo on homepage and /about, hreflang en + x-default. Merge e82fdda.
- Hub PR #30 into `main`: www to apex 301 in public/.htaccess. Left open for Rob.
- No prod merge, no Search Console or IndexNow submissions.
- Seed docs corrected to match the live hub (this update).
