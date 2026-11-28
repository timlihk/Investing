# Missing Tickers Deep Research Log

**Generated:** 2026-07-05
**Tickers:** 24
**Bloomberg source:** `bloomberg-data-missing24.json` via MCP reference/supply-chain/estimates calls
**News source:** `news-missing24.json` via Bing News RSS/Yahoo fallback (Brave Search 429)

## Progress

| Ticker | Bloomberg | News | Obsidian note | Dashboard report | Lines note/report |
|---|---|---|---|---|---:|
| LIN | OK | 10 items | `vault:04-Resources/Research/Companies/LIN/LIN-research.md` | `SpaceX-supply-chain/reports/LIN.md` (appended) | 287/300 |
| AMD | OK | 10 items | `vault:04-Resources/Research/Companies/AMD/AMD-research.md` | `SpaceX-supply-chain/reports/AMD.md` (appended) | 287/361 |
| TXN | OK | 9 items | `vault:04-Resources/Research/Companies/TXN/TXN-research.md` | `SpaceX-supply-chain/reports/TXN.md` (appended) | 287/304 |
| DIOD | OK | 7 items | `vault:04-Resources/Research/Companies/DIOD/DIOD-research.md` | `SpaceX-supply-chain/reports/DIOD.md` (appended) | 284/301 |
| CMTL | OK | 8 items | `vault:04-Resources/Research/Companies/CMTL/CMTL-research.md` | `SpaceX-supply-chain/reports/CMTL.md` (appended) | 287/300 |
| MPWR | OK | 10 items | `vault:04-Resources/Research/Companies/MPWR/MPWR-research.md` | `SpaceX-supply-chain/reports/MPWR.md` (appended) | 287/305 |
| M0YN.DE | OK | 4 items | `vault:04-Resources/Research/Companies/M0YN_DE/M0YN_DE-research.md` | `SpaceX-supply-chain/reports/M0YN_DE.md` (appended) | 271/281 |
| TRMB | OK | 6 items | `vault:04-Resources/Research/Companies/TRMB/TRMB-research.md` | `SpaceX-supply-chain/reports/TRMB.md` (appended) | 281/293 |
| 3402.T | OK | 2 items | `vault:04-Resources/Research/Companies/3402_T/3402_T-research.md` | `SpaceX-supply-chain/reports/3402_T.md` (appended) | 269/312 |
| CDNS | OK | 9 items | `vault:04-Resources/Research/Companies/CDNS/CDNS-research.md` | `SpaceX-supply-chain/reports/CDNS.md` (appended) | 287/326 |
| ARM | OK | 9 items | `vault:04-Resources/Research/Companies/ARM/ARM-research.md` | `SpaceX-supply-chain/reports/ARM.md` (appended) | 287/325 |
| QCOM | OK | 8 items | `vault:04-Resources/Research/Companies/QCOM/QCOM-research.md` | `SpaceX-supply-chain/reports/QCOM.md` (created) | 287/282 |
| SWKS | OK | 8 items | `vault:04-Resources/Research/Companies/SWKS/SWKS-research.md` | `SpaceX-supply-chain/reports/SWKS.md` (appended) | 287/325 |
| MRVL | OK | 9 items | `vault:04-Resources/Research/Companies/MRVL/MRVL-research.md` | `SpaceX-supply-chain/reports/MRVL.md` (appended) | 287/326 |
| ETN | OK | 10 items | `vault:04-Resources/Research/Companies/ETN/ETN-research.md` | `SpaceX-supply-chain/reports/ETN.md` (appended) | 287/369 |
| LSCC | OK | 6 items | `vault:04-Resources/Research/Companies/LSCC/LSCC-research.md` | `SpaceX-supply-chain/reports/LSCC.md` (appended) | 281/359 |
| KULR | OK | 9 items | `vault:04-Resources/Research/Companies/KULR/KULR-research.md` | `SpaceX-supply-chain/reports/KULR.md` (appended) | 287/366 |
| NXPI | OK | 8 items | `vault:04-Resources/Research/Companies/NXPI/NXPI-research.md` | `SpaceX-supply-chain/reports/NXPI.md` (appended) | 287/390 |
| SNPS | OK | 10 items | `vault:04-Resources/Research/Companies/SNPS/SNPS-research.md` | `SpaceX-supply-chain/reports/SNPS.md` (appended) | 287/392 |
| HWM | OK | 10 items | `vault:04-Resources/Research/Companies/HWM/HWM-research.md` | `SpaceX-supply-chain/reports/HWM.md` (appended) | 287/403 |
| ADI | OK | 8 items | `vault:04-Resources/Research/Companies/ADI/ADI-research.md` | `SpaceX-supply-chain/reports/ADI.md` (appended) | 287/490 |
| ON | OK | 8 items | `vault:04-Resources/Research/Companies/ON/ON-research.md` | `SpaceX-supply-chain/reports/ON.md` (appended) | 287/391 |
| MCHP | OK | 9 items | `vault:04-Resources/Research/Companies/MCHP/MCHP-research.md` | `SpaceX-supply-chain/reports/MCHP.md` (appended) | 287/401 |
| LFUS | OK | 10 items | `vault:04-Resources/Research/Companies/LFUS/LFUS-research.md` | `SpaceX-supply-chain/reports/LFUS.md` (appended) | 287/396 |

## Summary Observations

- Bloomberg MCP returned reference, estimates and supply-chain payloads for all 24 requested Bloomberg identifiers.
- Brave Search was rate-limited (HTTP 429); fallback news gathering used Bing News RSS/Yahoo Finance style queries and is stored in `news-missing24.json`.
- Existing dashboard reports were not overwritten wholesale; the generator upserted a rich July 2026 missing-ticker section while preserving other sections.
- Obsidian company directories were created for all 24 dashboard-safe ticker IDs used by the existing report naming convention (`M0YN_DE`, `3402_T`).
- Alias Obsidian directories were also created for the exact source tickers `M0YN.DE` and `3402.T`, each containing a full 150+ line research note copy pointing back to the dashboard-safe canonical note.

## Raw Artifacts

- `bloomberg-data-missing24.json`
- `news-missing24.json`
- `_collect_missing24_bloomberg.py`
- `_collect_missing24_news_bing.py`
- `_generate_missing24.py`
- `spacex-dashboard-data.js` refreshed via `npm run refresh:dashboard` after report updates

