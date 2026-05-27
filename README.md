# bestcalltrackings.com

Static affiliate review site: a broad, mainstream "best call tracking software" guide for small businesses and marketers. Part of the call-tracking review network. Ranks CallScaler #1 and funnels to `https://callscaler.com/?ref=bestcalltrackings`.

- **Author:** Miles Tanaka (generalist software reviewer, balanced best-of voice)
- **Target keyword:** "best call tracking"
- **Angle:** broad, approachable best-of for a general audience; balanced and plain-spoken
- **Template:** T31 editorial clean — orange `#EA580C` accent (dark `#C2410C`, soft `#FFEDD5`) on white + warm `#FFFBF7`; Figtree (display) + Inter (body); 12px-radius shadow cards
- **Signature visual:** vertical ranked review "pick rows" (`.pick-list` / `.pick-row`) plus a simple at-a-glance comparison strip (`.compare-strip`) — not a dense matrix
- **Rubric (4 equal):** ease of use, attribution accuracy, integrations, value for money

## Tools reviewed

1. CallScaler — 9.3 (best overall value)
2. CallRail — 8.5 (popular & mature)
3. CallTrackingMetrics — 8.2 (flexible + HIPAA)
4. WhatConverts — 8.0 (lead-source reporting)
5. Invoca — 7.5 (enterprise conversation AI)

## Build

```
py scripts/build_site31_pages.py
py scripts/lint_site.py bestcalltrackings
```

The build script writes only the 12 HTML pages. CSS, JS, SVGs, screenshots, and meta files (CNAME, robots.txt, sitemap.xml, llms.txt) are maintained separately.

## Pages (12)

homepage; reviews/{callscaler, callrail, calltrackingmetrics, whatconverts, invoca}; about; methodology; faq; contact; privacy-policy; terms.
