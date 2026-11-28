# LSCC - Lattice Semiconductor

## Date: 2026-03-29
## Score: 30/100
## Chokepoint Tier: Competitive with Differentiation

### Thesis
Lattice Semiconductor makes low-power, small-form-factor FPGAs that are genuinely well-suited for LEO satellite subsystems. The Certus-NX-RT is radiation-tolerant, consumes 4x less power than competitors, and costs 1/10th of traditional rad-hard FPGAs ($10K vs $100K). Frontgrade (formerly CAES) distributes Lattice FPGAs with radiation-tolerant packaging for satellite applications. However, there is zero confirmed SpaceX/Starlink usage -- Starlink V2 satellites use AMD Versal AI Core FPGAs (CEO-confirmed), not Lattice. Lattice's niche is power-efficient control-plane FPGAs, not the high-performance compute FPGAs SpaceX needs for phased-array beamforming.

### SpaceX Relationship: SPECULATED (Low Probability)
- No confirmed Starlink or SpaceX usage in any filing, teardown, or earnings call
- AMD Versal AI Core is the confirmed Starlink V2 satellite FPGA (AMD CEO confirmed)
- Lattice Certus-NX-RT targets LEO satellite control-plane tasks (housekeeping, I/O bridging), not beamforming compute
- Frontgrade/Lattice collaboration targets "distributed satellite computing" for defense/government constellations, not commercial mega-constellations
- **Estimate: SpaceX revenue = $0. Possible use in other LEO constellations (Kuiper, SDA) but unconfirmed**

### Value Chain Position
Lattice is a FABLESS semiconductor company designing low-power FPGAs.
- **Communications & Computing**: Record revenue in FY2025, driven by AI/data center (server FPGA revenue +85% YoY)
- **Industrial & Automotive**: Bread-and-butter markets
- **Space/Defense**: Niche via Frontgrade partnership; Certus-NX-RT is shipping flight-grade units since 2023

### Chokepoint Test

| Question | Score | Rationale |
|----------|-------|-----------|
| Breakage | 2 | SpaceX uses AMD FPGAs, not Lattice; other satellite makers may use Lattice but not critical |
| Alternatives | 2 | AMD/Xilinx, Microchip (PolarFire), Intel/Altera all make space-grade FPGAs |
| Qualification | 3 | Radiation qualification is genuinely hard and long (2+ years); Certus-NX-RT is qualified |
| COGS | 1 | Control-plane FPGAs are small cost items per satellite |
| Capacity | 2 | Fabless; depends on foundry (TSMC 28nm FD-SOI); not uniquely constrained |
| **Total** | **10/25** | |

### Quantitative Snapshot

| Metric | Value |
|--------|-------|
| Stock Price | ~$90.39 |
| Market Cap | ~$12.4B |
| 52-Week Range | ~$42 - $108 |
| FY2025 Revenue | $523.3M (+2.7% YoY) |
| GAAP Gross Margin | 68.2% |
| Non-GAAP Gross Margin | 69.3% |
| Non-GAAP EPS | $1.05 |
| P/E (Non-GAAP) | ~86x |
| Server Revenue Growth | +85% YoY |
| Analyst Consensus | Strong Buy, PT $102 |

### Scoring

| Dimension | Score | Notes |
|-----------|-------|-------|
| Chokepoint Strength (30) | 8 | 10/25 raw; no confirmed SpaceX usage; AMD is the satellite FPGA supplier |
| Financial Strength (25) | 18 | Excellent: 69% gross margin, fabless model, but revenue only $523M and barely growing |
| Growth (20) | 7 | Total revenue +2.7% -- cyclical trough recovery; server segment strong but space is tiny |
| Valuation (15) | 3 | 86x P/E for a company growing <3%; priced for AI FPGA narrative |
| Catalyst & Timing (10) | 2 | Certus-NX-RT shipping but no SpaceX design win; Frontgrade partnership is defense-focused |
| **Subtotal** | **38** | |

### Signal Adjustments
- Unconfirmed SpaceX relationship: **-3**
- AMD confirmed as Starlink satellite FPGA: **-3** (competitor owns the relationship)
- Strong gross margins signal IP quality: **+1**
- RSI near 70 after run from $42 to $90: **-1**

### Bearish Signals
- SpaceX uses AMD Versal, not Lattice, for satellite FPGAs
- Lattice FPGAs are too small for beamforming compute workloads
- 86x P/E on 2.7% revenue growth is extreme
- Space/defense FPGA revenue is likely <5% of total and not disclosed separately

### Final Score: 30/100 (after adjustments from 38, reduced by confirmed competitor ownership of SpaceX FPGA socket)

### Verdict: AVOID
Lattice makes genuinely good low-power FPGAs and the Certus-NX-RT is a real radiation-tolerant product. But SpaceX uses AMD for satellite FPGAs, and Lattice's space revenue is undisclosed and likely tiny. At 86x earnings with sub-3% growth, the stock is priced for an AI FPGA story, not a space story. The SpaceX thesis here is a non-starter.

**One-liner:** Right technology, wrong customer -- SpaceX chose AMD for satellite brains, and 86x P/E leaves no room for speculative space exposure.

### Source Trail
| Source | Date |
|--------|------|
| Lattice FY2025 Results Press Release | 2026-02 |
| Frontgrade/Lattice Certus-NX-RT Collaboration | 2022-01 |
| Certus-NX-RT Radiation Qualification | 2023-03 |
| AMD Versal in Starlink V2 (CEO confirmed) | 2024 |
| StockAnalysis LSCC Data | 2026-03 |

## Missing-Ticker Deep Research Update — July 2026

### LSCC — LATTICE SEMICONDUCTOR CORP Dashboard Report

**Generated:** 2026-07-05
**Primary sources:** Bloomberg MCP (`bloomberg_get_reference_data`, `bloomberg_get_supply_chain`, `bloomberg_get_estimates_detail`), Bing/Yahoo news RSS fallback (Brave Search quota hit 429), existing SpaceX supply-chain scoring TSVs.
**Research stance:** Evidence map only; not investment advice or a buy/sell recommendation.

## 1. Executive Snapshot

| Dimension | Data | Assessment |
|---|---:|---|
| Bloomberg ticker | LSCC US Equity | Identifier used for all Bloomberg calls |
| Company | LATTICE SEMICONDUCTOR CORP | Semiconductors & Semiconductor |
| Country / currency | US / USD | Use currency labels carefully for non-US listings |
| Project chokepoint tier | Competitive / Linked | Rad-tolerant Certus-NX-RT exists but AMD Versal is confirmed Starlink V2 FPGA; 86x P/E on 2.7% growth |
| Project score | 10 | Detailed score total: 10 |
| Verification status | Speculated | From results.tsv SpaceX supply-chain review |
| Risk level | Low | Project qualitative risk flag |
| Primary catalyst | AI FPGA recovery | Not necessarily SpaceX-specific |

## 2. Company Profile

- **Business:** Lattice makes low-power FPGAs and programmable logic for industrial, communications, automotive and edge systems; has radiation-tolerant space products.
- **Bloomberg sector:** Information Technology / Semiconductors & Semiconductor / Semiconductors
- **Why it is in the SpaceX map:** Speculated Starlink/space FPGA alternative; AMD/Xilinx is the confirmed Starlink V2 FPGA path.
- **Chokepoint logic:** Low-power FPGA niche is real, but Starlink-specific proof is weak.
- **Key risk framing:** Premium multiple, slow recovery, competition from AMD/Intel/Microchip.
- **Interpretation:** Treat this company as a SpaceX-supply-chain proxy only to the extent that the supply-chain evidence is verified and material relative to company revenue.

## 3. SpaceX Supply-Chain Role

| Topic | Evidence / interpretation |
|---|---|
| Project note | Rad-tolerant Certus-NX-RT exists but AMD Versal is confirmed Starlink V2 FPGA; 86x P/E on 2.7% growth |
| Verification | Speculated |
| Chokepoint tier | Competitive / Linked |
| Prior project stance label | AVOID (legacy dashboard label; not a recommendation) |
| Revenue materiality | Low / symbolic unless otherwise disclosed |
| SpaceX transmission mechanism | Speculated Starlink/space FPGA alternative; AMD/Xilinx is the confirmed Starlink V2 FPGA path. |

### Chokepoint Score Components

| Component | Score | What it means |
|---|---:|---|
| Uniqueness | 2 | Product/process differentiation versus alternatives |
| Switching cost | 2 | Requalification / redesign burden |
| Scarcity | 3 | Number of credible alternate suppliers |
| Pricing power | 1 | Ability to capture economics from demand |
| SpaceX exposure | 2 | Revenue sensitivity to SpaceX programs |
| Total | 10 | Dashboard aggregate |

## 4. Bloomberg Financial Snapshot

| Metric | Value | Assessment |
|---|---:|---|
| Price | 136.53 | Latest Bloomberg reference price |
| Open / High / Low | 146.52 / 146.52 / 130.17 | Current session range from Bloomberg reference data |
| Market cap | $18.71B | Scale of company versus SpaceX-exposure materiality |
| Revenue | $523.3 | Reported sales/revenue field |
| Net income | $3.1 | Profitability baseline |
| Operating income | $11.2 | Operating earnings if field available |
| EPS | $0.02 | Reported EPS field |
| Gross margin | 68.2% | Bloomberg percentages are already scaled |
| EBITDA margin | 11.8% | Operating leverage / profitability quality |
| Operating margin | 2.1% | Core margin |
| Free cash flow | $132.6 | Cash conversion |
| Cash & equivalents | $133.9 | Liquidity |
| Total assets | $883.1 | Balance-sheet scale |
| Debt / EBITDA | 0.6x | Leverage |
| P/E | 395.0x | Trailing valuation |
| P/B | 25.2x | Book multiple |
| P/S | 32.6x | Sales multiple |
| Dividend yield | 0.0% | Income contribution |

## 5. Market Momentum & Technical Indicators

| Metric | Value | Interpretation |
|---|---:|---|
| Price change 1D | -6.7% | Momentum context; not a valuation signal by itself |
| Price change 5D | -5.3% | Momentum context; not a valuation signal by itself |
| Price change 1M | +0.7% | Momentum context; not a valuation signal by itself |
| Price change 3M | +43.7% | Momentum context; not a valuation signal by itself |
| Price change 6M | +69.4% | Momentum context; not a valuation signal by itself |
| Price change YTD | +85.6% | Momentum context; not a valuation signal by itself |
| Price change 1Y | +162.5% | Momentum context; not a valuation signal by itself |
| RSI 14D | 46.2 | <30 oversold, >70 overbought; read with trend and volatility |
| 30D volatility | 75.4% | Annualized short-term volatility from Bloomberg |
| 90D volatility | 68.7% | Medium-term risk regime |
| Beta | 2.35 | Market sensitivity |
| Volume | 2,462,920 | Latest/reference volume |
| 20D avg volume | 2,080,149 | Liquidity benchmark |
| Turnover | $333.48M | Trading value; important for execution risk |

### Technical observations

- Current RSI is **46.2**; classify as neutral / trend-dependent.
- 30D volatility of **75.4%** and beta of **2.35** determine whether this is suitable as a stable SpaceX proxy or a high-beta thematic trade.
- YTD change of **+85.6%** should be compared with the project score; a weak SpaceX link plus strong YTD momentum often indicates theme-chasing risk.

## 6. Analyst Estimates & Price Targets

| Metric | FY1E | FY2E | FY3E |
|---|---:|---:|---:|
| EPS | $1.81 | $2.36 | $3.24 |
| EPS median | $1.80 | $2.31 | $2.94 |
| EPS 4-week revision | $0.00 | $0.00 | $0.00 |
| Sales | $753.5 | $934.3 | $1,127.6 |
| Sales growth | — | +24.0% | +20.7% |
| EBITDA | $301.4 | $366.8 | $449.7 |
| Net income | $252.5 | $329.9 | $449.2 |
| Forward P/E | 75.3x | 57.9x | 42.2x |

### Quarterly consensus trajectory

| Period | EPS | Sales | EBITDA | Net income |
|---|---:|---:|---:|---:|
| 1FQ | $0.44 | $185.4 | $73.0 | $62.0 |
| 2FQ | $0.47 | $196.9 | $78.6 | $64.8 |
| 3FQ | $0.49 | $206.4 | $81.5 | $68.9 |
| 4FQ | $0.52 | $215.6 | $80.2 | $73.0 |

### Analyst target / consensus

| Field | Value |
|---|---:|
| Bloomberg target price | 145.71 |
| Consensus rating | Strong Buy (4.50) |
| Analyst count | 14 |
| Bloomberg news sentiment | 0.00 |
| Daily average sentiment | 0.00 |

## 7. Bloomberg Supply Chain Data

### Suppliers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | 2330 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 2 | 005930 KS Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 3 | 3711 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 4 | 2454 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 5 | 2303 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |

### Customers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | 005930 KS Equity | Customer relationship returned by Bloomberg |
| 2 | 1211 HK Equity | Customer relationship returned by Bloomberg |
| 3 | ARW US Equity | Customer relationship returned by Bloomberg |
| 4 | 3048 TT Equity | Customer relationship returned by Bloomberg |
| 5 | RBOS GR Equity | Customer relationship returned by Bloomberg |

### Competitors returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| — | N/A | Bloomberg competitor field returned empty/invalid for this security |

### Supply-chain interpretation

- Suppliers: 2330 TT Equity, 005930 KS Equity, 3711 TT Equity, 2454 TT Equity, 2303 TT Equity
- Customers: 005930 KS Equity, 1211 HK Equity, ARW US Equity, 3048 TT Equity, RBOS GR Equity
- Competitors: N/A / not returned by Bloomberg supply-chain endpoint
- SpaceX-specific supply-chain evidence remains: **Speculated**; do not infer a SpaceX customer/supplier relationship from generic Bloomberg customers unless `SPCX US Equity` or named SpaceX data appears.

## 8. Recent News: April–July 2026 Search

_News source note: Brave Search returned HTTP 429 during this batch. I used Bing News RSS/Yahoo Finance search fallback and kept the query metadata in `news-missing24.json`._

- **2026-06-16 — Lattice to showcase industry-leading FPGA innovations at FPGA Conference Europe 2026** (source n/a)  
  Lattice Semiconductor (NASDAQ: LSCC), the low power programmable leader, today announced its exhibition plan for the upcoming FPGA Conference Europe. Lattice will participate in various speaker ...  
  Source: https://www.msn.com/en-us/news/technology/lattice-to-showcase-industry-leading-fpga-innovations-at-fpga-conference-europe-2026/ar-AA25Oafa
- **2026-06-11 — Lattice Semiconductor: Data Centers Fuel Growth As Competitive Risks Mount** (source n/a)  
  Lattice's growth is increasingly driven by its Communications & Computing segment, particularly strong data center server demand, offsetting weakness in Industrials & Embedded. FPGAs remain essential ...  
  Source: https://seekingalpha.com/article/4914072-lattice-semiconductor-data-centers-fuel-growth-as-competitive-risks-mount-downgrade-hold
- **2026-05-27 — ASPEED Technology and Lattice Semiconductor Announce Strategic Partnership to Advance Next-Generation Control for Datacenter Management** (source n/a)  
  ‒ Integration of Lattice FPGA Technology into ASPEED's AST1840 Platform Enables Flexible, Expandable Control for Modern Server Architectures ‒ HSINCHU and HILLSBORO, Ore., May 28, 2026 /PRNewswire/ -- ...  
  Source: https://www.morningstar.com/news/pr-newswire/20260528hk70017/aspeed-technology-and-lattice-semiconductor-announce-strategic-partnership-to-advance-next-generation-control-for-datacenter-management
- **2026-07-01 — Here’s What Supported Lattice Semiconductor Corp.’s (LSCC) Revenue Growth** (source n/a)  
  TimesSquare Capital Management, an equity investment management company, released its “U.S. Mid Cap Growth Strategy” first-quarter 2026 investor letter. A copy of the letter can be downloaded here.  
  Source: https://finance.yahoo.com/markets/stocks/articles/supported-lattice-semiconductor-corp-lscc-125706772.html
- **2026-06-26 — Lattice Semiconductor (LSCC) Wins AI Edge Solution Of The Year For sensAI** (source n/a)  
  Lattice Semiconductor's sensAI solution stack received the "AI Edge Solution of the Year" award at the 2026 AI Breakthrough Awards. The recognition focuses on sensAI's role in AI workloads at the edge ...  
  Source: https://finance.yahoo.com/technology/ai/articles/lattice-semiconductor-lscc-wins-ai-210927485.html
- **2026-06-10 — LSCC Rides on Strong AI-Related Demand: Will the Uptrend Persist?** (source n/a)  
  Lattice Semiconductor LSCC is benefiting from accelerating AI infrastructure and data center demand. The company’s field-programmable gate array solutions are designed to solve several major ...  
  Source: https://www.msn.com/en-us/money/general/lscc-rides-on-strong-ai-related-demand-will-the-uptrend-persist/ar-AA25k1AY

### News interpretation

- News flow should be separated into **company fundamentals** (earnings, guidance, deals) and **SpaceX relevance** (direct supply announcements or BOM confirmation).
- For LSCC, the strongest SpaceX evidence in the project file is: Rad-tolerant Certus-NX-RT exists but AMD Versal is confirmed Starlink V2 FPGA; 86x P/E on 2.7% growth
- If news items are generic earnings/AI/industrial-cycle items, they explain share-price movement but do not strengthen the SpaceX-supplier thesis.

## 9. Chokepoint Analysis

| Question | Answer |
|---|---|
| Is it hard to replace? | Low-power FPGA niche is real, but Starlink-specific proof is weak. |
| Is SpaceX revenue material? | Rad-tolerant Certus-NX-RT exists but AMD Versal is confirmed Starlink V2 FPGA |
| Does Bloomberg supply-chain data confirm SpaceX? | No direct SPCX row returned in this pull |
| Main non-SpaceX driver | AI FPGA recovery |
| Main kill condition | Evidence remains unverified, SpaceX revenue is immaterial, or valuation already capitalizes the thematic upside. |

## 10. Key Observations

1. **Business quality vs. SpaceX purity:** Lattice makes low-power FPGAs and programmable logic for industrial, communications, automotive and edge systems; has radiation-tolerant space products.
2. **Materiality discipline:** Speculated Starlink/space FPGA alternative; AMD/Xilinx is the confirmed Starlink V2 FPGA path.
3. **Valuation context:** trailing P/E is 395.0x; FY1/FY2/FY3 forward P/E path is 75.3x / 57.9x / 42.2x.
4. **Momentum context:** YTD move is +85.6%; compare against project score 10 and risk level Low.
5. **Supply-chain read-through:** Bloomberg returned 5 suppliers, 5 customers and 0 competitors; the generic supply-chain map is useful but not proof of SpaceX relationship.
6. **Analyst view:** consensus is Strong Buy (4.50) across 14 analysts with target 145.71.
7. **Risk:** Premium multiple, slow recovery, competition from AMD/Intel/Microchip.

## 11. Data Quality / Missing Fields

| Area | Status |
|---|---|
| Bloomberg reference data | Pulled 50 fields for LSCC US Equity |
| Bloomberg estimates | FY1/FY2/FY3 + 1FQ–4FQ pulled with revisions where available |
| Bloomberg supply chain | Pulled suppliers/customers/competitors; competitor field often invalid/empty |
| News | 6 fallback RSS items stored |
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
| NAME | LATTICE SEMICONDUCTOR CORP |
| PX_LAST | 136.53 |
| CUR_MKT_CAP | 18705682716.210003 |
| PE_RATIO | 395.03836319137315 |
| PX_TO_BOOK_RATIO | 25.239342726324523 |
| PX_TO_SALES_RATIO | 32.55463269865458 |
| SALES_REV_TURN | 523.262 |
| NET_INCOME | 3.084 |
| IS_EPS | 0.02 |
| IS_OPER_INC | 11.232 |
| GROSS_MARGIN | 68.21496688083599 |
| EBITDA_MARGIN | 11.843716736148737 |
| CF_FREE_CASH_FLOW | 132.57999999999998 |
| CHG_PCT_1D | -6.678059 |
| CHG_PCT_5D | -5.319001 |
| CHG_PCT_1M | 0.7081158 |
| CHG_PCT_3M | 43.68554 |
| CHG_PCT_6M | 69.41309 |
| CHG_PCT_YTD | 85.55313 |
| CHG_PCT_1YR | 162.5072 |
| RSI_14D | 46.232521057128906 |
| VOLATILITY_30D | 75.40181188902352 |
| VOLATILITY_90D | 68.68112896658336 |
| BETA_RAW_OVERRIDABLE | 2.3513700983707526 |
| BEST_TARGET_PRICE | 145.7142791748047 |
| EQY_REC_CONS | 4.5 |
| TOT_ANALYST_REC | 14 |
| EQY_SH_OUT | 137.0079 |
| EQY_FLOAT | 135.682 |
| NEWS_SENTIMENT | 0.0 |

## 14. Conclusion

LSCC belongs in the SpaceX supply-chain dashboard as **Competitive / Linked** with verification status **Speculated**. The central analytical point is not whether the company is high quality in isolation, but whether SpaceX demand is material, durable and difficult to substitute. For this name, the working conclusion is: Rad-tolerant Certus-NX-RT exists but AMD Versal is confirmed Starlink V2 FPGA; 86x P/E on 2.7% growth
