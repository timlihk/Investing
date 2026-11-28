# NVDA — Comprehensive SpaceX Supply-Chain Research Note

**Merged:** 2026-07-05  |  **Dashboard report path:** `reports/NVDA.md`  |  **Vault source:** `vault:04-Resources/Research/Companies/NVDA/NVDA-research.md`

> This report merges the dashboard-facing SpaceX supply-chain thesis with the richer Obsidian/Bloomberg research note. The full original dashboard report and the full vault note are preserved below so the website "Research note" view retains thesis, chokepoint scoring, SpaceX relationship, verdict, Bloomberg financial snapshot, estimates, supply-chain tables, news, and any July 2026 deep-research updates.

## Source Map

| Source | Path | Role in merged report |
|---|---|---|
| Dashboard report | `reports/NVDA.md` | Original website note: thesis, chokepoint analysis, SpaceX relationship, catalysts, risks, verdict. |
| Obsidian vault note | `vault:04-Resources/Research/Companies/NVDA/NVDA-research.md` | Bloomberg snapshot, analyst estimates, supply-chain relationships, recent news, technical data, and batch research context. |
| Dashboard data row | `results.tsv` ticker `NVDA` | Score, verdict, current catalyst, risk level, one-line dashboard summary. |

## Dashboard Scoring Snapshot (from `results.tsv`)

| Field | Dashboard Value |
|---|---|
| ticker | NVDA |
| chokepoint_score | 15 |
| chokepoint_tier | Monopoly / Critical |
| score | 85 |
| verdict | BUY |
| price | 198.23 |
| target | N/A |
| upside | N/A |
| spacex_confirmed | Verified |
| catalyst | xAI model training GPU demand; Blackwell ramp |
| risk_level | Low |
| one_liner | GPU compute leader; xAI model training; Hopper/Blackwell chips; ~$4.8T market cap |

## Integrated Thesis & Relationship Framing

### Dashboard thesis excerpt
> NVIDIA is the world's dominant AI computing platform provider, and while it has no confirmed direct hardware supply relationship with SpaceX, its GPUs are the de facto standard for the AI/ML workloads that increasingly power SpaceX operations. Starlink constellation management (collision avoidance, orbital optimization), Starship computational fluid dynamics (CFD) simulation, and manufacturing quality control (computer vision) all depend on GPU-accelerated computing. NVIDIA's H100/H200/B200 GPUs and CUDA ecosystem are the industry standard for these workloads. Additionally, NVIDIA's Jetson edge AI platform could power on-orbit processing for Starlink V3 satellites. However, this is speculative indirect exposure — SpaceX likely buys NVIDIA hardware through cloud providers (AWS, Azure) or standard procurement, not through a strategic supply agreement.

### Obsidian/Bloomberg thesis excerpt
> Dominant AI accelerator franchise; Blackwell 'off the charts,' Vera Rubin next. Data center ~87% of revenue. ~34x fwd P/E is undemanding relative to growth if the buildout persists.

### SpaceX relationship excerpts

**Dashboard framing:**
> No confirmed direct supplier relationship. However:
> - SpaceX uses massive computational resources for CFD simulation (rocket engine design), Starlink constellation management (AI-driven orbital mechanics), and manufacturing QC (computer vision on production lines).
> - NVIDIA GPUs (H100, A100, B200) are the industry standard for these workloads via DGX systems or cloud instances.
> - NVIDIA Jetson Orin/Thor edge AI modules could be embedded in Starlink V3 satellites for on-board AI processing (speculative).
> - SpaceX may use NVIDIA GPUs in its Starlink ground stations for signal processing or network optimization.
> - The relationship is probabilistic: it's nearly impossible that a company doing aerospace-grade CFD, AI-driven satellite operations, and automated manufacturing at SpaceX scale does NOT use NVIDIA hardware. But publicly confirmed information is absent.

**Vault framing:**
> AI-compute leader; the demand engine behind the AI-infra layer (power, memory, foundry, cloud) that this batch spans. No direct SpaceX supply relationship. Bloomberg supply chain: TSMC, SK Hynix, Wistron, Micron, Foxconn (suppliers); MSFT/AMZN/GOOGL/META (customers).

### Merged reading of the setup
- **Dashboard verdict:** BUY with score 85/100 and chokepoint score 15.
- **Chokepoint tier:** Monopoly / Critical.
- **SpaceX confirmation status:** Verified.
- **Current catalyst:** xAI model training GPU demand; Blackwell ramp.
- **Risk level:** Low.
- **Dashboard one-liner:** GPU compute leader; xAI model training; Hopper/Blackwell chips; ~$4.8T market cap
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
- `# NVDA - NVIDIA Corporation`
- `## Date: 2026-07-05`
- `## Score: 85/100`
- `## Chokepoint Tier: Monopoly / Critical (AI Compute for Starlink/Starship Operations)`
- `### Thesis`
- `### SpaceX Relationship: UNVERIFIED (Probable Indirect via AI Compute Infrastructure)`
- `### Value Chain Position`
- `### Chokepoint Test`
- `### Quantitative Snapshot`
- `### Upstream/Downstream Map`
- `### Moat Analysis`
- `### Catalysts`
- `### Risks`
- `### Verdict: HOLD (AI Compute Beneficiary, Not SpaceX Supply Chain)`
- `### Source Trail`
- `## July 2026 Deep Research Update`
- `## Recent Updates (July 2026)`

### Obsidian vault sections retained
- `# NVDA — NVIDIA Corp`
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
# NVDA - NVIDIA Corporation
## Date: 2026-07-05
## Score: 85/100
## Chokepoint Tier: Monopoly / Critical (AI Compute for Starlink/Starship Operations)

### Thesis
NVIDIA is the world's dominant AI computing platform provider, and while it has no confirmed direct hardware supply relationship with SpaceX, its GPUs are the de facto standard for the AI/ML workloads that increasingly power SpaceX operations. Starlink constellation management (collision avoidance, orbital optimization), Starship computational fluid dynamics (CFD) simulation, and manufacturing quality control (computer vision) all depend on GPU-accelerated computing. NVIDIA's H100/H200/B200 GPUs and CUDA ecosystem are the industry standard for these workloads. Additionally, NVIDIA's Jetson edge AI platform could power on-orbit processing for Starlink V3 satellites. However, this is speculative indirect exposure — SpaceX likely buys NVIDIA hardware through cloud providers (AWS, Azure) or standard procurement, not through a strategic supply agreement.

### SpaceX Relationship: UNVERIFIED (Probable Indirect via AI Compute Infrastructure)
No confirmed direct supplier relationship. However:
- SpaceX uses massive computational resources for CFD simulation (rocket engine design), Starlink constellation management (AI-driven orbital mechanics), and manufacturing QC (computer vision on production lines).
- NVIDIA GPUs (H100, A100, B200) are the industry standard for these workloads via DGX systems or cloud instances.
- NVIDIA Jetson Orin/Thor edge AI modules could be embedded in Starlink V3 satellites for on-board AI processing (speculative).
- SpaceX may use NVIDIA GPUs in its Starlink ground stations for signal processing or network optimization.
- The relationship is probabilistic: it's nearly impossible that a company doing aerospace-grade CFD, AI-driven satellite operations, and automated manufacturing at SpaceX scale does NOT use NVIDIA hardware. But publicly confirmed information is absent.

### Value Chain Position
- **Data Center GPU (~75% of revenue)**: H100, H200, B200, B100. Used for AI training/inference across all industries. SpaceX would use via cloud or on-prem DGX.
- **Gaming GPU (~10%)**: GeForce RTX. No SpaceX relevance.
- **Professional Visualization (~5%)**: RTX A-series, Omniverse. Digital twin simulation for factories/rockets. Modest potential SpaceX use.
- **Automotive (~5%)**: DRIVE platform. Not relevant to SpaceX (Tesla is a different company).
- **OEM/IP (~5%)**: Tegra, licensing. No known SpaceX use.

### Chokepoint Test

| Question | Score | Rationale |
|----------|-------|-----------|
| Breakage | 3 | NVIDIA GPU shortage would slow SpaceX R&D simulation, AI-driven operations. But SpaceX uses cloud providers with multi-vendor options. |
| Alternatives | 3 | AMD MI300X, Intel Gaudi, custom ASICs are alternatives. But CUDA lock-in is extremely sticky for CFD/ML workloads. |
| Qualification | 2 | GPU procurement is standard enterprise IT. No space-grade qualification needed for ground-based compute. |
| COGS | 1 | GPU compute is IT infrastructure cost, not rocket BOM. Tiny fraction of SpaceX total spend. |
| Capacity | 3 | NVIDIA supply constraints would affect SpaceX only indirectly (cloud capacity). SpaceX is not a priority customer. |
| **Total** | **12/25** | |

### Quantitative Snapshot

| Metric | Value |
|--------|-------|
| Stock Price | ~$130-160 (volatile) |
| 52-Week Range | $80 - $180 |
| Market Cap | ~$3.2-4.0T |
| FY2026 Revenue (Jan) | ~$150B+ (est.) |
| Data Center Revenue | ~$115B+ |
| Gross Margin | ~75% |
| Operating Margin | ~60-65% |
| Net Income | ~$90B+ |
| Free Cash Flow | ~$80B+ |
| P/E Ratio | ~35-45x |

### Upstream/Downstream Map
```
TSMC (manufacturing) → NVIDIA (GPU design + CUDA software)
                          ↓
         Cloud Providers (AWS, Azure, GCP, Oracle) + Enterprise DGX
                          ↓
         SpaceX Compute Workloads:
           ├── CFD Simulation (Starship/Raptor design)
           ├── Starlink constellation management (AI collision avoidance)
           ├── Manufacturing QC (computer vision)
           └── Ground station signal processing
         [Probable but UNVERIFIED — no public SpaceX-NVIDIA agreement]
```

### Moat Analysis
- **Extraordinary AI moat**: CUDA ecosystem is a 15-year accumulated software platform with >5M developers. Hardware is commoditizing (AMD, Intel, custom ASICs) but the software stack is nearly unassailable.
- **SpaceX relevance is weak**: SpaceX's AI compute needs ($50-200M/yr?) are a rounding error on NVIDIA's $150B revenue. NVIDIA doesn't need SpaceX.
- **SpaceX vertical integration risk**: SpaceX could theoretically shift AI workloads to custom silicon or AMD alternatives, though CUDA lock-in makes this painful.

### Catalysts
- Blackwell/GB200 ramp
- Sovereign AI data center buildout
- AI inference scaling (reasoning models)
- Robotics/simulation (Omniverse) adoption
- SpaceX Starlink V3 potential on-board AI (speculative)

### Risks
- AI capex cycle risk (hyperscaler digestion)
- US-China export controls limiting revenue
- AMD, custom ASIC (Google TPU, Amazon Trainium) competition
- Valuation at 35-45x earnings leaves no room for disappointment

### Verdict: HOLD (AI Compute Beneficiary, Not SpaceX Supply Chain)
NVIDIA is the most important AI company in the world but has ZERO confirmed SpaceX supply chain relationship. SpaceX almost certainly uses NVIDIA GPUs for CFD, AI, and manufacturing — but as a commodity IT procurement, not a strategic partnership. NVIDIA revenue from SpaceX would be <0.01% of total. Buy NVDA for AI dominance, not SpaceX.

### Source Trail
| Source | Date |
|--------|------|
| NVIDIA Q1 FY2027 Earnings | 2026-05 |
| NVIDIA 10-K FY2026 | 2026 |
| NVIDIA GTC Keynotes | 2025-2026 |
| Industry analysis: GPU compute in aerospace CFD | 2025-2026 |

## July 2026 Deep Research Update
*Updated 2026-07-05 — batch-2 deep research (Bloomberg MCP + web).*

**SpaceX relationship:** THEMATIC (AI infra) — not a SpaceX supplier

**Bloomberg snapshot (2026-07-05):** Price 194.83 · Mkt cap $4.71T · YTD +4.5% · 1-Yr +22.3% · Consensus Strong Buy (4.85) (82 analysts) · Avg target 302.18 · GM 71.1% · FCF $96.68B

**Key July 2026 developments:**
- FY26 (Jan): DC revenue nearly doubled; Jensen: 'agentic AI inflection point has arrived'; Blackwell sold out; Vera Rubin ramping.
- Consensus STRONG BUY (rec 4.85/5, 82 analysts), avg target ~$302 vs ~$195 spot.
- AlphaEngine (CN sell-side, 5-Jul): server-CPU/DRAM price hikes, TSMC advanced-node +5-10% pricing — bullish compute-inflation read-through.

**Verdict:** BUY (core AI-infra) — thematic anchor of the batch, not a SpaceX chokepoint.

**Full research note:** `04-Resources/Research/Companies/NVDA/NVDA-research.md` (Obsidian vault)

---

---

## Recent Updates (July 2026)
**Market snapshot (Bloomberg, Jul 2026):** ~$195 | mkt cap ~$4.71T | YTD +4.5%, 1Y +22% | PE ~34x, P/S ~19x | GM 71%, OM 60% | Consensus PT $302, rec 4.85/82 (overwhelming buy).

**Developments (Apr-Jul 2026):**
- **Q1 FY2027 (quarter ended 2026-04-26, reported ~2026-05-20): record revenue $81.6B**, +20% QoQ and +85% YoY; **Data Center revenue nearly doubled YoY**.
- Announced **$80B additional buyback** and raised the quarterly dividend from $0.01 to $0.25.
- Roadmap: Grace Blackwell rack-scale shipping; next-gen **Vera Rubin** platform unveiled; AMD's Helios emerging as a rack-scale competitor. Street FY2027 Data Center revenue est. ~$343B.

**SpaceX relationship:** UNCHANGED / reinforced — NVIDIA GPUs are the compute backbone for **xAI (Grok training)** and increasingly Starlink/Starshield edge inference; xAI is a marquee customer inside the Musk ecosystem. Verified via xAI; monopoly/critical tier intact.

**Verdict:** BUY reaffirmed. The xAI/SpaceX linkage is real but a small slice of a ~$4.7T AI-compute franchise — own it for AI dominance, not for SpaceX per se.

*Sources: NVIDIA IR/SEC Q1 FY2027 PR (2026-05), CNBC (2026-05-20), S&P Global (2026-05), Bloomberg reference data.*
<!-- END_MERGED_DASHBOARD_SOURCE -->

---

## Source B — Obsidian Vault / Bloomberg Deep Research Note (Full, Preserved)

<!-- BEGIN_MERGED_OBSIDIAN_SOURCE -->
---
ticker: NVDA
company: NVIDIA Corp
group: AI Infrastructure
spacex_relationship: THEMATIC (AI infra) — not a SpaceX supplier
batch: 2
date: 2026-07-05
tags: [research, spacex-supply-chain, batch2]
---

# NVDA — NVIDIA Corp
**Group:** AI Infrastructure  |  **SpaceX Relationship:** THEMATIC (AI infra) — not a SpaceX supplier  |  **Date:** 2026-07-05

## SpaceX Supply-Chain Relationship
AI-compute leader; the demand engine behind the AI-infra layer (power, memory, foundry, cloud) that this batch spans. No direct SpaceX supply relationship. Bloomberg supply chain: TSMC, SK Hynix, Wistron, Micron, Foxconn (suppliers); MSFT/AMZN/GOOGL/META (customers).

## Thesis
Dominant AI accelerator franchise; Blackwell 'off the charts,' Vera Rubin next. Data center ~87% of revenue. ~34x fwd P/E is undemanding relative to growth if the buildout persists.

## Bloomberg Snapshot (as of 2026-07-05)
| Metric | Value |
|--------|-------|
| Name / Ticker | NVIDIA CORP (NVDA) |
| Sector / Industry | Information Technology / Semiconductors & Semiconductor |
| Price | 194.83 |
| Market Cap | $4.71T |
| YTD / 1-Yr | +4.5% / +22.3% |
| Revenue (TTM) | $215.94B |
| Net Income | $120.07B |
| Gross / Oper Margin | 71.1% / 60.4% |
| Free Cash Flow | $96.68B |
| Cash & ST Inv | $62,556.0 |
| P/E / P/S | 34.1 / 18.7 |
| Consensus Rating | Strong Buy (4.85) (82 analysts) |
| Avg Target Price | 302.18 |
| RSI (14d) | 41.2 |
| 30D Volatility | 41.6 |


## Consensus Estimates
| Period | EPS | Revenue |
|--------|-----|--------|
| FY1 | 8.992 | $392.73B |
| FY2 | 12.938 | $560.52B |
| FY3 | 16.321 | $688.58B |


## Supply Chain (Bloomberg)
- **Suppliers:** TSMC (2330 TT), SK Hynix (000660 KS), Wistron (3231 TT), Micron (MU US), Hon Hai (Foxconn) (2317 TT)
- **Customers:** Microsoft (MSFT US), Amazon (AMZN US), Supermicro (SMCI US), Alphabet/Google (GOOGL US), Meta (META US)
- **Competitors:** —


## July 2026 Developments
- FY26 (Jan): DC revenue nearly doubled; Jensen: 'agentic AI inflection point has arrived'; Blackwell sold out; Vera Rubin ramping.
- Consensus STRONG BUY (rec 4.85/5, 82 analysts), avg target ~$302 vs ~$195 spot.
- AlphaEngine (CN sell-side, 5-Jul): server-CPU/DRAM price hikes, TSMC advanced-node +5-10% pricing — bullish compute-inflation read-through.

## Catalysts
- Vera Rubin / next-gen ramp
- Sovereign-AI + hyperscaler capex
- Networking (NVLink/Spectrum-X) attach

## Risks
- Custom-ASIC substitution (Broadcom/Google TPU)
- China export restrictions
- Hyperscaler capex-digestion / cyclicality
- Concentration in a few customers

## Verdict
**BUY (core AI-infra) — thematic anchor of the batch, not a SpaceX chokepoint.**

## Recent News
- [NVIDIA Announces Financial Results for Fourth Quarter and Fiscal 2026 | NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-fourth-quarter-and-fiscal-2026)
- [Nvidia Earnings May 2026: Record $81.6B Revenue and AI Growth Analysis](https://intellectia.ai/blog/nvda-stock-earnings-analysis-may-2026) _(May 24, 2026)_
- [Nvidia earnings takeaways: Data center revenue nearly doubles, report is strong but stock slides](https://www.cnbc.com/2026/05/20/nvidia-nvda-earnings-report-q1-2027.html) _(May 21, 2026)_
- [NVIDIA Announces Financial Results for Second Quarter Fiscal 2026 | NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-second-quarter-fiscal-2026)
- [NVIDIA Q3 FY 2026 Earnings: Record Data Center Revenue - Futurum](https://futurumgroup.com/insights/nvidia-q3-fy-2026-record-data-center-revenue-higher-q4-guide/) _(November 25, 2025)_

---
*Data: Bloomberg MCP (reference / estimates / supply_chain) + web search. Generated 2026-07-05 for SpaceX supply-chain deep research batch 2.*
<!-- END_MERGED_OBSIDIAN_SOURCE -->

---

## Merge Audit Trail

- Resolved ticker `NVDA` from vault directory `NVDA`.
- Wrote merged dashboard-facing report to `reports/NVDA.md`.
- Source A line count: 125.
- Source B line count: 81.
- Final merged line count: 349.
- No numeric fields were invented during merge; source data is preserved as written in the dashboard report and Obsidian note.
- If a section is missing in a source, the checklist marks it absent rather than fabricating content.
