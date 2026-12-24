# Screening log: Thu Dec 24, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue (item 4): the daily crosser scans on Thursday's half-day close (1pm ET early close, Christmas Eve), a free ratings re-pull on the day's biggest decliners, the gated names. Inputs: 7 saved scans re-run ~23:10 UTC, 2 ratings calls (14 + 30 symbols), 3 earnings pulls, 2 chain lists, 2 instrument lists, 1 option quote call (6 contracts), 1 daily-bar pull (ZVRA, PHAT, Apr 2025 - Dec 2026). 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 30 | 0 |
| Crossers B $7-18.04 | `997e8716` | 20 | 0 |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 25 | 0 |
| Crossers C2 $39.73+ | `1c9033be` | 42 | 0 |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 29 | 0 |
| Band C $25-100, Jan 15 - Feb 12 | `c12d4877` | **213 (capped)**, 200 shown down to $27.40 | 0 |
| Band C-low $25-34.39, Jan 15 - Mar 31 (the split) | `31f26969` | 102 | 0 |

Crossers 129 (Wed) -> **117** across A-C2. Semis and semi equipment led the drop again (AMAT, LRCX, TER, ONTO, ACLS, FORM, TSEM, AOSL, VSH, AXTI, CRDO), plus WYFI -12.1%, MATW -9.1%, GSHD -6.6%, CSTM -5.5%, SGML -5.2%.

Band C capped; the split scan (`31f26969`) covers everything below $34.39, so the tail under $27.40 is covered. Diff: whole-word grep of all 387 unique tickers against every Baxter .md, research_queue.md and the journal: 0 misses. Structured-mention re-check on short or word-like tickers turned up 28 weak hits (AHG, BFS, CPF, CSV, DJT, DMC, EGO, IPI, KOP, MFI, MPB, PKE, REX, UMC, SHOE, AROW, KALU and others); every one traced to a real verdict line in an earlier log (no coverage, R3, MID-OUT, or a worked scan row). **0 never-worked names.**

## 2. R3 / R4 proxy (free): 30 decliners re-rated

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| MATW, SGML, HEPS, AOSL, MRAM, NEWP, ELVR, MDXG, METCB, LWLG | | no coverage | | R3 (unchanged) |
| GSHD | $38.20 (-6.6%) | 6/7/2 | $35 | R3 |
| ACLS | $94.65 | 2/4/1 | $105 | R3 |
| YSS | $4.14 | 5/8/0 | $5 | R3 |
| AMR | $146.79 | 0/6/0 | $130 | R3 |
| VSH | $25.37 | 7/2/1 | $27 | R5 line on a $25 stock; R6 on file |
| WYFI | $8.06 (-12.1%) | 11/2/0 | $12 | R5 / R7 on file, stands |
| CSTM | $20.41 | 5/1/0 | $30 | killed Dec 19 (position-closing-only), stands |
| AXTI, TSEM, FORM, CRDO, TER, KKR, AEHR | | pass R3 + R4 proxy | | paper-size only (R5 line $1.29 on $35-$220 stocks); verdicts on file stand |
| CEVA | $25.49 | 9/1/0 | $30 | parked on file, stands |
| GENB | $12.39 | 6/0/0 | $21 | R6 on file (2 print history), stands |
| STTK | $4.16 | 11/0/0 | $14 | killed Dec 21 R7 + R5 + R6, stands |
| VNET | $2.10 | 11/2/0 | $1.89 | R4 proxy |
| **ZVRA** | $9.30 (-4.3%) | 10/0/0 | $18 | last verdict was on the Dec18 contracts (Nov print). New quarter worked below. |
| **PHAT** | $5.72 | 10/1/0 | $7.50 | last verdict Oct 8 (liquidity). New quarter worked below. |

## 3. New-quarter re-work (2)

**R5 line tonight:** reserve $646.97. Tier tops 10% / 16% / 20% = $0.647 / $1.035 / $1.29 per share, and the transitional lock caps every tier at **$1.00/share**.

| Ticker | Next print (tool) | LY | Contract | R6 moves (%) | Median / cap | Book (Dec 24 close) | Verdict |
|---|---|---|---|---|---|---|---|
| ZVRA | Mon Mar 8 2027 PM est. | Mar 9 PM | May21 (Mar 9 + 21 = Mar 30, no Apr in the chain; 10-K deadline <= Mar 31, 30+ trading days before May 21) | +3.43, -19.81, -9.73, +21.27, -2.22, +12.82, +8.87 | 9.73 / 14.60 | $9C 0.20 / 2.95 OI 243; $10C 0.30 / 3.70 OI 19; $11C - / 3.40 OI 19; $12C - / 3.10 OI 74 | **KILLED R5 + R7.** R6 BE line $10.66. Only the $9C reaches it, at mid 1.575 (BE $10.58); that's 1.6x the $1.00 lock, and Wednesday's close was 2.33. Spreads 150%+ of mid, OI under 250 on every strike but the $9C. |
| PHAT | Thu Feb 25 2027 AM est. | Feb 26 AM | May21 (Mar19 fails the 10-K leg unless PHAT is a large accelerated filer, which at ~$477M it isn't) | -21.68, +8.29, -1.63, +10.06, -4.92, -22.42, -0.96 | 8.29 / 12.43 | $5C 0.25 / 4.90 OI 0; $7.5C 0.30 / 1.05 OI 23 | **KILLED R6 + R5 + R7.** BE line $6.43. $7.5C needs +43%; $5C carries $0.72 intrinsic and closed Wednesday at 2.88. Strikes are 2.5 wide; no book. |

Christmas Eve closing books are wider than normal (the TAL $10C did the same thing at 0.40 / 0.70 on Wednesday's close), but both names fail R5 on Wednesday's normal-session closes too, so a better book won't change either verdict.

ZVRA May21 IDs: $9C `de745bcc-b02a-4159-803d-e4b85fa97e28`, $10C `6d373070-0134-4abc-9bf9-630aa2d0dcd6`. PHAT May21: $5C `dcafdd36-3d61-4cc9-9adc-c87a79d2f128`, $7.5C `f4419d91-245b-4eed-88ad-d5c33b305397`.

## 4. Gated / parked re-pulls (first ratings call)

TAL **16/3/0** low $11.50 (stamp Nov 1); COGT 10/2/0 low $30; HL 6/6/0 low $14; BAC 21/8/0 low $54; QFIN 4/3/1 low $3.21; USAS 10/0/0 low $4.16; DEC 10/1/0 low $14; PAYP 11/2/0 low $17; ESTA 10/0/0 low $90; SOUN 7/2/0 low $3.40; ONDS 11/0/0 low $13; paper GOOGL 63/10/0 low $300; NOW 46/3/1 low $70. Unchanged.

**CDNS moved:** 24/3/0 -> **25/2/0** (one Hold upgraded to Buy), low $300 and the **Dec 5 stamp unchanged**. Still no target dated after the Dec 22 drop, so Tab 6 keeps it off the paper book.

## 5. Tally

- 387 tickers diffed, 0 never-worked.
- 30 decliners re-rated; 2 re-worked on a new quarter (ZVRA, PHAT), both chained and killed.
- 14 gated re-pulls; 1 count moved (CDNS), no verdict changed.
- **0 advanced.** 0 web searches.

## GLOSSARY

- **Crossers:** stocks that fell more than 1.5% today and sit in the bottom quarter of their 52-week range with a print inside the option window. The daily feed of new candidates.
- **Never-worked:** a ticker with no verdict anywhere in Baxter's files.
- **R3:** at most 1 Sell, at least 3 Buys, Buys >= Holds.
- **R4 proxy:** lowest analyst target vs the stock price, a free pre-check before the real test (lowest Buy target vs the contract's breakeven).
- **R5 line:** the most one contract may cost, as a percent of spendable cash by conviction tier, capped at $1.00/share until the unlock milestone.
- **R6 / BE line:** breakeven must be within 1.5x the stock's median earnings-day move. The BE line is price x (1 + that cap).
- **R7:** the exact contract needs open interest >= 250 and a spread <= 25% of mid.
- **10-K leg:** Rule 2(b): the annual-report filing deadline has to fall at least 5 trading days before expiry (60/75/90 days after Dec 31 by filer size).
- **Tab 6 stale floor:** a target published before the drop doesn't count as a floor.
- **Book:** the live bid / ask on a contract.
