# MU — Comprehensive SpaceX Supply-Chain Research Note

**Merged:** 2026-07-05  |  **Dashboard report path:** `reports/MU.md`  |  **Vault source:** `vault:04-Resources/Research/Companies/MU/MU-research.md`

> This report merges the dashboard-facing SpaceX supply-chain thesis with the richer Obsidian/Bloomberg research note. The full original dashboard report and the full vault note are preserved below so the website "Research note" view retains thesis, chokepoint scoring, SpaceX relationship, verdict, Bloomberg financial snapshot, estimates, supply-chain tables, news, and any July 2026 deep-research updates.

## Source Map

| Source | Path | Role in merged report |
|---|---|---|
| Dashboard report | `reports/MU.md` | Original website note: thesis, chokepoint analysis, SpaceX relationship, catalysts, risks, verdict. |
| Obsidian vault note | `vault:04-Resources/Research/Companies/MU/MU-research.md` | Bloomberg snapshot, analyst estimates, supply-chain relationships, recent news, technical data, and batch research context. |
| Dashboard data row | `results.tsv` ticker `MU` | Score, verdict, current catalyst, risk level, one-line dashboard summary. |

## Dashboard Scoring Snapshot (from `results.tsv`)

| Field | Dashboard Value |
|---|---|
| ticker | MU |
| chokepoint_score | 5 |
| chokepoint_tier | Commodity / Indirect |
| score | 22 |
| verdict | AVOID |
| price | 357.22 |
| target | 443 |
| upside | +24% |
| spacex_confirmed | Confirmed |
| catalyst | AI/HBM supercycle |
| risk_level | Low |
| one_liner | Confirmed eMMC flash in Starlink terminal but $3 commodity part; <0.03% of $58B rev; buy for AI not SpaceX |

## Integrated Thesis & Relationship Framing

### Dashboard thesis excerpt
> Micron is a confirmed supplier of eMMC NAND flash storage found in Starlink user terminals and routers. Starlink teardowns have identified Micron eMMC chips used for firmware storage and local caching in the terminal. However, this is a low-cost (~$3 per unit) commodity memory part with multiple alternatives (Samsung, SK Hynix, Kioxia, Western Digital). Any JEDEC-standard eMMC from any manufacturer would work. Micron has zero pricing power, zero design-in lock, and negligible revenue exposure. SpaceX's total eMMC spend is sub-$10M/year on Micron's $30B+ memory revenue base. This is a confirmed but economically meaningless relationship.

### Obsidian/Bloomberg thesis excerpt
> Memory up-cycle turbo-charged by HBM scarcity and AI-driven DRAM tightness. Record Q3 FY26 (margins ~80%+); HBM4 the next leg. Stock has re-rated violently (+241% YTD, +698% 1yr per Bloomberg) on the memory melt-up.

### SpaceX relationship excerpts

**Dashboard framing:**
> Starlink terminal teardowns have identified Micron eMMC NAND flash chips (MTFC series) in Starlink Gen1 and Gen2 terminals. These are standard JEDEC-compliant eMMC 5.1 parts used for:
> - Firmware/boot storage (~8-16GB)
> - Local data caching
> - Log storage
> Starlink could substitute Samsung eMMC, SK Hynix eMMC, or any other JEDEC-compliant eMMC with ZERO hardware or firmware changes. There is no Micron-specific feature lock-in. This is the definition of a commodity relationship.

**Vault framing:**
> DRAM/NAND + HBM maker; HBM feeds NVIDIA/AMD AI accelerators. No direct SpaceX link. Suppliers: ASML/Lam/AMAT/KLA; customers: NVIDIA, Foxconn, MSFT, Dell.

### Merged reading of the setup
- **Dashboard verdict:** AVOID with score 22/100 and chokepoint score 5.
- **Chokepoint tier:** Commodity / Indirect.
- **SpaceX confirmation status:** Confirmed.
- **Current catalyst:** AI/HBM supercycle.
- **Risk level:** Low.
- **Dashboard one-liner:** Confirmed eMMC flash in Starlink terminal but $3 commodity part; <0.03% of $58B rev; buy for AI not SpaceX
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
- `# MU - Micron Technology, Inc.`
- `## Date: 2026-07-05`
- `## Score: 22/100`
- `## Chokepoint Tier: Commodity / Indirect (Commodity Flash in Starlink Terminals)`
- `### Thesis`
- `### SpaceX Relationship: VERIFIED (Commodity Flash Memory, Teardown-Confirmed)`
- `### Value Chain Position`
- `### Chokepoint Test`
- `### Quantitative Snapshot`
- `### Upstream/Downstream Map`
- `### Moat Analysis`
- `### Catalysts`
- `### Risks`
- `### Verdict: AVOID (Confirmed but Meaningless SpaceX Relationship)`
- `### Source Trail`
- `## July 2026 Deep Research Update`
- `## Recent Updates (July 2026)`

### Obsidian vault sections retained
- `# MU — Micron Technology Inc`
- `## SpaceX Supply-Chain Relationship`
- `## Thesis`
- `## Bloomberg Snapshot (as of 2026-07-05)`
- `## Consensus Estimates`
- `## Supply Chain (Bloomberg)`
- `## July 2026 Developments`
- `## Catalysts`
- `## Risks`
- `## Verdict`
- `## Recent News`

## Practical Reading Guide

1. Start with the **Dashboard Scoring Snapshot** for the current dashboard stance and risk/reward classification.
2. Read **Source A** for the original SpaceX-specific chokepoint thesis, supplier dependence logic, catalyst/risk framing, and verdict language used by the dashboard.
3. Read **Source B** for the richer Bloomberg-style company fundamentals: price, market cap, margins, FCF, consensus rating, estimates, suppliers/customers/competitors, technical indicators, and recent news.
4. When the two sources differ, treat the dashboard verdict as the current website stance and the vault note as the supporting data appendix; do not discard either without a fresh research pass.
5. Preserve uncertainty labels (Confirmed / Probable / Speculated / Unverified) because SpaceX supplier disclosures are uneven and often based on teardowns, procurement traces, or management comments.

---

## Source A — Original Dashboard Report (Full, Preserved)

<!-- BEGIN_MERGED_DASHBOARD_SOURCE -->
# MU - Micron Technology, Inc.
## Date: 2026-07-05
## Score: 22/100
## Chokepoint Tier: Commodity / Indirect (Commodity Flash in Starlink Terminals)

### Thesis
Micron is a confirmed supplier of eMMC NAND flash storage found in Starlink user terminals and routers. Starlink teardowns have identified Micron eMMC chips used for firmware storage and local caching in the terminal. However, this is a low-cost (~$3 per unit) commodity memory part with multiple alternatives (Samsung, SK Hynix, Kioxia, Western Digital). Any JEDEC-standard eMMC from any manufacturer would work. Micron has zero pricing power, zero design-in lock, and negligible revenue exposure. SpaceX's total eMMC spend is sub-$10M/year on Micron's $30B+ memory revenue base. This is a confirmed but economically meaningless relationship.

### SpaceX Relationship: VERIFIED (Commodity Flash Memory, Teardown-Confirmed)
Starlink terminal teardowns have identified Micron eMMC NAND flash chips (MTFC series) in Starlink Gen1 and Gen2 terminals. These are standard JEDEC-compliant eMMC 5.1 parts used for:
- Firmware/boot storage (~8-16GB)
- Local data caching
- Log storage

Starlink could substitute Samsung eMMC, SK Hynix eMMC, or any other JEDEC-compliant eMMC with ZERO hardware or firmware changes. There is no Micron-specific feature lock-in. This is the definition of a commodity relationship.

### Value Chain Position
- **DRAM (~70% of revenue)**: HBM3E (AI memory), DDR5 (servers), LPDDR5 (mobile). HBM is Micron's strategic growth driver for AI. No Starlink relevance — HBM is for GPU-attached memory, not satellite terminals.
- **NAND (~30% of revenue)**: Enterprise SSDs, client SSDs, eMMC/UFS (mobile/embedded). Starlink uses ~$3 eMMC chips in this segment. eMMC is Micron's lowest-margin, most commoditized NAND product line.

### Chokepoint Test

| Question | Score | Rationale |
|----------|-------|-----------|
| Breakage | 1 | Micron eMMC shortage = Starlink swaps to Samsung/SK Hynix/Kioxia eMMC in weeks. Zero operational impact. |
| Alternatives | 1 | Samsung, SK Hynix, Kioxia, Western Digital all produce JEDEC-standard eMMC. Completely interchangeable. |
| Qualification | 1 | Standard JEDEC eMMC 5.1 — no aerospace qualification, no SpaceX-specific validation. Drop-in replacement. |
| COGS | 2 | ~$3 per Starlink terminal. On ~5M terminals/year, ~$15M total Starlink eMMC spend. <0.05% of Micron $30B+ revenue. |
| Capacity | 1 | eMMC is a mature, high-volume commodity. Capacity is never a constraint. |
| **Total** | **6/25** | |

### Quantitative Snapshot

| Metric | Value |
|--------|-------|
| Stock Price | ~$100-130 (volatile) |
| 52-Week Range | $75 - $160 |
| Market Cap | ~$110-140B |
| FY2025 Revenue | ~$30-35B |
| DRAM Revenue | ~$22-25B (70%) |
| NAND Revenue | ~$8-10B (30%) |
| HBM Revenue | ~$5-8B (surging) |
| Gross Margin | ~35-40% (cyclical) |
| Net Income | ~$5-8B |
| Free Cash Flow | ~$2-5B |
| CapEx | ~$10-12B |

### Upstream/Downstream Map
```
Raw Materials → Micron (DRAM + NAND manufacturing)
                   ├── HBM3E → NVIDIA, AMD (AI GPUs)
                   ├── DDR5 → Server/PC OEMs
                   ├── Enterprise SSD → Cloud/Hyperscalers
                   └── eMMC → STARLINK TERMINALS ($3/unit, commodity)
                        └── Also: Automotive, IoT, consumer devices
         [Starlink uses Micron's lowest-margin, most commoditized product]
         [Zero switching cost — any JEDEC eMMC works]
```

### Moat Analysis
- **Strong in HBM**: Micron's HBM3E is ~20% of the market and growing fast. HBM is a true duopoly with Samsung/SK Hynix, with complex thermal+interposer integration creating real switching costs.
- **Weak in eMMC/NAND**: Commodity memory. 6+ equivalent suppliers. Zero switching cost for Starlink.
- **SpaceX relationship is meaningless**: The only interesting part of Micron (HBM, AI memory) has ZERO overlap with SpaceX/Starlink.

### Catalysts
- HBM3E/HBM4 ramp for AI GPUs
- Memory cycle recovery (pricing upcycle)
- Data center SSD growth
- US CHIPS Act funding for Idaho/New York fabs

### Risks
- Memory cyclicality (boom/bust pricing)
- Samsung/SK Hynix HBM competition
- China memory self-sufficiency (CXMT)
- US-China export controls
- Commodity eMMC pricing pressure (irrelevant to SpaceX thesis)

### Verdict: AVOID (Confirmed but Meaningless SpaceX Relationship)
Micron is in Starlink terminals — technically confirmed. But it's a $3 commodity part with 5+ drop-in alternatives and zero switching cost. Micron's investment thesis is entirely about HBM and the AI memory cycle. The Starlink relationship is economically irrelevant (<$15M/year on $30B+ revenue). Do not buy Micron for SpaceX exposure. Buy it for the AI memory story.

### Source Trail
| Source | Date |
|--------|------|
| Micron Q2 FY2026 Earnings | 2026-03 |
| Micron 10-K FY2025 | 2025 |
| Starlink Terminal Teardown (Oleg Kutkov, Ken Shirriff) | 2024-2025 |
| Previous MU SpaceX Supply Chain Report (this dashboard) | 2026-03 |

## July 2026 Deep Research Update
*Updated 2026-07-05 — batch-2 deep research (Bloomberg MCP + web).*

**SpaceX relationship:** THEMATIC (AI memory / HBM) — not a SpaceX supplier

**Bloomberg snapshot (2026-07-05):** Price 975.56 · Mkt cap $1.10T · YTD +241.8% · 1-Yr +697.7% · Consensus Strong Buy (4.79) (57 analysts) · Avg target 1,569.35 · GM 39.8% · FCF $1.67B

**Key July 2026 developments:**
- Record Q3 FY26 (24-Jun); HBM4 supply + NVIDIA allocation in focus; DRAM pricing tight.
- CN sell-side: memory H1 earnings visibility strong; DRAM/HBM capacity race (Korea $800T AI-infra plan; SK Hynix/Samsung mega-capex).
- Consensus STRONG BUY (rec 4.79/5, 57 analysts), avg target ~$1,569 vs ~$976 spot.

**Verdict:** BUY-but-late-cycle — powerful AI-memory cycle; watch for cycle-top signals. Thematic, not SpaceX.

**Full research note:** `04-Resources/Research/Companies/MU/MU-research.md` (Obsidian vault)

---

---

## Recent Updates (July 2026)
**Market snapshot (Bloomberg, Jul 2026):** ~$976 (report's ~$357 snapshot is badly stale) | mkt cap ~$1.10T | YTD +242%, 1Y +698% | PE ~22x, P/S ~12x | GM 40%, OM 26% | Consensus PT $1,569, rec 4.79/57.

**Developments (Apr-Jul 2026):**
- **Fiscal Q3 2026 (reported 2026-06-24): RECORD revenue $41.46B** (vs $23.86B prior quarter and $9.30B a year ago); GAAP net income $28.24B ($24.67/dil. share); non-GAAP NI $28.86B; operating cash flow $25.39B.
- DRAM, NAND and **HBM all hit new highs**; HBM4 ramp and NVIDIA allocation are the swing factors; customer supply agreements provide price premiums as bit costs rise.

**SpaceX relationship:** UNCHANGED — confirmed eMMC/NAND flash in the Starlink terminal, but a ~$3 commodity part. With memory revenue exploding on the AI/HBM supercycle, SpaceX exposure is now an even smaller rounding error (<0.01% of revenue).

**Verdict:** AVOID *as a SpaceX play* reaffirmed — MU is an AI/HBM story, not a SpaceX supply-chain chokepoint.

*Sources: Micron IR Q3 FY2026 (2026-06-24), CNBC (2026-06-24), Bloomberg reference data.*
<!-- END_MERGED_DASHBOARD_SOURCE -->

---

## Source B — Obsidian Vault / Bloomberg Deep Research Note (Full, Preserved)

<!-- BEGIN_MERGED_OBSIDIAN_SOURCE -->
---
ticker: MU
company: Micron Technology Inc
group: AI Infrastructure / Memory
spacex_relationship: THEMATIC (AI memory / HBM) — not a SpaceX supplier
batch: 2
date: 2026-07-05
tags: [research, spacex-supply-chain, batch2]
---

# MU — Micron Technology Inc
**Group:** AI Infrastructure / Memory  |  **SpaceX Relationship:** THEMATIC (AI memory / HBM) — not a SpaceX supplier  |  **Date:** 2026-07-05

## SpaceX Supply-Chain Relationship
DRAM/NAND + HBM maker; HBM feeds NVIDIA/AMD AI accelerators. No direct SpaceX link. Suppliers: ASML/Lam/AMAT/KLA; customers: NVIDIA, Foxconn, MSFT, Dell.

## Thesis
Memory up-cycle turbo-charged by HBM scarcity and AI-driven DRAM tightness. Record Q3 FY26 (margins ~80%+); HBM4 the next leg. Stock has re-rated violently (+241% YTD, +698% 1yr per Bloomberg) on the memory melt-up.

## Bloomberg Snapshot (as of 2026-07-05)
| Metric | Value |
|--------|-------|
| Name / Ticker | MICRON TECHNOLOGY INC (MU) |
| Sector / Industry | Information Technology / Semiconductors & Semiconductor |
| Price | 975.56 |
| Market Cap | $1.10T |
| YTD / 1-Yr | +241.8% / +697.7% |
| Revenue (TTM) | $37.38B |
| Net Income | $8.54B |
| Gross / Oper Margin | 39.8% / 26.1% |
| Free Cash Flow | $1.67B |
| Cash & ST Inv | $11,936.0 |
| P/E / P/S | 21.9 / 12.2 |
| Consensus Rating | Strong Buy (4.79) (57 analysts) |
| Avg Target Price | 1,569.35 |
| RSI (14d) | 48.5 |
| 30D Volatility | 128.5 |


## Consensus Estimates
| Period | EPS | Revenue |
|--------|-----|--------|
| FY1 | 73.150 | $129.72B |
| FY2 | 152.161 | $248.96B |
| FY3 | 167.428 | $279.22B |


## Supply Chain (Bloomberg)
- **Suppliers:** ASML (ASML NA), Lam Research (LRCX US), Applied Materials (AMAT US), KLA (KLAC US), Powertech (6239 TT)
- **Customers:** NVDA US, WPG (3702 TT), Lenovo (992 HK), Microsoft (MSFT US), Dell (DELL US)
- **Competitors:** —


## July 2026 Developments
- Record Q3 FY26 (24-Jun); HBM4 supply + NVIDIA allocation in focus; DRAM pricing tight.
- CN sell-side: memory H1 earnings visibility strong; DRAM/HBM capacity race (Korea $800T AI-infra plan; SK Hynix/Samsung mega-capex).
- Consensus STRONG BUY (rec 4.79/5, 57 analysts), avg target ~$1,569 vs ~$976 spot.

## Catalysts
- HBM4 ramp + AI-memory allocation
- DRAM/NAND pricing cycle
- Data-center + AI-PC/phone memory content growth

## Risks
- Memory is cyclical — the re-rating could reverse hard
- Supply additions (Korea mega-capex) could over-shoot
- Capital intensity

## Verdict
**BUY-but-late-cycle — powerful AI-memory cycle; watch for cycle-top signals. Thematic, not SpaceX.**

## Recent News
- [Micron Technology, Inc. Reports Record Results for the Third Quarter of Fiscal 2026 | Micron Technology](https://investors.micron.com/news-releases/news-release-details/micron-technology-inc-reports-record-results-third-quarter) _(2 weeks ago)_
- [Micron Q3 earnings: record margins and HBM4 in focus | IG International](https://www.ig.com/en/news-and-trade-ideas/micron-q3-fy2026-earnings-preview-260623) _(2 weeks ago)_
- [Financial results - Micron Investor Relations](https://investors.micron.com/static-files/530bd7ed-a8c8-4687-af4a-8c129f740e09)
- [Micron Technology, Inc. (MU) Stock Price, News, Quote & History - Yahoo Finance](https://finance.yahoo.com/quote/MU/) _(14 hours ago)_
- [Micron: A look at Memory ahead of earnings | S&P Global](https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/06/micron-a-look-at-memory-ahead-of-earning) _(3 weeks ago)_

---
*Data: Bloomberg MCP (reference / estimates / supply_chain) + web search. Generated 2026-07-05 for SpaceX supply-chain deep research batch 2.*
<!-- END_MERGED_OBSIDIAN_SOURCE -->

---

## Merge Audit Trail

- Resolved ticker `MU` from vault directory `MU`.
- Wrote merged dashboard-facing report to `reports/MU.md`.
- Source A line count: 120.
- Source B line count: 80.
- Final merged line count: 342.
- No numeric fields were invented during merge; source data is preserved as written in the dashboard report and Obsidian note.
- If a section is missing in a source, the checklist marks it absent rather than fabricating content.
