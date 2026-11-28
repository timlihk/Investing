# AVGO — Comprehensive SpaceX Supply-Chain Research Note

**Merged:** 2026-07-05  |  **Dashboard report path:** `reports/AVGO.md`  |  **Vault source:** `vault:04-Resources/Research/Companies/AVGO/AVGO-research.md`

> This report merges the dashboard-facing SpaceX supply-chain thesis with the richer Obsidian/Bloomberg research note. The full original dashboard report and the full vault note are preserved below so the website "Research note" view retains thesis, chokepoint scoring, SpaceX relationship, verdict, Bloomberg financial snapshot, estimates, supply-chain tables, news, and any July 2026 deep-research updates.

## Source Map

| Source | Path | Role in merged report |
|---|---|---|
| Dashboard report | `reports/AVGO.md` | Original website note: thesis, chokepoint analysis, SpaceX relationship, catalysts, risks, verdict. |
| Obsidian vault note | `vault:04-Resources/Research/Companies/AVGO/AVGO-research.md` | Bloomberg snapshot, analyst estimates, supply-chain relationships, recent news, technical data, and batch research context. |
| Dashboard data row | `results.tsv` ticker `AVGO` | Score, verdict, current catalyst, risk level, one-line dashboard summary. |

## Dashboard Scoring Snapshot (from `results.tsv`)

| Field | Dashboard Value |
|---|---|
| ticker | AVGO |
| chokepoint_score | 4 |
| chokepoint_tier | Commodity / Indirect |
| score | 15 |
| verdict | AVOID |
| price | 306 |
| target | N/A |
| upside | N/A |
| spacex_confirmed | Unverified |
| catalyst | AI custom silicon |
| risk_level | Low |
| one_liner | Wrong chip company — Starlink's confirmed partner is STMicro not Broadcom; zero verified Starlink exposure |

## Integrated Thesis & Relationship Framing

### Dashboard thesis excerpt
> Broadcom is a semiconductor and infrastructure software giant with dominant positions in networking (Tomahawk/Jericho switches), custom ASICs (Google TPU, Meta), and wireless (iPhone RF). Despite Broadcom's dominance in satellite-adjacent silicon (WiFi 7, custom ASIC capability), there is ZERO verified Starlink or SpaceX exposure. The confirmed Starlink chip partner is STMicroelectronics (custom beamforming ASIC, RF front-end), not Broadcom. Broadcom has never been cited in any Starlink teardown, FCC filing, or credible report. Market participants occasionally confuse Broadcom's satellite broadband chips (used by Viasat, HughesNet) with Starlink — this is incorrect.

### Obsidian/Bloomberg thesis excerpt
> Dual engine of AI custom-silicon (+networking) and sticky infrastructure software. AI revenue compounding triple-digits; multiple re-rating underway. ~55x P/E prices durable AI ASIC share gains.

### SpaceX relationship excerpts

**Dashboard framing:**
> The previous AVGO report in this dashboard concluded the same: "Wrong chip company — Starlink's confirmed partner is STMicro not Broadcom; zero verified Starlink exposure." This conclusion stands. Broadcom's satellite communication chips serve legacy GEO satellite broadband (Viasat, HughesNet), not LEO constellations. Starlink uses a vertically integrated chipset designed with STMicro, AMD (FPGA), and MediaTek (SoC). No Broadcom silicon has been found in any Starlink teardown.

**Vault framing:**
> Custom AI ASIC + networking + VMware software. Enables hyperscaler in-house accelerators (Google TPU) and AI networking — the 'second source' to NVIDIA. No direct SpaceX link. Suppliers: TSMC, ASE, Flex; customers: Google, Apple, Meta.

### Merged reading of the setup
- **Dashboard verdict:** AVOID with score 15/100 and chokepoint score 4.
- **Chokepoint tier:** Commodity / Indirect.
- **SpaceX confirmation status:** Unverified.
- **Current catalyst:** AI custom silicon.
- **Risk level:** Low.
- **Dashboard one-liner:** Wrong chip company — Starlink's confirmed partner is STMicro not Broadcom; zero verified Starlink exposure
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
- `# AVGO - Broadcom Inc.`
- `## Date: 2026-07-05`
- `## Score: 15/100`
- `## Chokepoint Tier: Commodity / Indirect (Wrong Chip Company for Starlink)`
- `### Thesis`
- `### SpaceX Relationship: UNVERIFIED (Zero Confirmed Starlink Exposure)`
- `### Value Chain Position`
- `### Chokepoint Test`
- `### Quantitative Snapshot`
- `### Upstream/Downstream Map`
- `### Moat Analysis`
- `### Catalysts`
- `### Risks`
- `### Verdict: AVOID (Wrong Chip Company — Zero SpaceX Exposure)`
- `### Source Trail`
- `## July 2026 Deep Research Update`
- `## Recent Updates (July 2026)`

### Obsidian vault sections retained
- `# AVGO — Broadcom Inc`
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
# AVGO - Broadcom Inc.
## Date: 2026-07-05
## Score: 15/100
## Chokepoint Tier: Commodity / Indirect (Wrong Chip Company for Starlink)

### Thesis
Broadcom is a semiconductor and infrastructure software giant with dominant positions in networking (Tomahawk/Jericho switches), custom ASICs (Google TPU, Meta), and wireless (iPhone RF). Despite Broadcom's dominance in satellite-adjacent silicon (WiFi 7, custom ASIC capability), there is ZERO verified Starlink or SpaceX exposure. The confirmed Starlink chip partner is STMicroelectronics (custom beamforming ASIC, RF front-end), not Broadcom. Broadcom has never been cited in any Starlink teardown, FCC filing, or credible report. Market participants occasionally confuse Broadcom's satellite broadband chips (used by Viasat, HughesNet) with Starlink — this is incorrect.

### SpaceX Relationship: UNVERIFIED (Zero Confirmed Starlink Exposure)
The previous AVGO report in this dashboard concluded the same: "Wrong chip company — Starlink's confirmed partner is STMicro not Broadcom; zero verified Starlink exposure." This conclusion stands. Broadcom's satellite communication chips serve legacy GEO satellite broadband (Viasat, HughesNet), not LEO constellations. Starlink uses a vertically integrated chipset designed with STMicro, AMD (FPGA), and MediaTek (SoC). No Broadcom silicon has been found in any Starlink teardown.

### Value Chain Position
- **Semiconductor Solutions (~60% of revenue)**: Networking (Tomahawk, Jericho, Trident switches), custom ASICs (Google TPU, Meta MTIA), wireless (iPhone WiFi/BT), broadband (cable modems), storage (SAS/FC RAID adapters).
- **Infrastructure Software (~40% of revenue)**: VMware (virtualization), CA Technologies (mainframe), Symantec (enterprise security). Subscription/maintenance revenue.
- **Space/Satellite Adjacent**: Broadcom has satellite broadband chipset products for GEO operators. These are NOT used in Starlink LEO terminals.

### Chokepoint Test

| Question | Score | Rationale |
|----------|-------|-----------|
| Breakage | 1 | Broadcom failure = zero impact on SpaceX operations or Starlink manufacturing. Not in the BOM. |
| Alternatives | 1 | STMicro, AMD, MediaTek are the confirmed Starlink chip suppliers. Broadcom is not an alternative; it's irrelevant. |
| Qualification | 1 | No qualification status with SpaceX — no products in evaluation. |
| COGS | 1 | Zero Broadcom silicon in Starlink BOM. |
| Capacity | 1 | Irrelevant to SpaceX. |
| **Total** | **5/25** | |

### Quantitative Snapshot

| Metric | Value |
|--------|-------|
| Stock Price | ~$250-300 (volatile) |
| 52-Week Range | $150 - $320 |
| Market Cap | ~$1.2-1.5T |
| FY2025 Revenue | ~$62B (incl. VMware) |
| Semiconductor Revenue | ~$35B |
| Infrastructure Software | ~$27B |
| Gross Margin | ~65% |
| Operating Margin | ~35-40% |
| Net Income | ~$20B+ |
| Free Cash Flow | ~$25B+ |
| Dividend Yield | ~1.0% |

### Upstream/Downstream Map
```
TSMC (manufacturing) → Broadcom (chip design + software)
                          ├── Networking: Tomahawk/Jericho → Hyperscalers, Enterprise
                          ├── Custom ASIC: Google TPU, Meta MTIA → AI Data Centers
                          ├── Wireless: iPhone WiFi/BT → Apple
                          ├── Broadband: Cable modem, GEO satellite → Telcos, Viasat
                          └── VMware → Enterprise IT
                          [ZERO path to Starlink or SpaceX]
```

### Moat Analysis
- **Extraordinary AI/Networking moat**: Broadcom's Tomahawk/Jericho switch ASICs are dominant in hyperscale data centers. Custom ASIC partnerships (Google TPU, Meta) are 3-5 year lock-ins. VMware has enterprise virtualization lock-in.
- **Zero SpaceX/Starlink moat**: Not in the supply chain. No known qualification, evaluation, or design win.

### Catalysts
- AI networking growth (800G/1.6T switch ramp)
- Custom ASIC wins (new hyperscaler customers beyond Google/Meta)
- VMware subscription transition
- Apple WiFi 7 upgrade cycle

### Risks
- ASIC competition from Marvell, Broadcom's own customers in-sourcing
- Post-VMware acquisition integration complexity
- AI capex digestion risk
- Valuation at ~50x earnings (high for a mature semiconductor company)

### Verdict: AVOID (Wrong Chip Company — Zero SpaceX Exposure)
Broadcom is a phenomenal AI/networking company but has ZERO confirmed Starlink or SpaceX exposure. The Starlink chip supply chain runs through STMicro (beamforming ASIC), AMD (FPGA), MediaTek (SoC), and Texas Instruments (power) — not Broadcom. This is a company you buy for AI infrastructure, not for SpaceX supply chain. The persistent market confusion between Broadcom GEO satellite chips and Starlink LEO chips is incorrect.

### Source Trail
| Source | Date |
|--------|------|
| Broadcom Q1 FY2026 Earnings | 2026-03 |
| Broadcom 10-K FY2025 | 2025 |
| Starlink Terminal Teardown Analyses | 2024-2026 |
| STMicroelectronics Starlink Partnership | 2024-2025 |
| Previous AVGO SpaceX Supply Chain Report (this dashboard) | 2026-03 |

## July 2026 Deep Research Update
*Updated 2026-07-05 — batch-2 deep research (Bloomberg MCP + web).*

**SpaceX relationship:** THEMATIC (AI infra / custom silicon) — not a SpaceX supplier

**Bloomberg snapshot (2026-07-05):** Price 360.45 · Mkt cap $1.71T · YTD +4.1% · 1-Yr +31.0% · Consensus Strong Buy (4.77) (61 analysts) · Avg target 522.77 · GM 67.8% · FCF $26.91B

**Key July 2026 developments:**
- Q1 FY26 AI revenue +106% YoY to $8.4B; Q2 FY26 total revenue +48% YoY (custom AI chips incl. Google TPU).
- Consensus STRONG BUY (rec 4.77/5, 61 analysts), avg target ~$523 vs ~$360 spot.
- CN sell-side flags hyperscaler self-design acceleration (Meta 'Muse Spark') — tailwind for AVGO custom-silicon.

**Verdict:** BUY (core AI-infra / custom silicon) — thematic, not SpaceX supply chain.

**Full research note:** `04-Resources/Research/Companies/AVGO/AVGO-research.md` (Obsidian vault)

---

---

## Recent Updates (July 2026)
**Market snapshot (Bloomberg, Jul 2026):** ~$360 | mkt cap ~$1.71T | YTD +4.1%, 1Y +31% | PE ~55x, P/S ~23x | GM 68%, OM 40% | Consensus PT $523, rec 4.77/61.

**Developments (Apr-Jul 2026):**
- **Q2 FY2026 (reported 2026-06-03): revenue $22.2B**, including **$10.8B AI semiconductors**; guided Q3 to ~$29.4B.
- Reiterated (did not raise) AI semiconductor revenue guidance of **>$100B for FY2027**; stock sold off on AI margin-mix / valuation concerns.

**SpaceX relationship:** UNCHANGED — thesis intact that Broadcom is the *wrong* chip company for Starlink (confirmed RF partner is STMicro, not Broadcom). Zero verified Starlink BOM exposure. AVGO's ecosystem relevance is indirect via **AI custom ASIC / Ethernet** for hyperscalers/xAI, not SpaceX hardware.

**Verdict:** AVOID *as a Starlink/SpaceX play* reaffirmed — this is an AI-ASIC franchise; no SpaceX chokepoint.

*Sources: Broadcom IR Q2 FY2026 (2026-06-03), CNBC (2026-06-03), Yahoo Finance (2026), Bloomberg reference data.*
<!-- END_MERGED_DASHBOARD_SOURCE -->

---

## Source B — Obsidian Vault / Bloomberg Deep Research Note (Full, Preserved)

<!-- BEGIN_MERGED_OBSIDIAN_SOURCE -->
---
ticker: AVGO
company: Broadcom Inc
group: AI Infrastructure
spacex_relationship: THEMATIC (AI infra / custom silicon) — not a SpaceX supplier
batch: 2
date: 2026-07-05
tags: [research, spacex-supply-chain, batch2]
---

# AVGO — Broadcom Inc
**Group:** AI Infrastructure  |  **SpaceX Relationship:** THEMATIC (AI infra / custom silicon) — not a SpaceX supplier  |  **Date:** 2026-07-05

## SpaceX Supply-Chain Relationship
Custom AI ASIC + networking + VMware software. Enables hyperscaler in-house accelerators (Google TPU) and AI networking — the 'second source' to NVIDIA. No direct SpaceX link. Suppliers: TSMC, ASE, Flex; customers: Google, Apple, Meta.

## Thesis
Dual engine of AI custom-silicon (+networking) and sticky infrastructure software. AI revenue compounding triple-digits; multiple re-rating underway. ~55x P/E prices durable AI ASIC share gains.

## Bloomberg Snapshot (as of 2026-07-05)
| Metric | Value |
|--------|-------|
| Name / Ticker | BROADCOM INC (AVGO) |
| Sector / Industry | Information Technology / Semiconductors & Semiconductor |
| Price | 360.45 |
| Market Cap | $1.71T |
| YTD / 1-Yr | +4.1% / +31.0% |
| Revenue (TTM) | $63.89B |
| Net Income | $23.13B |
| Gross / Oper Margin | 67.8% / 39.9% |
| Free Cash Flow | $26.91B |
| Cash & ST Inv | $16,178.0 |
| P/E / P/S | 55.5 / 22.6 |
| Consensus Rating | Strong Buy (4.77) (61 analysts) |
| Avg Target Price | 522.77 |
| RSI (14d) | 39.6 |
| 30D Volatility | 66.8 |


## Consensus Estimates
| Period | EPS | Revenue |
|--------|-----|--------|
| FY1 | 11.587 | $105.81B |
| FY2 | 19.232 | $173.28B |
| FY3 | 25.716 | $226.68B |


## Supply Chain (Bloomberg)
- **Suppliers:** TSMC (2330 TT), ASE Technology (3711 TT), Flex (FLEX US), Accton (2345 TT), JCET/Changdian (600584 CH)
- **Customers:** WPG Holdings (3036 TT), Alphabet/Google (GOOGL US), Apple (AAPL US), Meta (META US), TD Synnex (SNX US)
- **Competitors:** —


## July 2026 Developments
- Q1 FY26 AI revenue +106% YoY to $8.4B; Q2 FY26 total revenue +48% YoY (custom AI chips incl. Google TPU).
- Consensus STRONG BUY (rec 4.77/5, 61 analysts), avg target ~$523 vs ~$360 spot.
- CN sell-side flags hyperscaler self-design acceleration (Meta 'Muse Spark') — tailwind for AVGO custom-silicon.

## Catalysts
- New custom-ASIC customer wins (beyond Google/Meta)
- 1.6T networking / CPO ramp
- VMware software monetisation

## Risks
- Customer concentration in a few hyperscaler ASIC programs
- AI capex cyclicality
- High multiple

## Verdict
**BUY (core AI-infra / custom silicon) — thematic, not SpaceX supply chain.**

## Recent News
- [Broadcom (AVGO) earnings report Q2 2026](https://www.cnbc.com/2026/06/03/broadcom-avgo-earnings-report-q2-2026.html) _(1 month ago)_
- [Broadcom Inc. Announces First Quarter Fiscal Year 2026 Financial Results and Quarterly Dividend | Broadcom Inc.](https://investors.broadcom.com/news-releases/news-release-details/broadcom-inc-announces-first-quarter-fiscal-year-2026-financial) _(1 month ago)_
- [Broadcom (AVGO) Q2 FY2026 Earnings Preview: AI Chip Demand Accelerating Explosively, Valuation Re-rating Imminent, Major Bull Run Ahead? | Bitget News](https://www.bitget.com/amp/news/detail/12560605439249) _(June 2, 2026)_
- [Broadcom Inc. Stock Price: Quote, Forecast, Splits & News ...](https://www.perplexity.ai/finance/AVGO/earnings) _(1 month ago)_
- [FinancialContent - Broadcom’s AI Revenue Rockets 106% to $8.4 Billion as Custom Silicon Dominates the Infrastructure Build-Out](https://markets.financialcontent.com/stocks/article/marketminute-2026-3-24-broadcoms-ai-revenue-rockets-106-to-84-billion-as-custom-silicon-dominates-the-infrastructure-build-out) _(March 24, 2026)_

---
*Data: Bloomberg MCP (reference / estimates / supply_chain) + web search. Generated 2026-07-05 for SpaceX supply-chain deep research batch 2.*
<!-- END_MERGED_OBSIDIAN_SOURCE -->

---

## Merge Audit Trail

- Resolved ticker `AVGO` from vault directory `AVGO`.
- Wrote merged dashboard-facing report to `reports/AVGO.md`.
- Source A line count: 114.
- Source B line count: 80.
- Final merged line count: 332.
- No numeric fields were invented during merge; source data is preserved as written in the dashboard report and Obsidian note.
- If a section is missing in a source, the checklist marks it absent rather than fabricating content.
