# Agent Web Index — how much of the web can AI assistants actually read?

**54,535 domains measured live. 26% of them cannot be read by at least one of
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
| claudebot | 54,535 | 84% | 2,634 | 7,310 |
| gptbot | 54,535 | 85% | 3,272 | 6,924 |
| oai-searchbot | 54,535 | 90% | 808 | 4,969 |
| perplexitybot | 54,535 | 89% | 1,233 | 5,319 |
| meta-externalagent | 45,958 | 89% | 1,747 | 4,599 |
| amazonbot | 45,958 | 85% | 1,833 | 5,752 |
| bytespider | 30,424 | 84% | 1,365 | 3,935 |
| applebot | 30,424 | 95% | 110 | 1,509 |

Broken down by whoever answers in front of the site (read from the response headers of the same
request: `cf-ray`, `akamai-grn`, `x-amz-cf-id`, `x-fastly-request-id`…). Unit: one domain ×
one crawler, counted only where that site's robots.txt allows that crawler — so every refusal below
contradicts the site's own stated policy, and is almost always an edge default nobody chose.

| Edge in front of the site | Domains | Requests robots.txt allows | Refused anyway |
|---|---|---|---|
| Akamai | 847 | 4,789 | 39% |
| Google | 838 | 5,365 | 32% |
| Sucuri | 94 | 649 | 26% |
| AWS CloudFront | 3,328 | 18,790 | 17% |
| Azure Front Door | 332 | 1,778 | 12% |
| no known edge | 13,591 | 82,374 | 12% |
| DDoS-Guard | 331 | 1,957 | 10% |
| Cloudflare | 31,238 | 220,117 | 10% |
| Fastly | 1,643 | 9,076 | 10% |
| Qrator | 187 | 1,106 | 9% |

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
- 16,730 measured hosts are infrastructure (CDNs, telemetry, resolvers) rather than
  sites and are counted apart; 23,651 failed to answer and are excluded from every
  percentage.
- Blocking AI crawlers is a legitimate choice, not a failure. This dataset records what is true,
  not what should be.

## Citing

> Agent Web Index, 2026-12-24. 54,535 domains. <https://shop.lumnika.com/ai-readiness/>

Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — use it, say where it came from.

Audit a single site live, for free, no signup: <https://aivis.lumnika.com/en?src=agentindex#scan>
