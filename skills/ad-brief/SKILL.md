---
name: ad-brief
description: Generate a single-call advertising and DTC brand intelligence brief combining top brands, long-running creatives, selling angles, and annotated video hooks.
---

# Ad & Brand Intelligence Brief

1. Call `get_ad_intelligence_brief` with `query` or `industry`, optional `country` (ISO-2 like `US`/`DE` or full name), and `min_days_running` (default `14`).
2. Present four structured sections grounded strictly in tool outputs:
   - Top Active Brands (domain, estimated annual revenue, site visits, active ads, 30d impressions)
   - Long-Running Ad Creatives (format, days running, impressions/EU reach, copy preview, Ad Library URL)
   - Winning Selling Angles (CTR, 6s view rate, week-over-week growth; note US benchmark scope when non-US)
   - Annotated Video Hooks (emotion, hook duration, breakdown, link)
3. Always include the `data_as_of` dates returned by the tool and note that revenue and impression figures are estimates.
