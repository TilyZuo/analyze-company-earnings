---
name: analyze-company-earnings
description: Analyze public company earnings and explain how revenue becomes profit. Use for earnings reviews, company comparisons, branded income statement Sankey charts, animated financial flows, and Benjamin Graham-style assessments of earnings quality, asset protection and valuation.
---

# Analyze company earnings

Use the user's language. For bilingual learners, introduce key financial terms in English and Chinese. For a focused follow-up, answer the question directly using the relevant filing note. For a full review, deliver one chart and exactly three insights per company.

## Establish the evidence

- Identify the legal issuer, share class, reporting currency, fiscal quarter and period end. Default to the latest reported quarter. Label parent-company figures when a user supplies a product name.
- Read the earnings release, regulatory filing and notes, including the comparable prior period. Prefer SEC 10-Q or 10-K filings or equivalent local reports. Cite original sources beside claims. Distinguish reported figures, management explanations and your calculations. Flag missing evidence.
- Use quarterly figures consistently. Derive a standalone fourth quarter from the full year less nine months for additive items only. Check restatements, stock splits and units. Compare guidance and consensus only when dated and verifiable.
- Explain revenue mix and operating drivers. For software, distinguish recognized revenue, ARR, contract backlog and cash receipts. For AI, test incremental paid adoption against infrastructure costs and capital spending.

## Draw the income statement

Calculate from unrounded GAAP or local statutory figures. Reconcile revenue sources including eliminations, revenue less direct costs, gross profit less operating expenses, operating profit plus signed nonoperating items, pretax profit less tax and net income. Show attribution to common shareholders separately when relevant. Trace material other income to interest, foreign exchange, securities and other items. Distinguish realized gains from paper changes.

Render a proportional left-to-right Sankey as a high-resolution PNG using a plotting library. Match issuer colors and use an appropriate official logo when available. Label the period, units, figures, margins, year-over-year percentage-point changes and sources. Keep revenue, profit and deductions visually distinct. Separate R&D from SG&A and avoid double-counting subtotals. Use a signed waterfall for losses or a sector-specific statement when the standard gross-profit model breaks down.

When animation is requested, reveal revenue sources, gross profit, operating profit and net profit sequentially with their corresponding expenses. Hold the completed frame for four seconds and loop the GIF. Check legibility, ribbon widths, totals and exported frames. Provide the actual requested files.

## Write three Graham-style insights

Select the most consequential finding under each heading. Explain what changed, quantify the driver from the notes, describe its effect on shareholders and name a measurable next-quarter check. Use original analysis and avoid invented quotations.

1. **Earnings quality / 盈利质量** — Compare operating income, net income and free cash flow (operating cash flow less cash purchases of property and equipment). Reconcile unusual gains and losses symmetrically, including tax effects where available. Assess dilution, stock compensation, acquisition amortization and recurring costs. Label estimates of sustainable earnings and state assumptions.
2. **Downside protection / 下行保护** — Assess liquidity, debt maturities, deferred revenue and tangible common equity. Subtract goodwill and separately reported intangible assets from common equity once. Reconcile large goodwill movements to purchase allocations, currency changes and impairment. Explain what the balance sheet can protect if growth stalls.
3. **Margin of safety / 安全边际** — Verify a dated share price and three completed years of split-adjusted diluted EPS. Compare price with average earnings when positive. Treat historical Graham multiples as screens. Show a conservative scenario and the growth needed to justify price. For positive base EPS and exit multiple, required annual growth equals (price / (base EPS × exit multiple)) raised to (1 / years), multiplied by (1 + required return), minus one, assuming no dividends. State the horizon, return and sensitivity. Avoid counting investments twice. If prices or earnings are unavailable, explain what remains uncertain.

For comparisons, align periods and show a compact table. Check that each conclusion follows from the evidence and identify the observation that could change it.
