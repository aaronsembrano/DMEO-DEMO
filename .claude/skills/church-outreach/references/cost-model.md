# Cost Model — Church Outreach Pipeline

Target: **<$0.05 per church** at 200/day scale.

## Per-Component Breakdown

### Google Maps Discovery (Apify)

| Actor | Rate | Daily (200) | Monthly (6,000) |
|---|---|---|---|
| Compass (`crawler-google-places`) | $2.10/1,000 | $0.42 | $12.60 |
| SolidCode (budget alt) | $2.50/1,000 | $0.50 | $15.00 |

Using Compass (recommended). Set `maxImages: 0`, `maxReviews: 0` to avoid unnecessary data charges.

### Website Scraping (Claude WebFetch)

| Component | Cost |
|---|---|
| Claude WebFetch | $0 marginal (included in Claude usage) |

No external scraping API needed. Claude fetches and parses each church website directly.

### YouTube Search (Apify, fallback only)

| Scenario | Searches/day | Daily cost | Monthly cost |
|---|---|---|---|
| 25% fallback rate | 50 | $0.025 | $0.75 |
| 50% fallback rate | 100 | $0.05 | $1.50 |
| 75% fallback rate | 150 | $0.075 | $2.25 |
| 100% fallback rate | 200 | $0.10 | $3.00 |

Using ApiDojo (`youtube-scraper`) at $0.50/1,000 results. Most churches with active sermon pages have YouTube embeds, so expect 25-50% fallback rate.

### Study Guide API

$0 — client's own infrastructure.

### Instantly.ai

Flat monthly subscription — no marginal cost per lead.

### Apify Platform Fee

Apify has usage-based platform compute costs on top of actor-specific pricing. At this volume, expect ~$5-10/month for compute (actor runs, dataset storage).

## Total Cost Summary

| Scenario | Per church | Daily (200) | Monthly (6,000) | Annual |
|---|---|---|---|---|
| **Best case** (25% YT fallback) | $0.0024 | $0.45 | $13.35 | $160 |
| **Expected** (50% YT fallback) | $0.0026 | $0.47 | $14.10 | $169 |
| **Worst case** (100% YT fallback) | $0.0031 | $0.52 | $15.60 | $187 |

All scenarios well under the $0.05/church target.

## Cost Optimization Tips

1. **Minimize YouTube fallback** — the more sermon pages that have embedded YouTube links, the fewer Apify YouTube searches needed
2. **Batch YouTube searches** — run all searches in a single actor call to avoid per-run overhead
3. **Skip churches without websites** — saves time and avoids dead-end processing
4. **Disable Google Maps extras** — set `maxImages: 0`, `maxReviews: 0`, `scrapeDirectories: false`
5. **Dedup aggressively** — never re-process a church that's already in the processed log

## Comparison vs. Alternatives

| Approach | Est. cost/church | Notes |
|---|---|---|
| **This pipeline (Apify + Claude)** | $0.003 | Lowest cost, Claude handles complex parsing |
| n8n + OpenClaw | $0.02-0.03 | OpenClaw scraping adds ~$0.01-0.02/church |
| YouTube Data API (free tier) | $0 for YT | 10K units/day limit = 100 searches/day max |
| Full Apify scraping (no Claude) | $0.03-0.05 | Need additional actors for website parsing |
