# Screening log: Wed Dec 9, 2026, EVENING 2 (8:00pm ET, VM)

*Session 2 of 3. Job: research docs for names past the chain stage. Nothing was past the chain stage (EVENING 1 left 0 advanced; TEVA is paper-only and gated on R6), so per the queue this session started the $18+ Jan 15 - Mar 31 print bands (Dec 8 EVENING 2 covered $1-18 only). All numbers pulled ~01:00-01:30 UTC Dec 10 (Wednesday closes). 0 web searches.*

## 1. Account line

TAL $10C Feb19 held (1x), all else cash. Spendable $645.94, so the 3.5/5 R5 line is 10% x $645.94 / 100 = **$0.646/share**.

## 2. Band pulls (cap > $300M, prints Jan 15 - Mar 31 2027, R1 < 0.25, no down-day filter)

| Band | Scan | Rows |
|---|---|---|
| $18-25 | new: `be2e32cd` "Baxter Dec9 E2 band 18-25" | 92 (whole) |
| $25-34.39 | `31f26969` (Nov27 E3 C-low) | 76 (whole) |
| $34.39-38.15 | `4c789f87` (Nov30 C-gap, re-versioned tonight to 38.15) | 42 (whole) |
| $25-100 | `b6dbd264` (Nov27 E3 C) | 200 of 317, cut at $38.12 (the gap scan covers below) |
| $100+ | `52c79307` (Nov27 E3 D) | 116 (whole) |

**524 unique tickers.** Whole-word diff against every week-folder file, passes.md, paper_book.md, research_queue.md: **2 never-worked (SBSI, SSB).** One-letter tickers can't be diffed by a whole-word grep, so **B** (Barrick) and **T** (AT&T) were treated as never-worked too.

## 3. Free re-rate (524 names, 7 calls)

All 524 re-rated with `get_equity_analyst_ratings`. This pool has been chain-worked since the Nov 20-30 sweeps; for $18+ stocks the standing kills are R5 (no strike near the money fits under $0.646) and R4 (the strikes cheap enough to fit sit above the lowest target). A ratings move can't undo either of those at this reserve, so no old kill was re-chained. Held and paper names checked in the same pull:

- TEVA 15/3/0, low $47 (now stamped Nov 19): unchanged. Still paper, still R6-gated (Saturday search).
- COGT 10/2/0, low $30, no update stamp: gate (a Buy target dated after Dec 8 at or over ~$30) still shut.
- GOOGL 63/10/0, low $300; NOW 45/4/1, low $80: paper facts unchanged.

## 4. Never-worked names

| Name | Close | R1 | B/H/S, low | Print (tool / LY) | Verdict |
|---|---|---|---|---|---|
| SBSI | 30.84 | 0.246 | no coverage | Jan 29 | **Killed R3** |
| B | 36.80 | 0.234 | 12/4/1, $40.34 | Feb 5 | **Killed R4 proxy** (low = 1.096x the close, under 1.10x) |
| T | 22.25 | 0.247 | 16/12/1, $19 | Jan 27 | **Killed R4** (lowest target under the price) |
| **SSB** | 93.07 | 0.226 | 12/3/0, $105 | Jan 21 PM (f) / Jan 22 PM | Chained, below |

### SSB (SouthState): R1 / R2 / R3 pass, dies on the chain

R2 month: the expiry has to be at least 21 days past Jan 22, so Feb12 at the earliest. Listed expiries are Dec18, Jan15, Mar19, Jun17: **Mar19**. (Q4 is a 10-K; deadline for a large accelerated filer is ~Mar 1, well over 5 trading days before Mar 19.)

| Contract | Bid / Ask | OI | Spread (% of mid) | BE at ask | Verdict |
|---|---|---|---|---|---|
| $95C `06eff019` | 2.60 / 6.90 | 0 | 91% | 101.90 | R5 + R7 |
| $100C `a5c6ff87` | 0.30 / 4.60 | 0 | 176% | 104.60 | R5 + R7 |
| $105C `2501eb1d` | 0.00 / 3.90 | 0 | no bid | 108.90 | R4 + R5 + R7 |

Zero open interest anywhere near the money and market-maker-wide quotes. **Killed R5 + R7.** Not worth a paper slot either (R7 applies to paper).

## 5. Result

**4 names moved, 0 advanced, 0 docs.** SBSI (R3), B and T (R4), SSB (R5 + R7). 524 re-rated, no verdict changed. 0 searches.

What it means: the $18+ half of the dated universe is now fully diffed for Jan 15 - Mar 31 prints, same as the cheap half was on Dec 8. Nothing new is arriving there except crossers (EVENING 1's daily scans) and the April print window, which Saturday's sweep should open.

## GLOSSARY

- **R1 (Rule 1):** stock in the bottom quarter of its 52-week range: (price - 52w low) / (52w high - 52w low) < 0.25.
- **R2 (Rule 2):** a dated earnings print lands before expiry, with the expiry at least 21 days past the later of the tool date and last year's same-quarter date, and the 10-Q/10-K deadline at least 5 trading days before expiry.
- **R3 (Rule 3):** analyst mix: 3+ Buys, Buys at least equal to Holds, 0-1 Sells.
- **R4 (Rule 4):** the lowest Buy target sits above the contract's breakeven. The free screen uses a proxy: lowest target at least 10% over the price.
- **R5 (Rule 5):** one contract's ask must fit the conviction tier's share of reserve (3.5/5 = 10% of $645.94 = $0.646/share).
- **R6 (Rule 6):** the move to breakeven must be no more than 1.5x the stock's median earnings-day move.
- **R7 (Rule 7):** open interest 250+ and spread no more than 25% of mid on the exact contract.
- **BE (breakeven):** strike + ask paid.
- **OI (open interest):** contracts outstanding on that exact strike and expiry.
- **(f):** the tool's date is `verified: false` (estimated from cadence).
- **AH:** after-hours trade.
