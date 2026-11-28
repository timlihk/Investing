# CRWV — Comprehensive SpaceX Supply-Chain Research Note

**Merged:** 2026-07-05  |  **Dashboard report path:** `reports/CRWV.md`  |  **Vault source:** `vault:04-Resources/Research/Companies/CRWV/CRWV-research.md`

> This report merges the dashboard-facing SpaceX supply-chain thesis with the richer Obsidian/Bloomberg research note. The full original dashboard report and the full vault note are preserved below so the website "Research note" view retains thesis, chokepoint scoring, SpaceX relationship, verdict, Bloomberg financial snapshot, estimates, supply-chain tables, news, and any July 2026 deep-research updates.

## Source Map

| Source | Path | Role in merged report |
|---|---|---|
| Dashboard report | `reports/CRWV.md` | Original website note: thesis, chokepoint analysis, SpaceX relationship, catalysts, risks, verdict. |
| Obsidian vault note | `vault:04-Resources/Research/Companies/CRWV/CRWV-research.md` | Bloomberg snapshot, analyst estimates, supply-chain relationships, recent news, technical data, and batch research context. |
| Dashboard data row | `results.tsv` ticker `CRWV` | Score, verdict, current catalyst, risk level, one-line dashboard summary. |

## Dashboard Scoring Snapshot (from `results.tsv`)

| Field | Dashboard Value |
|---|---|
| ticker | CRWV |
| chokepoint_score | 4 |
| chokepoint_tier | Commodity / Indirect |
| score | 35 |
| verdict | WATCH |
| price | 97.7 |
| target | N/A |
| upside | N/A |
| spacex_confirmed | Unverified |
| catalyst | AI cloud GPU demand |
| risk_level | High |
| one_liner | AI GPU cloud provider; xAI customer; former crypto miner pivot |

## Integrated Thesis & Relationship Framing

### Dashboard thesis excerpt
> CoreWeave is the leading GPU-focused cloud provider (AI hyperscaler) offering NVIDIA H100/B200 GPU instances for AI training and inference — primarily to AI labs, startups, and enterprises. CRWV went public in March 2025 and has since been a volatile AI infrastructure pure-play. The SpaceX connection is entirely speculative: SpaceX uses AI compute for CFD simulation, Starlink constellation management, and manufacturing QC — it's possible SpaceX uses CoreWeave GPU cloud alongside AWS/Azure/GCP, but there is ZERO public evidence. CoreWeave's primary customers are AI companies (Cohere, Mistral, Inflection), not aerospace. CRWV's massive capital expenditure and debt load make it a high-risk AI infrastructure bet, not a SpaceX supply chain play.

### Obsidian/Bloomberg thesis excerpt
> Vault thesis is preserved in full in Source B below.

### SpaceX relationship excerpts

**Dashboard framing:**
> - SpaceX's AI/ML workloads (CFD simulation, orbital mechanics, manufacturing QC) require GPU compute. SpaceX likely uses a mix of on-premise and cloud GPU resources.
> - CoreWeave offers competitive NVIDIA GPU instances. SpaceX COULD be a customer. But there is no public disclosure, no case study, no press release.
> - CoreWeave's known customers are AI companies, not aerospace. SpaceX would be an unusual customer fit.
> - Even if SpaceX were a customer, it would be an arm's-length cloud compute transaction — zero supply chain integration.

**Vault framing:**
> Vault SpaceX relationship section is preserved in Source B below.

### Merged reading of the setup
- **Dashboard verdict:** WATCH with score 35/100 and chokepoint score 4.
- **Chokepoint tier:** Commodity / Indirect.
- **SpaceX confirmation status:** Unverified.
- **Current catalyst:** AI cloud GPU demand.
- **Risk level:** High.
- **Dashboard one-liner:** AI GPU cloud provider; xAI customer; former crypto miner pivot
- **SpaceX IPO context:** SpaceX is now public as `SPCX` on NASDAQ following its June 12, 2026 IPO at approximately $1.75T; supplier notes should be read as public-market SpaceX ecosystem research, not as private-company proxy speculation only.

## Content-Preservation Checklist

| Required item | Status | Where to read it |
|---|---:|---|
| Original dashboard thesis | Yes | Source A; excerpted above. |
| Original chokepoint analysis | Yes | Dashboard snapshot and Source A. |
| Original SpaceX relationship | Yes | Relationship excerpts plus Source A / Source B. |
| Original verdict | Yes | Dashboard snapshot and Source A. |
| Bloomberg financial snapshot table | Source-preserved | Source B if present; no values invented. |
| Analyst / consensus estimates | Source-preserved | Source B if present; no values invented. |
| Supply-chain relationships | Source-preserved | Source B and, where present, Source A. |
| Recent news / July developments | Source-preserved | Source B plus any Source A update. |
| Technical / market data | Source-preserved | Source B if present; no values invented. |
| July 2026 Deep Research Update retained | Yes | Source A and/or Source B if present. |

## Section Index

### Dashboard report sections retained
- `# CRWV - CoreWeave, Inc.`
- `## Date: 2026-07-05`
- `## Score: 35/100`
- `## Chokepoint Tier: Commodity / Indirect (GPU Cloud, No Direct SpaceX Connection)`
- `### Thesis`
- `### SpaceX Relationship: UNVERIFIED (Possible GPU Cloud Customer, No Evidence)`
- `### Value Chain Position`
- `### Chokepoint Test`
- `### Quantitative Snapshot`
- `### Upstream/Downstream Map`
- `### Moat Analysis`
- `### Catalysts`
- `### Risks`
- `### Verdict: AVOID (High-Risk AI Infrastructure, Zero SpaceX Connection)`
- `### Source Trail`
- `## July 2026 Deep Research Update`
- `### Financial Data (Bloomberg Live)`
- `### Analyst Consensus`
- `### Supply Chain (Bloomberg)`
- `### Recent Developments`
- `### SpaceX Supply Chain Assessment`
- `## Recent Updates (July 2026)`

### Obsidian vault sections retained
- `# CRWV — Coreweave Inc-Cl A`
- `## Company Profile`
- `## SpaceX Supply-Chain Role`
- `## Financial Snapshot (Bloomberg, 2026-07-05)`
- `## Market & Technical`
- `## Analyst Estimates (Bloomberg Consensus)`
- `## Bloomberg Supply Chain`
- `## Recent News (Apr–Jul 2026)`
- `## Key Observations`
- `## Verdict`

## Practical Reading Guide

1. Start with the **Dashboard Scoring Snapshot** for the current dashboard stance and risk/reward classification.
2. Read **Source A** for the original SpaceX-specific chokepoint thesis, supplier dependence logic, catalyst/risk framing, and verdict language used by the dashboard.
3. Read **Source B** for the richer Bloomberg-style company fundamentals: price, market cap, margins, FCF, consensus rating, estimates, suppliers/customers/competitors, technical indicators, and recent news.
4. When the two sources differ, treat the dashboard verdict as the current website stance and the vault note as the supporting data appendix; do not discard either without a fresh research pass.
5. Preserve uncertainty labels (Confirmed / Probable / Speculated / Unverified) because SpaceX supplier disclosures are uneven and often based on teardowns, procurement traces, or management comments.

---

## Source A — Original Dashboard Report (Full, Preserved)

<!-- BEGIN_MERGED_DASHBOARD_SOURCE -->
# CRWV - CoreWeave, Inc.
## Date: 2026-07-05
## Score: 35/100
## Chokepoint Tier: Commodity / Indirect (GPU Cloud, No Direct SpaceX Connection)

### Thesis
CoreWeave is the leading GPU-focused cloud provider (AI hyperscaler) offering NVIDIA H100/B200 GPU instances for AI training and inference — primarily to AI labs, startups, and enterprises. CRWV went public in March 2025 and has since been a volatile AI infrastructure pure-play. The SpaceX connection is entirely speculative: SpaceX uses AI compute for CFD simulation, Starlink constellation management, and manufacturing QC — it's possible SpaceX uses CoreWeave GPU cloud alongside AWS/Azure/GCP, but there is ZERO public evidence. CoreWeave's primary customers are AI companies (Cohere, Mistral, Inflection), not aerospace. CRWV's massive capital expenditure and debt load make it a high-risk AI infrastructure bet, not a SpaceX supply chain play.

### SpaceX Relationship: UNVERIFIED (Possible GPU Cloud Customer, No Evidence)
- SpaceX's AI/ML workloads (CFD simulation, orbital mechanics, manufacturing QC) require GPU compute. SpaceX likely uses a mix of on-premise and cloud GPU resources.
- CoreWeave offers competitive NVIDIA GPU instances. SpaceX COULD be a customer. But there is no public disclosure, no case study, no press release.
- CoreWeave's known customers are AI companies, not aerospace. SpaceX would be an unusual customer fit.
- Even if SpaceX were a customer, it would be an arm's-length cloud compute transaction — zero supply chain integration.

### Value Chain Position
- **GPU Cloud Infrastructure**: 30+ data centers with 250,000+ NVIDIA GPUs (primarily H100, with B200 orders). Renting GPU compute by the hour.
- **Customer Base**: AI startups (Cohere, Mistral, Inflection), enterprises, and research institutions. Microsoft is both a major customer and a competitor.
- **Revenue Model**: Usage-based GPU rental. High capital intensity (GPUs cost $30-40K each). Funded by $12B+ in debt financing.
- **Key Differentiators**: GPU specialization (vs general-purpose cloud), InfiniBand networking for AI workloads, faster GPU availability than AWS/GCP.

### Chokepoint Test

| Question | Score | Rationale |
|----------|-------|-----------|
| Breakage | 1 | CoreWeave failure = GPU capacity reallocated. SpaceX uses multiple cloud providers. No operational impact. |
| Alternatives | 1 | AWS, Azure, GCP, Lambda Labs, Crusoe, on-premise DGX — all provide equivalent GPU compute. Perfect substitutes. |
| Qualification | 1 | Cloud compute is perfectly substitutable. No qualification needed. |
| COGS | 1 | If SpaceX uses CoreWeave, GPU compute spend is tiny fraction of SpaceX operating costs. |
| Capacity | 2 | CoreWeave's GPU capacity is impressive but SpaceX is not a priority customer (if a customer at all). |
| **Total** | **6/25** | |

### Quantitative Snapshot

| Metric | Value |
|--------|-------|
| Stock Price | ~$50-70 (highly volatile) |
| 52-Week Range | $35 - $95 |
| Market Cap | ~$20-30B |
| FY2025 Revenue | ~$2.5-3.5B (est.) |
| Revenue Growth | ~300%+ YoY |
| Gross Margin | ~60-65% |
| Net Income | Heavily negative (~$2B loss) |
| Total Debt | ~$12B+ |
| NVIDIA GPU Fleet | 250,000+ H100s |
| Data Centers | 30+ |
| Cash Flow | Heavily negative (GPU capex) |

### Upstream/Downstream Map
```
NVIDIA (GPUs) → CoreWeave (GPU cloud infrastructure)
                   ↓
         AI Startups (Cohere, Mistral, Inflection) + Enterprises
         [GPU compute rental — usage-based]
                   ↓
         [POSSIBLE but UNCONFIRMED: SpaceX GPU workloads]
         [AWS, Azure, GCP are alternative providers]
         [Zero supply chain integration even if SpaceX is a customer]
```

### Moat Analysis
- **Weak moat**: GPU cloud is infrastructure. AWS, Azure, GCP have more scale, lower cost of capital, and broader service portfolios. CoreWeave's first-mover advantage in GPU-specialized cloud is eroding as hyperscalers catch up.
- **Debt load is terrifying**: $12B+ in debt financing secured against NVIDIA GPUs as collateral. If GPU prices drop or utilization falls, this becomes a distressed debt situation.
- **Zero SpaceX moat**: Cloud compute is the most commoditized thing in tech. Even if SpaceX were a customer (unconfirmed), it generates no competitive advantage for CRWV.

### Catalysts
- NVIDIA B200 Blackwell GPU deployment
- Enterprise AI adoption (beyond startups)
- Sovereign AI cloud contracts
- Improved profitability as fleet matures
- Eventual FCF generation (currently deeply negative)

### Risks
- $12B+ debt load — potential financial distress
- Hyperscaler competition (AWS, Azure, GCP catching up on GPU capacity)
- NVIDIA GPU price depreciation (collateral risk)
- GPU oversupply risk as AI capex cycle matures
- Customer concentration (top customers represent large share of revenue)
- Potential inability to refinance debt

### Verdict: AVOID (High-Risk AI Infrastructure, Zero SpaceX Connection)
CoreWeave is a fascinating GPU cloud company riding the AI wave — but it has absolutely nothing to do with SpaceX. There is NO confirmed relationship, NO supply chain integration, and the debt load ($12B+) makes this a high-risk financial structure play. SpaceX exposure is purely speculative GPU cloud spend of immaterial magnitude. Do not confuse CRWV with a SpaceX-related investment.

### Source Trail
| Source | Date |
|--------|------|
| CoreWeave Q1 2026 Earnings | 2026-05 |
| CoreWeave S-1 / IPO Prospectus | 2025-03 |
| CoreWeave Investor Relations | 2025-2026 |
| GPU Cloud Market Analysis | 2025-2026 |

## July 2026 Deep Research Update

**Date:** 2026-07-05 | **Source:** Bloomberg Terminal (MCP) + Brave web

**SpaceX relationship:** THEMATIC (AI GPU cloud) — NOT a direct SpaceX supplier

### Financial Data (Bloomberg Live)
- **Price:** $81.75 | **Market Cap:** $44.76B
- **Revenue (TTM):** $5.13B | **Net Income:** $-1.17B
- **Gross / EBITDA / Oper Margin:** 43.4% / 60.5% / -0.9%
- **FCF:** $-7.25B | **Debt/EBITDA:** 9.3x | **Cash:** $3.16B
- **YTD:** +14.2% | **1-Yr:** -50.5% | **RSI:** 33.7 | **Beta:** 1.33

### Analyst Consensus
- **FY1 EPS:** $-3.35 | **FY2 EPS:** $-0.92 | **FY3 EPS:** $2.24
- **FY1 Revenue:** $12.68B | **FY1 EBITDA:** $7.39B
- **Rating:** Buy (4.10) | **Analysts:** 41 | **Target:** $141.49
- **Forward P/E:** FY1 N/A (loss) | FY2 N/A (loss)

### Supply Chain (Bloomberg)
- **Suppliers:** Nvidia (NVDA US Equity), Dell (DELL US Equity), Nokia (NOKIA FH Equity), Applied Digital (APLD US Equity), Core Scientific (CORZ US Equity)
- **Customers:** Microsoft (MSFT US Equity), Meta (META US Equity), Alphabet/Google (GOOGL US Equity), IBM (IBM US Equity), Cloudflare (NET US Equity)

### Recent Developments
- [CoreWeave (CRWV) Q1 earnings report 2026](https://www.cnbc.com/2026/05/07/coreweave-crwv-q1-earnings-report-2026.html) _(May 8, 2026)_
- [CoreWeave - CoreWeave Reports Strong First Quarter 2026 Results](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-First-Quarter-2026-Results/) _(May 7, 2026)_
- [CoreWeave, Inc. (CRWV) Stock Price, News, Quote & History - Yahoo Finance](https://finance.yahoo.com/quote/CRWV/) _(1 day ago)_
- [CoreWeave, Inc. (CRWV) Q1 FY2026 earnings call transcript](https://finance.yahoo.com/quote/CRWV/earnings/CRWV-Q1-2026-earnings_call-572324.html) _(May 7, 2026)_

### SpaceX Supply Chain Assessment
AI GPU-cloud thematic (not SpaceX). Massive backlog vs steep losses & leverage — high-beta AI-capex proxy.

---
## Recent Updates (July 2026)
**Market snapshot (Bloomberg, Jul 2026):** ~$82 | mkt cap ~$45B | YTD +14%, 1Y -50% (post-IPO volatility) | P/S ~6.7x | Consensus PT $141, rec 4.10/41 (large implied upside).

**Developments (Apr-Jul 2026):**
- **Q1 2026 (reported 2026-05-07): revenue backlog ~$99.4B** after **>$40B of new commitments** (strongest bookings quarter in company history); ~3.5 GW of total contracted power.
- FY2026 revenue guidance **maintained at $12-13B**; 2026 exit run-rate floor lifted to ~$18B.
- Backlog anchored by NVIDIA, Meta, Microsoft and OpenAI; ~36% expected to be recognized within 24 months.

**SpaceX relationship:** UNCHANGED — **UNVERIFIED**; thesis is AI GPU cloud with potential xAI demand. Notably, disclosed backlog concentration names NVIDIA/Meta/MSFT/OpenAI (xAI not explicitly cited). No direct SpaceX link.

**Verdict:** WATCH reaffirmed — hyperscale AI-cloud backlog is enormous, but leverage/concentration risk and a -50% 1Y drawdown keep it high-beta; not a SpaceX chokepoint.

*Sources: CoreWeave Q1 2026 (CNBC/CoreWeave IR/Seeking Alpha, 2026-05-07), Bloomberg reference data.*
<!-- END_MERGED_DASHBOARD_SOURCE -->

---

## Source B — Obsidian Vault / Bloomberg Deep Research Note (Full, Preserved)

<!-- BEGIN_MERGED_OBSIDIAN_SOURCE -->
---
ticker: CRWV
company: Coreweave Inc-Cl A
group: AI Compute / Cloud
spacex_relationship: THEMATIC (AI GPU cloud) — NOT a direct SpaceX supplier
batch: 3
date: 2026-07-05
tags: [research, spacex-supply-chain, batch3]
---

# CRWV — Coreweave Inc-Cl A
**Group:** AI Compute / Cloud  |  **SpaceX Relationship:** THEMATIC (AI GPU cloud) — NOT a direct SpaceX supplier  |  **Date:** 2026-07-05

## Company Profile
CoreWeave is a specialized 'AI hyperscaler' renting Nvidia GPU capacity to frontier labs and enterprises. Q1 2026 was its strongest bookings quarter ever, with revenue backlog approaching ~$99-100B (Nvidia, Microsoft, Meta, OpenAI) and >1GW of active power, targeting >1.7GW by year-end. Still deeply loss-making (heavy interest + capex).

## SpaceX Supply-Chain Role
**Classification:** Thematic / No SpaceX link

No confirmed SpaceX relationship. CRWV is an AI-compute thematic; any SpaceX/xAI adjacency (GPU capacity for xAI) is speculative and not in the disclosed customer set (Microsoft, Meta, Google, IBM, Cloudflare). Suppliers: Nvidia, Dell, Nokia, Applied Digital, Core Scientific.

## Financial Snapshot (Bloomberg, 2026-07-05)
| Metric | Value |
|--------|-------|
| Name / Ticker | COREWEAVE INC-CL A (CRWV) |
| Sector / Industry | Information Technology / IT Services |
| Domicile / Currency | US / USD |
| Price | $81.75 |
| Market Cap | $44.76B |
| Revenue (TTM) | $5.13B |
| Net Income (TTM) | $-1.17B |
| Gross / EBITDA / Oper Margin | 43.4% / 60.5% / -0.9% |
| Free Cash Flow | $-7.25B |
| Cash & ST Inv | $3.16B |
| Debt / EBITDA | 9.3x |
| P/E (trailing) / P/S / P/B | N/A / 6.7x / 9.1x |

## Market & Technical
| Metric | Value |
|--------|-------|
| YTD / 1-Yr | +14.2% / -50.5% |
| 3-Mo / 1-Mo | -0.6% / -18.6% |
| RSI (14d) | 33.7 |
| Volatility (30d) | 90.4% |
| Beta | 1.33 |
| Consensus Rating | Buy (4.10) (41 analysts) |
| Avg Target Price | $141.49 |

## Analyst Estimates (Bloomberg Consensus)
| Period | EPS (mean) | EPS (median) | Revenue | EBITDA | Fwd P/E |
|--------|-----------|--------------|---------|--------|---------|
| 1FY | $-3.35 | $-3.31 | $12.68B | $7.39B | N/A (loss) |
| 2FY | $-0.92 | $-1.09 | $25.15B | $15.80B | N/A (loss) |
| 3FY | $2.24 | $1.58 | $39.86B | $25.27B | 36.4x |

_4-week EPS revision: FY1 -0.096 · FY2 -0.110_

## Bloomberg Supply Chain
- **Suppliers:** Nvidia (NVDA US Equity), Dell (DELL US Equity), Nokia (NOKIA FH Equity), Applied Digital (APLD US Equity), Core Scientific (CORZ US Equity)
- **Customers:** Microsoft (MSFT US Equity), Meta (META US Equity), Alphabet/Google (GOOGL US Equity), IBM (IBM US Equity), Cloudflare (NET US Equity)
- **Competitors:** — (Bloomberg returned none)

## Recent News (Apr–Jul 2026)
- [CoreWeave (CRWV) Q1 earnings report 2026](https://www.cnbc.com/2026/05/07/coreweave-crwv-q1-earnings-report-2026.html) _(May 8, 2026)_
- [CoreWeave - CoreWeave Reports Strong First Quarter 2026 Results](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-First-Quarter-2026-Results/) _(May 7, 2026)_
- [CoreWeave, Inc. (CRWV) Stock Price, News, Quote & History - Yahoo Finance](https://finance.yahoo.com/quote/CRWV/) _(1 day ago)_
- [CoreWeave, Inc. (CRWV) Q1 FY2026 earnings call transcript](https://finance.yahoo.com/quote/CRWV/earnings/CRWV-Q1-2026-earnings_call-572324.html) _(May 7, 2026)_
- [CoreWeave Q1 FY 2026: Capacity Constraints Amid Accelerating AI Demand](https://futurumgroup.com/insights/coreweave-q1-fy-2026-capacity-constraints-amid-accelerating-ai-demand/) _(May 13, 2026)_
- [CoreWeave (CRWV) Secures $99 Billion Backlog With Nvidia, Meta, Microsoft And OpenAI](https://finance.yahoo.com/technology/ai/articles/coreweave-crwv-secures-99-billion-220613159.html) _(1 week ago)_

## Key Observations
1. Backlog ~$99B vs $5.1B TTM revenue — enormous contracted visibility, but concentration in a few mega-customers.
2. Not yet profitable: FY1 EPS -$3.35, FY2 -$0.92, turning positive only FY3 (+$2.24 → ~36x); FCF -$7.3B (capex-heavy buildout).
3. High leverage (Debt/EBITDA ~9x) funds the GPU/power buildout — financing structure is the key risk.
4. Down -51% over 1-yr but +14% YTD; RSI ~34 (oversold). Consensus Buy (4.10/5, 41 analysts), target ~$141 (~+73%).
5. SpaceX linkage is thematic (AI compute), not a launch/Starlink supply-chain relationship.

## Verdict
**AI GPU-cloud thematic (not SpaceX). Massive backlog vs steep losses & leverage — high-beta AI-capex proxy.**

---
*Data: Bloomberg MCP (reference / estimates / supply_chain) + Brave web search. Generated 2026-07-05 for SpaceX supply-chain deep research batch 3.*
<!-- END_MERGED_OBSIDIAN_SOURCE -->

---

## Merge Audit Trail

- Resolved ticker `CRWV` from vault directory `CRWV`.
- Wrote merged dashboard-facing report to `reports/CRWV.md`.
- Source A line count: 136.
- Source B line count: 82.
- Final merged line count: 363.
- No numeric fields were invented during merge; source data is preserved as written in the dashboard report and Obsidian note.
- If a section is missing in a source, the checklist marks it absent rather than fabricating content.
