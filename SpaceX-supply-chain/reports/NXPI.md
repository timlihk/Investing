# NXPI -- NXP Semiconductors

**Score: 32/100 | Chokepoint: 10/25 | HOLD**

## Thesis

Probable SpaceX supplier via PowerPC microcontrollers in Falcon 9 engine and grid fin control systems. NXP inherited the PowerPC MCU line from Freescale (acquired 2015). Falcon 9's flight computers use triple-redundant PowerPC MCUs for engine control -- a well-documented architecture. However, SpaceX uses commercial-off-the-shelf (COTS) parts with system-level radiation tolerance rather than rad-hardened chips, meaning the switching cost is lower than typical space-grade components. NXP's automotive/industrial focus means SpaceX is financially invisible.

## SpaceX Relationship

PROBABLE -- PowerPC MCUs in Falcon 9 engine microcontrollers (documented in SpaceX AMA and public talks). SpaceX uses COTS PowerPC with triple-redundancy rather than rad-hardened parts. Not confirmed in any NXP filing or IR communication. Starship may use different architecture.

## Chokepoint Score: 10/25

| # | Question | Score | Rationale |
|---|----------|-------|-----------|
| 1 | What breaks if they stop shipping? | 3 | Engine control delayed -- but RISC-V/ARM alternatives emerging |
| 2 | How many alternatives exist? | 2 | PowerPC is legacy; ARM Cortex-R, RISC-V alternatives viable for new designs |
| 3 | How long to qualify a replacement? | 2 | 6-24 months; SpaceX uses COTS, not space-grade qual |
| 4 | What % of customer COGS? | 1 | Sub-$50 MCUs per engine; negligible vs rocket cost |
| 5 | Is capacity physically constrained? | 2 | PowerPC MCUs are mature node; capacity available but requalification needed |

**Tier: Competitive with Differentiation**

Note: Chokepoint capped because (a) unconfirmed in filings and (b) SpaceX COTS approach reduces qualification barriers vs traditional aerospace.

## SpaceX Revenue Exposure

| Metric | Value | Confidence |
|--------|-------|------------|
| Estimated SpaceX Revenue | $1-5M | Very Low |
| % of Total Revenue | <0.05% | Estimated |
| % of Industrial/IoT Segment | <0.1% | Estimated |
| Trajectory | Flat to declining | Estimated |

Methodology: ~100 Falcon 9 launches/yr x 9 engines x 3 MCUs x ~$15-30/MCU = $0.4-0.8M for engines; grid fins, avionics add some. Starship transition may change architecture entirely.

## Price Action (as of March 26, 2026)

| Metric | Value |
|--------|-------|
| Price | $197.53 |
| 52-Week High | $256.36 |
| 52-Week Low | $148.09 |
| Market Cap | $49.9B |
| % Off 52-Week High | -23% |

## 5-Year Historical Financials

| Metric | FY2021 | FY2022 | FY2023 | FY2024 | FY2025 |
|--------|--------|--------|--------|--------|--------|
| Revenue | $11.1B | $13.2B | $13.3B | $12.6B | $12.3B |
| Revenue Growth % | +28% | +19% | +1% | -5% | -3% |
| Gross Margin % (non-GAAP) | ~56% | ~58% | ~57% | ~57% | ~57% |
| Net Income | $1.9B | $2.8B | $2.8B | $2.5B | ~$2.4B (est.) |
| EPS (Diluted) | ~$7.00 | ~$10.50 | ~$10.80 | ~$9.80 | $11.81 (non-GAAP) |

## 3-Year Forward Projections (Consensus)

| Metric | FY2026E | FY2027E | FY2028E |
|--------|---------|---------|---------|
| Revenue | $13.7B | $15.1B | N/A |
| EPS | $13.99 | $17.00 | N/A |

Source: 35 analysts, consensus "Buy," avg PT $261.

## Latest Earnings: Q4 2025 (February 2026)

Revenue $3.34B (+7% YoY, +5% QoQ), beating consensus $3.3B. Non-GAAP EPS $3.35 vs consensus $3.30. Full-year 2025 revenue $12.27B (-3% YoY). Non-GAAP gross margin 56.8%, operating margin 33.1%. Q1 2026 guidance: revenue $3.15B (+11% YoY). Automotive and Industrial/IoT expected to recover. No mention of SpaceX, space, or satellite in earnings materials.

## Scoring

| Dimension | Score | Max | Rationale |
|-----------|-------|-----|-----------|
| Chokepoint Strength | 9 | 30 | 10/25 raw = Competitive tier (7-13 pts) |
| Financial Strength | 18 | 25 | 57% GM, solid FCF, manageable debt |
| Growth | 7 | 20 | Revenue declining; auto cycle recovering slowly |
| Valuation | 10 | 15 | 14x FY2026E EPS; reasonable for mature semi |
| Catalyst & Timing | 2 | 10 | No SpaceX catalyst; auto recovery is the story |
| **Subtotal** | **46** | **100** | |

### Signal Adjustments
- Unconfirmed supplier relationship: -3
- Vertical integration risk (Starship may use different MCU): -3
- PowerPC legacy declining: -2
- Automotive cycle recovery (own merits): +2

**Adjusted Score: ~32/100** (penalized for unconfirmed + legacy architecture risk)

## Risks

- **Unconfirmed relationship**: No NXP filing mentions SpaceX
- **Architecture migration**: Starship may move to ARM/RISC-V, obsoleting PowerPC MCUs
- **SpaceX COTS philosophy**: Lower switching costs than traditional aerospace
- **Automotive slowdown**: Core business headwind independent of SpaceX
- **PowerPC sunset risk**: NXP de-emphasizing PowerPC for ARM-based i.MX line

## SpaceX DD Checklist

- [x] Supplier relationship confirmed? Probable only (public SpaceX talks mention PowerPC, not NXP by name)
- [x] % of revenue from SpaceX? <0.05% -- completely immaterial
- [x] Could SpaceX in-house? No, but could switch to ARM/RISC-V
- [x] TAM from SpaceX big enough to matter? No ($1-5M vs $12.3B revenue)
- [x] Benefits from both launch and Starlink? Launch only (Falcon 9 engines); Starlink terminals use different MCUs (STM32)
- [x] Thesis survives IPO delay? N/A -- no SpaceX thesis

## Verdict

**HOLD** -- on own merits as an auto/industrial semi leader recovering from a downcycle. **AVOID** as a SpaceX play. The PowerPC MCU relationship is probable but financially invisible, architecturally at risk, and provides no chokepoint leverage.

**One-liner:** Probable Falcon 9 PowerPC MCUs but COTS philosophy + architecture migration risk = zero chokepoint; buy for auto recovery, not rockets.

## Missing-Ticker Deep Research Update — July 2026

### NXPI — NXP SEMICONDUCTORS NV Dashboard Report

**Generated:** 2026-07-05
**Primary sources:** Bloomberg MCP (`bloomberg_get_reference_data`, `bloomberg_get_supply_chain`, `bloomberg_get_estimates_detail`), Bing/Yahoo news RSS fallback (Brave Search quota hit 429), existing SpaceX supply-chain scoring TSVs.
**Research stance:** Evidence map only; not investment advice or a buy/sell recommendation.

## 1. Executive Snapshot

| Dimension | Data | Assessment |
|---|---:|---|
| Bloomberg ticker | NXPI US Equity | Identifier used for all Bloomberg calls |
| Company | NXP SEMICONDUCTORS NV | Semiconductors & Semiconductor |
| Country / currency | NL / USD | Use currency labels carefully for non-US listings |
| Project chokepoint tier | Competitive with Differentiation | Probable PowerPC MCUs in Falcon 9 engines; COTS approach lowers switching cost; <0.05% of $12.3B rev; architecture migration risk |
| Project score | 10 | Detailed score total: 10 |
| Verification status | Probable | From results.tsv SpaceX supply-chain review |
| Risk level | Low | Project qualitative risk flag |
| Primary catalyst | Auto cycle recovery | Not necessarily SpaceX-specific |

## 2. Company Profile

- **Business:** NXP supplies automotive, industrial, secure connectivity, microcontrollers, processors, RF and power-management semiconductors.
- **Bloomberg sector:** Information Technology / Semiconductors & Semiconductor / Semiconductors
- **Why it is in the SpaceX map:** Probable Falcon/engine controller COTS microcontroller exposure and broad aerospace embedded use; not a confirmed Starlink content winner.
- **Chokepoint logic:** Automotive-grade/industrial MCU qualification matters, but COTS strategy keeps alternatives open.
- **Key risk framing:** Auto cycle, China/Europe exposure, architecture migration.
- **Interpretation:** Treat this company as a SpaceX-supply-chain proxy only to the extent that the supply-chain evidence is verified and material relative to company revenue.

## 3. SpaceX Supply-Chain Role

| Topic | Evidence / interpretation |
|---|---|
| Project note | Probable PowerPC MCUs in Falcon 9 engines; COTS approach lowers switching cost; <0.05% of $12.3B rev; architecture migration risk |
| Verification | Probable |
| Chokepoint tier | Competitive with Differentiation |
| Prior project stance label | HOLD (legacy dashboard label; not a recommendation) |
| Revenue materiality | Low / symbolic unless otherwise disclosed |
| SpaceX transmission mechanism | Probable Falcon/engine controller COTS microcontroller exposure and broad aerospace embedded use; not a confirmed Starlink content winner. |

### Chokepoint Score Components

| Component | Score | What it means |
|---|---:|---|
| Uniqueness | 3 | Product/process differentiation versus alternatives |
| Switching cost | 2 | Requalification / redesign burden |
| Scarcity | 2 | Number of credible alternate suppliers |
| Pricing power | 1 | Ability to capture economics from demand |
| SpaceX exposure | 2 | Revenue sensitivity to SpaceX programs |
| Total | 10 | Dashboard aggregate |

## 4. Bloomberg Financial Snapshot

| Metric | Value | Assessment |
|---|---:|---|
| Price | 273.36 | Latest Bloomberg reference price |
| Open / High / Low | 281.53 / 285.94 / 267.55 | Current session range from Bloomberg reference data |
| Market cap | $69.02B | Scale of company versus SpaceX-exposure materiality |
| Revenue | $12,269.0 | Reported sales/revenue field |
| Net income | $2,021.0 | Profitability baseline |
| Operating income | $3,047.0 | Operating earnings if field available |
| EPS | $8.00 | Reported EPS field |
| Gross margin | 54.7% | Bloomberg percentages are already scaled |
| EBITDA margin | 37.7% | Operating leverage / profitability quality |
| Operating margin | 24.8% | Core margin |
| Free cash flow | $2,423.0 | Cash conversion |
| Cash & equivalents | $3,267.0 | Liquidity |
| Total assets | $26,560.0 | Balance-sheet scale |
| Debt / EBITDA | 2.5x | Leverage |
| P/E | 26.0x | Trailing valuation |
| P/B | 6.3x | Book multiple |
| P/S | 5.5x | Sales multiple |
| Dividend yield | 1.5% | Income contribution |

## 5. Market Momentum & Technical Indicators

| Metric | Value | Interpretation |
|---|---:|---|
| Price change 1D | -2.1% | Momentum context; not a valuation signal by itself |
| Price change 5D | -8.5% | Momentum context; not a valuation signal by itself |
| Price change 1M | -7.6% | Momentum context; not a valuation signal by itself |
| Price change 3M | +40.5% | Momentum context; not a valuation signal by itself |
| Price change 6M | +22.1% | Momentum context; not a valuation signal by itself |
| Price change YTD | +25.9% | Momentum context; not a valuation signal by itself |
| Price change 1Y | +17.8% | Momentum context; not a valuation signal by itself |
| RSI 14D | 40.7 | <30 oversold, >70 overbought; read with trend and volatility |
| 30D volatility | 62.1% | Annualized short-term volatility from Bloomberg |
| 90D volatility | 61.2% | Medium-term risk regime |
| Beta | 1.48 | Market sensitivity |
| Volume | 5,660,833 | Latest/reference volume |
| 20D avg volume | 4,825,242 | Liquidity benchmark |
| Turnover | $1.55B | Trading value; important for execution risk |

### Technical observations

- Current RSI is **40.7**; classify as neutral / trend-dependent.
- 30D volatility of **62.1%** and beta of **1.48** determine whether this is suitable as a stable SpaceX proxy or a high-beta thematic trade.
- YTD change of **+25.9%** should be compared with the project score; a weak SpaceX link plus strong YTD momentum often indicates theme-chasing risk.

## 6. Analyst Estimates & Price Targets

| Metric | FY1E | FY2E | FY3E |
|---|---:|---:|---:|
| EPS | $14.75 | $17.72 | $20.97 |
| EPS median | $14.87 | $17.46 | $21.14 |
| EPS 4-week revision | $0.08 | $0.15 | $0.29 |
| Sales | $14,073.9 | $15,580.6 | $16,900.2 |
| Sales growth | — | +10.7% | +8.5% |
| EBITDA | $5,608.5 | $6,582.4 | $7,339.7 |
| Net income | $3,727.3 | $4,367.6 | $5,026.2 |
| Forward P/E | 18.5x | 15.4x | 13.0x |

### Quarterly consensus trajectory

| Period | EPS | Sales | EBITDA | Net income |
|---|---:|---:|---:|---:|
| 1FQ | $3.54 | $3,455.2 | $1,359.1 | $889.2 |
| 2FQ | $4.00 | $3,681.3 | $1,511.8 | $1,006.4 |
| 3FQ | $4.21 | $3,757.7 | $1,571.8 | $1,054.0 |
| 4FQ | $3.87 | $3,595.0 | $1,479.5 | $963.4 |

### Analyst target / consensus

| Field | Value |
|---|---:|
| Bloomberg target price | 313.36 |
| Consensus rating | Buy (4.40) |
| Analyst count | 30 |
| Bloomberg news sentiment | 0.00 |
| Daily average sentiment | 0.00 |

## 7. Bloomberg Supply Chain Data

### Suppliers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | 2330 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 2 | GFS US Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 3 | 4004 JP Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 4 | ARM US Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 5 | 600584 CH Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |

### Customers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | AVT US Equity | Customer relationship returned by Bloomberg |
| 2 | AAPL US Equity | Customer relationship returned by Bloomberg |
| 3 | RBOS GR Equity | Customer relationship returned by Bloomberg |
| 4 | 005930 KS Equity | Customer relationship returned by Bloomberg |
| 5 | 1810 HK Equity | Customer relationship returned by Bloomberg |

### Competitors returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| — | N/A | Bloomberg competitor field returned empty/invalid for this security |

### Supply-chain interpretation

- Suppliers: 2330 TT Equity, GFS US Equity, 4004 JP Equity, ARM US Equity, 600584 CH Equity
- Customers: AVT US Equity, AAPL US Equity, RBOS GR Equity, 005930 KS Equity, 1810 HK Equity
- Competitors: N/A / not returned by Bloomberg supply-chain endpoint
- SpaceX-specific supply-chain evidence remains: **Probable**; do not infer a SpaceX customer/supplier relationship from generic Bloomberg customers unless `SPCX US Equity` or named SpaceX data appears.

## 8. Recent News: April–July 2026 Search

_News source note: Brave Search returned HTTP 429 during this batch. I used Bing News RSS/Yahoo Finance search fallback and kept the query metadata in `news-missing24.json`._

- **2026-07-03 — What to expect from NXP Semiconductors’ Q2 2026 earnings report** (source n/a)  
  Headquartered in Eindhoven, the Netherlands, NXP Semiconductors N.V. (NXPI) designs and manufactures semiconductor products for automotive, industrial, mobile, and connected devices. With a market cap ...  
  Source: https://www.msn.com/en-us/money/top-stocks/what-to-expect-from-nxp-semiconductors-q2-2026-earnings-report/ar-AA278Lli
- **2026-04-24 — NXPI to Report Q1 Earnings: What's in the Cards for the Stock?** (source n/a)  
  NXP SemiconductorsNXPI is scheduled to report first-quarter 2026 results on April 28, after market close. NXPI expects first-quarter revenues between $3.05 billion and $3.25 billion. The Zacks ...  
  Source: https://www.theglobeandmail.com/investing/markets/stocks/GRMN-N/pressreleases/1501549/nxpi-to-report-q1-earnings-what-s-in-the-cards-for-the-stock/
- **2026-07-01 — Q1 earnings highlights: NXP Semiconductors (NASDAQ:NXPI) vs the rest of the analog semiconductors stocks** (source n/a)  
  Earnings results often indicate what direction a company will take in the months ahead. With Q1 behind us, let’s have a look at NXP Semiconductors (NASDAQ:NXPI) and its peers. Demand for analog chips ...  
  Source: https://www.msn.com/en-us/money/topstocks/q1-earnings-highlights-nxp-semiconductors-nasdaqnxpi-vs-the-rest-of-the-analog-semiconductors-stocks/ar-AA27353f
- **2026-04-20 — Wells Fargo resets NXP Semiconductors forecast ahead of earnings** (source n/a)  
  Three Wall Street firms turned more cautious on NXP Semiconductors in the same week, all pointing to the same concern: The automotive market is not recovering fast enough. Wells Fargo downgraded NXP ...  
  Source: https://www.aol.com/articles/wells-fargo-resets-nxp-semiconductors-215400000.html
- **2026-07-01 — Will NXP (NXPI)ʼs New Investor Relations Leader Subtly Reframe Its Automotive and AI-Edge Story?** (source n/a)  
  In June 2026, NXP Semiconductors N.V. announced that longtime Senior Vice President of Investor Relations Jeff Palmer will retire after 16 years, with former Uber Global Head of FP&A and Corporate ...  
  Source: https://uk.finance.yahoo.com/news/nxp-nxpi-investor-relations-leader-153047816.html
- **2026-06-13 — NXP Semiconductors (NXPI) Stock Valuation After Strong Multi Year Momentum And Modest Overvaluation Signals** (source n/a)  
  Why NXP Semiconductors (NasdaqGS:NXPI) is on investors’ radar today NXP Semiconductors (NasdaqGS:NXPI) is drawing attention after a strong multi year performance, with the stock showing double digit ...  
  Source: https://finance.yahoo.com/markets/stocks/articles/nxp-semiconductors-nxpi-stock-valuation-161241805.html
- **2026-06-21 — NXP Semiconductors N.V. (NXPI) Reports Quarterly Dividend** (source n/a)  
  NXP Semiconductors N.V. (NASDAQ:NXPI) is among the 10 Best EV Stocks to Invest In According to Hedge Funds. On June 11, NXP Semiconductors N.V. (NASDAQ:NXPI) announced an interim dividend. NXP USA, ...  
  Source: https://www.insidermonkey.com/blog/nxp-semiconductors-n-v-nxpi-reports-quarterly-dividend-1786030/
- **2026-06-05 — Has NXP Semiconductors (NXPI) Run Too Far After Its Recent 45% One Year Surge** (source n/a)  
  Wondering if NXP Semiconductors at around US$295.96 is offering fair value or if you might be paying too much for recent excitement. The stock is up 33.7% year to date and 45.2% over the last year, ...  
  Source: https://finance.yahoo.com/markets/stocks/articles/nxp-semiconductors-nxpi-run-too-061035073.html

### News interpretation

- News flow should be separated into **company fundamentals** (earnings, guidance, deals) and **SpaceX relevance** (direct supply announcements or BOM confirmation).
- For NXPI, the strongest SpaceX evidence in the project file is: Probable PowerPC MCUs in Falcon 9 engines; COTS approach lowers switching cost; <0.05% of $12.3B rev; architecture migration risk
- If news items are generic earnings/AI/industrial-cycle items, they explain share-price movement but do not strengthen the SpaceX-supplier thesis.

## 9. Chokepoint Analysis

| Question | Answer |
|---|---|
| Is it hard to replace? | Automotive-grade/industrial MCU qualification matters, but COTS strategy keeps alternatives open. |
| Is SpaceX revenue material? | Probable PowerPC MCUs in Falcon 9 engines |
| Does Bloomberg supply-chain data confirm SpaceX? | No direct SPCX row returned in this pull |
| Main non-SpaceX driver | Auto cycle recovery |
| Main kill condition | Evidence remains unverified, SpaceX revenue is immaterial, or valuation already capitalizes the thematic upside. |

## 10. Key Observations

1. **Business quality vs. SpaceX purity:** NXP supplies automotive, industrial, secure connectivity, microcontrollers, processors, RF and power-management semiconductors.
2. **Materiality discipline:** Probable Falcon/engine controller COTS microcontroller exposure and broad aerospace embedded use; not a confirmed Starlink content winner.
3. **Valuation context:** trailing P/E is 26.0x; FY1/FY2/FY3 forward P/E path is 18.5x / 15.4x / 13.0x.
4. **Momentum context:** YTD move is +25.9%; compare against project score 10 and risk level Low.
5. **Supply-chain read-through:** Bloomberg returned 5 suppliers, 5 customers and 0 competitors; the generic supply-chain map is useful but not proof of SpaceX relationship.
6. **Analyst view:** consensus is Buy (4.40) across 30 analysts with target 313.36.
7. **Risk:** Auto cycle, China/Europe exposure, architecture migration.

## 11. Data Quality / Missing Fields

| Area | Status |
|---|---|
| Bloomberg reference data | Pulled 50 fields for NXPI US Equity |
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
| NAME | NXP SEMICONDUCTORS NV |
| PX_LAST | 273.36 |
| CUR_MKT_CAP | 69015494155.44 |
| PE_RATIO | 25.968238432782385 |
| PX_TO_BOOK_RATIO | 6.319901738760729 |
| PX_TO_SALES_RATIO | 5.47074625201802 |
| SALES_REV_TURN | 12269.0 |
| NET_INCOME | 2021.0 |
| IS_EPS | 8.0 |
| IS_OPER_INC | 3047.0 |
| GROSS_MARGIN | 54.73958757844974 |
| EBITDA_MARGIN | 37.6773682124455 |
| CF_FREE_CASH_FLOW | 2423.0 |
| CHG_PCT_1D | -2.084677 |
| CHG_PCT_5D | -8.465042 |
| CHG_PCT_1M | -7.636164 |
| CHG_PCT_3M | 40.50886 |
| CHG_PCT_6M | 22.10112 |
| CHG_PCT_YTD | 25.93753 |
| CHG_PCT_1YR | 17.77682 |
| RSI_14D | 40.7063102722168 |
| VOLATILITY_30D | 62.1094736663857 |
| VOLATILITY_90D | 61.16894780830526 |
| BETA_RAW_OVERRIDABLE | 1.483592657582493 |
| BEST_TARGET_PRICE | 313.3571472167969 |
| EQY_REC_CONS | 4.400000095367432 |
| TOT_ANALYST_REC | 30 |
| EQY_SH_OUT | 252.47109999999998 |
| EQY_FLOAT | 252.1317 |
| NEWS_SENTIMENT | 0.0 |

## 14. Conclusion

NXPI belongs in the SpaceX supply-chain dashboard as **Competitive with Differentiation** with verification status **Probable**. The central analytical point is not whether the company is high quality in isolation, but whether SpaceX demand is material, durable and difficult to substitute. For this name, the working conclusion is: Probable PowerPC MCUs in Falcon 9 engines; COTS approach lowers switching cost; <0.05% of $12.3B rev; architecture migration risk
