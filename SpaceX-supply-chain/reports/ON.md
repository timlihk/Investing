# ON — ON Semiconductor (onsemi)
## Date: 2026-03-29
## Score: 27/100
## Chokepoint Tier: Commodity / Indirect

### Thesis
Confirmed via teardown: FDMS86182 power MOSFETs found on Starlink Rev 3 (V2) terminal power board. However, these are commodity power semiconductors with abundant alternatives from Infineon, Vishay, Nexperia, and others. onsemi is a large-cap analog/power semi company undergoing a strategic pivot toward SiC automotive, but Starlink is an afterthought in a $6B revenue base.

### SpaceX Relationship: CONFIRMED (teardown)
- **Source**: Oleg Kutkov teardown of Starlink Rev 3 (V2) power architecture (Dec 2024)
- **Part**: FDMS86182 — 100V N-channel MOSFET in SO-8 package
- **Function**: Power switching on terminal power board, 250 KHz switching frequency, 12V output
- **Volume**: Two MOSFETs per terminal. At ~2M terminals/year, ~4M units = ~$2-4M revenue
- **Catalog part**: Not co-designed, standard catalog component available from distributors

### Chokepoint Test

| Question | Score | Rationale |
|----------|-------|-----------|
| Breakage | 1 | Terminal production continues with trivial BOM swap. No disruption |
| Alternatives | 1 | 10+ viable MOSFET suppliers (Infineon, Vishay, Nexperia, TI, Toshiba, etc.) |
| Qualification | 2 | Consumer-grade terminal, not space-grade. Qualification <6 months |
| COGS | 1 | Sub-$1 part on a $400-600 terminal BOM. Irrelevant cost |
| Capacity | 1 | Massive global MOSFET capacity. No constraints |
| **Total** | **6/25** | |

### SpaceX Revenue Exposure

| Metric | Value | Confidence |
|--------|-------|------------|
| Estimated SpaceX Revenue | $2-4M/yr | Low-Medium |
| % of Total Revenue | <0.07% | Estimated |
| % of Power Solutions Segment | <0.1% | Estimated |
| Trajectory | Flat to declining (BOM cost pressure) | Estimated |

Methodology: ~2M Starlink terminals/year x 2 MOSFETs x $0.50-1.00 ASP. Immaterial by any measure.

### Price Action

| Metric | Value |
|--------|-------|
| Current Price | ~$63.10 |
| 52-Week Range | $31.04 - $73.76 |
| Market Cap | ~$24.9B |
| % Off 52-Week High | -14.5% |
| Analyst Consensus Target | $67.28 (12 Buy, 22 Hold) |

### 5-Year Historical Financials

| Metric | FY2021 | FY2022 | FY2023 | FY2024 | FY2025 |
|--------|--------|--------|--------|--------|--------|
| Revenue ($B) | 6.74 | 8.33 | 8.25 | 7.08 | 6.00 |
| Revenue Growth % | +28% | +24% | -1% | -14% | -15% |
| Gross Margin % | 38.3% | 48.5% | 47.3% | 45.1% | 38.4% |
| Operating Margin % | 20.5% | 32.8% | 31.5% | 26.1% | 16.1% |
| Net Income ($B) | 1.01 | 1.90 | 2.19 | 1.59 | 0.97 (est) |
| EPS | $2.30 | $4.26 | $4.89 | $3.66 | $2.30 (est) |
| FCF ($B) | 1.4 | 2.3 | 2.7 | 1.8 | 1.4 |

Note: Revenue and margins peaked in 2022-2023 semiconductor cycle. Now in cyclical downturn with strategic pivot to SiC/automotive.

### 3-Year Forward Projections

| Metric | FY2026E | FY2027E | FY2028E |
|--------|---------|---------|---------|
| Revenue ($B) | 6.0-6.3 | 6.5-7.0 | 7.0-7.5 |
| EPS | $2.40-2.70 | $3.00-3.50 | $3.50-4.00 |

Source: Q1 2026 guidance $1.44-1.54B implies ~$6B run rate. 24 analysts, consensus "Buy." Recovery driven by automotive SiC and AI data center, not Starlink.

### Latest IR / Earnings Call Review (Q4 2025)
- Revenue $1.53B, EPS $0.64 (beat by $0.02)
- Full year 2025: $6.0B revenue, 38.4% non-GAAP gross margin
- Record FCF of $1.4B (24% of revenue)
- **No mention of SpaceX or Starlink** in Q4 2025 call
- Launched "Treo Platform" for AI data center power
- Exiting $300M of non-core revenue in 2026 to focus on SiC/automotive
- Q1 2026 guidance: $1.44-1.54B revenue, first Y/Y growth since downturn

### Scoring

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Chokepoint Strength (30) | 6 | Commodity MOSFET, 10+ alternatives, zero switching cost |
| Financial Strength (25) | 13 | GM 38%, good FCF, but declining from peak |
| Growth (20) | 6 | Revenue declining 15% Y/Y, recovery nascent |
| Valuation (15) | 7 | ~26x forward PE, fair for cyclical semi in trough |
| Catalyst & Timing (10) | 2 | Zero SpaceX catalyst. SiC/auto story irrelevant to thesis |
| **Subtotal** | **34** | |
| Bearish: Commodity part, zero leverage | -3 | |
| Bearish: SpaceX <0.1% of revenue | -4 | |
| **Total** | **27/100** | |

### Risks
- **Irrelevance risk**: SpaceX exposure so small it literally does not matter
- Cyclical downturn in automotive/industrial continues
- SiC competition from Wolfspeed, Infineon, STM
- SpaceX actively reducing terminal BOM cost — may switch to cheaper MOSFETs

### Verdict: AVOID for Starlink
Confirmed supplier but completely irrelevant to investment thesis. Sub-$1 commodity MOSFET in a $25B company. Own onsemi for the SiC/automotive pivot, not for SpaceX.

**One-liner:** Confirmed but irrelevant — a fifty-cent MOSFET does not make a space thesis in a $25B semiconductor company.

### Source Trail
| Source | Date |
|--------|------|
| Oleg Kutkov Starlink Rev 3 Power Architecture Teardown | 2024-12 |
| onsemi Q4 2025 Earnings Call | 2026-02 |
| onsemi Q1 2026 Guidance | 2026-02 |
| MacroTrends ON Semiconductor Financials | 2026 |
| Yahoo Finance ON Price Data | 2026-03 |

## Missing-Ticker Deep Research Update — July 2026

### ON — ON SEMICONDUCTOR Dashboard Report

**Generated:** 2026-07-05
**Primary sources:** Bloomberg MCP (`bloomberg_get_reference_data`, `bloomberg_get_supply_chain`, `bloomberg_get_estimates_detail`), Bing/Yahoo news RSS fallback (Brave Search quota hit 429), existing SpaceX supply-chain scoring TSVs.
**Research stance:** Evidence map only; not investment advice or a buy/sell recommendation.

## 1. Executive Snapshot

| Dimension | Data | Assessment |
|---|---:|---|
| Bloomberg ticker | ON US Equity | Identifier used for all Bloomberg calls |
| Company | ON SEMICONDUCTOR | Semiconductors & Semiconductor |
| Country / currency | US / USD | Use currency labels carefully for non-US listings |
| Project chokepoint tier | Commodity / Indirect | Confirmed FDMS86182 MOSFET in Starlink Rev 3; commodity power semi with 10+ alternatives; <0.07% of $6B revenue |
| Project score | 6 | Detailed score total: 6 |
| Verification status | Confirmed | From results.tsv SpaceX supply-chain review |
| Risk level | Low | Project qualitative risk flag |
| Primary catalyst | SiC automotive pivot | Not necessarily SpaceX-specific |

## 2. Company Profile

- **Business:** onsemi supplies power semiconductors, sensors, SiC, MOSFETs and analog products to automotive, industrial and communications customers.
- **Bloomberg sector:** Information Technology / Semiconductors & Semiconductor / Semiconductors
- **Why it is in the SpaceX map:** Confirmed Starlink MOSFET/discrete power content; commodity power semiconductor exposure.
- **Chokepoint logic:** Power semis are critical for boards but substitutable unless uniquely qualified.
- **Key risk framing:** SiC/EV cycle, price pressure, and small SpaceX revenue share.
- **Interpretation:** Treat this company as a SpaceX-supply-chain proxy only to the extent that the supply-chain evidence is verified and material relative to company revenue.

## 3. SpaceX Supply-Chain Role

| Topic | Evidence / interpretation |
|---|---|
| Project note | Confirmed FDMS86182 MOSFET in Starlink Rev 3; commodity power semi with 10+ alternatives; <0.07% of $6B revenue |
| Verification | Confirmed |
| Chokepoint tier | Commodity / Indirect |
| Prior project stance label | AVOID (legacy dashboard label; not a recommendation) |
| Revenue materiality | Low / symbolic unless otherwise disclosed |
| SpaceX transmission mechanism | Confirmed Starlink MOSFET/discrete power content; commodity power semiconductor exposure. |

### Chokepoint Score Components

| Component | Score | What it means |
|---|---:|---|
| Uniqueness | 1 | Product/process differentiation versus alternatives |
| Switching cost | 1 | Requalification / redesign burden |
| Scarcity | 2 | Number of credible alternate suppliers |
| Pricing power | 1 | Ability to capture economics from demand |
| SpaceX exposure | 1 | Revenue sensitivity to SpaceX programs |
| Total | 6 | Dashboard aggregate |

## 4. Bloomberg Financial Snapshot

| Metric | Value | Assessment |
|---|---:|---|
| Price | 91.22 | Latest Bloomberg reference price |
| Open / High / Low | 94.75 / 98.20 / 89.25 | Current session range from Bloomberg reference data |
| Market cap | $35.75B | Scale of company versus SpaceX-exposure materiality |
| Revenue | $5,995.4 | Reported sales/revenue field |
| Net income | $121.0 | Profitability baseline |
| Operating income | $84.2 | Operating earnings if field available |
| EPS | $0.29 | Reported EPS field |
| Gross margin | 33.1% | Bloomberg percentages are already scaled |
| EBITDA margin | 25.5% | Operating leverage / profitability quality |
| Operating margin | 1.4% | Core margin |
| Free cash flow | $1,418.6 | Cash conversion |
| Cash & equivalents | $2,147.6 | Liquidity |
| Total assets | $12,524.1 | Balance-sheet scale |
| Debt / EBITDA | 2.1x | Leverage |
| P/E | 33.8x | Trailing valuation |
| P/B | 4.9x | Book multiple |
| P/S | 6.1x | Sales multiple |
| Dividend yield | 0.0% | Income contribution |

## 5. Market Momentum & Technical Indicators

| Metric | Value | Interpretation |
|---|---:|---|
| Price change 1D | -3.6% | Momentum context; not a valuation signal by itself |
| Price change 5D | -23.2% | Momentum context; not a valuation signal by itself |
| Price change 1M | -22.2% | Momentum context; not a valuation signal by itself |
| Price change 3M | +46.7% | Momentum context; not a valuation signal by itself |
| Price change 6M | +55.4% | Momentum context; not a valuation signal by itself |
| Price change YTD | +68.5% | Momentum context; not a valuation signal by itself |
| Price change 1Y | +61.2% | Momentum context; not a valuation signal by itself |
| RSI 14D | 38.9 | <30 oversold, >70 overbought; read with trend and volatility |
| 30D volatility | 120.2% | Annualized short-term volatility from Bloomberg |
| 90D volatility | 85.3% | Medium-term risk regime |
| Beta | 1.83 | Market sensitivity |
| Volume | 16,104,494 | Latest/reference volume |
| 20D avg volume | 15,274,079 | Liquidity benchmark |
| Turnover | $1.48B | Trading value; important for execution risk |

### Technical observations

- Current RSI is **38.9**; classify as neutral / trend-dependent.
- 30D volatility of **120.2%** and beta of **1.83** determine whether this is suitable as a stable SpaceX proxy or a high-beta thematic trade.
- YTD change of **+68.5%** should be compared with the project score; a weak SpaceX link plus strong YTD momentum often indicates theme-chasing risk.

## 6. Analyst Estimates & Price Targets

| Metric | FY1E | FY2E | FY3E |
|---|---:|---:|---:|
| EPS | $3.09 | $4.31 | $5.92 |
| EPS median | $3.10 | $4.28 | $5.78 |
| EPS 4-week revision | $0.01 | $0.06 | $0.29 |
| Sales | $6,470.1 | $7,197.8 | $8,214.0 |
| Sales growth | — | +11.2% | +14.1% |
| EBITDA | $2,054.4 | $2,570.1 | $3,182.7 |
| Net income | $1,211.7 | $1,649.5 | $2,271.1 |
| Forward P/E | 29.5x | 21.2x | 15.4x |

### Quarterly consensus trajectory

| Period | EPS | Sales | EBITDA | Net income |
|---|---:|---:|---:|---:|
| 1FQ | $0.71 | $1,588.7 | $498.5 | $278.7 |
| 2FQ | $0.83 | $1,662.8 | $538.4 | $323.0 |
| 3FQ | $0.92 | $1,703.7 | $571.0 | $354.2 |
| 4FQ | $0.92 | $1,692.3 | $544.9 | $354.4 |

### Analyst target / consensus

| Field | Value |
|---|---:|
| Bloomberg target price | 113.25 |
| Consensus rating | Buy (3.70) |
| Analyst count | 30 |
| Bloomberg news sentiment | 0.00 |
| Daily average sentiment | 0.00 |

## 7. Bloomberg Supply Chain Data

### Suppliers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | 981 HK Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 2 | AMKR US Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 3 | 4063 JP Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 4 | KLAC US Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 5 | 2449 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |

### Customers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | 3036 TT Equity | Customer relationship returned by Bloomberg |
| 2 | ARW US Equity | Customer relationship returned by Bloomberg |
| 3 | AVT US Equity | Customer relationship returned by Bloomberg |
| 4 | 005380 KS Equity | Customer relationship returned by Bloomberg |
| 5 | KMCACZ CH Equity | Customer relationship returned by Bloomberg |

### Competitors returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| — | N/A | Bloomberg competitor field returned empty/invalid for this security |

### Supply-chain interpretation

- Suppliers: 981 HK Equity, AMKR US Equity, 4063 JP Equity, KLAC US Equity, 2449 TT Equity
- Customers: 3036 TT Equity, ARW US Equity, AVT US Equity, 005380 KS Equity, KMCACZ CH Equity
- Competitors: N/A / not returned by Bloomberg supply-chain endpoint
- SpaceX-specific supply-chain evidence remains: **Confirmed**; do not infer a SpaceX customer/supplier relationship from generic Bloomberg customers unless `SPCX US Equity` or named SpaceX data appears.

## 8. Recent News: April–July 2026 Search

_News source note: Brave Search returned HTTP 429 during this batch. I used Bing News RSS/Yahoo Finance search fallback and kept the query metadata in `news-missing24.json`._

- **2026-06-18 — Can onsemi's Treo platform unlock new automotive opportunities?** (source n/a)  
  onsemi's ON Treo platform is gaining momentum as automakers transition toward software-defined vehicles, creating a significant opportunity for it to expand automotive footprint. During the ...  
  Source: https://www.msn.com/en-us/money/general/can-onsemi-s-treo-platform-unlock-new-automotive-opportunities/ar-AA25YcHq
- **2026-07-02 — Broadcom vs. ON Semiconductor: Which Technology Stock Is a Better Buy in 2026?** (source n/a)  
  Broadcom and ON Semiconductor give chip investors two very different paths into the next semiconductor cycle. The question is which stock offers the better setup as AI spending, industrial demand, and ...  
  Source: https://www.aol.com/finance/broadcom-vs-semiconductor-technology-stock-201900098.html
- **2026-06-25 — Onsemi vs. STMicroelectronics: Which EV chip stock is the better buy?** (source n/a)  
  The electrification of transportation continues to create long-term opportunities for semiconductor companies specializing in power management, silicon carbide (SiC), sensors and automotive ...  
  Source: https://www.msn.com/en-us/money/general/onsemi-vs-stmicroelectronics-which-ev-chip-stock-is-the-better-buy/ar-AA26xcoi
- **2026-06-05 — How onsemi Is Winning in Renewable Energy Infrastructure** (source n/a)  
  Detailed price information for Stmicroelectronics N.V. ADR (STM-N) from The Globe and Mail including charting and trades.  
  Source: https://www.theglobeandmail.com/investing/markets/stocks/STM-N/pressreleases/2326418/how-onsemi-is-winning-in-renewable-energy-infrastructure/
- **2026-06-26 — Why did ON Semiconductor stock plunge 21% after its $7B Synaptics acquisition?** (source n/a)  
  Sell SYNA. The premium is already reflected in the all-stock exchange ratio, and SYNA shareholders are effectively taking ON’s execution risk. If the market is already skeptical of ON’s ability to ...  
  Source: https://invezz.com/news/2026/06/26/why-did-on-semiconductor-stock-plunge-19-after-its-7b-synaptics-acquisition/
- **2026-06-26 — ON Semiconductor Tumbles 20%: Is It Dragging Down Semiconductor Names Like AMD and Intel?** (source n/a)  
  Shares of ON Semiconductor (NASDAQ:ON | ON Price Prediction) are down 20% in early Friday trading, sliding to $95 after the chipmaker unveiled an all-stock acquisition of Synaptics (NASDAQ:SYNA). The ...  
  Source: https://247wallst.com/investing/2026/06/26/on-semiconductor-tumbles-20-is-it-dragging-down-semiconductor-names-like-amd-and-intel/
- **2026-06-29 — onsemi's $7B Synaptics Acquisition Positions The Combined Company For The Robotics Inflection** (source n/a)  
  Synaptics in a $7B all-equity deal, aiming to expand into industrial robotics and automation. Read more on ON and SYNA stocks here.  
  Source: https://seekingalpha.com/article/4918485-onsemis-7b-synaptics-acquisition-positions-the-combined-company-for-the-robotics-inflection
- **2026-06-25 — Onsemi to acquire Synaptics in $7B all-stock deal to expand AI chip portfolio** (source n/a)  
  The companies announced June 25 that they had entered into a definitive agreement under which San Jose-based Synaptics shareholders will receive 1.35 shares of onsemi stock for each Synaptics share.  
  Source: https://www.bizjournals.com/phoenix/news/2026/06/25/onsemi-arizona-acquisition-synaptics-chips.html

### News interpretation

- News flow should be separated into **company fundamentals** (earnings, guidance, deals) and **SpaceX relevance** (direct supply announcements or BOM confirmation).
- For ON, the strongest SpaceX evidence in the project file is: Confirmed FDMS86182 MOSFET in Starlink Rev 3; commodity power semi with 10+ alternatives; <0.07% of $6B revenue
- If news items are generic earnings/AI/industrial-cycle items, they explain share-price movement but do not strengthen the SpaceX-supplier thesis.

## 9. Chokepoint Analysis

| Question | Answer |
|---|---|
| Is it hard to replace? | Power semis are critical for boards but substitutable unless uniquely qualified. |
| Is SpaceX revenue material? | Confirmed FDMS86182 MOSFET in Starlink Rev 3 |
| Does Bloomberg supply-chain data confirm SpaceX? | No direct SPCX row returned in this pull |
| Main non-SpaceX driver | SiC automotive pivot |
| Main kill condition | Evidence remains unverified, SpaceX revenue is immaterial, or valuation already capitalizes the thematic upside. |

## 10. Key Observations

1. **Business quality vs. SpaceX purity:** onsemi supplies power semiconductors, sensors, SiC, MOSFETs and analog products to automotive, industrial and communications customers.
2. **Materiality discipline:** Confirmed Starlink MOSFET/discrete power content; commodity power semiconductor exposure.
3. **Valuation context:** trailing P/E is 33.8x; FY1/FY2/FY3 forward P/E path is 29.5x / 21.2x / 15.4x.
4. **Momentum context:** YTD move is +68.5%; compare against project score 6 and risk level Low.
5. **Supply-chain read-through:** Bloomberg returned 5 suppliers, 5 customers and 0 competitors; the generic supply-chain map is useful but not proof of SpaceX relationship.
6. **Analyst view:** consensus is Buy (3.70) across 30 analysts with target 113.25.
7. **Risk:** SiC/EV cycle, price pressure, and small SpaceX revenue share.

## 11. Data Quality / Missing Fields

| Area | Status |
|---|---|
| Bloomberg reference data | Pulled 50 fields for ON US Equity |
| Bloomberg estimates | FY1/FY2/FY3 + 1FQ–4FQ pulled with revisions where available |
| Bloomberg supply chain | Pulled suppliers/customers/competitors; competitor field often invalid/empty |
| News | 8 fallback RSS items stored |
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
| NAME | ON SEMICONDUCTOR |
| PX_LAST | 91.22 |
| CUR_MKT_CAP | 35749409083.02 |
| PE_RATIO | 33.78109437142358 |
| PX_TO_BOOK_RATIO | 4.895643103501752 |
| PX_TO_SALES_RATIO | 6.0766927352717515 |
| SALES_REV_TURN | 5995.4 |
| NET_INCOME | 121.0 |
| IS_EPS | 0.29 |
| IS_OPER_INC | 84.2 |
| GROSS_MARGIN | 33.09036928311705 |
| EBITDA_MARGIN | 25.50057727197757 |
| CF_FREE_CASH_FLOW | 1418.6 |
| CHG_PCT_1D | -3.603508 |
| CHG_PCT_5D | -23.17669 |
| CHG_PCT_1M | -22.20706 |
| CHG_PCT_3M | 46.67953 |
| CHG_PCT_6M | 55.42682 |
| CHG_PCT_YTD | 68.45798 |
| CHG_PCT_1YR | 61.16608 |
| RSI_14D | 38.8724250793457 |
| VOLATILITY_30D | 120.20912118500044 |
| VOLATILITY_90D | 85.32429989359866 |
| BETA_RAW_OVERRIDABLE | 1.8310446265223732 |
| BEST_TARGET_PRICE | 113.25 |
| EQY_REC_CONS | 3.700000047683716 |
| TOT_ANALYST_REC | 30 |
| EQY_SH_OUT | 391.90319999999997 |
| EQY_FLOAT | 389.6727 |
| NEWS_SENTIMENT | 0.0 |

## 14. Conclusion

ON belongs in the SpaceX supply-chain dashboard as **Commodity / Indirect** with verification status **Confirmed**. The central analytical point is not whether the company is high quality in isolation, but whether SpaceX demand is material, durable and difficult to substitute. For this name, the working conclusion is: Confirmed FDMS86182 MOSFET in Starlink Rev 3; commodity power semi with 10+ alternatives; <0.07% of $6B revenue
