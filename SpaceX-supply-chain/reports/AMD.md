# AMD — Advanced Micro Devices (Starlink Exposure)
## Date: 2026-03-28
## Score: 58/100
## Chokepoint Tier: Duopoly Chokepoint

### Thesis
AMD has a confirmed design win inside every Starlink V2 Mini satellite via its Versal AI Core adaptive SoC (from Xilinx acquisition). CEO Lisa Su named SpaceX on the Q3 2024 earnings call. The Versal handles digital beamforming, inter-satellite laser link routing, direct-to-cell processing, and on-board AI. Strategically significant but financially modest (~1% of Embedded segment, est. $25-35M/yr).

### SpaceX Relationship: CONFIRMED
- **Q3 2024 earnings call**: Lisa Su stated "SpaceX recently launched their latest generation broadband satellites powered by Versal AI Core adaptive SoCs"
- **Chip**: Commercial-grade XCVC1902 (lists at $32K-$37K single-unit on DigiKey; SpaceX likely pays $8K-$12K at volume)
- **What it does**: Heterogeneous SoC with 400 AI Engine tiles (133 TOPS INT8) + ~2,000 DSP58 engines + ARM processors + FPGA fabric. Handles beamforming, laser link routing, D2C signal processing, dynamic spectrum allocation
- **Volume**: ~2,822+ V2 Mini satellites use Versal; SpaceX launching 3,000+ sats/year
- **Revenue est.**: $25-35M/year base case; bull case $50-75M if V3 also uses Versal
- **Space-grade pipeline**: XQR VC1902 (7nm rad-hard) sampling 2026, flight-qualified 2027

### Chokepoint Test

| Question | Score | Rationale |
|----------|-------|-----------|
| Breakage | 4 | Satellite avionics redesign = 12-18 months minimum |
| Alternatives | 3 | Microchip RT PolarFire has far less compute. Intel/Altera in turmoil. Lattice too small. Switch possible but painful |
| Qualification | 4 | Vitis/Vivado toolchain deeply embedded in SpaceX design flow. Multi-year switching effort |
| COGS | 2 | ~$8K-12K per satellite on $250K-$800K BOM = 2-5% of cost |
| Capacity | 3 | TSMC 7nm. No reported constraints. SpaceX volume small vs total TSMC capacity |
| **Total** | **16/25** | |

### Quantitative Snapshot

| Metric | Value |
|--------|-------|
| Stock Price | ~$115 |
| Market Cap | ~$185B |
| FY2025 Revenue | ~$23B+ |
| Embedded Segment | $3.45B |
| SpaceX Revenue Est. | $25-35M/yr (~1% of Embedded) |
| Q4 2025 | Cited "strength with aerospace customers" |

### Moat
- **Strong**: 30+ years Xilinx space FPGA heritage. Versal AI Core has NO direct equivalent (AI Engines + DSPs + FPGA + ARM in one SoC). Vitis/Vivado toolchain lock-in
- **Weak**: SpaceX could develop custom ASIC in 3-5 years if volumes justify it. Microchip RT PolarFire improving

### Catalysts
- V3 satellite ramp (if also Versal)
- Space-grade XQR Versal shipping 2027 — opens military/GEO market
- Constellation expansion beyond 12,000 sats
- Validates Versal for other LEO operators (Kuiper, OneWeb, Telesat)

### Risks
- **#1: SpaceX custom ASIC** — if volumes justify, SpaceX could design their own chip (3-5yr timeline)
- V3 may use different architecture
- AMD Embedded segment cyclicality
- Pricing pressure — SpaceX driving sat costs from $800K toward $250K

### Verdict: HOLD
Confirmed, strategically valuable, but financially small (~1% of Embedded). Better framed as positive optionality within AMD's Embedded recovery than a standalone thesis. Moderate chokepoint — embedded but not irreplaceable.

**One-liner:** Versal AI Core powers every new Starlink satellite — strategically iconic but ~$30M/yr is a rounding error on a $185B company.

### Source Trail
| Source | Date |
|--------|------|
| AMD Q3 2024 Earnings Call (Lisa Su SpaceX quote) | 2024-10 |
| AMD Versal Space-Grade page | 2026 |
| Starlink V2 Mini satellite count (planet4589.org) | 2026-03 |
| AMD Q4 2025 Earnings Call ("aerospace strength") | 2026-02 |
| XCVC1902 DigiKey listing | 2026 |

---

## Recent Updates (July 2026)
**Market snapshot (Bloomberg, Jul 2026):** ~$517.82 (report's $115 is badly stale — stock ~4.5x'd) | mkt cap ~$844B | YTD +142%, 1Y +276% | PE ~179x, P/S ~22.5x | GM 49.5%, OM 10.7% | Consensus PT $506.55, rec 4.62/68.

**Developments (Apr-Jul 2026):**
- **Q1 2026 (reported 2026-05-05): revenue $10.25B (+38% YoY), EPS $1.37**; **Data Center $5.8B (+57%)**; Q2 guided to ~$11.2B; stock jumped ~16-18% on the print.
- Management raised long-term server-CPU market projections; MI-series AI GPU / rack-scale (Helios) momentum building against NVIDIA.

**SpaceX relationship:** UNCHANGED — CONFIRMED **Versal AI Core FPGA in every Starlink V2 satellite** (CEO-confirmed), est. ~$25-35M/yr (~1% of Embedded). Iconic but financially small, and shrinking as a share of a rapidly growing AI-DC business; multi-year ASIC-displacement risk remains.

**Verdict:** HOLD *as a SpaceX play* reaffirmed — AMD is an AI-datacenter story; the Starlink content is strategically notable but immaterial to the P&L.

*Sources: AMD Q1 2026 (AMD IR/CNBC/TradingKey, 2026-05-05), Bloomberg reference data.*

## Missing-Ticker Deep Research Update — July 2026

### AMD — ADVANCED MICRO DEVICES Dashboard Report

**Generated:** 2026-07-05
**Primary sources:** Bloomberg MCP (`bloomberg_get_reference_data`, `bloomberg_get_supply_chain`, `bloomberg_get_estimates_detail`), Bing/Yahoo news RSS fallback (Brave Search quota hit 429), existing SpaceX supply-chain scoring TSVs.
**Research stance:** Evidence map only; not investment advice or a buy/sell recommendation.

## 1. Executive Snapshot

| Dimension | Data | Assessment |
|---|---:|---|
| Bloomberg ticker | AMD US Equity | Identifier used for all Bloomberg calls |
| Company | ADVANCED MICRO DEVICES | Semiconductors & Semiconductor |
| Country / currency | US / USD | Use currency labels carefully for non-US listings |
| Project chokepoint tier | Duopoly Chokepoint | Versal AI Core in every Starlink V2 sat (CEO confirmed); est. $25-35M/yr (~1% Embedded); strategically iconic but financially small; ASIC ri |
| Project score | 16 | Detailed score total: 16 |
| Verification status | Confirmed | From results.tsv SpaceX supply-chain review |
| Risk level | Low | Project qualitative risk flag |
| Primary catalyst | Embedded recovery + V3 ramp | Not necessarily SpaceX-specific |

## 2. Company Profile

- **Business:** High-performance compute and adaptive embedded semiconductor supplier spanning EPYC CPUs, Instinct GPUs, Xilinx FPGAs/adaptive SoCs, embedded devices and semi-custom silicon.
- **Bloomberg sector:** Information Technology / Semiconductors & Semiconductor / Semiconductors
- **Why it is in the SpaceX map:** Confirmed architectural exposure through Xilinx/Versal-class adaptive compute in Starlink V2 satellites; strategically important because flight compute/RF control is hard to requalify.
- **Chokepoint logic:** FPGA/adaptive compute qualification and radiation-tolerant design know-how create switching friction, but SpaceX can migrate toward custom ASICs over time.
- **Key risk framing:** SpaceX dollars are tiny versus AI/data-center revenue; valuation is driven by AI GPU/CPU share battles, not Starlink content.
- **Interpretation:** Treat this company as a SpaceX-supply-chain proxy only to the extent that the supply-chain evidence is verified and material relative to company revenue.

## 3. SpaceX Supply-Chain Role

| Topic | Evidence / interpretation |
|---|---|
| Project note | Versal AI Core in every Starlink V2 sat (CEO confirmed); est. $25-35M/yr (~1% Embedded); strategically iconic but financially small; ASIC risk in 3-5yr |
| Verification | Confirmed |
| Chokepoint tier | Duopoly Chokepoint |
| Prior project stance label | HOLD (legacy dashboard label; not a recommendation) |
| Revenue materiality | Low / symbolic unless otherwise disclosed |
| SpaceX transmission mechanism | Confirmed architectural exposure through Xilinx/Versal-class adaptive compute in Starlink V2 satellites; strategically important because flight compute/RF control is hard to requalify. |

### Chokepoint Score Components

| Component | Score | What it means |
|---|---:|---|
| Uniqueness | 4 | Product/process differentiation versus alternatives |
| Switching cost | 3 | Requalification / redesign burden |
| Scarcity | 4 | Number of credible alternate suppliers |
| Pricing power | 3 | Ability to capture economics from demand |
| SpaceX exposure | 2 | Revenue sensitivity to SpaceX programs |
| Total | 16 | Dashboard aggregate |

## 4. Bloomberg Financial Snapshot

| Metric | Value | Assessment |
|---|---:|---|
| Price | 517.82 | Latest Bloomberg reference price |
| Open / High / Low | 538.16 / 547.65 / 506.00 | Current session range from Bloomberg reference data |
| Market cap | $844.36B | Scale of company versus SpaceX-exposure materiality |
| Revenue | $34,639.0 | Reported sales/revenue field |
| Net income | $4,335.0 | Profitability baseline |
| Operating income | $3,694.0 | Operating earnings if field available |
| EPS | $2.67 | Reported EPS field |
| Gross margin | 49.5% | Bloomberg percentages are already scaled |
| EBITDA margin | 19.7% | Operating leverage / profitability quality |
| Operating margin | 10.7% | Core margin |
| Free cash flow | $6,735.0 | Cash conversion |
| Cash & equivalents | $5,539.0 | Liquidity |
| Total assets | $76,926.0 | Balance-sheet scale |
| Debt / EBITDA | 0.5x | Leverage |
| P/E | 179.2x | Trailing valuation |
| P/B | 13.1x | Book multiple |
| P/S | 22.5x | Sales multiple |
| Dividend yield | 0.0% | Income contribution |

## 5. Market Momentum & Technical Indicators

| Metric | Value | Interpretation |
|---|---:|---|
| Price change 1D | -4.3% | Momentum context; not a valuation signal by itself |
| Price change 5D | -2.8% | Momentum context; not a valuation signal by itself |
| Price change 1M | +11.0% | Momentum context; not a valuation signal by itself |
| Price change 3M | +138.1% | Momentum context; not a valuation signal by itself |
| Price change 6M | +134.2% | Momentum context; not a valuation signal by itself |
| Price change YTD | +141.8% | Momentum context; not a valuation signal by itself |
| Price change 1Y | +275.5% | Momentum context; not a valuation signal by itself |
| RSI 14D | 52.3 | <30 oversold, >70 overbought; read with trend and volatility |
| 30D volatility | 81.1% | Annualized short-term volatility from Bloomberg |
| 90D volatility | 75.0% | Medium-term risk regime |
| Beta | 2.02 | Market sensitivity |
| Volume | 28,228,930 | Latest/reference volume |
| 20D avg volume | 32,093,864 | Liquidity benchmark |
| Turnover | $14.69B | Trading value; important for execution risk |

### Technical observations

- Current RSI is **52.3**; classify as neutral / trend-dependent.
- 30D volatility of **81.1%** and beta of **2.02** determine whether this is suitable as a stable SpaceX proxy or a high-beta thematic trade.
- YTD change of **+141.8%** should be compared with the project score; a weak SpaceX link plus strong YTD momentum often indicates theme-chasing risk.

## 6. Analyst Estimates & Price Targets

| Metric | FY1E | FY2E | FY3E |
|---|---:|---:|---:|
| EPS | $7.27 | $13.16 | $17.71 |
| EPS median | $7.30 | $12.77 | $17.69 |
| EPS 4-week revision | $0.02 | $0.03 | $0.03 |
| Sales | $49,814.7 | $76,820.0 | $101,653.2 |
| Sales growth | — | +54.2% | +32.3% |
| EBITDA | $13,776.9 | $24,363.6 | $33,407.9 |
| Net income | $11,986.6 | $22,130.4 | $30,617.2 |
| Forward P/E | 71.3x | 39.4x | 29.2x |

### Quarterly consensus trajectory

| Period | EPS | Sales | EBITDA | Net income |
|---|---:|---:|---:|---:|
| 1FQ | $1.62 | $11,278.8 | $3,085.2 | $2,655.5 |
| 2FQ | $1.82 | $12,325.3 | $3,526.9 | $2,991.2 |
| 3FQ | $2.59 | $15,535.0 | $4,832.3 | $4,260.9 |
| 4FQ | $2.76 | $16,518.1 | $5,100.5 | $4,560.5 |

### Analyst target / consensus

| Field | Value |
|---|---:|
| Bloomberg target price | 506.55 |
| Consensus rating | Strong Buy (4.62) |
| Analyst count | 68 |
| Bloomberg news sentiment | 0.11 |
| Daily average sentiment | 0.00 |

## 7. Bloomberg Supply Chain Data

### Suppliers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | 2330 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 2 | 002156 CH Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 3 | 005930 KS Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 4 | GFS US Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 5 | MU US Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |

### Customers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | HPQ US Equity | Customer relationship returned by Bloomberg |
| 2 | META US Equity | Customer relationship returned by Bloomberg |
| 3 | AVT US Equity | Customer relationship returned by Bloomberg |
| 4 | DELL US Equity | Customer relationship returned by Bloomberg |
| 5 | ORCL US Equity | Customer relationship returned by Bloomberg |

### Competitors returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| — | N/A | Bloomberg competitor field returned empty/invalid for this security |

### Supply-chain interpretation

- Suppliers: 2330 TT Equity, 002156 CH Equity, 005930 KS Equity, GFS US Equity, MU US Equity
- Customers: HPQ US Equity, META US Equity, AVT US Equity, DELL US Equity, ORCL US Equity
- Competitors: N/A / not returned by Bloomberg supply-chain endpoint
- SpaceX-specific supply-chain evidence remains: **Confirmed**; do not infer a SpaceX customer/supplier relationship from generic Bloomberg customers unless `SPCX US Equity` or named SpaceX data appears.

## 8. Recent News: April–July 2026 Search

_News source note: Brave Search returned HTTP 429 during this batch. I used Bing News RSS/Yahoo Finance search fallback and kept the query metadata in `news-missing24.json`._

- **2026-06-30 — SpaceX's AI boom comes with a perk for Memphis residents: half-price for Starlink** (source n/a)  
  SpaceX is offering Memphis residents a 50% Starlink discount amid AI expansions, linked to xAI's Colossus data center in the region.  
  Source: https://www.businessinsider.com/spacex-half-price-starlink-memphis-residents-2026-6
- **2026-06-30 — SpaceX Cuts Starlink Internet Prices in Memphis After Data Center Opposition** (source n/a)  
  SpaceX is offering discounts for Starlink internet plans in Memphis, Tennessee, as the Elon Musk-led company endures blowback and legal challenges from opponents of its data centers in the area and ...  
  Source: https://www.msn.com/en-us/money/companies/spacex-cuts-starlink-internet-prices-in-memphis-after-data-center-opposition/ar-AA26TZU5
- **2026-07-02 — Elon Musk Denies SpaceX AI Device Report as Starlink Strategy Questions Grow** (source n/a)  
  Elon Musk denied a SpaceX AI device report, but Starlink, xAI, and direct-to-cell strategy raise platform questions for IT teams.  
  Source: https://www.techrepublic.com/article/news-spacex-ai-device-report/
- **2026-06-11 — SpaceX is way ahead of competitors with Starlink, but growth is harder heading into IPO** (source n/a)  
  Heading into its IPO, SpaceX's only profitable business is Starlink. But there are red flags for investors. Average revenue per user is down, just as the company is trying to move into more cities and ...  
  Source: https://www.cnbc.com/2026/06/11/spacex-starlink-growth-getting-harder-ahead-of-ipo.html
- **2026-06-27 — Starlink Mobile Is Coming for AT&T and Verizon: SpaceX Has Spectrum, Still Needs Towers** (source n/a)  
  Starlink mobile service moved from rumor to investor disclosure on June 26 when SpaceX President Gwynne Shotwell told IPO roadshow investors that the company plans to challenge AT&T, Verizon, and T-Mo ...  
  Source: https://www.techtimes.com/articles/319177/20260627/starlink-mobile-coming-t-verizon-spacex-has-spectrum-still-needs-towers.htm
- **2026-06-16 — SpaceX Hits 1,500th Starlink Satellite of 2026 on Its First Launch as a Public Company** (source n/a)  
  A SpaceX Falcon 9 rocket with a payload of 20 Starlink satellites is seen in the evening sky above Lawndale, California after being launched from Vandenberg Space Force Base on June 18, 2024. PATRICK ...  
  Source: https://www.techtimes.com/articles/318494/20260616/spacex-hits-1500th-starlink-satellite-2026-its-first-launch-public-company.htm
- **2026-06-29 — How SpaceX Uses a Secret Launch Subsidy to Make Starlink Look Insanely Profitable** (source n/a)  
  SpaceX charges most of its customers $102 million per rocket launch. It charges Starlink $0.  
  Source: https://www.msn.com/en-us/money/economy/how-spacex-uses-a-secret-launch-subsidy-to-make-starlink-look-insanely-profitable/ar-AA26MJut
- **2026-06-09 — SpaceX: You Are Buying 2030 At The 2026 Offer Price** (source n/a)  
  SpaceX IPO is significantly overvalued at $135, implying a ~$1.77T market cap versus a probability-weighted fair value of $91. Starlink is the core value driver, delivering $7.2B segment EBITDA in ...  
  Source: https://seekingalpha.com/article/4913236-spacex-you-are-buying-2030-at-the-2026-offer-price

### News interpretation

- News flow should be separated into **company fundamentals** (earnings, guidance, deals) and **SpaceX relevance** (direct supply announcements or BOM confirmation).
- For AMD, the strongest SpaceX evidence in the project file is: Versal AI Core in every Starlink V2 sat (CEO confirmed); est. $25-35M/yr (~1% Embedded); strategically iconic but financially small; ASIC risk in 3-5yr
- If news items are generic earnings/AI/industrial-cycle items, they explain share-price movement but do not strengthen the SpaceX-supplier thesis.

## 9. Chokepoint Analysis

| Question | Answer |
|---|---|
| Is it hard to replace? | FPGA/adaptive compute qualification and radiation-tolerant design know-how create switching friction, but SpaceX can migrate toward custom ASICs over time. |
| Is SpaceX revenue material? | Versal AI Core in every Starlink V2 sat (CEO confirmed) |
| Does Bloomberg supply-chain data confirm SpaceX? | No direct SPCX row returned in this pull |
| Main non-SpaceX driver | Embedded recovery + V3 ramp |
| Main kill condition | Evidence remains unverified, SpaceX revenue is immaterial, or valuation already capitalizes the thematic upside. |

## 10. Key Observations

1. **Business quality vs. SpaceX purity:** High-performance compute and adaptive embedded semiconductor supplier spanning EPYC CPUs, Instinct GPUs, Xilinx FPGAs/adaptive SoCs, embedded devices and semi-custom silicon.
2. **Materiality discipline:** Confirmed architectural exposure through Xilinx/Versal-class adaptive compute in Starlink V2 satellites; strategically important because flight compute/RF control is hard to requalify.
3. **Valuation context:** trailing P/E is 179.2x; FY1/FY2/FY3 forward P/E path is 71.3x / 39.4x / 29.2x.
4. **Momentum context:** YTD move is +141.8%; compare against project score 16 and risk level Low.
5. **Supply-chain read-through:** Bloomberg returned 5 suppliers, 5 customers and 0 competitors; the generic supply-chain map is useful but not proof of SpaceX relationship.
6. **Analyst view:** consensus is Strong Buy (4.62) across 68 analysts with target 506.55.
7. **Risk:** SpaceX dollars are tiny versus AI/data-center revenue; valuation is driven by AI GPU/CPU share battles, not Starlink content.

## 11. Data Quality / Missing Fields

| Area | Status |
|---|---|
| Bloomberg reference data | Pulled 50 fields for AMD US Equity |
| Bloomberg estimates | FY1/FY2/FY3 + 1FQ–4FQ pulled with revisions where available |
| Bloomberg supply chain | Pulled suppliers/customers/competitors; competitor field often invalid/empty |
| News | 10 fallback RSS items stored |
| Existing report merge | Upserted into existing report preserving old sections |

## 12. Follow-Up Questions

- What percentage of revenue is truly SpaceX-related, and is it disclosed in filings or only inferred from BOM teardown?
- Is the SpaceX content designed into the current generation only, or into next-generation Starship/Starlink V3/Starshield architectures?
- Are there single-source qualifications, long-term supply agreements, warrants, or customer concentration disclosures?
- Does the market already price the SpaceX angle through a high P/E, high P/S, or extreme YTD momentum?
- What would disconfirm the thesis: alternative supplier, in-house design, contract loss, pricing pressure, or public-equity delisting?

## 13. Bloomberg Field Appendix

| Field | Raw value |
|---|---:|
| NAME | ADVANCED MICRO DEVICES |
| PX_LAST | 517.82 |
| CUR_MKT_CAP | 844357622886.9801 |
| PE_RATIO | 179.1876956045409 |
| PX_TO_BOOK_RATIO | 13.093708106147444 |
| PX_TO_SALES_RATIO | 22.50574641748223 |
| SALES_REV_TURN | 34639.0 |
| NET_INCOME | 4335.0 |
| IS_EPS | 2.67 |
| IS_OPER_INC | 3694.0 |
| GROSS_MARGIN | 49.516441005802704 |
| EBITDA_MARGIN | 19.71218027447002 |
| CF_FREE_CASH_FLOW | 6735.0 |
| CHG_PCT_1D | -4.263423 |
| CHG_PCT_5D | -2.769589 |
| CHG_PCT_1M | 11.02963 |
| CHG_PCT_3M | 138.0782 |
| CHG_PCT_6M | 134.2229 |
| CHG_PCT_YTD | 141.7912 |
| CHG_PCT_1YR | 275.4768 |
| RSI_14D | 52.252872467041016 |
| VOLATILITY_30D | 81.11734667553604 |
| VOLATILITY_90D | 74.96776529943739 |
| BETA_RAW_OVERRIDABLE | 2.0165852283526027 |
| BEST_TARGET_PRICE | 506.5466613769531 |
| EQY_REC_CONS | 4.617647171020508 |
| TOT_ANALYST_REC | 68 |
| EQY_SH_OUT | 1630.6009999999999 |
| EQY_FLOAT | 1624.619 |
| NEWS_SENTIMENT | 0.10678147706595072 |

## 14. Conclusion

AMD belongs in the SpaceX supply-chain dashboard as **Duopoly Chokepoint** with verification status **Confirmed**. The central analytical point is not whether the company is high quality in isolation, but whether SpaceX demand is material, durable and difficult to substitute. For this name, the working conclusion is: Versal AI Core in every Starlink V2 sat (CEO confirmed); est. $25-35M/yr (~1% Embedded); strategically iconic but financially small; ASIC risk in 3-5yr
