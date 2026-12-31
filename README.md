# Rivalook - Ad & Brand Intelligence for Claude

**Benchmark DTC brands, long-running ad creatives, selling angles, and high-performing video hooks.**

Rivalook (by Deviantly) brings cross-channel advertising and brand intelligence into Claude for growth marketers, media buyers, creative strategists, and agencies: audit competing brand footprints, discover evergreen creative formats, compare stores side by side, and study annotated hooks and selling points.

[Website](https://deviantly.ai) · [Open the app](https://app.deviantly.ai) · [Plans](https://deviantly.ai/pricing) · [Docs](https://mcp.deviantly.ai/docs) · [Support](https://deviantly.ai/claude/support) · [Privacy](https://deviantly.ai/privacy)

## What you can do

| Skill | Use it to | Try asking |
| --- | --- | --- |
| `ad-brief` | Get a single-call niche brief: top brands, long-running creatives, selling angles, and hooks | *"Give me an ad & brand intelligence brief for skincare in the US with creatives running 14+ days."* |
| `creative-search` | Filter and rank cross-channel ad creatives by keyword, domain, country, format, and longevity | *"Find top long-running video ad creatives for serums in the US sorted by days running."* |
| `brand-audit` | Audit one brand's store benchmarks and creative mix, or compare 2–8 brands side by side | *"Compare the advertising strategy and store benchmarks of prepmymeal.com, championstore.com, and rocskincare.com."* |
| `winning-hooks` | Retrieve industry selling points (CTR, 6s view rate, WoW growth) and annotated video hooks by emotion | *"Show top Beauty selling angles and Joy-emotion video hooks for the US market."* |

### Example prompts

- Give me an ad & brand intelligence brief for "skincare" in the United States (14+ days running).
- Find the highest-reach active ad creatives in Germany sorted by EU reach.
- Audit `prepmymeal.com`: store traffic, estimated annual revenue, format mix, and top creatives.
- Compare `prepmymeal.com`, `championstore.com`, and `rocskincare.com` side by side.
- Show top selling points and Surprise-emotion video hook breakdowns for Beauty & Personal Care.

## Who it is for

Performance marketers, media buyers, creative strategists, DTC founders, and advertising agencies benchmarking competitors and planning new campaigns.

## How to use

1. Enable **Rivalook - Ad & Brand Intelligence** in Claude's Plugins or Connectors view (or install in Claude Code with `/plugin install rivalook --marketplace deviationlab/rivalook-claude-plugin`) and sign in with your Deviantly account via OAuth.
2. Free accounts include 5 data lookups per day, resetting at 00:00 UTC; see [Plans](https://deviantly.ai/pricing) for higher limits.
3. Ask about any niche, industry, brand domain, country, or creative emotion in plain language.

## Good to know

- Country filters accept ISO-2 codes (`US`, `GB`, `DE`, `AU`, `VN`) as well as full English country names (`United States`, `Germany`, `Vietnam`).
- `est_annual_revenue_usd` and `est_impressions_30d` are third-party estimates rather than audited financials; always cite the `data_as_of` timestamps returned by tools.
- `days_running` reflects tracked 1–30 day run windows plus `365` for long-running evergreen campaigns.
- Industry selling-point benchmarks currently cover the US market and are clearly labeled when referenced for other regions.

## Data and privacy

- **Zero local code execution**: This plugin contains only Markdown skills and JSON configuration—no binaries, scripts, or hardcoded API keys.
- **Hosted service**: The plugin connects to `https://mcp.deviantly.ai/mcp/ad-intelligence` via OAuth. It queries public advertising library benchmarks, store analytics, and annotated creative hooks available to your Deviantly account.
- **Read-only research**: All advertising and brand intelligence tools are read-only; the only write action is an optional user-initiated feedback report. The plugin stores nothing locally and does not access your local files, email, or other accounts.
- [Privacy Policy](https://deviantly.ai/privacy) · [Support](https://deviantly.ai/claude/support)

## License

MIT License — see [LICENSE](LICENSE).
