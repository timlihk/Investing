# Analog Devices (ADI)

**Score: 27/100 | Chokepoint: 7/25 | Rating: HOLD (own merits), AVOID for Starlink**

## Thesis

ADI is a world-class analog/mixed-signal semiconductor company with premium margins and a recovering growth profile. The MAX16056 power supervisor IC is confirmed via teardown in Starlink Rev 3 terminals, but this is a sub-$1 commodity catalog part with abundant alternatives. SpaceX exposure is completely immaterial at <0.05% of revenue. Own ADI for its analog franchise, not for SpaceX.

## SpaceX Relationship: CONFIRMED (via teardown)

Confirmed via Oleg Kutkov's detailed teardown of the Starlink Rev 3 (V2) power architecture (Dec 2024):

- **MAX16056** -- ultra-low-current (125nA) microprocessor supervisory IC on the power board
- Used to soft-start the LM3751 voltage regulator after PoE power stabilizes
- Configured with a 229ms RESET delay via external resistors/capacitors
- Powered directly from the input PoE line via current-limiting resistors and 5V TL4050 shunt voltage reference

The MAX16056 is a standard catalog part (originally Maxim, now ADI post-acquisition). It monitors a single supply voltage and asserts active-low reset when VCC drops below threshold. This is a commodity function with dozens of equivalent parts from TI, Microchip, ON Semi, etc.

## Value Chain Position

| Attribute | Detail |
|-----------|--------|
| Component | MAX16056 power supervisor IC |
| Function | Voltage monitoring / reset control for power sequencing |
| Terminal Location | Power board (PoE input stage) |
| Tier | Tier 2 -- confirmed supplier |
| Relationship Type | Catalog purchase, no co-design |
| Acquired via | Maxim Integrated acquisition (Aug 2021, $21B) |

## Chokepoint Test: 7/25

| # | Question | Score | Rationale |
|---|----------|-------|-----------|
| 1 | What breaks if they stop shipping? | 2 | Minor inconvenience -- power supervisor easily replaced |
| 2 | How many alternatives exist? | 1 | 5+ alternatives (TI TPS386x, Microchip MCP130, ON Semi CAT811, etc.) |
| 3 | How long to qualify a replacement? | 2 | <6 months -- standard catalog part, minimal qualification |
| 4 | What % of customer COGS? | 1 | Sub-$1 part, negligible COGS impact |
| 5 | Is capacity physically constrained? | 1 | No -- standard CMOS, many fabs can produce |
| **Total** | | **7/25** | **Competitive / Linked** |

**Chokepoint Tier: Competitive / Linked** -- Standard catalog part with no switching costs and abundant alternatives.

## SpaceX Revenue Exposure

| Metric | Estimate | Confidence |
|--------|----------|------------|
| Estimated SpaceX $ | $1-5M | Low |
| % of Total Revenue | <0.05% | High confidence it's immaterial |
| % of Industrial Segment | <0.1% | Estimated |
| Methodology | BOM cost estimate x terminal volume |
| Trajectory | Flat -- catalog part, no content growth story |

At ~$0.50-1.00 per MAX16056 and ~2-4M terminals/year, SpaceX revenue contribution is roughly $1-4M against $11-13B total ADI revenue. Completely immaterial.

## Price Action

| Metric | Value |
|--------|-------|
| Current Price | ~$312 |
| 52-Week High | $363.20 |
| 52-Week Low | $158.65 |
| Market Cap | ~$150B |
| % Off 52-Week High | -14% |
| SMA(50) | ~$315 |
| SMA(200) | ~$329 |
| RSI(14) | ~40 (neutral-bearish) |
| Technical Signal | Below both 50-day and 200-day SMAs |

Stock has pulled back ~14% from February 2026 highs near $360. Trading below key moving averages with bearish technical signals.

## 5-Year Historical Financials

ADI fiscal year ends in late October/early November. FY2021 includes partial Maxim contribution (closed Aug 2021).

| Metric | FY2021 | FY2022 | FY2023 | FY2024 | FY2025 |
|--------|--------|--------|--------|--------|--------|
| Revenue ($B) | $7.32 | $12.01 | $12.31 | $9.43 | $11.02 |
| Revenue Growth % | +72%* | +64%* | +2.4% | -23.4% | +16.9% |
| Gross Margin % (GAAP) | ~62% | ~65% | ~67% | ~57% | ~64% |
| Gross Margin % (Non-GAAP) | ~68% | ~72% | ~73% | ~64% | ~69% |
| Operating Margin % (GAAP) | ~23% | ~28% | ~31% | ~22% | ~35% |
| Operating Margin % (Non-GAAP) | ~42% | ~50% | ~52% | ~41% | ~44% |
| Net Income ($B) | $1.39 | $2.75 | $3.31 | $1.64 | ~$3.8 |
| Diluted EPS | $2.61 | $5.26 | $6.42 | $6.38 | $7.79 |
| Free Cash Flow ($B) | ~$2.2 | ~$4.0 | ~$4.5 | ~$3.1 | $4.3 |
| FCF Margin % | ~30% | ~33% | ~37% | ~33% | ~39% |
| Operating Cash Flow ($B) | ~$2.8 | ~$4.6 | ~$5.2 | ~$3.9 | $4.8 |
| CapEx ($B) | ~$0.6 | ~$0.6 | ~$0.7 | ~$0.8 | ~$0.5 |
| Total Debt ($B) | ~$6.5 | ~$6.5 | ~$6.7 | ~$8.2 | ~$8.7 |
| Net Debt ($B) | ~$5.0 | ~$4.5 | ~$4.5 | ~$6.5 | ~$5.2 |
| Cash ($B) | ~$1.5 | ~$2.0 | ~$2.2 | ~$1.7 | ~$3.5 |
| Shares Outstanding (M) | ~530 | ~520 | ~500 | ~497 | ~495 |

*FY2021 and FY2022 growth rates reflect Maxim acquisition (closed Aug 2021). Organic growth was ~20-25%.

Sources: ADI investor relations, SEC filings, MacroTrends. Some figures are estimated/rounded.

## 3-Year Forward Projections

| Metric | FY2026E | FY2027E | FY2028E |
|--------|---------|---------|---------|
| Revenue ($B) | $13.0-13.5 | $14.5-15.0 | $15.5-16.5 |
| Revenue Growth % | +18-22% | +10-12% | +7-10% |
| Adj. EPS | ~$11.40 | ~$13.00 | ~$14.50 |
| Free Cash Flow ($B) | ~$5.3 | ~$6.0 | ~$6.5 |
| Adj. Operating Margin % | ~47-48% | ~48-50% | ~49-51% |

Source: Wall Street consensus (~32 analysts). Mean price target $385 (21 Buy, 7 Outperform, 7 Hold). Q2 FY2026 guided to $3.5B revenue (+/- $100M) and adj. EPS of $2.88 (+/- $0.15), well above prior consensus.

## Latest IR / Earnings Call Highlights

**Q1 FY2026 (Feb 18, 2026):**

- Revenue $3.16B, up 30% YoY and 3% QoQ, near high end of guidance
- Non-GAAP EPS $2.46 vs. $2.33 consensus (beat by $0.13)
- **Aerospace & Defense:** New records. A&D now >$1B annualized run rate (>10% of revenue), grew "strong double digits" in FY2025 and continuing in FY2026
- A&D growth driven by Hittite acquisition RF/microwave portfolio for defense systems and satellite communications
- Company expects "further growth" in A&D driven by sensor, mixed-signal, and power solutions
- Mentioned "increasingly strong opportunity pipeline" in LEO satellite market
- Industrial up 38% YoY, Communications up 63% YoY (data center + wireless)
- Q2 FY2026 guided well above consensus: $3.5B revenue, $2.88 EPS
- 11% dividend increase announced
- $4.1B returned to shareholders in FY2025 (dividends + buybacks)

**Key quote on space:** ADI expects to "maintain strong presence in the growing low Earth orbit satellite market" -- but no specific SpaceX mention. The A&D commentary is broadly about defense primes and satellite communications, not specifically about Starlink power supervisor ICs.

## Supply Chain Map

```
SpaceX Starlink Rev 3 Terminal -- Power Board
    |
    +-- PoE Input Stage
    |     |
    |     +-- TL4050 Shunt Voltage Reference (TI)
    |     +-- MAX16056 Power Supervisor (ADI/Maxim) <-- THIS REPORT
    |     +-- LM3751 Voltage Regulator (controlled by MAX16056)
    |     +-- DC/DC Converters (TI, others)
    |
    +-- Main Board
          +-- Custom ASIC (SpaceX)
          +-- RF Beamforming ICs (STM)
          +-- Power Management ICs (MPS, others)
          +-- Memory, passives, connectors
```

ADI's MAX16056 sits on the power input stage -- a commodity position in the bill of materials. The critical/high-value components are the custom ASIC and STM RF chips on the main board.

## Moat Analysis

| Moat Factor | Rating | Notes |
|-------------|--------|-------|
| Analog IP Portfolio | Very Strong | 75,000+ products, decades of analog design expertise |
| Customer Switching Costs | Strong | Sticky in industrial/auto design cycles (NOT in Starlink context) |
| Scale Economics | Strong | $11B+ revenue, industry-leading R&D efficiency |
| Pricing Power | Strong | Non-GAAP GM ~69%, premium analog margins |
| Maxim Synergies | Moderate | Integration expanding power/automotive portfolio |
| SpaceX-Specific Moat | None | Catalog part, zero switching costs |

ADI has an exceptional analog semiconductor moat -- but none of it applies to the Starlink relationship. The MAX16056 is a generic supervisory IC that any competitor can replace.

## Catalysts

**Bullish (company-level, NOT SpaceX-related):**
- Broad-based analog recovery after FY2024 inventory correction
- Data center / AI power management growing rapidly (Communications +63% YoY)
- A&D segment at record levels, >$1B run rate
- Q2 FY2026 guidance well above consensus signals accelerating demand
- FCF generation supports growing dividend + buybacks

**Bearish:**
- SpaceX exposure is completely immaterial (<0.05%)
- No pricing power or content growth in Starlink
- Stock trades at ~27x forward EPS -- premium valuation
- Below 50-day and 200-day SMAs; bearish technical setup
- $8.7B total debt from Maxim acquisition

## Risks

| Risk | Impact | Probability |
|------|--------|-------------|
| SpaceX switches to alternative supervisor IC | Zero impact on ADI | Moderate |
| Analog cycle downturn (inventory correction repeat) | High -- FY2024 showed -23% revenue decline | Low near-term |
| China/trade exposure | Moderate -- significant Asia revenue | Moderate |
| Automotive slowdown | Moderate -- 25% of revenue | Low-Moderate |
| Interest rate / debt service | Low -- manageable at 1.1x net debt/EBITDA | Low |

## Scoring

| Dimension | Score | Max | Rationale |
|-----------|-------|-----|-----------|
| Chokepoint Strength | 8 | 30 | 7/25 chokepoint = Competitive/Linked tier. Catalog part, zero switching costs. |
| Financial Strength | 9 | 25 | Premium analog margins (~69% non-GAAP GM), strong FCF ($4.3B), but high debt. Score limited by SpaceX irrelevance. |
| Growth | 5 | 20 | Company growing well (+17-30% YoY), but SpaceX exposure too small to matter. |
| Valuation | 4 | 15 | ~27x forward EPS is full. SpaceX narrative is zero -- no hidden value. |
| Catalyst & Timing | 1 | 10 | SpaceX relationship is confirmed but completely immaterial. No catalyst. |
| **Total** | **27** | **100** | |

**Signal Adjustments:** +0 (confirmed supplier status doesn't help when exposure is <0.05%)

## Verdict: HOLD (own merits), AVOID for Starlink

**Score: 27/100**

ADI is an outstanding analog semiconductor franchise with premium margins, accelerating growth, and a strong competitive position across industrial, automotive, and communications markets. The A&D segment is at record levels and the data center opportunity is compelling.

However, as a SpaceX supply chain investment, ADI scores poorly. The MAX16056 power supervisor is a sub-$1 commodity catalog part with zero switching costs and abundant alternatives. SpaceX revenue is estimated at $1-5M out of $11B+ total revenue -- less than 0.05%. Even if Starlink terminal volumes tripled, it would remain a rounding error.

**Bottom line:** Great company, immaterial SpaceX exposure. If you own ADI, own it for the analog recovery and AI/data center power story -- not Starlink.

**One-liner:** World-class analog franchise with a confirmed but invisible Starlink footprint -- own the company, ignore the SpaceX angle.

## Missing-Ticker Deep Research Update — July 2026

### ADI — ANALOG DEVICES INC Dashboard Report

**Generated:** 2026-07-05
**Primary sources:** Bloomberg MCP (`bloomberg_get_reference_data`, `bloomberg_get_supply_chain`, `bloomberg_get_estimates_detail`), Bing/Yahoo news RSS fallback (Brave Search quota hit 429), existing SpaceX supply-chain scoring TSVs.
**Research stance:** Evidence map only; not investment advice or a buy/sell recommendation.

## 1. Executive Snapshot

| Dimension | Data | Assessment |
|---|---:|---|
| Bloomberg ticker | ADI US Equity | Identifier used for all Bloomberg calls |
| Company | ANALOG DEVICES INC | Semiconductors & Semiconductor |
| Country / currency | US / USD | Use currency labels carefully for non-US listings |
| Project chokepoint tier | Competitive / Linked | Confirmed MAX16056 power supervisor in Starlink Rev 3; commodity catalog part; <0.05% of $11B revenue |
| Project score | 7 | Detailed score total: 7 |
| Verification status | Confirmed | From results.tsv SpaceX supply-chain review |
| Risk level | Low | Project qualitative risk flag |
| Primary catalyst | Analog recovery | Not necessarily SpaceX-specific |

## 2. Company Profile

- **Business:** Analog Devices supplies precision analog, mixed-signal, power, RF and sensor ICs across industrial, automotive, communications and aerospace.
- **Bloomberg sector:** Information Technology / Semiconductors & Semiconductor / Semiconductors
- **Why it is in the SpaceX map:** Confirmed MAX16056/power-supervisor Starlink BOM exposure; important board function but catalog-like economics.
- **Chokepoint logic:** Analog reliability matters, yet SpaceX-specific revenue is negligible.
- **Key risk framing:** Industrial inventory correction, valuation, and low content leverage.
- **Interpretation:** Treat this company as a SpaceX-supply-chain proxy only to the extent that the supply-chain evidence is verified and material relative to company revenue.

## 3. SpaceX Supply-Chain Role

| Topic | Evidence / interpretation |
|---|---|
| Project note | Confirmed MAX16056 power supervisor in Starlink Rev 3; commodity catalog part; <0.05% of $11B revenue |
| Verification | Confirmed |
| Chokepoint tier | Competitive / Linked |
| Prior project stance label | HOLD (legacy dashboard label; not a recommendation) |
| Revenue materiality | Low / symbolic unless otherwise disclosed |
| SpaceX transmission mechanism | Confirmed MAX16056/power-supervisor Starlink BOM exposure; important board function but catalog-like economics. |

### Chokepoint Score Components

| Component | Score | What it means |
|---|---:|---|
| Uniqueness | 2 | Product/process differentiation versus alternatives |
| Switching cost | 1 | Requalification / redesign burden |
| Scarcity | 2 | Number of credible alternate suppliers |
| Pricing power | 1 | Ability to capture economics from demand |
| SpaceX exposure | 1 | Revenue sensitivity to SpaceX programs |
| Total | 7 | Dashboard aggregate |

## 4. Bloomberg Financial Snapshot

| Metric | Value | Assessment |
|---|---:|---|
| Price | 377.16 | Latest Bloomberg reference price |
| Open / High / Low | 390.81 / 396.00 / 372.64 | Current session range from Bloomberg reference data |
| Market cap | $183.71B | Scale of company versus SpaceX-exposure materiality |
| Revenue | $11,019.7 | Reported sales/revenue field |
| Net income | $2,267.3 | Profitability baseline |
| Operating income | $2,932.5 | Operating earnings if field available |
| EPS | $4.59 | Reported EPS field |
| Gross margin | 61.5% | Bloomberg percentages are already scaled |
| EBITDA margin | 48.4% | Operating leverage / profitability quality |
| Operating margin | 26.6% | Core margin |
| Free cash flow | $4,278.7 | Cash conversion |
| Cash & equivalents | $2,499.4 | Liquidity |
| Total assets | $47,992.7 | Balance-sheet scale |
| Debt / EBITDA | 1.4x | Leverage |
| P/E | 38.4x | Trailing valuation |
| P/B | 5.4x | Book multiple |
| P/S | 14.5x | Sales multiple |
| Dividend yield | 1.1% | Income contribution |

## 5. Market Momentum & Technical Indicators

| Metric | Value | Interpretation |
|---|---:|---|
| Price change 1D | -3.0% | Momentum context; not a valuation signal by itself |
| Price change 5D | -9.8% | Momentum context; not a valuation signal by itself |
| Price change 1M | -6.0% | Momentum context; not a valuation signal by itself |
| Price change 3M | +18.5% | Momentum context; not a valuation signal by itself |
| Price change 6M | +36.0% | Momentum context; not a valuation signal by itself |
| Price change YTD | +39.1% | Momentum context; not a valuation signal by itself |
| Price change 1Y | +53.5% | Momentum context; not a valuation signal by itself |
| RSI 14D | 40.5 | <30 oversold, >70 overbought; read with trend and volatility |
| 30D volatility | 59.7% | Annualized short-term volatility from Bloomberg |
| 90D volatility | 45.4% | Medium-term risk regime |
| Beta | 1.62 | Market sensitivity |
| Volume | 6,144,834 | Latest/reference volume |
| 20D avg volume | 5,810,303 | Liquidity benchmark |
| Turnover | $2.33B | Trading value; important for execution risk |

### Technical observations

- Current RSI is **40.5**; classify as neutral / trend-dependent.
- 30D volatility of **59.7%** and beta of **1.62** determine whether this is suitable as a stable SpaceX proxy or a high-beta thematic trade.
- YTD change of **+39.1%** should be compared with the project score; a weak SpaceX link plus strong YTD momentum often indicates theme-chasing risk.

## 6. Analyst Estimates & Price Targets

| Metric | FY1E | FY2E | FY3E |
|---|---:|---:|---:|
| EPS | $12.42 | $14.95 | $16.99 |
| EPS median | $12.37 | $14.67 | $17.15 |
| EPS 4-week revision | $0.03 | $0.04 | $-0.16 |
| Sales | $14,757.3 | $17,021.7 | $18,670.2 |
| Sales growth | — | +15.3% | +9.7% |
| EBITDA | $8,251.6 | $9,483.4 | $10,079.8 |
| Net income | $6,108.7 | $7,138.9 | $7,813.2 |
| Forward P/E | 30.4x | 25.2x | 22.2x |

### Quarterly consensus trajectory

| Period | EPS | Sales | EBITDA | Net income |
|---|---:|---:|---:|---:|
| 1FQ | $3.34 | $3,913.8 | $2,190.6 | $1,635.5 |
| 2FQ | $3.52 | $4,059.8 | $2,292.9 | $1,716.6 |
| 3FQ | $3.45 | $4,012.3 | $2,205.1 | $1,655.1 |
| 4FQ | $3.67 | $4,189.4 | $2,320.6 | $1,758.0 |

### Analyst target / consensus

| Field | Value |
|---|---:|
| Bloomberg target price | 457.40 |
| Consensus rating | Strong Buy (4.59) |
| Analyst count | 34 |
| Bloomberg news sentiment | 0.00 |
| Daily average sentiment | 0.00 |

## 7. Bloomberg Supply Chain Data

### Suppliers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | 2330 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 2 | 600584 CH Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 3 | 3711 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 4 | 2303 TT Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |
| 5 | AMKR US Equity | Supplier relationship returned by Bloomberg; resolve separately for names if needed |

### Customers returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| 1 | ARW US Equity | Customer relationship returned by Bloomberg |
| 2 | 3036 TT Equity | Customer relationship returned by Bloomberg |
| 3 | SIE GR Equity | Customer relationship returned by Bloomberg |
| 4 | AAPL US Equity | Customer relationship returned by Bloomberg |
| 5 | AMZN US Equity | Customer relationship returned by Bloomberg |

### Competitors returned by Bloomberg

| # | Ticker / entity | Role note |
|---:|---|---|
| — | N/A | Bloomberg competitor field returned empty/invalid for this security |

### Supply-chain interpretation

- Suppliers: 2330 TT Equity, 600584 CH Equity, 3711 TT Equity, 2303 TT Equity, AMKR US Equity
- Customers: ARW US Equity, 3036 TT Equity, SIE GR Equity, AAPL US Equity, AMZN US Equity
- Competitors: N/A / not returned by Bloomberg supply-chain endpoint
- SpaceX-specific supply-chain evidence remains: **Confirmed**; do not infer a SpaceX customer/supplier relationship from generic Bloomberg customers unless `SPCX US Equity` or named SpaceX data appears.

## 8. Recent News: April–July 2026 Search

_News source note: Brave Search returned HTTP 429 during this batch. I used Bing News RSS/Yahoo Finance search fallback and kept the query metadata in `news-missing24.json`._

- **2026-06-27 — Analog Devices (ADI) Up More Than 60% Over the Past 6 Months. Here’s What You Need to Know** (source n/a)  
  Analog Devices, Inc. (NASDAQ:ADI) is one of the Best Growth Stocks to Buy and Hold for the Next Decade. Analog Devices, Inc. (NASDAQ:ADI) has gained more than 60% over the past 6 months. ADI has ...  
  Source: https://uk.finance.yahoo.com/news/analog-devices-adi-more-60-221305939.html
- **2026-06-19 — Analog Devices (ADI) up 13.1% since last earnings report: Can it continue?** (source n/a)  
  A month has gone by since the last earnings report for Analog Devices (ADI). Shares have added about 13.1% in that time frame, outperforming the S&P 500. Will the recent positive trend continue ...  
  Source: https://www.msn.com/en-us/money/other/analog-devices-adi-up-13-1-since-last-earnings-report-can-it-continue/ar-AA264dFI
- **2026-06-29 — Stifel Raises PT on Analog Devices (ADI), Keeps a Buy** (source n/a)  
  Analog Devices, Inc. (NASDAQ:ADI) is one of the High Growth Semiconductor Stocks to Buy Now. Recently, on June 24, Stifel raised the firm’s price target on Analog Devices, Inc. (NASDAQ:ADI) from $450 ...  
  Source: https://finance.yahoo.com/markets/stocks/articles/stifel-raises-pt-analog-devices-075318279.html
- **2026-05-20 — Analog Devices: Fiscal Q2 Earnings Snapshot** (source n/a)  
  WILMINGTON, Mass. (AP) — WILMINGTON, Mass. (AP) — Analog Devices Inc. (ADI) on Wednesday reported fiscal second-quarter profit of $1.18 billion. The Wilmington, Massachusetts-based company said it had ...  
  Source: https://wtop.com/news/2026/05/analog-devices-fiscal-q2-earnings-snapshot/
- **2026-06-22 — Can Analog Devices Sustain Margin Expansion Throughout 2026?** (source n/a)  
  Analog Devices’ ADI margins have been improving for the past several quarters. In the second quarter of fiscal 2026, ADI posted a gross margin of 73%, up from 69.4% in the year-ago quarter. ADI’s ...  
  Source: https://www.theglobeandmail.com/investing/markets/stocks/ADI-Q/pressreleases/2581745/can-analog-devices-sustain-margin-expansion-throughout-2026/
- **2026-05-18 — Analog Devices takes advantage of analog tailwinds ahead of Q2 earnings: Stifel** (source n/a)  
  Analog Devices (ADI) has taken advantage of broad-based analog tailwinds and should surpass estimates when it releases its second-quarter fiscal 2026 financial results pre-market on Wednesday, May 20, ...  
  Source: https://seekingalpha.com/news/4594392-analog-devices-takes-advantage-of-analog-tailwinds-ahead-of-q2-earnings-stifel
- **2026-05-19 — Analog Devices Stock Pulls Back from Record Before Earnings** (source n/a)  
  Analog Devices will report earnings before the open tomorrow, May 20 Analog Devices Inc (NASDAQ:ADI) will report fiscal second-quarter earnings before the open on Tuesday, May 20. According to Zacks ...  
  Source: https://www.schaeffersresearch.com/content/analysis/2026/05/19/analog-devices-stock-pulls-back-from-record-before-earnings
- **2026-06-29 — Can ADI's Strong Cash Flow and Inventory Strategy Drive Future Growth?** (source n/a)  
  Analog DevicesADI has a strong cash flow profile supported by high gross margins, low capital intensity and disciplined capital allocation. During the first six months of fiscal 2026, the company ...  
  Source: https://www.theglobeandmail.com/investing/markets/stocks/AVGO/pressreleases/3036868/can-adis-strong-cash-flow-and-inventory-strategy-drive-future-growth/

### News interpretation

- News flow should be separated into **company fundamentals** (earnings, guidance, deals) and **SpaceX relevance** (direct supply announcements or BOM confirmation).
- For ADI, the strongest SpaceX evidence in the project file is: Confirmed MAX16056 power supervisor in Starlink Rev 3; commodity catalog part; <0.05% of $11B revenue
- If news items are generic earnings/AI/industrial-cycle items, they explain share-price movement but do not strengthen the SpaceX-supplier thesis.

## 9. Chokepoint Analysis

| Question | Answer |
|---|---|
| Is it hard to replace? | Analog reliability matters, yet SpaceX-specific revenue is negligible. |
| Is SpaceX revenue material? | Confirmed MAX16056 power supervisor in Starlink Rev 3 |
| Does Bloomberg supply-chain data confirm SpaceX? | No direct SPCX row returned in this pull |
| Main non-SpaceX driver | Analog recovery |
| Main kill condition | Evidence remains unverified, SpaceX revenue is immaterial, or valuation already capitalizes the thematic upside. |

## 10. Key Observations

1. **Business quality vs. SpaceX purity:** Analog Devices supplies precision analog, mixed-signal, power, RF and sensor ICs across industrial, automotive, communications and aerospace.
2. **Materiality discipline:** Confirmed MAX16056/power-supervisor Starlink BOM exposure; important board function but catalog-like economics.
3. **Valuation context:** trailing P/E is 38.4x; FY1/FY2/FY3 forward P/E path is 30.4x / 25.2x / 22.2x.
4. **Momentum context:** YTD move is +39.1%; compare against project score 7 and risk level Low.
5. **Supply-chain read-through:** Bloomberg returned 5 suppliers, 5 customers and 0 competitors; the generic supply-chain map is useful but not proof of SpaceX relationship.
6. **Analyst view:** consensus is Strong Buy (4.59) across 34 analysts with target 457.40.
7. **Risk:** Industrial inventory correction, valuation, and low content leverage.

## 11. Data Quality / Missing Fields

| Area | Status |
|---|---|
| Bloomberg reference data | Pulled 50 fields for ADI US Equity |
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
| NAME | ANALOG DEVICES INC |
| PX_LAST | 377.16 |
| CUR_MKT_CAP | 183709748006.40005 |
| PE_RATIO | 38.41154118945308 |
| PX_TO_BOOK_RATIO | 5.444537079024433 |
| PX_TO_SALES_RATIO | 14.512550278034519 |
| SALES_REV_TURN | 11019.707 |
| NET_INCOME | 2267.342 |
| IS_EPS | 4.59 |
| IS_OPER_INC | 2932.496 |
| GROSS_MARGIN | 61.46695188901121 |
| EBITDA_MARGIN | 48.440058953580994 |
| CF_FREE_CASH_FLOW | 4278.650000000001 |
| CHG_PCT_1D | -3.038717 |
| CHG_PCT_5D | -9.755222 |
| CHG_PCT_1M | -6.036527 |
| CHG_PCT_3M | 18.4771 |
| CHG_PCT_6M | 36.01644 |
| CHG_PCT_YTD | 39.07079 |
| CHG_PCT_1YR | 53.51677 |
| RSI_14D | 40.5283088684082 |
| VOLATILITY_30D | 59.719877368398265 |
| VOLATILITY_90D | 45.38695510277644 |
| BETA_RAW_OVERRIDABLE | 1.6205840905347422 |
| BEST_TARGET_PRICE | 457.3999938964844 |
| EQY_REC_CONS | 4.588235378265381 |
| TOT_ANALYST_REC | 34 |
| EQY_SH_OUT | 487.087 |
| EQY_FLOAT | 485.8502 |
| NEWS_SENTIMENT | 0.0 |

## 14. Conclusion

ADI belongs in the SpaceX supply-chain dashboard as **Competitive / Linked** with verification status **Confirmed**. The central analytical point is not whether the company is high quality in isolation, but whether SpaceX demand is material, durable and difficult to substitute. For this name, the working conclusion is: Confirmed MAX16056 power supervisor in Starlink Rev 3; commodity catalog part; <0.05% of $11B revenue
