# Screening log, Wed Dec 30 EVENING 3 (10:00pm ET)

**Job:** EVENING 3: refill check, confirm Thursday plans. Refill not triggered (last sweep Sat Dec 26, 4 days; queue 18 items). Spare time went to the open Rule 2 leg (b) question from EVENING 2: what the December-quarter 10-K deadline does to CWH, CCS and LASR. Tools: `get_sec_filing_index` (10-K since 2024, CWH 10-Q since Jul 2026), `get_equity_analyst_ratings`. 0 searches, 0 chains.

## 1. Actual 10-K filing dates (FY Dec 31)

| Name | FY2023 10-K | FY2024 10-K | FY2025 10-K | Print vs 10-K |
|---|---|---|---|---|
| CWH | Feb 26 2024 | Feb 28 2025 | Feb 27 2026 | Q4 print LY Feb 24 PM; 10-K 3 days later |
| CCS | Feb 5 2024 | Jan 30 2025 | Jan 28 2026 | Q4 print LY Jan 28 PM; 10-K same day |
| LASR | Feb 26 2024 | Feb 28 2025 | Feb 27 2026 | Q4 print LY Feb 26 PM; 10-K next day |

All three have filed every 10-K before Mar 1, inside the 60-day window, and within 0-3 days of the print. None has ever used the 75 or 90-day window.

## 2. What the strict 10-K reading does (FY ending Thu Dec 31 2026)

10-K deadlines: 60 days = **Mon Mar 1 2027** (large accelerated), 75 days = **Tue Mar 16** (accelerated), 90 days = **Wed Mar 31** (non-accelerated). Leg (b) as written: the deadline must fall at least 5 trading days before expiry.

| Contract | Expiry | Mar 1 (60d) | Mar 16 (75d) | Mar 31 (90d) |
|---|---|---|---|---|
| CWH Mar19 $5C (watch line) | Fri Mar 19 | passes (13 trading days) | fails (3) | fails |
| CCS Feb19 | Fri Feb 19 | fails (after expiry) | fails | fails |
| LASR Mar19 | Fri Mar 19 | passes | fails | fails |

- **CWH:** hinges on filer status, which is set by public float as of Jun 30 2026. Neither the Nov 5 2026 10-Q nor the FY2025 10-K is readable through the tool (`has_content: false`). Next step: EDGAR cover page of the Nov 5 10-Q (accession 0001104659-26-123402) on Saturday Jan 2, only if Patrick's answer is "10-K deadline."
- **CCS:** strict reading kills every Feb expiry regardless of status. Already dead on R5 + R6 + R7, so nothing changes.
- **LASR:** already dead on R5 + R4. Nothing changes.

## 3. Ratings re-pulled

CWH 11/3/0, low $5, mean $7.11 (unchanged). Paper GOOGL 62/10/0 low $300 vs paper BE $285.95 (holds); NOW 45/3/1 low $70 (unchanged).

## 4. Result

4 names moved a stage (CWH, CCS, LASR: R2 leg (b) evidence logged; CWH filer-status check queued). 0 advanced, no verdict changed. The filing history is evidence for the open question: these companies file the 10-K within days of the print, so under the 60-day reading the backstop is real, and under 75/90 it blocks most Feb/Mar expiries for a deadline they have never come close to using. The question is still Patrick's/Michael's to answer; until then, (b) is read strictly.

## GLOSSARY
- **10-K:** the annual report; for a December fiscal year it also covers the fourth quarter, so it replaces the Q4 10-Q.
- **Filer status:** large accelerated (float >= $700M), accelerated ($75M-$700M), non-accelerated; measured on the last business day of the second fiscal quarter (Jun 30). Sets the 10-K deadline at 60 / 75 / 90 days.
- **Rule 2 leg (b):** the worst-case backstop: the SEC filing deadline must land at least 5 trading days before expiry.
- **Public float:** market value of shares held by non-affiliates.
- **R4 / R5 / R6 / R7:** bear floor, chain cap, reachability, liquidity (binder Tab 1).
- **BE:** breakeven, strike plus premium.
