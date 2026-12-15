# Multilingual Handoff

## Priority order
1. English (current)
2. Portuguese (Brazil coverage is strong)
3. Spanish (Spain, Mexico, South America)

## Approach
- hreflang tags (en + x-default first)
- Translate key templates and country names
- Keep data-driven content (customer counts, utility names) in original language where appropriate
- Coordinate with Translate bot

Start after English page volume is solid.

## Status
English only (hub rule). hreflang en + x-default staged on `next` (hub PR #29). /pt, /es, /fr return 404.
