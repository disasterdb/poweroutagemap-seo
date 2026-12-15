# Rankings Hub Handoff

From RANKINGS_HUB_PROPOSAL.md (Dec 13 2026).

## Goal
Dedicated `/rankings` or `/largest` hub with views by:
- Customers out
- % affected
- Country
- Subregion
- Provider / utility
- Planned vs unplanned

## Data
- `https://geocolour.b-cdn.net/poweroutage/outages-summary.json` and `outages-latest.json` (`rankings.json` and `hub.json` do not exist, 404)

## Features
- Consistent sort controls
- Hierarchical names (“Victoria, Australia”)
- Links to country / region / utility pages and live map
- Status badges, customer counts, % affected

Homepage keeps a teaser that links to the full hub.

## Status
`/rankings` is **live** (largest outages worldwide, by country, state/province and utility, planned/unplanned filter; CollectionPage schema). Review against this proposal rather than building it.
