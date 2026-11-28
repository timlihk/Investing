# TSM — Comprehensive SpaceX Supply-Chain Research Note

**Merged:** 2026-07-05  |  **Dashboard report path:** `reports/TSM.md`  |  **Vault source:** `vault:04-Resources/Research/Companies/TSM/TSM-research.md`

> This report merges the dashboard-facing SpaceX supply-chain thesis with the richer Obsidian/Bloomberg research note. The full original dashboard report and the full vault note are preserved below so the website "Research note" view retains thesis, chokepoint scoring, SpaceX relationship, verdict, Bloomberg financial snapshot, estimates, supply-chain tables, news, and any July 2026 deep-research updates.

## Source Map

| Source | Path | Role in merged report |
|---|---|---|
| Dashboard report | `reports/TSM.md` | Original website note: thesis, chokepoint analysis, SpaceX relationship, catalysts, risks, verdict. |
| Obsidian vault note | `vault:04-Resources/Research/Companies/TSM/TSM-research.md` | Bloomberg snapshot, analyst estimates, supply-chain relationships, recent news, technical data, and batch research context. |
| Dashboard data row | `results.tsv` ticker `TSM` | Score, verdict, current catalyst, risk level, one-line dashboard summary. |

## Dashboard Scoring Snapshot (from `results.tsv`)

| Field | Dashboard Value |
|---|---|
| ticker | TSM |
| chokepoint_score | 18 |
| chokepoint_tier | Monopoly / Critical |
| score | 82 |
| verdict | BUY |
| price | 468.43 |
| target | N/A |
| upside | N/A |
| spacex_confirmed | Verified |
| catalyst | 3nm ramp; CoWoS capacity expansion; AI chip demand |
| risk_level | Low |
| one_liner | World's largest foundry; manufactures NVIDIA GPUs + Broadcom ASICs; 3nm/5nm |

## Integrated Thesis & Relationship Framing

### Dashboard thesis excerpt
> TSMC manufactures virtually every advanced chip in the world — including the silicon that goes into Starlink terminals, SpaceX avionics, and potentially Starship flight computers. Every confirmed Starlink chip supplier (STMicro, AMD, MediaTek, Texas Instruments) uses TSMC as their primary foundry. STMicro's custom beamforming ASIC for Starlink is fabbed at TSMC; AMD's Versal FPGA is TSMC 7nm; MediaTek's MT7629 SoC is TSMC. TSMC is the ultimate upstream chokepoint — if TSMC stops producing, every Starlink terminal on Earth cannot be manufactured. However, SpaceX's chip spend through TSMC is microscopic relative to TSMC's $90B+ revenue (Apple alone is ~25% of TSMC revenue), making SpaceX an immaterial customer for TSMC.

### Obsidian/Bloomberg thesis excerpt
> Indispensable leading-edge foundry monopoly (3nm/2nm) with pricing power. 2026 capex $52-56B on 2nm/3nm + advanced packaging (CoWoS). Structural AI + advanced-node demand; ~60% gross margin.

### SpaceX relationship excerpts

**Dashboard framing:**
> TSMC does NOT have a confirmed direct commercial agreement with SpaceX. However, TSMC manufactures chips for every semiconductor company that IS confirmed in the Starlink supply chain: STMicro (beamforming ASIC), AMD/Xilinx (Versal FPGA), MediaTek (WiFi SoC), Texas Instruments (power ICs), and others. This makes TSMC a verified 2nd-degree supplier — SpaceX buys chips from chip companies who buy wafers from TSMC. The relationship is indirect but structurally unavoidable: there is no alternative to TSMC for <7nm advanced node manufacturing at scale.

**Vault framing:**
> The foundry that fabricates the advanced chips (STMicro, Broadcom, NVIDIA silicon) ultimately used across Starlink terminals, satellites, and AI infrastructure. Not a direct SpaceX supplier but the base of the entire silicon stack. Asian ticker — AlphaEngine (Chinese) coverage pulled.

### Merged reading of the setup
- **Dashboard verdict:** BUY with score 82/100 and chokepoint score 18.
- **Chokepoint tier:** Monopoly / Critical.
- **SpaceX confirmation status:** Verified.
- **Current catalyst:** 3nm ramp; CoWoS capacity expansion; AI chip demand.
- **Risk level:** Low.
- **Dashboard one-liner:** World's largest foundry; manufactures NVIDIA GPUs + Broadcom ASICs; 3nm/5nm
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
- `# TSM - Taiwan Semiconductor Manufacturing Company Ltd.`
- `## Date: 2026-07-05`
- `## Score: 82/100`
- `## Chokepoint Tier: Monopoly / Critical (Advanced Node Manufacturing for ALL SpaceX Chips)`
- `### Thesis`
- `### SpaceX Relationship: VERIFIED (Upstream Foundry — 2nd-Degree Supplier)`
- `### Value Chain Position`
- `### Chokepoint Test`
- `### Quantitative Snapshot`
- `### Upstream/Downstream Map`
- `### Moat Analysis`
- `### Catalysts`
- `### Risks`
- `### Verdict: HOLD (Upstream Monopoly, Immaterial SpaceX Exposure)`
- `### Source Trail`
- `## July 2026 Deep Research Update`
- `## Recent Updates (July 2026)`

### Obsidian vault sections retained
- `# TSM — Taiwan Semiconductor (TSMC)`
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
# TSM - Taiwan Semiconductor Manufacturing Company Ltd.
## Date: 2026-07-05
## Score: 82/100
## Chokepoint Tier: Monopoly / Critical (Advanced Node Manufacturing for ALL SpaceX Chips)

### Thesis
TSMC manufactures virtually every advanced chip in the world — including the silicon that goes into Starlink terminals, SpaceX avionics, and potentially Starship flight computers. Every confirmed Starlink chip supplier (STMicro, AMD, MediaTek, Texas Instruments) uses TSMC as their primary foundry. STMicro's custom beamforming ASIC for Starlink is fabbed at TSMC; AMD's Versal FPGA is TSMC 7nm; MediaTek's MT7629 SoC is TSMC. TSMC is the ultimate upstream chokepoint — if TSMC stops producing, every Starlink terminal on Earth cannot be manufactured. However, SpaceX's chip spend through TSMC is microscopic relative to TSMC's $90B+ revenue (Apple alone is ~25% of TSMC revenue), making SpaceX an immaterial customer for TSMC.

### SpaceX Relationship: VERIFIED (Upstream Foundry — 2nd-Degree Supplier)
TSMC does NOT have a confirmed direct commercial agreement with SpaceX. However, TSMC manufactures chips for every semiconductor company that IS confirmed in the Starlink supply chain: STMicro (beamforming ASIC), AMD/Xilinx (Versal FPGA), MediaTek (WiFi SoC), Texas Instruments (power ICs), and others. This makes TSMC a verified 2nd-degree supplier — SpaceX buys chips from chip companies who buy wafers from TSMC. The relationship is indirect but structurally unavoidable: there is no alternative to TSMC for <7nm advanced node manufacturing at scale.

### Value Chain Position
- **Advanced Nodes (<7nm) — ~65% of revenue**: 3nm (N3), 5nm (N5), 7nm (N7). Used by Apple, NVIDIA, AMD, Qualcomm, MediaTek. Starlink chips use N7 and N5.
- **Mature Nodes (7nm+) — ~35%**: 16nm, 28nm, 40nm+. Power management, RF, automotive. Some Starlink power ICs.
- **Packaging (CoWoS, InFO)**: Advanced packaging for AI chips. Not directly relevant to SpaceX.
- **Customer Concentration**: Apple ~25%, NVIDIA ~10%, AMD ~7%, Qualcomm ~5%, MediaTek ~5%. SpaceX through its suppliers = <<1%.

### Chokepoint Test

| Question | Score | Rationale |
|----------|-------|-----------|
| Breakage | 5 | TSMC Taiwan disruption (geopolitical) = global chip famine. Every Starlink chip supplier stops production. SpaceX cannot make Starlink terminals. Catastrophic chokepoint. |
| Alternatives | 2 | Samsung Foundry (limited capacity, inferior yields at 3nm/5nm), Intel Foundry (years behind). For mature nodes, there are alternatives. For advanced nodes (<7nm), TSMC is effectively a monopoly. |
| Qualification | 5 | Semiconductor process qualification takes 6-24 months per node. SpaceX (through STMicro/AMD) is qualified on TSMC N7/N5. Switching to Samsung would require full re-qualification. |
| COGS | 1 | TSMC wafer cost is a large fraction of Starlink chip BOM but infinitesimal fraction of SpaceX's total spend. TSMC doesn't need SpaceX. |
| Capacity | 5 | TSMC advanced node capacity allocation determines global chip supply. SpaceX competes with Apple, NVIDIA, AMD for wafer allocation. |
| **Total** | **18/25** | |

### Quantitative Snapshot

| Metric | Value |
|--------|-------|
| Stock Price | ~$170-200 (ADR) |
| 52-Week Range | $130 - $220 |
| Market Cap | ~$900B-1.1T |
| FY2025 Revenue | ~$90B (NT$2.9T) |
| Revenue Growth | ~25-30% YoY |
| Gross Margin | ~58-60% |
| Operating Margin | ~48-50% |
| Net Income | ~$40B |
| Free Cash Flow | ~$30B+ |
| CapEx | ~$35-40B |
| Advanced Node Share | ~65% of revenue |

### Upstream/Downstream Map
```
ASML (EUV lithography) → TSMC (wafer fabrication)
                           ├── Apple (A-series, M-series) → iPhones, Macs
                           ├── NVIDIA (H100, B200) → AI Data Centers
                           ├── AMD (Versal FPGA, EPYC) → Servers, Starlink V2
                           ├── STMicro (beamforming ASIC) → STARLINK TERMINALS
                           ├── MediaTek (MT7629 SoC) → STARLINK ROUTERS
                           ├── Qualcomm (Snapdragon, X105) → Phones + D2C
                           └── Texas Instruments (power ICs) → STARLINK POWER
         [TSMC is the 2nd-degree upstream chokepoint for ALL Starlink silicon]
         [SpaceX dependency is structural but TSMC exposure is negligible]
```

### Moat Analysis
- **Extraordinary manufacturing moat**: TSMC's advanced node monopoly (<7nm) is the most important industrial moat in the world. $40B annual capex, 30+ years of accumulated process knowledge, ASML EUV exclusivity. Competitors are 1-3 generations behind.
- **SpaceX relationship is 2nd-degree**: TSMC doesn't even know which wafers end up in Starlink terminals. SpaceX is a rounding error in TSMC's customer mix.
- **Geopolitical risk is the real chokepoint**: Taiwan Strait conflict = TSMC offline = global chip supply halted. This would affect SpaceX far more than any SpaceX-specific risk affects TSMC.

### Catalysts
- N2 (2nm) ramp in 2025-2026
- AI-driven wafer demand growth (NVIDIA, AMD, custom ASICs)
- Arizona/Japan fab de-risking from Taiwan concentration
- Intel foundry outsourcing
- Advanced packaging (CoWoS) capacity expansion

### Risks
- Taiwan Strait geopolitical risk (existential)
- US export controls limiting China revenue
- Samsung/Intel foundry competitive catch-up
- Cyclical semiconductor demand
- Arizona fab cost/political risk

### Verdict: HOLD (Upstream Monopoly, Immaterial SpaceX Exposure)
TSMC is the single most important chokepoint in the SpaceX chip supply chain — all Starlink silicon flows through TSMC's fabs. This is a structural, unavoidable dependency. However, the relationship is 2nd-degree (SpaceX → STMicro/AMD/MediaTek → TSMC) and SpaceX's total wafer demand is <<0.01% of TSMC revenue. TSMC is a phenomenal company whose moat extends to every advanced semiconductor user on Earth, including SpaceX. But it is not a SpaceX-specific investment. Buy TSMC for AI and global semiconductor dominance.

### Source Trail
| Source | Date |
|--------|------|
| TSMC Q1 2026 Earnings | 2026-04 |
| TSMC 20-F FY2025 | 2025 |
| Starlink Terminal Teardown Analyses | 2024-2026 |
| STMicro Starlink Partnership | 2024-2025 |
| Semiconductor Industry Analysis | 2025-2026 |

## July 2026 Deep Research Update
*Updated 2026-07-05 — batch-2 deep research (Bloomberg MCP + web).*

**SpaceX relationship:** DEEP-UPSTREAM ENABLER (foundry) — indirect via chips in Starlink/space hardware

**Bloomberg snapshot (2026-07-05):** Price 2,445.00 · Mkt cap $63.40T · YTD +57.7% · 1-Yr +125.3% · Consensus Strong Buy (4.93) (40 analysts) · Avg target 2,874.15 · GM 59.9% · FCF $1.09T

**Key July 2026 developments:**
- 2026 capex guided $52-56B focused on 2nm/3nm + advanced packaging; monthly revenue at records.
- CN sell-side (5-Jul): TSMC raising all ≤7nm advanced-node pricing 5-10% — margin-accretive, confirms tight leading-edge supply.
- Consensus STRONG BUY (rec 4.9/5, 29 analysts), avg target ~$478 vs ~$434 ADR; +85% 1yr.

**Verdict:** BUY (core foundry) — the silicon base of the whole stack; strategic, not a direct SpaceX supplier.

**Full research note:** `04-Resources/Research/Companies/TSM/TSM-research.md` (Obsidian vault)

---

---

## Recent Updates (July 2026)
**Market snapshot (Bloomberg, Jul 2026):** ~$434 (ADR) | mkt cap ~$2.25T | YTD +43%, 1Y +85% | GM 60%, OM 51% | Consensus PT $478, rec 4.90/29 (near-unanimous buy).

**Developments (Apr-Jul 2026):**
- **Q1 2026 revenue +40.6% YoY**; GM 66.2%, OM 58.1%, NM 50.5%.
- **Q2 2026 guidance $39.0-40.2B** (~+10% QoQ) on continued AI demand.
- **Raised FY2026 revenue forecast and capex** (Reuters, 2026-04-16) to chase "insatiable" AI-chip demand; Arizona expansion continuing.
- **N2 (2nm) ramp** begins diluting gross margin ~2-3% in 2H 2026 (initial-yield drag), but pricing power intact.

**SpaceX relationship:** UNCHANGED — TSMC fabricates the **NVIDIA GPUs (xAI training) and Broadcom/Marvell ASICs** that underpin the Starlink/xAI compute stack; indirect but critical foundry monopoly. Monopoly/critical tier reaffirmed.

**Verdict:** BUY reaffirmed — dominant AI foundry; the SpaceX/Starlink link is indirect (via NVDA/AVGO/MRVL silicon), the core thesis is advanced-node monopoly.

*Sources: TSMC Q1 2026 earnings (Manufacturing Dive/Investing.com, 2026-04), Reuters (2026-04-16), Bloomberg reference data.*
<!-- END_MERGED_DASHBOARD_SOURCE -->

---

## Source B — Obsidian Vault / Bloomberg Deep Research Note (Full, Preserved)

<!-- BEGIN_MERGED_OBSIDIAN_SOURCE -->
---
ticker: TSM
company: Taiwan Semiconductor (TSMC)
group: AI Infrastructure / Foundry
spacex_relationship: DEEP-UPSTREAM ENABLER (foundry) — indirect via chips in Starlink/space hardware
batch: 2
date: 2026-07-05
tags: [research, spacex-supply-chain, batch2]
---

# TSM — Taiwan Semiconductor (TSMC)
**Group:** AI Infrastructure / Foundry  |  **SpaceX Relationship:** DEEP-UPSTREAM ENABLER (foundry) — indirect via chips in Starlink/space hardware  |  **Date:** 2026-07-05

## SpaceX Supply-Chain Relationship
The foundry that fabricates the advanced chips (STMicro, Broadcom, NVIDIA silicon) ultimately used across Starlink terminals, satellites, and AI infrastructure. Not a direct SpaceX supplier but the base of the entire silicon stack. Asian ticker — AlphaEngine (Chinese) coverage pulled.

## Thesis
Indispensable leading-edge foundry monopoly (3nm/2nm) with pricing power. 2026 capex $52-56B on 2nm/3nm + advanced packaging (CoWoS). Structural AI + advanced-node demand; ~60% gross margin.

## Bloomberg Snapshot (as of 2026-07-05)
| Metric | Value |
|--------|-------|
| Name / Ticker | TAIWAN SEMICONDUCTOR MANUFAC (TSM) |
| Sector / Industry | Information Technology / Semiconductors & Semiconductor |
| Price | 2,445.00 |
| Market Cap | $63.40T |
| YTD / 1-Yr | +57.7% / +125.3% |
| Revenue (TTM) | $3.81T |
| Net Income | $1.72T |
| Gross / Oper Margin | 59.9% / 50.8% |
| Free Cash Flow | $1.09T |
| Cash & ST Inv | $3.07M |
| P/E / P/S | 32.9 / 15.4 |
| Consensus Rating | Strong Buy (4.93) (40 analysts) |
| Avg Target Price | 2,874.15 |
| RSI (14d) | 57.0 |
| 30D Volatility | 32.7 |


## Consensus Estimates
| Period | EPS | Revenue |
|--------|-----|--------|
| FY1 | 99.381 | $5.22T |
| FY2 | 127.222 | $6.72T |
| FY3 | 157.496 | $8.31T |


## Supply Chain (Bloomberg)
- **Suppliers:** ASML (ASML NA), Applied Materials (AMAT US), Lam Research (LRCX US), KLA (KLAC US), Tokyo Electron (8035 JP)
- **Customers:** NVDA US, Apple (AAPL US), AMD (AMD US), Qualcomm (QCOM US), AVGO US
- **Competitors:** —


## July 2026 Developments
- 2026 capex guided $52-56B focused on 2nm/3nm + advanced packaging; monthly revenue at records.
- CN sell-side (5-Jul): TSMC raising all ≤7nm advanced-node pricing 5-10% — margin-accretive, confirms tight leading-edge supply.
- Consensus STRONG BUY (rec 4.9/5, 29 analysts), avg target ~$478 vs ~$434 ADR; +85% 1yr.

## Catalysts
- 2nm (N2) ramp 2026 + Arizona fab progress
- CoWoS advanced-packaging capacity (HBM/AI)
- Advanced-node price increases flowing through

## Risks
- Taiwan geopolitical concentration risk
- AI-capex cyclicality
- FX (NT$) and overseas-fab margin dilution

## Verdict
**BUY (core foundry) — the silicon base of the whole stack; strategic, not a direct SpaceX supplier.**

## Recent News
- [TSMC 2026 Q1 Quarterly Results - Taiwan Semiconductor Manufacturing Company Limited](https://investor.tsmc.com/english/quarterly-results/2026/q1) _(April 17, 2026)_
- [TSMC (NYSE: TSM) posts 2025 growth surge and expands advanced fabs worldwide](https://www.stocktitan.net/sec-filings/TSM/20-f-taiwan-semiconductor-manufacturing-co-ltd-files-annual-report-fo-e7792df70159.html) _(April 16, 2026)_
- [Annual Reports - Taiwan Semiconductor Manufacturing Company Limited](https://investor.tsmc.com/english/annual-reports)
- [TSMC 2026 Q2 Quarterly Results - Taiwan Semiconductor Manufacturing Company Limited](https://investor.tsmc.com/english/quarterly-results/2026/q2) _(1 week ago)_
- [TSMC 2026 monthly revenue - Taiwan Semiconductor Manufacturing Company Limited](https://investor.tsmc.com/english/monthly-revenue/2026) _(4 weeks ago)_

---
*Data: Bloomberg MCP (reference / estimates / supply_chain) + web search. Generated 2026-07-05 for SpaceX supply-chain deep research batch 2.*
<!-- END_MERGED_OBSIDIAN_SOURCE -->

---

## Merge Audit Trail

- Resolved ticker `TSM` from vault directory `TSM`.
- Wrote merged dashboard-facing report to `reports/TSM.md`.
- Source A line count: 123.
- Source B line count: 80.
- Final merged line count: 341.
- No numeric fields were invented during merge; source data is preserved as written in the dashboard report and Obsidian note.
- If a section is missing in a source, the checklist marks it absent rather than fabricating content.
