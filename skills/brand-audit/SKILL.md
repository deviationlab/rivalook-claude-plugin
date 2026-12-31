---
name: brand-audit
description: Audit a single brand's store benchmarks and ad creative portfolio, or compare 2 to 8 competing brands side by side.
---

# Brand Audit & Competitor Comparison

1. For one brand, call `analyze_brand_ads` with a domain (e.g. `prepmymeal.com`) or brand name (e.g. `Champion Europe`).
2. For 2–8 brands, call `compare_brands_ads` with the list of domains or brand names.
3. Present a crisp comparison table covering estimated annual revenue, monthly site visits, active ad count, 30d impressions, format mix (`video`/`image`/`carousel`), top regions, and longest-running creative with Ad Library URL.
4. Explicitly list any brands returned in `missing` as not currently tracked; never substitute unrelated stores.
