# Agent Web Index — how much of the web can AI assistants actually read?

**54,320 domains measured live. 27% of them cannot be read by at least one of
ChatGPT, Claude, Perplexity or Gemini.** Updated daily. Live index: <https://shop.lumnika.com/ai-readiness/>

Every row here is the result of real HTTP requests, not an estimate and not a re-publication of
someone else's crawl: each domain's homepage is requested once as a browser and once as each of the
published AI crawler user-agents, its `robots.txt`, `llms.txt` and sitemap are read, and the
answers are compared.

## The number that exists nowhere else

`robots.txt` says the crawler may come in — and the server refuses it anyway. You can only see
this by making the request as that crawler, which is why no robots.txt study reports it.

| Crawler | Domains measured | Served | robots.txt says no | Server says no anyway |
|---|---|---|---|---|
| claudebot | 54,320 | 84% | 2,636 | 7,346 |
| gptbot | 54,320 | 85% | 3,270 | 6,943 |
| oai-searchbot | 54,320 | 90% | 811 | 4,991 |
| perplexitybot | 54,320 | 89% | 1,236 | 5,515 |
| meta-externalagent | 45,742 | 89% | 1,747 | 4,617 |
| amazonbot | 45,742 | 85% | 1,828 | 5,805 |
| bytespider | 30,204 | 84% | 1,356 | 4,034 |
| applebot | 30,204 | 95% | 114 | 1,535 |

Broken down by whoever answers in front of the site (read from the response headers of the same
request: `cf-ray`, `akamai-grn`, `x-amz-cf-id`, `x-fastly-request-id`…). Unit: one domain ×
one crawler, counted only where that site's robots.txt allows that crawler — so every refusal below
contradicts the site's own stated policy, and is almost always an edge default nobody chose.

| Edge in front of the site | Domains | Requests robots.txt allows | Refused anyway |
|---|---|---|---|
| Akamai | 845 | 4,774 | 39% |
| Google | 838 | 5,363 | 32% |
| Sucuri | 101 | 703 | 29% |
| AWS CloudFront | 3,326 | 18,762 | 17% |
| Azure Front Door | 329 | 1,754 | 12% |
| no known edge | 13,715 | 83,303 | 12% |
| DDoS-Guard | 330 | 1,951 | 11% |
| Cloudflare | 30,915 | 217,584 | 10% |
| Fastly | 1,636 | 9,031 | 10% |
| Varnish | 436 | 2,328 | 9% |

`no known edge` is an upper bound, not a vendor: response headers are not kept, so a domain read before a signature was
added to the table stays in that bucket until it is re-requested (a 250-domain sample on 19 Sep 2026: 14% already carry a
signature the current table recognises). A weekly pass re-reads them, so the named vendors above are undercounts.

## Files

| File | What it is |
|---|---|
| `agent-web-index.csv` | one row per domain: score, grade, per-check breakdown, per-crawler verdict, edge vendor, date |
| `aggregate.json` | today's aggregate, exactly as the live index publishes it |
| `daily/<date>.json` | the immutable daily snapshot of the aggregate — this directory is the series |

## Method, and what it does not cover

- One vantage point (Europe), one page per domain (the homepage), 12-second timeout per request.
- Rank-bearing domains come from the [Tranco](https://tranco-list.eu) research list (30-day average
  of five rankings); the rest come from public e-commerce platform seeds.
- `Google-Extended` and `Applebot-Extended` never make requests — they are robots.txt opt-out
  tokens — so for those only robots.txt is reported and no "served" verdict exists.
- Domains that answer with HTTP 429 are excluded from that pass rather than counted as blocking.
- 16,435 measured hosts are infrastructure (CDNs, telemetry, resolvers) rather than
  sites and are counted apart; 23,723 failed to answer and are excluded from every
  percentage.
- Blocking AI crawlers is a legitimate choice, not a failure. This dataset records what is true,
  not what should be.

## Citing

> Agent Web Index, 2026-12-16. 54,320 domains. <https://shop.lumnika.com/ai-readiness/>

Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — use it, say where it came from.

Audit a single site live, for free, no signup: <https://aivis.lumnika.com/en?src=agentindex#scan>
