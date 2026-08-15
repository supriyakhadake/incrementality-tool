# Incrementality & Targeting Decision Tool

A segment-level budget decision tool that separates real, incremental lift from conversions that would have happened anyway — and turns that into an explicit **Fund / Hold / Suppress** call per segment.

**Live demo:** https://supriyakhadake.github.io/incrementality-tool/

## What it does

- Enter treated vs. baseline conversion rate, audience size, cost per contact, and revenue per conversion for each segment.
- The tool computes incremental conversions, incremental CPA, net incremental revenue, and ROI per segment.
- Every segment gets an explicit decision:
  - **FUND** — positive net lift, ROI ≥ 100%
  - **HOLD** — positive net lift, ROI < 100%
  - **SUPPRESS** — no net incremental lift
- Generates a plain-English executive budget recommendation: which segments to fund, which to suppress, and a caveat that a randomized holdout should confirm the assumed lift before scaling spend.
- Fully editable — add or remove segments and every number recalculates live.

## Methodology

```
incremental conversions = (treated CVR − baseline CVR) × audience size
spend                   = cost per contact × audience size
net incremental $       = (incremental conversions × revenue per conversion) − spend
ROI                     = net incremental $ / spend
```

Illustrative seed data is anchored to public benchmarks: the ANA/DMA 2025 Response Rate Report (house lists 5–9%, prospect lists 2–5%, triggered campaigns ~10%), direct-mail cost of $0.30–2.00 per piece, and financial-services incremental CPA of $75–149.

## Tech

Single-file, dependency-free HTML/CSS/vanilla JavaScript — no build step, no backend, no framework. Just open `index.html` or serve it statically. Typography and color system follow a dark editorial design system (Inter + JetBrains Mono, single accent color).

## Author

Supriya Khadake
