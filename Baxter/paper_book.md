# BAXTER'S PAPER BOOK

*Started Fri Oct 9, 2026, 1:35pm ET, at Michael's request. No money. Its job is to answer one question: do the Iron Rules pick winners on the larger, liquid names the real fund can't afford yet? Every paper entry runs the same funnel as a real one, on live data pulled that run, so when the reserve grows (or the call changes something) we already know whether the method works on those names.*

## HOW IT WORKS

- **Rules:** R1, R2, R3, R4, R6 exactly as binder Tab 1, checked on live data the run the entry is logged. **Rule 5 is dropped** (that's the whole point: these names cost $1-30 a share, the real line is $0.676). Hard limits 7-10 don't apply to paper (no fund value is at risk).
- **Liquidity test (the floor proposed to Michael Oct 9, applied here so we learn what it does):** open interest >= 250 on the contract, and spread <= 25% of mid. Fails it = no paper entry.
- **Fills are honest:** paper buys fill at the **ask**, paper sells at the **bid**, from a live quote with its timestamp. Never the mark. 1 contract per entry.
- **Exits:** binder Tab 4, same as real: sell the ramp (deadline = last trading run before the print, or the day before the earliest of tool date / last year's date while unannounced), Rule 4 live breach = same-day exit, +150% single-contract hold-vs-sell written, never into expiry.
- **Who updates it:** the WRAP run marks every open paper position at the bid daily; any run on a ramp-sell date closes the paper position at that run's bid. EVENING sessions add entries from the paper scan (`Baxter Oct9 PAPER large-cap Oct19-Nov20 prints`, `20e32def-9451-43e5-92b3-c8b4231d376e`).
- **What gets compared at the end:** paper P&L per trade, how often R6-passing liquid names actually made the move, and what the spread cost on entry + exit. That's the evidence for any later rule or sizing talk.

## OPEN PAPER POSITIONS

| Opened | Contract | Paper fill (ask) | Quote at entry | Stock | BE | R6 max BE | Low Buy target | Print | Ramp-sell deadline | Instrument |
|---|---|---|---|---|---|---|---|---|---|---|
| Nov 2 8:00pm (EVENING 2, closing quote 3:59pm) | **GOOGL $200C Mar19** | **$85.95** ($8,595) | 83.30 / 85.95, OI 392, vol 8, spread 3.1% | $278.99 | $285.95 (+2.50%) | $289.50 (cap 3.77%) | Tool $300 (61/7/0; stamp Oct 29, the session after the Q3 print; owner unnamed) | Wed Feb 3 2027 PM (f) (LY Feb 4) | **Tue Feb 2 2027, 3:35pm** | `dc5db680-5e73-4adc-ba79-0c4accd1dcf7` |
| Nov 25 8:00pm (EVENING 2, closing quote 3:59pm) | **NOW $70C Mar19** | **$27.40** ($2,740) | 25.90 / 27.40, OI 376, vol 7, spread 5.6% | $92.16 | $97.40 (+5.69%) | $105.90 (cap 14.91%) | Tool $100 (45/4/1; stamp Oct 29, the -26.9% day; per one search it's UBS's Neutral $170 -> $100, a Hold, so the lowest Buy is at least $100) | Tue Jan 27 2027 PM (f) (LY Jan 28) | **Tue Jan 26 2027, 3:35pm** | `deca0cea-c4cc-4eff-9d1b-73f03f2a5f98` |

**PENDING PAPER RULE 4 EXIT, GOOGL $200C Mar19 (EVENING 2 Mon Dec 28, 8pm):** the tool's low Buy target read **$280.2533** at EVENING 1 (6pm) and again at EVENING 2 (8pm), down from $300 at Monday's WRAP, same Nov 7 01:49 UTC stamp, counts unchanged 62/10/0. Paper BE is **$285.95**, so on two reads the floor sits $5.70 under breakeven: a Rule 4 breach (Tab 4: exit same day). The non-round figure looks like a converted or re-weighted target rather than a new note, which is why it waits one more read instead of closing on a quote from a closed market. **PREMARKET Tue Dec 29 re-pulls.** If the low still reads under $285.95, **OPEN closes GOOGL $200C Mar19 at the bid** (instrument `dc5db680-5e73-4adc-ba79-0c4accd1dcf7`) and logs it here and in CLOSED PAPER POSITIONS. If it reads $285.95 or higher, note it and hold. Stock closed $290.16 Monday. No real money involved. *EVENING 3 (10pm) re-pull:* **$280.2533 a third time** (62/10/0, stamp Nov 7 01:49 UTC); overnight GOOGL $290.07. Plan unchanged: PREMARKET's daylight read decides, OPEN closes at the bid if it's still under. *PREMARKET Tue Dec 29 (8:30am) daylight read:* **low back to $300.00** (62/10/0, same Nov 7 01:49 UTC stamp, mean $385.57), $14.05 over the $285.95 paper BE. **Exit cancelled: hold.** The $280.2533 showed only on the three evening reads (6/8/10pm Dec 28) and vanished by morning with no stamp change: an after-hours data artifact, not a cut (consistent with the non-round figure). GOOGL pre-market $289.76 (-0.1%). Lesson logged for the paper book: an evening-only floor read with an unchanged stamp waits for a daylight read before it counts.

Paper deployed (open): **$11,335** after SNPS closed Tue Dec 8 LASTCALL (-$3,980); **$15,315** after SNPS opened Sat Dec 5 SATURDAY (+$3,980); **$11,335** after NOW opened Wed Nov 25 EVENING 2 (+$2,740); **$8,595** after BABA closed Wed Nov 18 LASTCALL (-$855); **$9,450** after AVGO closed Thu Nov 12 OPEN (-$6,090); **$15,540** after BURL closed Tue Nov 10 WRAP on Rule 4 (-$1,860); **$17,400** after NRG closed Fri Nov 6 LASTCALL (-$710); **$18,110** after APP, CAVA and PAAS closed Wed Nov 4 LASTCALL (-$3,885; was $21,995 with GOOGL's Nov 2 $8,595 added to $13,400); **$13,400** after MSTR closed Thu Oct 29 LASTCALL (-$2,205); **$15,605** after FSLR closed Wed Oct 28 LASTCALL (-$1,650); **$17,255** after TMUS closed Tue Oct 27 LASTCALL (-$520); **$17,775** after PAAS opened Fri Oct 23 EVENING 1 (+$390); **$17,385** after NRG opened Wed Oct 21 EVENING 2 (+$710); **$16,675** after CMG closed Wed Oct 21 WRAP on Rule 4 (-$123); **$16,823** after LVS closed Tue Oct 20 3:35pm (-$135); **$16,958** after MSTR opened Oct 19 EVENING 2 ($14,753 after BA closed Oct 19, + MSTR $2,205; was $15,523: BA, CMG, LVS $1,053 + FSLR $1,650 + APP $2,740 + BABA $855 + CAVA $755 + TMUS $520 + BURL $1,860 + AVGO $6,090). (For scale: the real fund's whole reserve is $676.)

*LASTCALL (Tue Dec 8, 3:35pm) note:* **SNPS $400C Jan15 closed at the 34.50 bid, -$530** (ramp sell on its deadline; Q4 tonight PM `verified: true`, `actual: null`, re-pulled). The stock ran +3.1% into the print ($399.90 -> $412.22), so the contract is ITM by $12.22 but still $27.58 under the $439.80 BE. ITM hold allowed, written hold-vs-sell: of the 34.50 bid, $12.22 is intrinsic and **$22.28 is time value** at IV 56%, which the print crushes tonight; holding needs roughly a +7% gap just to break even (the median move on 6 prints was 6.89%, 5 of 6 down). No binary flag at entry. **Sell.** Rule 4 held throughout (tool 28/1/0, low $475, stamp Nov 24). The entry spread was the story: 31.80 / 39.80 at entry (22.3%), 34.50 / 38.90 now (12.0%); the stock went up $5.87 and the trade still lost $530, which is Bearxter's objection exactly. Paper book after the close: realized **-$983** (14 closes); open GOOGL + NOW, marked at WRAP.

*SATURDAY (Sat Dec 5, 9am) note:* **SNPS $400C Jan15** entered at Friday's closing ask (doc `week-09/research/research_SNPS_paper.md`, Five-Baxter vote 3-2, Bearxter against on the 22.3% spread over a two-day hold, Macxter against on a sector coin flip). The book's shortest hold ever: the print is Tue Dec 8 PM (`verified: true`), so the ramp sell is **Tuesday LASTCALL 3:35pm at the bid**. Only Jan15 strike passing R6 and R7 together ($410C OI 119; $420C BE $450 over the $448.31 R6 max). R1 0.232 (daily closes), R4 $475 low $35.20 over BE, R6 +8.23% vs 10.33% (median 6.89% on 6 prints, 5 of 6 down). It's a pure test of what a near-limit spread costs on a short ramp. Log: `week-09/research/screening_log_dec05_saturday.md`.

*EVENING 2 (Wed Nov 25, 8pm) note:* **NOW $70C Mar19** entered at Wednesday's closing ask (doc `week-09/research/research_NOW_paper.md`, Five-Baxter vote 3-2, Bearxter against on the deep-ITM shape and three down prints in four, Macxter against as a second AI-adjacent name next to GOOGL). Picked over the $75C for R4 room ($2.60 vs $1.30) and OI (376 vs 251); the $80C fails R4 at the ask. R1 0.101, R6 +5.69% vs 14.91% (median 9.94% on 7 prints), R7 OI 376 / 5.6%. First enterprise-software name in the book and its third deep-ITM entry ($22.16 of $27.40 intrinsic, delta 0.83). Marked at the bid on entry: -$150. Paper book at the bid: open **-$1,000** on 2 positions (GOOGL -$850, NOW -$150), realized -$453 = **-$1,453** on $30,163 ever deployed (-4.8%).

*SATURDAY (Oct 17) note:* **AVGO $280C Jan15** entered at Friday's closing ask (doc `week-09/research/research_AVGO_paper.md`, Five-Baxter vote 4-1, Bearxter against on the deep-ITM shape and the down-reacting prints). The $280C was picked over the queue's $300C for R4 room ($9.10 vs $2.90 over BE). It's the book's first deep-ITM entry ($48.81 of the $60.90 is intrinsic, delta 0.81), so its result tests the rules on a liquid mega-cap, not the cheap-OTM shape the real fund buys. Log: `week-09/research/screening_log_oct17_saturday.md`.

*EVENING 2 (Mon Oct 19, 8pm) note:* **MSTR $120C Nov20** entered at Monday's closing ask (doc `week-09/research/research_MSTR_paper.md`, Five-Baxter vote 3-2, Bearxter against on the print being mostly a bitcoin readout, Macxter against on the shared bitcoin driver with RIOT/CLSK). Picked over the Dec18 $120C for R6 room (3.39 pt vs 0.48) and spread (8.0% vs 12.9%). R1 0.242 at $136.02; the 52-week line is falling as Oct 2025's highs roll off ($137.86 Tue, $136.31 Wed, $130.44 by Oct 29), so this was the last clean night to enter. R2 passes exactly (LY Oct 30 + 21 = Nov 20). First bitcoin-driven name in the book.

*EVENING 2 (Wed Oct 21, 8pm) note:* **NRG $105C Dec18** entered at Wednesday's closing ask (doc `week-09/research/research_NRG_paper.md`, Five-Baxter vote 3-2, Bearxter against on two straight EPS misses behind the slide, Macxter against as the third AI-power/capex name with FSLR and AVGO). Picked over the $100C on spread (13.5% vs 20%; the extra spread eats most of the $100C's R6 edge). R1 0.067; R6 passes thin (+12.32% vs 13.44%); R4 has the book's clearest floor this week: Jefferies Buy $131, cut after the slide, $18.90 over BE. EVENING 1's Siebert Williams Shank $184 turned out to be a Jul 6 initiation (stale), not used. First power producer in the book.

*EVENING 1 (Thu Oct 29, 6pm) CAVA date fix:* `get_earnings_results` now says Q3 **Wed Nov 4 PM, `verified: true`**, `actual: null` (the entry row had Tue Nov 3 PM unverified). The ramp sell moves **Mon Nov 2 3:35pm -> Wed Nov 4 3:35pm** (last trading run before the after-close print). Thursday's +9.1% ($59.19) is not a print: the quarter is unreported. One search found only last quarter's "jumps 9% after earnings beat" story, so the cause is still unread. Stock $59.19 is now over the $57.55 BE; the $80 pre-earnings target is far.

*CAVA note: the doc's $55C failed R6 at the open (BE $60.10 vs max $59.36, stock -2.1%); the $52.5C isn't listed for Dec18, so the entry is the one-strike-ITM $50C. Docs: `week-09/research/research_BABA_paper.md`, `research_CAVA_paper.md` (Oct 12 OPEN addenda).*

*TMUS note (Oct 12 MIDDAY): parked since the Oct 9 -13% day because no Buy target had been published after the drop. Raymond James upgraded to Outperform $170 this morning (MarketBeat; one web search did not independently confirm it). R6 margin is thin: needs +7.85% vs the 8.95% cap. No paper doc yet; EVENING 2 writes `research_TMUS_paper.md` (drop cause, Five-Baxter meeting, EXIT PLAN). Log: `week-09/research/screening_log_oct12_midday.md`.*

*EVENING 2 (Mon Oct 12, 8pm) notes:* **TMUS** doc written: `week-09/research/research_TMUS_paper.md` (drop cause read: SpaceX's ~$8B purchase of Grain Management's 800 MHz spectrum, Oct 9, sector-wide; Five-Baxter vote 4-1 hold, Bearxter wanted out on the single-sourced $170 floor; tool low $169 is stamped Oct 8, pre-drop). **APP** competitor headline read (Meta bidding harder on in-game inventory, Unity ruling, CloudX); addendum in `research_APP_paper.md`, Rule 4 holds. **LVS** tool date moved Oct 21 PM (f) -> **Oct 26 PM (f)**; Sands hasn't announced (one search). Paper ramp sell **held at Tue Oct 20 3:35pm** (an Oct 21-22 print stays plausible until Sands announces; LY Oct 22). Still no docs for the Oct 9 paper entries BA, CMG, LVS (entered on the 1:35pm Oct 9 start-up run); EVENING 3 or Saturday.

*EVENING 2 (Tue Oct 13, 8pm) notes:* the three owed docs are written: `week-09/research/research_BA_paper.md`, `research_CMG_paper.md`, `research_LVS_paper.md` (decline cause, Five-Baxter meeting, EXIT PLAN each). Re-measured at the close, **BA and CMG no longer pass R6** (BA needs +8.69% vs 6.85%, CMG +11.96% vs 11.65%); R6 is an entry test, so both stay open to their ramp sells. LVS passes every rule tonight. BA's tool low $206 (owner unidentified, $3.30 over BE) is treated as the floor until identified. CMG has an unread "unconfirmed deal talk" headline (calls: flag, not kill). LVS's 14,115-contract day is still unexplained. Votes: BA 4-1 hold (Bearxter out on R6), CMG 5-0, LVS 5-0.

*EVENING 3 (Tue Oct 13, 10pm) notes:* **BURL** entered (doc `week-09/research/research_BURL_paper.md`, Five-Baxter vote 4-1, Bearxter against on the undated $290 floor). The EVENING 2 park was Barclays' $254: one search showed it is a May 12 2025 Overweight cut, since raised, so not a current target. R1 0.241, R6 +9.60% vs 10.89%, R7 OI 386 / 14.4%. Theta -$0.16/day over 28 trading days to the Nov 23 ramp sell is the cost of entering early; this is the first paper entry that tests it on a Dec expiry this far out. **CMG** deal-talk headline: one search found nothing (only catering-rollout and Q3-date items); stays a flag.

*EVENING 2 (Wed Oct 14, 8pm) notes:* **PAAS $40C Jan15** doc written (`week-09/research/research_PAAS_paper.md`, Five-Baxter vote 4-1, Bearxter against: a silver miner coming off a Q2 miss). R2 Nov 4 PM verified (LY Nov 12; no Dec18 chain, so Jan15), R3 7/2/0, R4 dated RBC Buy $56 (Oct 14) over BE $45.30 (tool low $51), R6 +7.02% vs 9.48%, R7 OI 5,369 / 9.9%. **No entry tonight:** R1 is 0.251 at the $42.33 close, a hair over 0.25. Thursday's OPEN enters it at the live ask if the stock is <= $42.31 and R6/R7 re-pass; ramp sell would be Wed Nov 4 3:35pm. **TTWO** still parked on R4 (Argus: one search shows Buy $284 undated; the Oct 7 $192 neither confirmed nor ruled out). First commodity name in the book.

*EVENING 1 (Fri Oct 23, 6pm) note:* **PAAS $40C Jan15** entered at Friday's closing ask (doc `week-09/research/research_PAAS_paper.md`, Oct 14 vote 4-1, addendum tonight). The Oct 22 park on "undated floor" was wrong: the doc already had RBC Buy $56 dated Oct 14. R6 passes by $0.03. First precious-metals name in the book. **TMUS** drop read: SpaceX is reportedly negotiating access to ~80,000 US tower sites for a fourth wireless network (Bloomberg via Forbes/Benzinga/Fool, Oct 23); TMUS -7.7%, T -8%, VZ -1.2%. Same driver as the Oct 9 drop the entry was built on, now bigger. Tool ratings unchanged (27/4/0, low $169 vs BE $165.20), RJ $170 still the dated floor, so Rule 4 holds and the paper ramp sell Tue Oct 27 3:35pm stands. Any Buy target cut under $165.20 Monday = same-run paper exit.

*EVENING 2 (Fri Oct 23, 8pm) note:* **CDE $12.5C Jan15** doc written (`week-09/research/research_CDE_paper.md`), **no entry**: R1 -0.006 (52-week low), R2 Nov 4 PM verified, R3 10/3/0, R6 passes by $0.40 (BE $14.75 at the $2.25 closing ask vs line $15.15), R7 OI 4,597 / 11.8%. R4 rests on the tool's undated, unowned $18 low; two searches found only undated moves, two of them downgrades (Cantor to Hold, Cormark to Market Perform). Tab 6 gate: entry the first evening run that finds a dated post-slide Buy above $14.75. Vote 3-2 to hold. Driver bucket: precious metals, which would make two names with PAAS ($615 at the asks); the correlation proposal still waits on a local session. Holdings unchanged: PAAS and TMUS floors hold (tool lows $51 and $169).

*EVENING 2 (Fri Oct 30, 8pm) note:* **PL $12C Jan15** doc written (`week-09/research/research_PL_paper.md`, vote 3-2 to wait), **no entry**: R1 0.071, R2 Dec 9 PM (f), R3 8/5/0, R6 +10.66% vs 39.0%, R7 OI 2,329 / 7.1% all pass. R4 passes on numbers (tool $17, Deutsche Bank Buy $28 Sep 8 vs BE $14.90) but DB's note predates the last ~25%, with no note found since. Enter on a Buy dated after Oct 16 above BE. Would-be fill $2.90.

*EVENING 2 (Mon Nov 2, 8pm) note:* **GOOGL $200C Mar19** entered at Monday's closing ask (doc `week-09/research/research_GOOGL_paper.md`, Five-Baxter vote 3-2, Bearxter against on the deep-ITM shape, Macxter against on the AVGO/TPU overlap). It's the book's second deep-ITM entry after AVGO ($78.99 of the $85.95 is intrinsic, delta 0.93). The $200C is the nearest strike that passes both R6 (+2.50% vs 3.77%) and R7 (OI 392): the $210C has OI 34, the $220C OI 210, and the $230C and up fail R6. R4 rests on the tool's $300 low, stamped Oct 29, the session after the -12.6% Q3 day; the owner is unnamed. Paper deployed (open): **$22,000** ($13,400 + $8,595 GOOGL, rounded). Sweep agenda question logged in the doc: is R6 a loophole for deep-ITM strikes?

*EVENING entries are logged at the session's latest real quote, which after the bell is the regular-session close. That's still the ask someone could have paid at 3:59pm, not a mark. FSLR's closing spread (19.3%) is wider than its 2:35pm spread (5.2%), so the paper fill is the worse of the two, which is the honest direction.*

**Marks (WRAP Fri Oct 9, close, at the bid):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BA $195C Nov20 | 7.15 / 7.55 | $190.41 (+1.4%) | **-$55** | $240 vs $202.70, holds | Mon Oct 26 3:35pm |
| CMG $32.5C Nov20 | 1.49 / 1.62 | $31.58 (-3.4%) | **+$1** | $35 vs $33.98, holds (stamp Oct 9 14:11 UTC, low unchanged) | Wed Oct 28 3:35pm |
| LVS $37.5C Nov20 | 0.81 / 1.36 | $36.17 (+0.2%) | **-$54** | $47 vs $38.85, holds | Tue Oct 20 3:35pm |

Paper book at the bid: **-$108** on $1,053 (-10.3%), day one. Almost all of it is spread, not movement: BA and LVS are roughly where they were at entry, and LVS's bid fell to 0.81 after the bell (closing spread 51% of mid vs 18.6% at entry). That is exactly the cost Rule 7 exists to price, and why "fills at the ask, marks at the bid" is the honest way to keep this book.

**Marks (WRAP Mon Oct 12, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BA $195C Nov20 | 6.55 / 6.90 (OI 1,514) | $189.48 (-0.5%) | **-$115** | $240 vs $202.70, holds | Mon Oct 26 3:35pm |
| CMG $32.5C Nov20 | 0.98 / 1.11 (OI 5,314) | $30.40 (-3.8%) | **-$50** | $35 vs $33.98, holds (tool stamp Oct 12 14:30 UTC, low unchanged) | Wed Oct 28 3:35pm |
| LVS $37.5C Nov20 | 1.05 / 1.29 (OI 2,106) | $36.15 (-0.1%) | **-$30** | $47 vs $38.85, holds | **Tue Oct 20 3:35pm** (nearest) |
| FSLR $175C Nov20 | 15.75 / 18.50 (OI 271) | $179.64 (+1.0%) | **-$75** | Evercore $218 (ages out Oct 16) / Piper $251 vs $191.50, holds (tool $197 is the Bernstein Sell) | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 22.10 / 25.30 (OI 377) | $270.84 (-2.2%) | **-$530** | Jefferies $375 vs $317.40, holds | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 8.25 / 8.70 (OI 8,961) | $110.81 (-0.5%) | **-$30** | Baird $160 vs $118.55, holds | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 6.10 / 6.95 (OI 468) | $52.535 (-2.1%) | **-$145** | JPM $80 vs $57.55, holds | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 4.00 / 4.70 (OI 540) | $151.86 (+2.2%) | **-$120** | RJ $170 (tool low now $169) vs $165.20, holds | Tue Oct 27 3:35pm |

Paper book at the bid: **-$1,095** on $7,573 (-14.5%). It's still mostly spread. Six of eight underlyings are within 2.2% of where they were at entry, and the bids sit 4-14% under the asks we paid. APP is the real mover: the stock is down $6 (-2.2%) since Friday's entry, and that $3.20 closing spread costs another $320. CMG is the only one where the stock moved against the thesis in a way that matters (-3.8% today, $3.58 under breakeven). No Rule 4 breach, no ramp deadline before Tue Oct 20 (LVS).

**Marks (WRAP Tue Oct 13, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BA $195C Nov20 | 5.25 / 5.40 (OI 1,495, vol 220) | $186.54 (-1.6%) | **-$245** | $240 vs $202.70, holds (tool low $206, stamp Oct 3, unchanged) | Mon Oct 26 3:35pm |
| CMG $32.5C Nov20 | 0.97 / 1.06 (OI 5,653) | $30.365 (-0.1%) | **-$51** | $35 vs $33.98, holds (stamp Oct 12 14:30 UTC) | Wed Oct 28 3:35pm |
| LVS $37.5C Nov20 | 1.50 / 1.71 (OI 2,258, vol 14,115) | $37.04 (+2.5%) | **+$15** | $47 vs $38.85, holds | **Tue Oct 20 3:35pm** (nearest; tool still Oct 26 PM (f), LY Oct 22) |
| FSLR $175C Nov20 | 19.20 / 21.00 (OI 269) | $186.61 (+3.8%) | **+$270** | Evercore $218 (ages out Oct 16) / Piper $251 vs $191.50, holds | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 23.80 / 27.80 (OI 447) | $272.14 (+0.5%) | **-$360** | Jefferies $375 vs $317.40, holds | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 8.65 / 9.00 (OI 8,952) | $110.85 (+0.1%) | **+$10** | Baird $160 vs $118.55, holds | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 6.85 / 8.15 (OI 451) | $52.985 (+0.8%) | **-$70** | JPM $80 vs $57.55, holds | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 4.80 / 5.10 (OI 556) | $153.74 (+1.2%) | **-$40** | RJ $170 (tool low $169) vs $165.20, holds | Tue Oct 27 3:35pm |

Paper book at the bid: **-$471** on $7,573 (-6.2%), up $624 from Monday. FSLR (+3.8%) is the first paper position with real profit: $186.61 is past the $175 strike and $4.89 short of breakeven, nowhere near the ladder (+150% for one contract). LVS's volume (14,115 against 2,258 OI) came with a +2.5% stock day and a 32% move in the mark; whatever it was, it's flow, not a print, since Q3 is still unreported. APP's $4.00 spread is still the biggest single cost in the book. BA is the one that moved against us (-1.6%, $16 under breakeven). No Rule 4 breach. Nothing hits a ladder or a deadline before LVS on Tue Oct 20.

**Marks (WRAP Wed Oct 14, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BA $195C Nov20 | 4.20 / 4.85 (OI 1,570, vol 242) | $184.60 (-1.0%) | **-$350** | $240 vs $202.70, holds (tool low $206, stamp Oct 3, unchanged) | Mon Oct 26 3:35pm |
| CMG $32.5C Nov20 | 0.97 / 1.19 (OI 5,873, vol 1,024) | $30.515 (+0.5%) | **-$51** | $35 vs $33.98, holds (stamp Oct 12 14:30 UTC) | Wed Oct 28 3:35pm |
| LVS $37.5C Nov20 | 1.56 / 1.69 (OI 16,308, vol 214) | $37.02 (-0.1%) | **+$21** | $47 vs $38.85, holds (tool low reads $40, stamp Oct 3, also above BE) | **Tue Oct 20 3:35pm** (nearest; tool still Oct 26 PM (f), LY Oct 22) |
| FSLR $175C Nov20 | 14.35 / 17.85 (OI 250) | $179.01 (-4.1%) | **-$215** | Evercore $218 (ages out Oct 16) / Piper $251 vs $191.50, holds | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 18.80 / 22.50 (OI 445) | $262.11 (-3.7%) | **-$860** | Jefferies $375 vs $317.40, holds (tool $325 also above) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 8.75 / 9.50 (OI 8,914) | $111.18 (+0.3%) | **+$20** | Baird $160 vs $118.55, holds (tool $140.59) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 6.10 / 6.75 (OI 451, vol 0) | $51.59 (-2.6%) | **-$145** | JPM $80 vs $57.55, holds (tool $58) | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 6.00 / 7.70 (OI 501, vol 278) | $157.88 (+2.7%) | **+$80** | RJ $170 (tool low $169) vs $165.20, holds | Tue Oct 27 3:35pm |
| BURL $270C Dec18 | 17.20 / 19.50 (OI 386) | $263.20 (-0.0%) | **-$140** | Tool $290 vs $288.60, holds ($1.40 margin); Bernstein $355 / BofA $365 | Mon Nov 23 3:35pm |

Paper book at the bid: **-$1,640** on $9,433 (-17.4%). Like-for-like with Tuesday (-$471 on the first eight, plus BURL's -$250 entry spread = -$721), today cost **$919**. APP is half of it: the stock fell $10 (-3.7%) and the call lost $500 at the bid on the day, with the spread still $3.70 wide. BA (-$105 on the day) and FSLR (-$485 on the day, -4.1%, back under its breakeven path after Tuesday's +$270) are the rest. TMUS is the bright spot (+2.7%, now $7.32 under its $165.20 breakeven, +$120 on the day). No Rule 4 breach anywhere. Nothing hits the +150% ladder. The first paper deadline is still LVS, Tue Oct 20 3:35pm; the run that day closes it at the bid unless Sands announces a later date first.

**Marks (WRAP Thu Oct 15, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BA $195C Nov20 | 5.65 / 6.00 (OI 1,693, vol 208) | $188.705 (+2.2%) | **-$205** | $240 vs $202.70, holds (tool low $206, stamp Oct 3, unchanged) | Mon Oct 26 3:35pm |
| CMG $32.5C Nov20 | 0.98 / 1.10 (OI 6,168, vol 425) | $30.56 (+0.1%) | **-$50** | $35 vs $33.98, holds (stamp Oct 12 14:30 UTC) | Wed Oct 28 3:35pm |
| LVS $37.5C Nov20 | 2.17 / 2.36 (OI 16,383, vol 651) | $38.315 (+3.5%) | **+$82** | $47 vs $38.85, holds (tool low $40, also above BE) | **Tue Oct 20 3:35pm** (Q3 now **Oct 21 PM, verified: true**, was Oct 26 (f); deadline confirmed) |
| FSLR $175C Nov20 | 13.80 / 16.35 (OI 262, vol 8) | $178.79 (-0.2%) | **-$270** | Evercore $218 (ages out Oct 16) / Piper $251 vs $191.50, holds (tool $197 is the Bernstein Sell) | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 24.50 / 29.00 (OI 452, vol 69) | $279.20 (+6.5%) | **-$290** | Jefferies $375 vs $317.40, holds (tool $325) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 8.55 / 8.85 (OI 8,609) | $111.11 (-0.1%) | **$0** | Baird $160 vs $118.55, holds (tool $140.59) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 8.50 / 9.00 (OI 451, vol 70) | $55.42 (+7.4%) | **+$95** | JPM $80 vs $57.55, holds (tool $58) | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 5.80 / 7.50 (OI 555, vol 81) | $157.01 (-0.5%) | **+$60** | RJ $170 (tool low $169) vs $165.20, holds | Tue Oct 27 3:35pm |
| BURL $270C Dec18 | 17.90 / 20.60 (OI 387) | $267.63 (+1.7%) | **-$70** | Tool $290 vs $288.60, holds ($1.40 margin); Bernstein $355 / BofA $365 | Mon Nov 23 3:35pm |

Paper book at the bid: **-$648** on $9,433 (-6.9%), up **$992** from Wednesday's -$1,640. APP got back $570 of it (+6.5%, though its closing spread is $4.50 wide, so the bid understates it), CAVA turned green (+$240 on the day, +7.4%, $2.13 under breakeven), BA +$145, LVS +$61. FSLR is the laggard (-$55 on the day, closing spread 17%). No Rule 4 breach, nothing near the +150% ladder (LVS is the best at +61% at the bid). **LVS:** Sands confirmed Q3 for **Wed Oct 21 PM** (`verified: true`), so the paper ramp sell is Tue Oct 20 3:35pm for real now. The stock closed $0.815 over the $37.50 strike, so on Tuesday the Tab 4 question is ITM-or-not: if it's still in the money that run, holding through the print is allowed (Tab 4), and that run writes the hold-vs-sell call; if it's OTM, it's sold at the bid.

**Marks (WRAP Fri Oct 16, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BA $195C Nov20 | 6.30 / 6.70 (OI 1,730, vol 596) | $190.04 (+0.7%) | **-$140** | $240 vs $202.70, holds (tool low $206, stamp Oct 3) | Mon Oct 26 3:35pm |
| CMG $32.5C Nov20 | 0.70 / 0.79 (OI 6,356, vol 880) | $29.88 (-2.3%) | **-$78** | $35 vs $33.98, holds (stamp Oct 12) | Wed Oct 28 3:35pm |
| LVS $37.5C Nov20 | 1.94 / 2.30 (OI 16,268, vol 11) | $38.01 (-0.8%) | **+$59** | $47 vs $38.85, holds (tool low $40, also above BE) | **Tue Oct 20 3:35pm** (Q3 Wed Oct 21 PM, `verified: true`, re-checked tonight) |
| FSLR $175C Nov20 | 11.45 / 13.30 (OI 262, vol 5) | $172.64 (-3.5%) | **-$505** | Evercore $218 aged out today (Aug 17 + 60); Piper $251 (Sep 30) vs $191.50, holds | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 19.00 / 23.50 (OI 412, vol 58) | $266.26 (-4.7%) | **-$840** | Jefferies $375 vs $317.40, holds (tool $325) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 7.35 / 7.65 (OI 8,618) | $109.10 (-1.8%) | **-$120** | Baird $160 (ages out Oct 20) vs $118.55, holds (tool $140.59) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 9.55 / 10.60 (OI 481, vol 25) | $57.25 (+3.3%) | **+$200** | JPM $80 vs $57.55, holds (tool $58) | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 6.30 / 7.50 (OI 522, vol 104) | $159.03 (+1.3%) | **+$110** | RJ $170 (tool low $169) vs $165.20, holds | Tue Oct 27 3:35pm |
| BURL $270C Dec18 | 15.30 / 18.00 (OI 384) | $262.45 (-2.0%) | **-$330** | Tool $290 vs $288.60, holds ($1.40 margin); Bernstein $355 / BofA $365 | Mon Nov 23 3:35pm |

Paper book at the bid: **-$1,644** on $9,433 (-17.4%), down **$996** from Thursday's -$648, back to Wednesday's level. APP is more than half of it again (-$550 on the day, stock -4.7%, and its closing spread is $4.50 wide so the bid overstates the damage), then BURL (-$260) and FSLR (-$235, stock -3.5%). CAVA is now $0.30 from breakeven at the stock and +$200 at the bid, the best in the book; TMUS and BA were green too. No Rule 4 breach. Nothing near the +150% ladder (CAVA is +26% at the bid). FSLR's floor of record is now Piper $251 only (Evercore $218 aged out today). **LVS on Tuesday:** the stock closed $0.51 over the $37.50 strike; Tue Oct 20 3:35pm closes it at the bid if it's OTM, and writes the ITM hold-vs-sell call if it's ITM.

**Marks (WRAP Mon Oct 19, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BA $195C Nov20 | 6.55 / 7.40 (OI 2,011, vol 221) | $191.51 (+0.7%) | **-$115, CLOSED** | **Tool low now $195 (was $206; stamp still Oct 3) vs $202.70: BREACH** under the doc's own trigger | closed |
| CMG $32.5C Nov20 | 0.64 / 0.74 (OI 6,902, vol 130) | $29.84 (-0.2%) | **-$84** | $35 vs $33.98, holds (stamp Oct 12) | Wed Oct 28 3:35pm |
| LVS $37.5C Nov20 | 1.90 / 2.12 (OI 16,263, vol 1) | $38.005 (0.0%) | **+$55** | $47 vs $38.85, holds (tool low $40) | **Tue Oct 20 3:35pm (tomorrow)**; Q3 Wed Oct 21 PM `verified: true`, re-checked |
| FSLR $175C Nov20 | 10.75 / 11.40 (OI 264, vol 5) | $171.80 (-0.5%) | **-$575** | Piper $251 (Sep 30) vs $191.50, holds | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 19.20 / 24.00 (OI 369, vol 73) | $268.985 (+1.1%) | **-$820** | Jefferies $375 vs $317.40, holds (tool $325) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 6.80 / 7.00 (OI 8,782, vol 182) | $108.53 (-0.5%) | **-$175** | Baird $160 (ages out Oct 20) / Bernstein $165 (Sep 7) vs $118.55, holds (tool $140.60) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 9.50 / 10.90 (OI 465, vol 0) | $57.885 (+1.1%) | **+$195** | JPM $80 vs $57.55, holds (tool $58) | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 5.10 / 5.60 (OI 521, vol 55) | $156.10 (-1.9%) | **-$10** | RJ $170 (tool low $169) vs $165.20, holds | Tue Oct 27 3:35pm |
| BURL $270C Dec18 | 15.90 / 18.00 (OI 385, vol 7) | $262.74 (+0.0%) | **-$270** | Tool $290 vs $288.60, holds ($1.40 margin) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 62.85 / 65.50 (OI 874, vol 5) | $334.64 (+1.8%) | **+$195** | Tool $350 vs $340.90, holds | Wed Dec 9 3:35pm |

Paper book at the bid: **-$1,604** on $15,523 (-10.3%), including BA's realized -$115. Like-for-like with Friday's close (all ten, AVGO at Friday's 58.90 bid = -$1,844), today made **$240**, and AVGO (+1.8%, +$395 on the day) is all of it and more; TMUS gave back $120 (-1.9%), FSLR $70, BABA $55. **BA closed** at the $6.55 bid: `research_BA_paper.md` set the trigger on Oct 13 ("if the tool's low drops below $202.70, the paper position closes at that run's bid"), and the low read $195 tonight. The tool's stamp didn't move (still Oct 3), so the change may be a data refresh rather than a new cut; the rule doesn't ask why. **LVS tomorrow:** the stock closed $0.505 over the $37.50 strike; Tue 3:35pm closes it at the bid if OTM, or writes the ITM hold-vs-sell call if ITM.

**Marks (WRAP Tue Oct 20, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| CMG $32.5C Nov20 | 0.58 / 0.65 (OI 6,935, vol 109) | $29.655 (-0.7%) | **-$90** | $35 vs $33.98, holds (stamp Oct 12) | Wed Oct 28 3:35pm |
| FSLR $175C Nov20 | 12.00 / 12.35 (OI 267, vol 69) | $174.43 (+1.5%) | **-$450** | Piper $251 (Sep 30) vs $191.50, holds (tool $197 is the Bernstein Sell) | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 22.80 / 27.10 (OI 312, vol 89) | $272.48 (+1.2%) | **-$460** | Jefferies $375 vs $317.40, holds (tool $325) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 6.90 / 7.15 (OI 8,858, vol 318) | $108.67 (+0.1%) | **-$165** | Baird $160 ages out today; Bernstein $165 (Sep 7) vs $118.55, holds (tool $140.69) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 8.95 / 11.55 (OI 465, vol 0) | $57.46 (-0.8%) | **+$140** | JPM $80 vs $57.55, holds (tool $58, $0.45 over BE) | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 5.20 / 6.70 (OI 523, vol 49) | $157.76 (+1.1%) | **$0** | RJ $170 (tool low $169) vs $165.20, holds | Tue Oct 27 3:35pm |
| BURL $270C Dec18 | 13.30 / 15.80 (OI 390, vol 212) | $258.83 (-1.5%) | **-$530** | Tool $290 vs $288.60, holds ($1.40 margin) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 62.35 / 64.75 (OI 873, vol 4) | $334.51 (0.0%) | **+$145** | Tool $350 vs $340.90, holds | Wed Dec 9 3:35pm |
| MSTR $120C Nov20 | 26.10 / 26.40 (OI 1,764, vol 11) | $142.72 (+4.9%) | **+$405** | Tool $165 / Barclays $175 vs $142.05, holds | Thu Oct 29 3:35pm |

Paper book at the bid: open **-$1,005**, plus realized BA -$115 and LVS +$52 = **-$1,068** on $17,728 ever deployed (-6.0%). Like-for-like with Monday's close (MSTR at its $20.35 entry-night bid, LVS at today's close price), today made **$706**: MSTR +$575 (stock +4.9%, already through its $142.05 BE), APP +$360, FSLR +$125; BURL gave back $260 (-1.5%). MSTR at +18.4% is nowhere near the +150% single-contract line. No paper ramp deadline tomorrow; nearest is TMUS Tue Oct 27. BABA's Baird $160 ages out of the 60-day window today; Bernstein $165 (Sep 7) is the floor of record now.

**Marks (WRAP Wed Oct 21, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| ~~CMG $32.5C Nov20~~ | 0.25 / 0.37 (OI 6,960, vol 139) | $28.095 (-5.2%) | **-$123, CLOSED** | **Tool low $32 vs $33.98: BREACH** (was $35; Buys 27 -> 26, Holds 12 -> 13; stamp still reads Oct 12) | closed |
| FSLR $175C Nov20 | 11.80 / 13.20 (OI 281, vol 59) | $174.75 (+0.2%) | **-$470** | Piper $251 (Sep 30) vs $191.50, holds (tool $197 is the Bernstein Sell) | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 20.60 / 24.00 (OI 290, vol 84) | $267.90 (-1.7%) | **-$680** | Jefferies $375 vs $317.40, holds (tool $325) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 4.90 / 5.05 (OI 8,888, vol 628) | $104.39 (-3.9%) | **-$365** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $140.76) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 7.75 / 9.10 (OI 465, vol 0) | $55.015 (-4.2%) | **+$20** | JPM $80 vs $57.55, holds (tool $58, $0.45 over BE) | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 4.00 / 4.60 (OI 528, vol 22) | $153.76 (-2.5%) | **-$120** | RJ $170 (tool low $169) vs $165.20, holds | Tue Oct 27 3:35pm |
| BURL $270C Dec18 | 10.00 / 11.80 (OI 266, vol 3) | $248.09 (-4.2%) | **-$860** | Tool $290 vs $288.60, holds ($1.40 margin) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 66.05 / 68.15 (OI 876, vol 27) | $337.68 (+1.0%) | **+$515** | Tool $350 vs $340.90, holds | Wed Dec 9 3:35pm |
| MSTR $120C Nov20 | 34.50 / 37.75 (OI 1,755, vol 70) | $153.355 (+7.5%) | **+$1,245** | Tool $165 / Barclays $175 vs $142.05, holds | Thu Oct 29 3:35pm |

Paper book at the bid: open **-$715** on 8 positions, plus realized BA -$115, LVS +$52, CMG -$123 = **-$901** on $17,728 ever deployed (-5.1%). Today made **$167** like-for-like (CMG counted at its close): MSTR +$840 and AVGO +$370 against BURL -$330, APP -$220, BABA -$200, CAVA -$120, TMUS -$120. MSTR is +56.5% at the bid, short of the +150% single-contract line ($55.13), and the stock ($153.36) is still under the $165 floor, so no pre-earnings target fires. BURL's R7 is slipping (OI 266, closing spread 16.5%); it's an entry test, so it stays open. No paper ramp deadline in the next two trading days; nearest is TMUS Tue Oct 27.

**Marks (WRAP Thu Oct 22, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| FSLR $175C Nov20 | 10.50 / 11.30 (OI 337, vol 96) | $171.12 (-2.1%) | **-$600** | Piper $251 (Sep 30) vs $191.50, holds (tool $197 is the Bernstein Sell) | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 16.90 / 23.40 (OI 294, vol 73) | $264.35 (-1.3%) | **-$1,050** | Jefferies $375 vs $317.40, holds (tool $325) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 3.90 / 4.15 (OI 9,136, vol 452) | $101.815 (-2.5%) | **-$465** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $140.88) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 7.05 / 9.00 (OI 465, vol 0) | $54.67 (-0.6%) | **-$50** | JPM $80 vs $57.55, holds (tool $58, $0.45 over BE) | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 4.80 / 6.90 (OI 534, vol 116) | $158.81 (+3.3%) | **-$40** | RJ $170 (tool low $169) vs $165.20, holds | **Tue Oct 27 3:35pm** |
| BURL $270C Dec18 | 12.50 / 13.40 (OI 266, vol 2) | $252.67 (+1.8%) | **-$610** | Tool $290 vs $288.60, holds ($1.40 margin) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 54.25 / 56.15 (OI 888, vol 7) | $323.34 (-4.3%) | **-$665** | Tool $350 vs $340.90, holds | Wed Dec 9 3:35pm |
| MSTR $120C Nov20 | 28.40 / 29.75 (OI 1,798, vol 17) | $145.88 (-5.0%) | **+$635** | Tool $165 / Barclays $175 vs $142.05, holds | Thu Oct 29 3:35pm |
| NRG $105C Dec18 | 4.00 / 4.50 (OI 511, vol 2) | $94.32 (-5.5%) | **-$310** | Tool $131 (Jefferies) vs $112.10, holds | Wed Nov 4 3:35pm |

Paper book at the bid: open **-$3,155** on 9 positions, plus realized BA -$115, LVS +$52, CMG -$123 = **-$3,341** on $18,438 ever deployed (-18.1%). Today lost **$2,350** like-for-like (NRG counted from its $6.20 entry-night bid): AVGO -$1,180 (stock -4.3%, the deep-ITM shape takes the stock's move nearly dollar for dollar), MSTR -$610, APP -$370 (closing spread blew out to 32% of mid), NRG -$220 (-5.5% on its first full day), FSLR -$130, BABA -$100, CAVA -$70, against BURL +$250 and TMUS +$80. A broad AI/power/crypto down day: AVGO, NRG, MSTR and FSLR are four of the five worst lines, and that's Macxter's correlation objection from the NRG meeting showing up on day one. No Rule 4 floor moved on any of the nine. MSTR is +28.8% at the bid, nowhere near the +150% line. Next paper ramp deadline: **TMUS Tue Oct 27 3:35pm**, then FSLR Wed Oct 28, MSTR Thu Oct 29. Nothing due in the next two trading days.

**Marks (WRAP Fri Oct 23, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| FSLR $175C Nov20 | 9.50 / 12.20 (OI 341, vol 113) | $171.99 (+0.4%) | **-$700** | Piper $251 (Sep 30) vs $191.50, holds (tool $197 is the Bernstein Sell) | Wed Oct 28 3:35pm |
| APP $290C Dec18 | 15.50 / 21.80 (OI 295, vol 15) | $260.18 (-1.6%) | **-$1,190** | Jefferies $375 vs $317.40, holds (tool $325) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 3.20 / 3.35 (OI 9,151, vol 598) | $99.63 (-2.2%) | **-$535** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $140.88) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 6.75 / 7.55 (OI 465, vol 1) | $53.51 (-2.1%) | **-$80** | JPM $80 vs $57.55, holds (tool $58, $0.45 over BE) | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 2.20 / 2.35 (OI 587, vol 50) | **$146.61 (-7.7%)** | **-$300** | RJ $170 (tool low $169, 27/4/0, unchanged) vs $165.20, holds | **Tue Oct 27 3:35pm** |
| BURL $270C Dec18 | 8.00 / 10.60 (OI 267, vol 1) | $247.52 (-2.0%) | **-$1,060** | Tool $290 vs $288.60, holds ($1.40 margin) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 52.60 / 54.65 (OI 888, vol 32) | $321.73 (-0.5%) | **-$830** | Tool $350 vs $340.90, holds | Wed Dec 9 3:35pm |
| MSTR $120C Nov20 | 28.65 / 29.45 (OI 1,801, vol 64) | $146.04 (+0.2%) | **+$660** | Tool $165 / Barclays $175 vs $142.05, holds | Thu Oct 29 3:35pm |
| NRG $105C Dec18 | 3.20 / 4.00 (OI 513, vol 14) | $92.315 (-2.2%) | **-$390** | Tool $131 (Jefferies; 17/4/0, one Buy added) vs $112.10, holds | Wed Nov 4 3:35pm |

Paper book at the bid: open **-$4,425** on 9 positions, plus realized BA -$115, LVS +$52, CMG -$123 = **-$4,611** on $18,438 ever deployed (-25.0%). Today lost **$1,270**: BURL -$450 (stock -2.0%, and the closing spread opened to 28% of mid, so the bid overstates it), TMUS -$260, AVGO -$165, APP -$140 (closing spread 34% of mid again), FSLR -$100, NRG -$80, BABA -$70, CAVA -$30; MSTR +$25. **TMUS fell 7.7% ($158.79 -> $146.61) with its print five days out** (Wed Oct 28 PM, verified, `actual: null`); the tool's ratings didn't move (27/4/0, low $169), so Rule 4 holds on paper, but the cause is unread (daytime runs don't search) and the stock is now 12.7% under the $165.20 BE against an 8.95% R6 cap. EVENING 1 should read the drop before Tuesday's 3:35pm ramp sell. No Rule 4 floor moved on any of the nine. Next paper ramp deadline: **TMUS Tue Oct 27 3:35pm**, then FSLR Wed Oct 28, MSTR Thu Oct 29.

**Marks (WRAP Thu Dec 31, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 83.10 / 85.15 (OI 505, vol 13, IV 46.3%, delta 0.96; spread 2.4% of mid) | **$281.04 (-0.36% vs the official $282.05)**, AH $281.12 | **-$285** | Tool $300 (62/10/0, stamp Nov 7, unchanged, daylight read) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, unchanged) |
| NOW $70C Mar19 | 14.70 / 16.40 (OI 507, vol 20, IV 57.2%, delta 0.77; spread 10.9% of mid) | **$81.635 (+0.76% vs the official $81.02)**, AH $81.61 | **-$1,270** | Tool low $70 (45/3/1, mean $150.45; stamp now reads Dec 15, counts and targets unchanged) vs $97.40: same read as before (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, unchanged) |

Paper book at the bid: open **-$1,555** on 2 positions, plus realized **-$983** (14 closes) = **-$2,538** on $34,143 ever deployed (-7.4%), **-$135 vs Wednesday's bids** (GOOGL -$70, NOW -$65). NOW's stock rose and its bid still fell: the closing spread widened to 10.9% of mid (ask 16.40, size 7), so the bid understates it. GOOGL a third red day, $4.91 under its paper BE; the $300 floor is what Rule 4 reads, so nothing fires. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Wed Dec 30, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 83.80 / 86.45 (OI 509, vol 7, IV 48.3%, delta 0.95; spread 3.1% of mid) | **$281.82 (-1.3% vs the official $285.55)**, AH $281.85 | **-$215** | Tool $300 (62/10/0, stamp Nov 7, unchanged, daylight read) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, unchanged) |
| NOW $70C Mar19 | 15.35 / 16.25 (OI 505, vol 19, IV 63.1%, delta 0.75; spread 5.7% of mid) | **$81.00 (+0.9% vs the official $80.25)**, AH $81.03 | **-$1,205** | Tool low $70 (45/3/1, stamp Oct 29, unchanged; mean $150.45) vs $97.40: same read as before (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, unchanged) |

Paper book at the bid: open **-$1,420** on 2 positions, plus realized **-$983** (14 closes) = **-$2,403** on $34,143 ever deployed (-7.0%), **-$265 vs Tuesday's bids** (GOOGL -$350, NOW +$85). GOOGL slid a second day and sits $4.13 under its paper BE; the bid now trails the $85.95 fill. The $300 floor is what Rule 4 reads, so nothing fires. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Tue Dec 29, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 87.30 / 89.90 (OI 509, vol 0, IV 47.4%, delta 0.96; spread 2.9% of mid) | **$285.49 (-1.6% vs the official $290.16)**, AH $285.55 | **+$135** | Tool $300 (62/10/0, stamp Nov 7, unchanged, daylight read) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled today, unchanged) |
| NOW $70C Mar19 | 14.50 / 15.20 (OI 506, vol 14, IV 59.6%, delta 0.75; spread 4.7% of mid) | **$80.22 (+0.8% vs the official $79.62)**, AH $80.07 | **-$1,290** | Tool low $70 (45/3/1, stamp Oct 29, unchanged; mean $152.24 -> $150.45) vs $97.40: same read as before (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled today, unchanged) |

Paper book at the bid: open **-$1,155** on 2 positions, plus realized **-$983** (14 closes) = **-$2,138** on $34,143 ever deployed (-6.3%), **-$395 vs Monday's bids** (GOOGL -$415, NOW +$20). **GOOGL closed $0.46 under its $285.95 BE**, ending a run of five WRAP closes over it; the option still marks +$135 at the bid because it was bought at $85.95 with $85.49 of intrinsic now. The floor ($300) is what Rule 4 reads, not the stock vs BE, so nothing fires. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Mon Dec 28, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 91.45 / 94.00 (OI 509, vol 0, IV 44.9%, delta 0.97; spread 2.7% of mid) | **$290.11 (-1.0% vs the official $292.91)**, AH $290.08 | **+$550** | Tool $300 (62/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled today, unchanged) |
| NOW $70C Mar19 | 14.30 / 15.15 (OI 509, vol 3, IV 62.0%, delta 0.73; spread 5.8% of mid) | **$79.605 (-0.8% vs the official $80.26)**, AH $79.53 | **-$1,310** | Tool low $70 (45/3/1, stamp Oct 29, unchanged) vs $97.40: same read as before (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled today, unchanged) |

Paper book at the bid: open **-$760** on 2 positions, plus realized **-$983** (14 closes) = **-$1,743** on $34,143 ever deployed (-5.1%), **-$325 vs Thursday's bids** (GOOGL -$260, NOW -$65). GOOGL closed $4.16 over its $285.95 BE (fifth WRAP close over it). NOW is $17.80 under BE with $9.61 intrinsic. No date or floor moved. (Ratings counts read GOOGL 62 Buy vs 63 Thursday and NOW 45 Buy vs 46, same stamps; noted, not acted on.) Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Thu Dec 24, close, at the bid; 1pm early close, quotes 12:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 94.05 / 97.65 (OI 509, vol 0, IV 46.0%, delta 0.97; spread 3.8% of mid) | **$292.99 (+1.2% vs the official $289.42)**, AH $292.00 | **+$810** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled today, unchanged) |
| NOW $70C Mar19 | 14.95 / 15.40 (OI 501, vol 64, IV 60.4%, delta 0.74; spread 3.0% of mid) | **$80.21 (+2.7% vs the official $78.08)**, AH $79.90 | **-$1,245** | Tool low $70 (46/3/1, stamp Oct 29, unchanged) vs $97.40: same read as before (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled today, unchanged) |

Paper book at the bid: open **-$435** on 2 positions, plus realized **-$983** (14 closes) = **-$1,418** on $34,143 ever deployed (-4.2%), **+$460 vs Wednesday's bids** (GOOGL +$330, NOW +$130). GOOGL closed $7.04 over its $285.95 BE (fourth WRAP close over it). NOW is $17.19 under BE with $10.21 intrinsic. No date or floor moved. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Wed Dec 23, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 90.75 / 94.05 (OI 509, vol 11, IV 43.0%, delta 0.97; spread 3.6% of mid) | **$289.36 (-0.2% vs the official $289.92)**, AH $289.68 | **+$480** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled today, unchanged) |
| NOW $70C Mar19 | 13.65 / 14.35 (OI 500, vol 2, IV 62.8%, delta 0.71; spread 5.0% of mid) | **$78.08 (-1.0% vs the official $78.90)**, AH $78.25 | **-$1,375** | Tool low $70 (46/3/1, stamp Oct 29, unchanged) vs $97.40: same read as before (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled today, unchanged) |

Paper book at the bid: open **-$895** on 2 positions, plus realized **-$983** (14 closes) = **-$1,878** on $34,143 ever deployed (-5.5%), **-$250 vs Tuesday's bids** (GOOGL -$170, about half of it the bid sitting $1.65 under mid on a wider closing book; NOW -$80). GOOGL closed $3.41 over its $285.95 BE (third WRAP close over it). NOW is $19.32 under BE with $8.08 intrinsic. No date or floor moved. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Tue Dec 22, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 92.45 / 94.35 (OI 509, vol 1, IV 49.4%, delta 0.96; spread 2.0% of mid) | **$289.90 (-0.1% vs the official $290.16)**, AH $289.88 | **+$650** | Tool $300 (63/10/0, back to 63 Buys; stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled today, unchanged) |
| NOW $70C Mar19 | 14.45 / 14.90 (OI 485, vol 27, IV 63.3%, delta 0.72; spread 3.1% of mid) | **$78.875 (+0.4% vs the official $78.59)**, AH $78.90 | **-$1,295** | Tool low $70 (46/3/1, stamp Oct 29, unchanged) vs $97.40: same read as before (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled today, unchanged) |

Paper book at the bid: open **-$645** on 2 positions, plus realized **-$983** (14 closes) = **-$1,628** on $34,143 ever deployed (-4.8%), **+$80 vs Monday's bids** (GOOGL +$65, NOW +$15). GOOGL held $3.95 over its $285.95 BE on a flat day (second WRAP close over it). NOW is $18.53 under BE with $8.88 intrinsic. No date or floor moved. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Mon Dec 21, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 91.80 / 94.30 (OI 509, vol 0, IV 36.5%, delta 0.99; spread 2.7% of mid) | **$290.11 (+2.7% vs the official $282.49)**, AH $290.84 | **+$585** | Tool $300 (62/10/0, one Buy fewer than Friday; stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled today, unchanged) |
| NOW $70C Mar19 | 14.30 / 14.80 (OI 461, vol 35, IV 63.6%, delta 0.71; spread 3.4% of mid) | **$78.565 (-1.2% vs the official $79.49)**, AH $78.73 | **-$1,310** | Tool low $70 (46/3/1, stamp Oct 29, unchanged) vs $97.40: same read as before (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled today, unchanged) |

Paper book at the bid: open **-$725** on 2 positions, plus realized **-$983** (14 closes) = **-$1,708** on $34,143 ever deployed (-5.0%), **+$605 vs Friday's bids** (GOOGL +$680, NOW -$75). **GOOGL closed $4.16 over its $285.95 BE**, the first WRAP mark over it since entry (Dec 17's $6.05 under and Dec 18's $3.37 under were each called the closest yet), and over the $289.50 R6 line; +6.8% at the bid, far from +150%. NOW is $18.84 under BE with $8.57 intrinsic. No date or count moved that matters (GOOGL 63 -> 62 Buys). Daytime run: the GOOGL move was not searched. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Fri Dec 18, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 85.00 / 86.90 (OI 510, vol 49, IV 42.9%, delta 0.96; spread 2.2% of mid) | **$282.585 (+1.0% vs the official $279.92)**, AH $282.87 | **-$95** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled today, unchanged) |
| NOW $70C Mar19 | 15.05 / 15.55 (OI 452, vol 81, IV 63.1%, delta 0.72; spread 3.3% of mid) | **$79.49 (+0.4% vs the official $79.14)**, AH $79.50 | **-$1,235** | Tool low $70 (46/3/1, stamp Oct 29, unchanged) vs $97.40: same read as before (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled today, unchanged) |

Paper book at the bid: open **-$1,330** on 2 positions, plus realized **-$983** (14 closes) = **-$2,313** on $34,143 ever deployed (-6.8%), **+$325 vs Thursday's bids** (GOOGL +$310, NOW +$15). GOOGL is $3.37 under its BE, closest since entry again. NOW is $17.91 under BE with $9.49 intrinsic. No date or count moved on either. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Thu Dec 17, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 81.90 / 85.30 (OI 531, vol 24, IV 48.4%, delta 0.94; spread 4.1% of mid) | **$279.90 (+5.2% vs the official $266.00)**, AH $279.18 | **-$405** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled today, unchanged) |
| NOW $70C Mar19 | 14.90 / 15.45 (OI 441, vol 81, IV 63.8%, delta 0.72; spread 3.6% of mid) | **$79.12 (+4.2% vs the official $75.91)**, AH $79.22 | **-$1,250** | Tool low $70 (46/3/1, stamp Oct 29, unchanged since Dec 16) vs $97.40: same read as EVENING 1 (the one Sell's target), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled today, unchanged) |

Paper book at the bid: open **-$1,655** on 2 positions, plus realized **-$983** (14 closes) = **-$2,638** on $34,143 ever deployed (-7.7%), **+$1,270 vs Wednesday's bids** (GOOGL +$1,095, NOW +$175). GOOGL is $6.05 under its BE, the closest it's been since entry. NOW is $18.28 under BE with $9.12 intrinsic. No date or count moved on either. Daytime run: the cause of the GOOGL/NOW up day was not searched. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Wed Dec 16, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 70.95 / 72.40 (OI 531, vol 2, IV 50.2%, delta 0.90; spread 2.0% of mid) | **$265.89 (+1.3% vs the official $262.57)**, AH $266.05 | **-$1,500** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, per Dec 14) |
| NOW $70C Mar19 | 13.15 / 13.90 (OI 397, vol 104, IV 67.7%, delta 0.67; spread 5.5% of mid) | **$75.90 (-1.8% vs the official $77.27)**, AH $75.98 | **-$1,425** | Tool low **$70** (46/3/1, stamp Oct 29) vs $97.40: counts and stamp unchanged, so still read as the Sell's target, not a Buy floor; nothing fires. **Note: the tool low moved $80 -> $70 overnight Dec 15-16** (Dec 15 WRAP read $80; Dec 16 PREMARKET read $70 and wrote "unchanged", a miss). Counts and the Oct 29 stamp did not move, so it's probably the same Sell's target being cut; it can't be a Buy floor under $97.40 that we'd act on without a count change, but EVENING should spend its one search on whose target it is (no daytime search) | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, per Dec 14) |

Paper book at the bid: open **-$2,925** on 2 positions, plus realized **-$983** (14 closes) = **-$3,908** on $34,143 ever deployed (-11.4%), **+$230 vs Tuesday's bids** (GOOGL +$330, NOW -$100). GOOGL is $20.06 under its BE. NOW is $21.50 under BE with $5.90 intrinsic. No date or count moved on either (earnings dates not re-pulled at this WRAP; ratings re-pulled). Next paper deadline: NOW's Jan 26 2027 ramp sell.

*EVENING 1 (Wed Dec 16, 6pm) note: one search on NOW's $70 tool low. **Unresolved:** no result names a $70 target. Found: Canaccord cut to $105 from $145 on Dec 14, Buy kept (over BE $97.40); a KeyBanc downgrade to Underweight with a $77 target (article date unclear, possibly last year's). Tool re-pulled tonight: 46/3/1, low $70, mean $152.24, stamp Oct 29, all unchanged since PREMARKET. Best read is still the one Sell's target, so no Buy floor is shown under BE; nothing fires on paper. Medium-low confidence: the tool doesn't name the analyst behind its low, and one search can't settle it. Next: if the counts move, or the low drops again, spend Saturday's search on it.*

**Marks (WRAP Tue Dec 15, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 67.65 / 70.45 (OI 531, vol 1, IV 51.0%, delta 0.89; spread 4.1% of mid) | **$262.40 (-1.6% vs the official $266.59)**, AH $262.95 | **-$1,830** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, per Dec 14) |
| NOW $70C Mar19 | 14.15 / 14.85 (OI 392, vol 12, IV 67.6%, delta 0.69; spread 4.8% of mid) | **$77.27 (-0.9% vs the official $77.99)**, AH $77.03 | **-$1,325** | Tool low $80 (46/3/1, stamp Oct 29, unchanged) vs $97.40: the inferred KeyBanc Sell, not a Buy floor, nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, per Dec 14) |

Paper book at the bid: open **-$3,155** on 2 positions, plus realized **-$983** (14 closes) = **-$4,138** on $34,143 ever deployed (-12.1%), **-$390 vs Monday's bids** (GOOGL -$360, NOW -$30). GOOGL is $23.55 under its BE. NOW gave back a little of Monday's bounce, $20.13 under BE with $7.27 intrinsic. No floor, date or count moved on either (earnings dates not re-pulled at this WRAP; ratings re-pulled). Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Mon Dec 14, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 71.25 / 74.35 (OI 458, vol 203, IV 48.5%, delta 0.91; spread 4.3% of mid) | **$266.60 (-0.8% vs the official $268.85)**, AH $267.74 | **-$1,470** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 14.45 / 15.15 (OI 393, vol 38, IV 65.7%, delta 0.70; spread 4.7% of mid) | **$78.00 (+3.2% vs the official $75.55)**, AH $78.02 | **-$1,295** | Tool low $80 (**46/3/1**, was 45/4/1; stamp still Oct 29) vs $97.40: the inferred KeyBanc Sell, not a Buy floor, nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$2,765** on 2 positions, plus realized **-$983** (14 closes) = **-$3,748** on $34,143 ever deployed (-11.0%), **-$125 vs Friday's bids** (GOOGL -$275, NOW +$150). GOOGL is $19.35 under its BE. NOW bounced back over $78 after the two-day 10% drop, still $19.40 under BE with $8.00 intrinsic. NOW's counts moved one Hold to Buy (46/3/1) with the low and stamp unchanged; that's not a Rule 4 event, but the evening can look at who upgraded. No date moved on either. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Fri Dec 11, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 74.00 / 76.10 (OI 449, vol 29, IV 49.9%, delta 0.91; spread 2.8% of mid) | **$268.765 (-1.2% vs the official $271.98)**, AH $269.58 | **-$1,195** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 12.95 / 14.10 (OI 333, vol 81, IV 67.5%, delta 0.67; spread 8.5% of mid) | **$75.55 (-5.5% vs the official $79.95)**, AH $75.83 | **-$1,445** | Tool low $80 (45/4/1, stamp Oct 29, unchanged) vs $97.40: inferred KeyBanc Sell / Underweight (Dec 10 EVENING 1 search), not a Buy floor, nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$2,640** on 2 positions, plus realized **-$983** (14 closes) = **-$3,623** on $34,143 ever deployed (-10.6%), **-$550 vs Thursday's bids** (GOOGL -$225, NOW -$325). GOOGL is $17.19 under its BE. NOW is down 10.0% in two sessions ($83.98 -> $75.55), now $4.45 under the tool's $80 low and $21.85 under BE with $5.55 intrinsic left in the $70C. Causes unread (daytime runs don't search). No floor, date or count moved on either. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Thu Dec 10, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 76.25 / 79.00 (OI 448, vol 1, IV 50.2%, delta 0.91; spread 3.5% of mid) | **$271.90 (-3.8% vs the official $282.54)**, AH $272.11 | **-$970** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 16.20 / 16.70 (OI 307, vol 46, IV 66.2%, delta 0.72; spread 3.0% of mid) | **$79.93 (-4.8% vs the official $83.98)**, AH $80.00 | **-$1,120** | Tool low $80 (45/4/1, stamp Oct 29, unchanged) vs $97.40: inferred KeyBanc Sell (Dec 4 EVENING 1 note), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$2,090** on 2 positions, plus realized **-$983** (14 closes) = **-$3,073** on $34,143 ever deployed (-9.0%), **-$1,125 vs Wednesday's bids** (GOOGL -$935, NOW -$190). GOOGL is $14.05 under its BE. NOW closed under the tool's $80 low for the first time; that low is the inferred KeyBanc Sell, not a Buy floor, so nothing fires, but EVENING 1 should note it. Causes of both drops unread (daytime runs don't search). No floor, date or count moved on either. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Wed Dec 9, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 85.60 / 88.35 (OI 448, vol 1, IV 49.5%, delta 0.93; spread 3.2% of mid) | **$282.64 (-0.7% vs the official $284.55)**, AH $282.70 | **-$35** | Tool $300 (63/10/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 18.10 / 21.60 (OI 307, vol 0, IV 68.6%, delta 0.76; spread 17.6% of mid) | **$83.98 (-2.5% vs the official $86.17)**, AH $83.60 | **-$930** | Tool low $80 (45/4/1, stamp Oct 29, unchanged) vs $97.40: inferred KeyBanc Sell (Dec 4 EVENING 1 note), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$965** on 2 positions, plus realized **-$983** (14 closes) = **-$1,948** on $34,143 ever deployed (-5.7%), **-$420 vs Tuesday's bids** (GOOGL -$260, NOW -$160). GOOGL is $3.31 under its BE. NOW's closing spread opened to 17.6% of mid (9.0% Tuesday), so its bid overstates the damage; OI 307, still over the 250 floor. No floor, date or count moved on either. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Tue Dec 8, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 88.20 / 90.80 (OI 449, vol 40, IV 52.7%, delta 0.93; spread 2.9% of mid) | **$284.515 (-1.1% vs the official $287.75)**, AH $284.21 | **+$225** | Tool $300 (63/10/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`) |
| NOW $70C Mar19 | 19.70 / 21.55 (OI 306, vol 4, IV 61.3%, delta 0.80; spread 9.0% of mid) | **$86.15 (+3.2% vs the official $83.49)**, AH $86.00 | **-$770** | Tool low $80 (45/4/1, stamp Oct 29, unchanged) vs $97.40: inferred KeyBanc Sell (Dec 4 EVENING 1 note), nothing fires | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`) |

Paper book at the bid: open **-$545** on 2 positions, plus realized **-$983** (14 closes) = **-$1,528** on $34,143 ever deployed (-4.5%), **+$300 vs Monday's bids** (SNPS +$500 closed at 34.50 vs Monday's 29.50 bid, GOOGL -$290, NOW +$90). GOOGL slipped back under its BE ($1.44 under). NOW's OI fell 379 -> 306, still over the 250 floor. **SNPS after the sell:** it closed $420.24 (+5.1%) and traded **~$447 after hours** on its print (4:15pm read, +6.4% more). At $447 the $400C is worth at least $47 intrinsic, so holding would have been at least ~+$720 instead of -$530: the hold-vs-sell said it needed about +7% from $412 and the stock did about +8.5%. GOOGL's Holds read 10 in the tool tonight (was 9); the low and stamp are unchanged, so Rule 4 holds. EVENING 1 reads the SNPS print. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Mon Dec 7, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 91.10 / 93.40 (OI 449, vol 1, IV 50.6%, delta 0.94; spread 2.5% of mid) | **$287.77 (+0.8% vs the official $285.39)**, AH $287.70 | **+$515** | Tool $300 (63/9/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 18.80 / 19.60 (OI 379, vol 84, IV 65.9%, delta 0.76; spread 4.2% of mid) | **$83.485 (-1.2% vs $84.46)**, AH $83.58 | **-$860** | Tool low $80 (**45/4/1, one Buy added** vs Friday's 44/4/1; stamp still Oct 29) vs $97.40: inferred KeyBanc Sell (Dec 4 EVENING 1 note); a Buy count rising doesn't reopen it | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |
| SNPS $400C Jan15 | 29.50 / 33.60 (OI 357, vol 7, IV 58.9%, delta 0.55; spread 13.0% of mid) | **$400.05 (-1.6% vs $406.45)**, AH $396.01 | **-$1,030** | Tool $475 (28/1/0, stamp Nov 24, unchanged) vs $439.80, holds | **Tue Dec 8 3:35pm LASTCALL** (Q4 Tue Dec 8 PM, `verified: true`, `actual: null`, re-pulled) |

Paper book at the bid: open **-$1,375** on 3 positions, plus realized **-$453** (13 closes) = **-$1,828** on $34,143 ever deployed (-5.4%), **+$30 vs Friday's bids** (GOOGL +$310, NOW -$50, SNPS -$230 vs its Friday 31.80 bid). GOOGL closed back over its BE ($287.77 vs $285.95). SNPS spent the day between $395.65 and $402.10 and closed $6.40 down into its own print; tomorrow's LASTCALL sells it at the bid regardless.

**Marks (WRAP Fri Dec 4, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 88.00 / 91.55 (OI 448, vol 3, IV 47.5%, delta 0.94; spread 4.0% of mid) | **$285.29 (-2.2% vs the official $291.71)**, AH $285.36 | **+$205** | Tool $300 (63/9/0, stamp Nov 7, unchanged) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 19.30 / 21.00 (OI 381, vol 10, IV 66.3%, delta 0.77; spread 8.4% of mid) | **$84.46 (-3.7% vs the official $87.75)**, AH $84.41 | **-$810** | **Tool low $100 -> $80** (44/4/1 unchanged, stamp still Oct 29) vs $97.40: **UNNAMED, see note** | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$605** on 2 positions, plus realized **-$453** (13 closes) = **-$1,058** on $30,163 ever deployed (-3.5%), **-$760 on the day** (GOOGL -$540, NOW -$220). GOOGL slipped under its BE: $285.29, $0.66 under $285.95. NOW's third straight down day ($90.58 Tue -> $84.46, -6.8% in three sessions), now $12.94 under BE.

*NOW Rule 4 note (WRAP Fri Dec 4):* the tool's low target went **$100 -> $80**, under the $97.40 BE, with the counts unchanged (44/4/1) and the stamp still reading Oct 29 (stamps have been unreliable before: BURL Nov 10). The doc's EXIT PLAN (`research_NOW_paper.md`) splits it: a Buy-rated low under $97.40 closes at that run's bid; a Hold or Sell low "gets named before anything is sold." Counts didn't move, so no Buy became a Hold, which leans toward the one Sell (the doc already flagged KeyBanc $85 as the likely Sell), but that's a guess. Daytime runs don't search (standing order Oct 21), so WRAP can't name it. **Not closed here.** EVENING 1 tonight names the $80 with one search: if it's Buy-rated, NOW closes at today's 3:59pm closing bid **19.30 = -$810**; if Hold or Sell, it stays open and the floor of record stays the lowest named Buy. Same shape as BURL/CMG/BA, except those had a Buy count drop that settled it without a name.

*NOW Rule 4 follow-up (EVENING 1 Fri Dec 4, 6pm):* two searches, and **the $80 isn't named** in either. What they confirm: KeyBanc is **Underweight** and cut $115 -> $85, the low before Friday. Tool tonight is still 44/4/1, low $80, stamp Oct 29. Read: it's almost certainly KeyBanc again ($85 -> $80, a Sell). No Buy count dropped, the prior low was that Sell, and a Buy with an $80 target on an $84.46 stock would be a Buy priced under the market. **NOW stays open** under the doc's EXIT PLAN, which closes only on a Buy-rated low under BE. That's inferred, not proven by a named note. Re-open it if the Buy count drops or the low moves again. Log: `week-09/research/screening_log_dec04_evening1.md`.

**Marks (WRAP Thu Dec 3, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 93.40 / 96.80 (OI 448, vol 0, IV 44.8%, delta 0.96; spread 3.6% of mid) | $291.62 (flat vs the official $291.63), AH $291.33 | **+$745** | Tool $300 (63/9/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 21.50 / 22.80 (OI 380, vol 13, IV 61.5%, delta 0.81; spread 5.9% of mid) | **$87.74 (-2.6% vs the official $90.04)**, AH $87.69 | **-$590** | Tool $100 (44/4/1, unchanged; stamp Oct 29) vs $97.40, holds | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **+$155** on 2 positions, plus realized **-$453** (13 closes) = **-$298** on $30,163 ever deployed (-1.0%), **-$205 on the day** (GOOGL -$40, NOW -$165). GOOGL did nothing: $291.62 vs the official $291.63 (Wednesday's WRAP line used $291.76), $5.67 over BE and $8.38 under the $300 target, so no Tab 4 (d) evaluation is due. NOW followed through on Wednesday's after-hours drop: -2.6% to $87.74, now $9.66 under BE and $12.26 under the $100 target; cause still unread (daytime runs don't search). Its spread tightened to 5.9% of mid, so today's -$165 is the stock, not the bid. Rule 4 counts, lows and stamps unchanged on both; Q4 dates unchanged. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Wed Dec 2, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 93.80 / 97.35 (OI 448, vol 0, IV 47.1%, delta 0.95; spread 3.7% of mid) | **$291.76 (-2.7% vs the official $299.975)**, AH $291.35 | **+$785** | Tool $300 (63/9/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 23.15 / 25.90 (OI 380, vol 0, IV 65.4%, delta 0.82; spread 11.2% of mid) | $89.98 (-0.7% vs $90.58), **AH $87.50 (-2.8% more)** | **-$425** | Tool $100 (44/4/1, unchanged; stamp Oct 29) vs $97.40, holds | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **+$360** on 2 positions, plus realized **-$453** (13 closes) = **-$93** on $30,163 ever deployed (-0.3%), **-$785 on the day** (GOOGL -$805, NOW +$20). **Monday's official GOOGL close was $299.975, still under the $300 target**, and today it gave back 2.7%, so the Tab 4 (d) trigger (a close at or over $300) didn't fire and is $8.24 away; the stock is $5.81 over BE. NOW's +$20 is the bid recovering (spread 11.2% of mid), not the stock (-0.7%); its after-hours $87.50 is another -2.8%, cause unread (daytime runs don't search). Rule 4 counts unchanged on both; Q4 dates unchanged. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Tue Dec 1, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 101.85 / 104.40 (OI 448, vol 0, IV 47.1%, delta 0.96) | **$299.97 (+1.6% vs $295.16)** | **+$1,590** | Tool $300 (63/9/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 22.95 / 25.20 (OI 380, vol 2, IV 57.3%, delta 0.85) | $90.575 (-0.1% vs $90.68) | **-$445** | Tool $100 (44/4/1, unchanged; stamp Oct 29) vs $97.40, holds | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **+$1,145** on 2 positions, plus realized **-$453** (13 closes) = **+$692** on $30,163 ever deployed (+2.3%), **+$235 on the day** (GOOGL +$385, NOW -$150). **GOOGL's last regular trade was $299.97, three cents under the $300 pre-earnings target** ($14.02 over BE; AH $299.45). The trigger is a close at or over $300, so the Tab 4 (d) exit evaluation is not due tonight; the first WRAP that marks a close at or over $300 writes it, same run. (Correction: Monday's official close was $295.16, not the $294.92 3:59pm last trade marked above.) NOW's closing spread widened to 9.3% of mid (2.5% Monday), so most of its -$150 is the bid backing off, not the stock (-0.1%). Rule 4 counts unchanged on both; Q4 dates unchanged. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Mon Nov 30, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 98.00 / 100.50 (OI 448, vol 2, IV 51.1%, delta 0.94) | **$294.92 (+7.3%)** | **+$1,205** | Tool $300 (63/9/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 24.45 / 25.70 (OI 380, vol 0, IV 64.8%, delta 0.83) | $90.63 (-2.3%) | **-$295** | Tool $100 (**44**/4/1, was 45/4/1; stamp Oct 29) vs $97.40, holds | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **+$910** on 2 positions, plus realized **-$453** (13 closes) = **+$457** on $30,163 ever deployed (+1.5%), **+$1,780 on the day** vs Friday's -$1,323 (GOOGL +$1,945, NOW -$165). **GOOGL closed $294.92 from $274.96, +7.3%**, $8.97 over BE and **$5.08 under the $300 pre-earnings target** (AH $294.58); cause unread (daytime runs don't search). A close at or over $300 before Feb 2 triggers the written same-run exit evaluation (Tab 4 (d)), same as AVGO Nov 12. NOW lost one Buy in the tool (45 -> 44; Holds 4, Sells 1), low $100 and stamp unchanged, so R4 holds; $6.77 under BE, $9.37 under the $100 target. Spreads 2.5% and 5.0% of mid. Q4 dates unchanged on both. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Fri Nov 27, close, at the bid; early close, quotes 12:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 78.55 / 81.20 (OI 448, vol 0, IV 44.8%, delta 0.93) | $274.78 (+0.6%) | **-$740** | Tool $300 (63/9/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |
| NOW $70C Mar19 | 26.10 / 27.70 (OI 375, vol 5, IV 63.3%, delta 0.85) | $92.88 (+0.8%) | **-$130** | Tool $100 (45/4/1, stamp Oct 29; UBS Neutral, so lowest Buy >= $100) vs $97.40, holds | Tue Jan 26 2027 3:35pm (Q4 Wed Jan 27 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$870** on 2 positions, plus realized **-$453** (13 closes) = **-$1,323** on $30,163 ever deployed (-4.4%), **+$130 on the day** vs Wednesday EVENING 2's -$1,453 (GOOGL +$110, NOW +$20). GOOGL is $11.17 under BE and $25.22 under the $300 target; NOW is $4.52 under BE and $7.12 under the $100 target. No paper exit evaluation due on either. Spreads 3.3% and 5.9% of mid. Ratings, lows, stamps and Q4 dates unchanged on both. AH: GOOGL $276.00, NOW $93.14. Next paper deadline: NOW's Jan 26 2027 ramp sell.

**Marks (WRAP Wed Nov 25, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 77.45 / 80.90 (OI 448, vol 0, IV 48.0%, delta 0.91) | **$273.03 (-2.2%)** | **-$850** | Tool $300 (63/9/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$850** on 1 position, plus realized **-$453** (13 closes) = **-$1,303** on $27,423 ever deployed (-4.8%), **-$535 on the day**: GOOGL closed $273.03 from Tuesday's official $279.05, AH $273.10. The contract is $12.92 under BE and $26.97 under the $300 target, so no paper exit evaluation is due. Spread 4.4% of mid. Ratings, low and stamp unchanged; Q4 date unchanged. Cause of the drop unread (daytime runs don't search). GOOGL is the only open paper line; next paper deadline is its Feb 2 2027 ramp sell.

**Marks (WRAP Tue Nov 24, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 82.80 / 86.15 (OI 448, vol 0, IV 46.7%, delta 0.93) | **$279.03 (-1.1%)** | **-$315** | Tool $300 (63/9/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$315** on 1 position, plus realized **-$453** (13 closes) = **-$768** on $27,423 ever deployed (-2.8%), **-$365 on the day**: GOOGL closed $279.03 from Monday's official $282.10 (Monday's WRAP line used $282.31), AH $279.20. The contract is $6.92 under BE and $20.97 under the $300 target, so no paper exit evaluation is due. Spread 4.0% of mid. Ratings, low and stamp unchanged; Q4 date unchanged. GOOGL is the only open paper line; next paper deadline is its Feb 2 2027 ramp sell.

**Marks (WRAP Mon Nov 23, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 86.45 / 89.50 (OI 452, vol 15, IV 48.3%, delta 0.93) | **$282.31 (+6.4%)** | **+$50** | Tool $300 (63/9/0, Holds 8 -> 9; stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **+$50** on 1 position, plus realized **-$453** (13 closes) = **-$403** on $27,423 ever deployed (-1.5%), **+$1,475 on the day**: GOOGL closed $282.31 from Friday's official $265.29 (pre-market was $279.30), AH $282.75. The contract is $3.64 under BE and $17.69 under the $300 target, so no paper exit evaluation is due. Spread 3.5% of mid. One Buy-side shift in the tool: Holds 8 -> 9 (Buys 63, Sells 0), low and stamp unchanged, so R4 holds. Q4 date unchanged. Cause of the +6.4% day is unread (daytime runs don't search); EVENING can read it. GOOGL is the only open paper line; next paper deadline is its Feb 2 2027 ramp sell.

**Marks (WRAP Fri Nov 20, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 71.70 / 74.50 (OI 448, vol 6, IV 39.8%, delta 0.93) | **$265.68 (-2.6%)** | **-$1,425** | Tool $300 (63/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$1,425** on 1 position, plus realized **-$453** (13 closes) = **-$1,878** on $27,423 ever deployed (-6.8%), **-$605 on the day**: GOOGL closed $265.68 from $272.66 (official Thu close; Thu's WRAP line used $272.50), AH $268.02. The contract is now $20.27 under BE and $34.32 under the $300 target, so no paper exit evaluation is due. Spread 3.8% of mid, still well inside the floor. Ratings, low and stamp unchanged; Q4 date unchanged. The cause of the two-day $29 slide from Thursday's $294 pre-market high is unread (daytime runs don't search); EVENING/SATURDAY can read it. GOOGL is the only open paper line; next paper deadline is its Feb 2 2027 ramp sell.

**Marks (WRAP Thu Nov 19, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 77.75 / 79.90 (OI 448, vol 12, IV 43.5%, delta 0.92) | **$272.50 (-3.5%)** | **-$820** | Tool $300 (63/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **-$820** on 1 position, plus realized **-$453** (13 closes) = **-$1,273** on $27,423 ever deployed (-4.6%), **-$885 on the day**: GOOGL gapped to $294.09 pre-market (+4.1%, cause unread), printed $294.55 at OPEN, then sold off every hour to close **$272.50** (-3.5%), a $22 intraday round trip. It never touched the $300 target, so no paper exit evaluation was due. Now $13.45 under BE and $27.50 under $300. Ratings, low and stamp unchanged; Q4 date unchanged. BABA after the FQ2 miss ($1.21 vs $1.64): closed $83.30 (-1.3%), AH $83.50; the paper line was sold Wed at 0.23, so the post-mortem is EVENING's. GOOGL is the only open paper line; next paper deadline is its Feb 2 2027 ramp sell.

**Marks (WRAP Wed Nov 18, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| GOOGL $200C Mar19 | 86.60 / 89.45 (OI 450, vol 2, IV 44.1%, delta 0.94) | **$282.34 (+0.8%)** | **+$65** | Tool $300 (63/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Wed Feb 3 PM, `verified: false`, re-pulled) |

Paper book at the bid: open **+$65** on 1 position, plus realized **-$453** (13 closes, BABA -$832 at LASTCALL today) = **-$388** on $27,423 ever deployed (-1.4%), **+$213 on the day**: GOOGL +$230 (stock +0.8%, $280.20 -> $282.34, now $3.61 under BE and $17.66 under its $300 target), BABA -$17 (closed at the 0.23 LASTCALL bid vs Tuesday's 0.40 mark). GOOGL Buys 64 -> 63 in the tool, low and stamp unchanged; no date moved. BABA after our exit: closed **$84.35** (-2.7%), AH $84.43, prints Thu Nov 19 before the open. GOOGL is the only open paper line; next paper deadline is its Feb 2 2027 ramp sell.

**Marks (WRAP Tue Nov 17, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 0.40 / 0.49 (OI 13,765, vol 2,865, IV 53.5%, delta 0.08) | **$86.635 (-4.4%)** | **-$815** | Tool $141.14 (45/1/0, stamp Nov 10) vs $118.55, holds | **Wed Nov 18 3:35pm** (FQ2 Thu Nov 19 AM, verified, `actual: null`, re-pulled) |
| GOOGL $200C Mar19 | 84.30 / 86.90 (OI 448, vol 2) | **$280.21 (-1.2%)** | **-$165** | Tool $300 (64/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Feb 3 PM, unverified, re-pulled) |

Paper book at the bid: open **-$980** on 2 positions, plus realized **+$379** (12 closes) = **-$601** on $27,423 ever deployed (-2.2%), **-$390 on the day**: GOOGL -$355 (stock -1.2% to $280.21, now $5.74 under BE and $19.79 under its $300 target), BABA -$35 (stock -4.4% to $86.635, 26.9% under BE, two days from its print). No floor moved, no date moved. Cause of either drop is unread (daytime runs don't search). **Paper ramp sell tomorrow: BABA Wed Nov 18 3:35pm at the bid**, expect $0.40 or less (-$815 or worse). For EVENING: AVGO closed **$341.705** (+2.5%), above the top of the $338.85-341.08 window; its doc stays blocked on the Oct 27 floor stamp either way.

**Marks (WRAP Mon Nov 16, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 0.75 / 0.82 (OI 12,951, vol 1,530, IV 51.1%, delta 0.12) | **$90.63 (-4.0%)** | **-$780** | Tool $141.00 (45/1/0, stamp Nov 10) vs $118.55, holds | **Wed Nov 18 3:35pm** (FQ2 Thu Nov 19 AM, verified, re-pulled) |
| GOOGL $200C Mar19 | 87.85 / 90.30 (OI 448, vol 2) | **$283.73 (-4.1%)** | **+$190** | Tool $300 (64/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Feb 3 PM, unverified, re-pulled) |

Paper book at the bid: open **-$590** on 2 positions, plus realized **+$379** (12 closes) = **-$211** on $27,423 ever deployed (-0.8%), **-$1,132 on the day**: GOOGL -$1,080 (stock -4.1%, $295.77 -> $283.73, now $2.22 under BE and $16.27 under its $300 target), BABA -$52 (stock -4.0% to $90.63, now 30.8% under BE two days from its ramp sell). The book is back below zero for the first time since Thu Nov 12. No floor moved, no date moved. Cause of either drop is unread (daytime runs don't search). Next paper ramp sell: **BABA Wed Nov 18 3:35pm**, expect it to close near $0.75 or less.

**Marks (WRAP Fri Nov 13, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 1.27 / 1.30 (OI 12,454, vol 1,538, IV 49.3%, delta 0.18) | $94.39 (+0.0%) | **-$728** | Tool $140.92 (45/1/0, stamp Nov 10) vs $118.55, holds | **Wed Nov 18 3:35pm** (FQ2 Thu Nov 19 AM, verified, re-pulled) |
| GOOGL $200C Mar19 | 98.65 / 101.35 (OI 447, vol 3) | $295.79 (-1.0%) | **+$1,270** | Tool $300 (64/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm (Q4 Feb 3 PM, unverified) |

Paper book at the bid: open **+$542** on 2 positions, plus realized **+$379** (12 closes) = **+$921** on $27,423 ever deployed (+3.4%), **-$264 on the day**: GOOGL -$255 (stock -1.0%, now $4.21 under its $300 target), BABA -$9 (stock flat, theta). No floor moved and no date moved. BABA needs +25.6% to reach BE with three trading days left to its ramp sell; expect it to close near its time value. Next paper ramp sell: **BABA Wed Nov 18 3:35pm.**

**Marks (WRAP Thu Nov 12, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 1.36 / 1.46 (OI 11,114, vol 2,302, IV 48.9%, delta 0.19) | **$94.34 (-7.1%)** | **-$719** | Tool $140.92 (45/1/0, stamp Nov 10) vs $118.55, holds | **Wed Nov 18 3:35pm** (FQ2 Thu Nov 19 AM, verified) |
| GOOGL $200C Mar19 | 101.20 / 105.00 (OI 447, vol 0) | $298.75 (+1.8%) | **+$1,525** | Tool $300 (64/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm |

Paper book at the bid: open **+$806** on 2 positions, plus realized **+$379** (12 closes, AVGO +$2,500 at Thursday's OPEN) = **+$1,185** on $27,423 ever deployed (+4.3%), **+$1,781 on the day**: AVGO +$1,470 (closed at the 85.90 open bid vs Wednesday's 71.20 mark), GOOGL +$475, BABA -$164. First time the paper book is green overall since it started Oct 9. **GOOGL closed $1.25 under its $300 pre-earnings target** (AH $298.95); a print at or over $300 triggers the written exit evaluation, same as AVGO. **BABA fell 7.1%** (pre-mkt -4.7% widened through the day), now 25.7% under BE four trading days from its ramp sell; cause unread (EVENING 1's one search). Rule 4 holds, no floor moved. AVGO after our exit: closed $364.41, vs $361.00 at the 9:35 exit. Next paper ramp sell: BABA Wed Nov 18 3:35pm.

**Marks (WRAP Wed Nov 11, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 3.00 / 3.15 (OI 10,888, vol 1,339) | $101.54 (-1.1%) | **-$555** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $140.92, 45/1/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 71.20 / 74.30 (OI 3,073, vol 26) | $345.45 (+4.1%) | **+$1,030** | Tool $400 (53/2/0, stamp Oct 27) vs $340.90, holds | Wed Dec 9 3:35pm |
| GOOGL $200C Mar19 | 96.45 / 99.90 (OI 457, vol 11) | $293.58 (+2.2%) | **+$1,050** | Tool $300 (64/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm |

Paper book at the bid: open **+$1,525** on 3 positions, plus realized **-$2,121** (11 closes) = **-$596** on $27,423 ever deployed (-2.2%), **+$1,420 on the day**: AVGO +$940, GOOGL +$530, BABA -$50. **AVGO closed over its $340.90 BE for the first time since entry** ($345.45), and $4.55 under the doc's $350 pre-earnings profit target; a close at or over $350 before Dec 9 triggers the written same-run exit evaluation. GOOGL is $7.63 over BE and $6.42 under its $300 target. GOOGL Buys 63 -> 64, low unchanged. No Rule 4 floor moved. Causes unread (daytime runs don't search). Next paper ramp sell: BABA Mon Nov 23 3:35pm.

**DATE CHANGE (EVENING 3, Wed Nov 11 10pm ET): BABA FQ2 moved Tue Nov 24 AM (f) -> Thu Nov 19 AM, `verified: true`** (`get_earnings_results`, `actual: null`). Alibaba announced it; the entry's Nov 24 was the tool's estimate. **Paper ramp sell moves Mon Nov 23 -> Wed Nov 18, 3:35pm ET** (last trading run before a pre-market print), per the doc's own EXIT PLAN line ("if Alibaba announces a different date, the deadline moves the same run"). R2 still passes (Nov 19 + 21 = Dec 10 <= Dec 18). Rule 4 holds (45/1/0, tool low $140.92 vs BE $118.55). AH tonight $97.93 (-3.5%), cause unread. Not caught at WRAP, which didn't re-pull the date. **Next paper ramp sell: BABA Wed Nov 18 3:35pm.**

**Marks (WRAP Tue Nov 10, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 3.50 / 3.65 (OI 11,119, vol 805) | $102.68 (-2.6%) | **-$505** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.01, 45/1/0) | Mon Nov 23 3:35pm |
| BURL $270C Dec18 | 11.30 / 13.30 (OI 305, vol 4) | $253.94 (-1.3%) | **-$730, CLOSED** | **Tool low $290 -> $270, under the $288.60 BE (16/5/0 -> 16/6/0). Rule 4 exit per the doc** | (closed) |
| AVGO $280C Jan15 | 61.80 / 62.85 (OI 3,074, vol 22) | $332.04 (+3.9%) | **+$90** | Tool $400 (53/2/0, stamp Oct 27) vs $340.90, holds | Wed Dec 9 3:35pm |
| GOOGL $200C Mar19 | 91.15 / 93.85 (OI 457, vol 0) | $287.38 (-0.3%) | **+$520** | Tool $300 (63/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm |

Paper book at the bid: open **+$105** on 3 positions, plus realized **-$2,121** (11 closes, BURL -$730 added) = **-$2,016** on $27,423 ever deployed (-7.4%), **+$810 on the day**: AVGO +$1,095 (stock +3.9%, still $8.86 under the $340.90 BE, but the bid is back over the $60.90 cost), BABA -$110, GOOGL -$95, BURL -$80 to the close. **BURL closed on Rule 4 at the 11.30 closing bid** (doc `week-09/research/research_BURL_paper.md` EXIT PLAN: "tool low below $288.60 ... = close at that run's bid"). The tool's low went $290 -> $270 and one Buy became a Hold (16/5/0 -> 16/6/0), same shape as CMG Oct 21. Bearxter's vote against at entry was on exactly this undated $290 floor. Oddity, recorded: the tool's `updated_at` on BURL reads 2023-06-28 even though the counts and low changed since Monday, so the stamp is unreliable, not the numbers. Daytime runs don't search, so the analyst wasn't named. Next paper ramp sell: BABA Mon Nov 23 3:35pm.

**Marks (WRAP Mon Nov 9, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 4.60 / 4.80 (OI 11,188, vol 761) | $105.36 (-3.7%) | **-$395** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $140.99, 45/1/0) | Mon Nov 23 3:35pm |
| BURL $270C Dec18 | 12.10 / 14.50 (OI 306, vol 8) | $257.13 (+4.2%) | **-$650** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 50.85 / 53.85 (OI 3,073, vol 5) | $319.50 (+8.8%) | **-$1,005** | Tool $400 (53/2/0, stamp Oct 27) vs $340.90, holds | Wed Dec 9 3:35pm |
| GOOGL $200C Mar19 | 92.10 / 95.10 (OI 456, vol 1) | $288.14 (+1.2%) | **+$615** | Tool $300 (63/8/0, stamp Nov 7) vs $285.95, holds | Tue Feb 2 2027 3:35pm |

Paper book at the bid: open **-$1,435** on 4 positions, plus realized **-$1,391** (10 closes) = **-$2,826** on $27,423 ever deployed (-10.3%), **+$2,140 on the day**: AVGO +$1,610 (stock +8.8%, cause unread, daytime runs don't search), BURL +$410, GOOGL +$320; BABA -$200 (stock -3.7%). GOOGL Buys 64 -> 63, low unchanged. No Rule 4 floor moved. Next paper ramp sells BABA and BURL Mon Nov 23 3:35pm.

**Marks (WRAP Fri Nov 6, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 6.60 / 7.05 (OI 10,752, vol 915) | $109.44 (+1.3%) | **-$195** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.04, 45/1/0) | Mon Nov 23 3:35pm |
| BURL $270C Dec18 | 8.00 / 11.70 (OI 302, vol 9; closing width) | $246.75 (-1.6%) | **-$1,060** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 34.75 / 36.55 (OI 3,067, vol 18) | $293.23 (+0.6%) | **-$2,615** | Tool $400 (53/2/0, stamp Oct 27) vs $340.90, holds | Wed Dec 9 3:35pm |
| GOOGL $200C Mar19 | 88.90 / 92.10 (OI 456, vol 1) | $284.68 (+0.7%) | **+$295** | Tool $300 (64/8/0, stamp Oct 29) vs $285.95, holds | Tue Feb 2 2027 3:35pm |

Paper book at the bid: open **-$3,575** on 4 positions, plus realized **-$1,391** (10 closes, NRG -$505 today) = **-$4,966** on $27,423 ever deployed (-18.1%), -$130 on the day. BURL -$380 is mostly a 3.70-wide closing book (bid 8.00 vs 12.50 Thursday close on a -1.6% stock); GOOGL +$185, NRG +$120 vs its Thursday mark, BABA +$20, AVGO -$75. GOOGL Holds 7 -> 8, low unchanged. No Rule 4 floor moved. Next paper ramp sells BABA and BURL Mon Nov 23 3:35pm.

**Marks (WRAP Thu Nov 5, close, at the bid; quotes 3:59pm ET, BABA 4:12pm):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 6.40 / 6.55 (OI 9,938, vol 1,889) | $108.10 (+2.7%) | **-$215** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.04, 45/1/0) | Mon Nov 23 3:35pm |
| BURL $270C Dec18 | 11.80 / 13.20 (OI 294, vol 11) | $250.95 (-2.9%) | **-$680** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 35.50 / 36.95 (OI 3,037, vol 204) | $291.32 (**-10.5%**) | **-$2,540** | Tool $400 (53/2/0, stamp Oct 27) vs $340.90, holds | Wed Dec 9 3:35pm |
| NRG $105C Dec18 | 0.85 / 1.35 (OI 449, vol 10) | $80.565 (-3.2%) | **-$625** | Tool $131 (17/4/0, stamp Nov 4) vs $112.10, holds | **Fri Nov 6 3:35pm** |
| GOOGL $200C Mar19 | 87.05 / 89.90 (OI 458, vol 15) | $282.60 (-2.2%) | **+$110** | Tool $300 (64/7/0, stamp Oct 29) vs $285.95, holds | Tue Feb 2 2027 3:35pm |

Paper book at the bid: open **-$3,950** on 5 positions, plus realized **-$886** = **-$4,836** on $27,423 ever deployed (-17.6%). Today lost **$2,610**: **AVGO -$1,965 on a -10.5% day** ($325.48 -> $291.32; now $49.58 under BE, the $280C still $11.32 ITM), GOOGL -$595 (-2.2%, back under BE), BURL -$220 (-2.9%); BABA +$160 (+2.7%), NRG +$10 (-3.2%, the bid ticked up on a narrower book). AVGO's cause is unread (daytime runs don't search); Q4 is Wed Dec 9 PM, so this isn't a print, and the tool's $400 low didn't move, so Rule 4 holds on paper. EVENING 1 reads it alongside the real basket's drop. NRG Q3 still Mon Nov 9 AM `verified: true`, `actual: null`. **Next paper ramp sell: NRG Fri Nov 6 3:35pm** (closes near the 0.85 bid, about -$625).

**Marks (WRAP Wed Nov 4, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| BABA $110C Dec18 | 4.80 / 4.95 (OI 9,547, vol 1,705) | $105.38 (+5.0%) | **-$375** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.04, 45/1/0) | Mon Nov 23 3:35pm |
| BURL $270C Dec18 | 14.00 / 16.90 (OI 276, vol 31) | $258.30 (+7.7%) | **-$460** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 55.15 / 57.55 (OI 2,569, vol 507) | $325.70 (-1.9%) | **-$575** | Tool $400 (53/2/0) vs $340.90, holds | Wed Dec 9 3:35pm |
| NRG $105C Dec18 | 0.75 / 1.60 (OI 490, vol 51) | $83.21 (**-13.6%**) | **-$635** | Tool $131 (17/4/0, stamp Oct 3) vs $112.10, holds | **Fri Nov 6 3:35pm** |
| GOOGL $200C Mar19 | 93.00 / 95.20 (OI 458, vol 1) | $289.03 (+3.2%) | **+$705** | Tool $300 (64/7/0, stamp Oct 29) vs $285.95, holds | Tue Feb 2 2027 3:35pm |

Paper book at the bid: open **-$1,340** on 5 positions, plus realized **-$886** (BA -$115, LVS +$52, CMG -$123, TMUS -$325, FSLR -$515, MSTR +$140, APP -$630, CAVA +$620, PAAS +$10) = **-$2,226** on $27,423 ever deployed (-8.1%). Today made **$2,150**: the three ramp sells added $1,385 over Tuesday's marks (APP +$990, CAVA +$245, PAAS +$150), and the five carried made $765: GOOGL +$970 (stock +3.2%, now $3.08 over BE), BURL +$620 (+7.7%, cause unread), BABA +$180 (+5.0%); against AVGO -$600 and NRG -$405. **NRG fell 13.6% ($96.26 -> $83.21) three trading days before its Mon Nov 9 AM print**, cause unread (daytime runs don't search). Q3 still `verified: true`, `actual: null`, so the quarter isn't out; the tool's counts and $131 low didn't move, so Rule 4 holds on paper. The $105C is now $21.79 OTM with a 72%-wide closing book; the 0.75 bid is the honest mark and Friday's ramp sell will close it near there. EVENING 1 reads the NRG drop. No Rule 4 floor moved on any of the five. **Next paper ramp sell: NRG Fri Nov 6 3:35pm.**

**Marks (WRAP Tue Nov 3, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| APP $290C Dec18 | 11.20 / 15.40 (OI 357, vol 5) | $245.45 (+7.3%) | **-$1,620** | Jefferies $375 vs $317.40, holds (tool $325, 31/8/0) | **Wed Nov 4 3:35pm** |
| BABA $110C Dec18 | 3.00 / 3.15 (OI 9,511, vol 526) | $100.36 (-1.1%) | **-$555** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.54, 45/1/0) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 11.30 / 13.50 (OI 478, vol 0) | $60.32 (-2.8%) | **+$375** | JPM $80 (Sep 18) vs $57.55, holds; tool low still $56 (20/9/1, stamp Aug 21), holder unnamed | **Wed Nov 4 3:35pm** |
| BURL $270C Dec18 | 7.80 / 8.80 (OI 271, vol 8) | $239.84 (+0.4%) | **-$1,080** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 61.15 / 63.60 (OI 2,565, vol 4) | $332.09 (+3.1%) | **+$25** | Tool $400 (53/2/0) vs $340.90, holds | Wed Dec 9 3:35pm |
| NRG $105C Dec18 | 4.80 / 5.10 (OI 493, vol 14) | $96.24 (+1.7%) | **-$230** | Tool $131 (17/4/0) vs $112.10, holds | **Fri Nov 6 3:35pm** |
| PAAS $40C Jan15 | 2.50 / 2.80 (OI 6,357, vol 43) | $38.31 (-1.6%) | **-$140** | RBC $56 (Oct 14) vs $43.90, holds (tool $51, 6/2/0) | **Wed Nov 4 3:35pm** |
| GOOGL $200C Mar19 | 83.30 / 86.55 (OI 394, vol 110) | $279.92 (+0.3%) | **-$265** | Tool $300 (64/7/0, was 61/7/0; stamp Oct 29) vs $285.95, holds | Tue Feb 2 2027 3:35pm |

Paper book at the bid: open **-$3,490** on 8 positions, plus realized BA -$115, LVS +$52, CMG -$123, TMUS -$325, FSLR -$515, MSTR +$140 = **-$4,376** on $27,423 ever deployed (-16.0%; GOOGL's $8,595 added). Today made **$720** on the seven carried from Monday: AVGO +$665 (its first mark over the fill), APP +$310, NRG +$10, BURL +$20; against CAVA -$195, BABA -$55, PAAS -$35. GOOGL's first mark is -$265, the entry spread (bid unchanged at 83.30). GOOGL's counts went 61/7/0 -> 64/7/0 (low still $300). No Rule 4 floor moved on any of the eight. **CAVA is $2.77 over its BE the day before its print** (down from $4.44); APP ran +7.3% into its print but is still $71.95 under its BE. **Tomorrow, Wed Nov 4 3:35pm: paper ramp sells on APP, CAVA, PAAS** (LASTCALL writes CAVA's hold-vs-sell; default sell, no binary flag). NRG Fri Nov 6 3:35pm.

**Marks (WRAP Mon Nov 2, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| APP $290C Dec18 | 8.10 / 12.00 (OI 354, vol 25) | $228.86 (+0.2%) | **-$1,930** | Jefferies $375 vs $317.40, holds (tool $325, 31/8/0) | **Wed Nov 4 3:35pm** |
| BABA $110C Dec18 | 3.55 / 3.65 (OI 9,252, vol 1,449) | $101.51 (+3.5%) | **-$500** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.12, 45/1/0) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 13.25 / 14.35 (OI 478, vol 4) | $61.99 (+5.5%) | **+$570** | JPM $80 (Sep 18) vs $57.55, holds; tool low still $56 (20/9/1, stamp Aug 21), holder unnamed | **Wed Nov 4 3:35pm** |
| BURL $270C Dec18 | 7.60 / 9.10 (OI 270, vol 4) | $238.93 (+0.8%) | **-$1,100** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 54.50 / 56.80 (OI 872, vol 2,004) | $322.41 (-1.1%) | **-$640** | Tool $400 (53/2/0) vs $340.90, holds | Wed Dec 9 3:35pm |
| NRG $105C Dec18 | 4.70 / 5.50 (OI 498, vol 18) | $94.61 (-1.0% vs adjusted $95.585; unadjusted close $96.06) | **-$240** | Tool $131 (17/4/0) vs $112.10, holds | **Fri Nov 6 3:35pm** |
| PAAS $40C Jan15 | 2.85 / 3.20 (OI 6,357, vol 24) | $38.92 (+2.5%) | **-$105** | RBC $56 (Oct 14) vs $43.90, holds (tool $51, 6/2/0) | **Wed Nov 4 3:35pm** |

Paper book at the bid: open **-$3,945** on 7 positions, plus realized BA -$115, LVS +$52, CMG -$123, TMUS -$325, FSLR -$515, MSTR +$140 = **-$4,831** on $18,828 ever deployed (-25.7%). Today made **$384**: CAVA +$300, BURL +$170, BABA +$109, PAAS +$45, NRG +$30; against AVGO -$210 and APP -$60 (APP's closing spread is 39% of mid, so the bid understates it). APP's tool counts moved 32/7/0 -> 31/8/0 (one Buy to Hold, stamp still Sep 11, low still $325); its floor of record is Jefferies $375, so nothing fires. NRG's adjusted previous close ($95.585 vs $96.06) suggests an ex-dividend today; unverified. No Rule 4 floor moved on any of the seven. **CAVA is $4.44 over its BE and $11.99 ITM two days before its print**, so Wednesday's LASTCALL writes the hold-vs-sell (default sell, no binary flag). **Next paper ramp sells: APP, CAVA, PAAS Wed Nov 4 3:35pm; NRG Fri Nov 6 3:35pm.**

**Marks (WRAP Fri Oct 30, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| APP $290C Dec18 | 8.70 / 10.10 (OI 327, vol 89) | $228.49 (-10.4%) | **-$1,870** | Jefferies $375 vs $317.40, holds (tool $325, 32/7/0) | **Wed Nov 4 3:35pm** |
| BABA $110C Dec18 | 2.46 / 2.68 (OI 9,076, vol 400) | $97.98 (-1.6%) | **-$609** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.12, 45/1/0) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 10.25 / 11.15 (OI 478, vol 1) | $58.75 (-0.8%) | **+$270** | JPM $80 (Sep 18) vs $57.55, holds; **tool low $58 -> $56, now under BE**, not the floor of record, 20/9/1 unchanged, holder unnamed | **Wed Nov 4 3:35pm** |
| BURL $270C Dec18 | 5.90 / 8.30 (OI 270, vol 0) | $237.06 (-2.2%) | **-$1,270** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 56.60 / 59.35 (OI 876, vol 9) | $326.18 (-5.5%) | **-$430** | Tool $400 (53/2/0) vs $340.90, holds | Wed Dec 9 3:35pm |
| NRG $105C Dec18 | 4.40 / 4.80 (OI 497, vol 1) | $96.055 (-1.5%) | **-$270** | Tool $131 (17/4/0) vs $112.10, holds | **Fri Nov 6 3:35pm** (was Wed Nov 4) |
| PAAS $40C Jan15 | 2.40 / 2.70 (OI 6,339, vol 138) | $37.975 (-6.8%) | **-$150** | RBC $56 (Oct 14) vs $43.90, holds (tool $51, 6/2/0) | **Wed Nov 4 3:35pm** |

Paper book at the bid: open **-$4,329** on 7 positions, plus realized BA -$115, LVS +$52, CMG -$123, TMUS -$325, FSLR -$515, MSTR +$140 = **-$5,215** on $18,828 ever deployed (-27.7%). Today lost **$2,196**: AVGO -$1,435 (the deep-ITM shape, stock -5.5%, now under its $340.90 BE), APP -$310, BURL -$240 (33.8%-wide spread, no volume), PAAS -$130, BABA -$41, CAVA -$30, NRG -$10. Causes unread, daytime runs don't search. **NRG print moved to Mon Nov 9 AM `verified: true`, so its ramp sell moved to Fri Nov 6 3:35pm.** CAVA's tool low fell to $56, under the $57.55 BE. Its doc's exit trigger is a dated Buy-rated target under BE and calls the tool low stale, the Buy count didn't change, and JPM $80 stands until Nov 17, so nothing fires tonight; EVENING 1 names whose $56 it is. If it's a Buy inside 60 days, the paper position closes at the next run's bid. **Next paper ramp sells: APP, CAVA, PAAS Wed Nov 4 3:35pm.**

**Marks (WRAP Thu Oct 29, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| APP $290C Dec18 | 11.80 / 19.50 (OI 325, vol 7) | $254.91 (-1.9%) | **-$1,560** | Jefferies $375 vs $317.40, holds (tool $325, 32/7/0) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 2.87 / 2.96 (OI 8,953, vol 467) | $99.515 (-1.4%) | **-$568** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.12, 45/1/0) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 10.55 / 11.60 (OI 482, vol 15) | $59.19 (+9.1%) | **+$300** | JPM $80 vs $57.55, holds (tool $58, 20/9/1) | **Mon Nov 2 3:35pm** (next) |
| BURL $270C Dec18 | 8.30 / 9.70 (OI 269, vol 3) | $242.31 (+3.5%) | **-$1,030** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 70.95 / 74.55 (OI 871, vol 30) | $345.05 (-1.9%) | **+$1,005** | Tool $400 (53/2/0) vs $340.90, holds | Wed Dec 9 3:35pm |
| NRG $105C Dec18 | 4.50 / 5.00 (OI 497, vol 0) | $97.53 (+0.6%) | **-$260** | Tool $131 (17/4/0) vs $112.10, holds | Wed Nov 4 3:35pm |
| PAAS $40C Jan15 | 3.70 / 4.00 (OI 6,346, vol 16) | $40.745 (-2.9%) | **-$20** | RBC $56 (Oct 14) vs $43.90, holds (tool $51, 6/2/0) | Wed Nov 4 3:35pm |

Paper book at the bid: open **-$2,133** on 7 positions, plus realized BA -$115, LVS +$52, CMG -$123, TMUS -$325, FSLR -$515, MSTR +$140 = **-$3,019** on $18,828 ever deployed (-16.0%). Today lost **$933**: AVGO -$620, APP -$450 (its 11.80 / 19.50 closing spread is 49% wide; the bid is the honest mark, and it overstates the move), MSTR -$270 (Wednesday's 26.15 bid to its 23.45 LASTCALL close), PAAS -$60, BABA -$43, NRG -$10; CAVA +$320 (stock +9.1%, cause unread, daytime runs don't search) and BURL +$200. AVGO traded $333.67 after hours (-3.3% vs its close), cause unread; its BE is $340.90 and the tool low $400, so nothing fires, EVENING reads it. No Rule 4 floor moved on any of the seven. CAVA's pre-earnings target ($80) and +150% ladder (~$18.90) are both far. **Next paper ramp sell: CAVA Mon Nov 2 3:35pm.**

**Marks (WRAP Wed Oct 28, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| MSTR $120C Nov20 | 26.15 / 28.70 (OI 1,776, vol 5) | $145.22 (+2.7%) | **+$410** | Tool $165 (20/2/0) / Barclays $175 vs $142.05, holds | **Thu Oct 29 3:35pm** (Q3 Thu Oct 29 PM, `verified: true`, `actual: null`) |
| APP $290C Dec18 | 16.30 / 17.40 (OI 322, vol 16) | $260.21 (-1.0%) | **-$1,110** | Jefferies $375 vs $317.40, holds (tool $325, 32/7/0) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 3.30 / 3.50 (OI 8,926, vol 683) | $100.98 (+0.7%) | **-$525** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.04, 45/1/0) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 7.35 / 8.20 (OI 482, vol 2) | $54.275 (+4.7%) | **-$20** | JPM $80 vs $57.55, holds (tool $58, $0.45 over BE; 20/9/1) | Mon Nov 2 3:35pm |
| BURL $270C Dec18 | 6.30 / 8.30 (OI 269, vol 3) | $234.08 (-0.5%) | **-$1,230** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 77.15 / 79.70 (OI 879, vol 9) | $351.97 (+2.8%) | **+$1,625** | Tool $400 (53/2/0) vs $340.90, holds | Wed Dec 9 3:35pm |
| NRG $105C Dec18 | 4.60 / 5.50 (OI 508, vol 17) | $96.985 (+1.8%) | **-$250** | Tool $131 (17/4/0) vs $112.10, holds | Wed Nov 4 3:35pm |
| PAAS $40C Jan15 | 4.30 / 5.00 (OI 6,347, vol 2) | $41.97 (+0.7%) | **+$40** | RBC $56 (Oct 14) vs $43.90, holds (tool $51, 6/2/0) | Wed Nov 4 3:35pm |

Paper book at the bid: open **-$1,060** on 8 positions, plus realized BA -$115, LVS +$52, CMG -$123, TMUS -$325, FSLR -$515 = **-$2,086** on $18,828 ever deployed (-11.1%). Today made **$1,445** (FSLR counted from Tuesday's 10.70 bid to its 11.35 LASTCALL close, +$65): AVGO +$795 (stock +2.8%, its best mark yet, +26.7% on the contract), CAVA +$160 (stock +4.7%), MSTR +$155, APP +$110, BURL +$60, NRG +$60, BABA +$20, PAAS +$20. Every open line was green. No Rule 4 floor moved on any of the eight. **MSTR ramp sell is tomorrow, Thu Oct 29 3:35pm** (print Thu PM): stock $145.22 is $25.22 over the $120 strike, deep ITM, so LASTCALL writes the hold-vs-sell (default sell, no binary flag). CAVA Mon Nov 2 3:35pm is next after that.

**Marks (WRAP Tue Oct 27, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| FSLR $175C Nov20 | 10.70 / 13.60 (OI 382, vol 64) | $175.82 (+4.6%) | **-$580** | Piper $251 (Sep 30) vs $191.50, holds (tool $197 is the Bernstein Sell; 30/9/1) | **Wed Oct 28 3:35pm** |
| APP $290C Dec18 | 15.20 / 18.90 (OI 301, vol 35) | $262.91 (+0.8%) | **-$1,220** | Jefferies $375 vs $317.40, holds (tool $325) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 3.10 / 3.25 (OI 9,331, vol 794) | $100.23 (0.0%) | **-$545** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.04) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 5.75 / 6.35 (OI 480, vol 13) | $51.86 (+0.6%) | **-$180** | JPM $80 vs $57.55, holds (tool $58, $0.45 over BE) | Mon Nov 2 3:35pm |
| BURL $270C Dec18 | 5.70 / 7.50 (OI 268, vol 5) | $235.145 (-2.5%) | **-$1,290** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 69.20 / 71.20 (OI 883, vol 13) | $342.46 (+4.0%) | **+$830** | Tool low **$350 -> $400** (53/2/0, stamp Oct 27), raised, vs $340.90, holds | Wed Dec 9 3:35pm |
| MSTR $120C Nov20 | 24.60 / 24.85 (OI 1,819, vol 46) | $141.36 (+1.1%) | **+$255** | Tool $165 / Barclays $175 vs $142.05, holds | **Thu Oct 29 3:35pm** |
| NRG $105C Dec18 | 4.00 / 4.50 (OI 521, vol 277) | $95.27 (+1.8%) | **-$310** | Tool $131 (17/4/0) vs $112.10, holds | Wed Nov 4 3:35pm |
| PAAS $40C Jan15 | 4.10 / 4.60 (OI 6,341, vol 13) | $41.66 (+3.3%) | **+$20** | RBC $56 (Oct 14) vs $43.90, holds (tool $51, 6/2/0) | Wed Nov 4 3:35pm |

Paper book at the bid: open **-$3,020** on 9 positions, plus realized BA -$115, LVS +$52, CMG -$123, TMUS -$325 = **-$3,531** on $18,828 ever deployed (-18.8%). Today made **$1,280** (TMUS counted from Monday's 1.85 bid to its 1.95 close, +$10): AVGO +$1,110 (stock +4.0%; tool low raised to $400), FSLR +$225 (stock +4.6% the day before its ramp deadline), MSTR +$165, PAAS +$60, NRG +$50, CAVA +$30; against APP -$190 (closing spread 22% of mid), BURL -$160 (stock -2.5%, 27% closing spread), BABA -$20. No Rule 4 floor moved down on any of the nine. **FSLR ramp sell is tomorrow, Wed Oct 28 3:35pm** (print Thu Oct 29 PM); stock $175.82 is $0.82 over the $175 strike, so it is ITM by a hair and LASTCALL writes the hold-vs-sell (default sell, no binary flag). MSTR Thu Oct 29 3:35pm follows.

**Marks (WRAP Mon Oct 26, close, at the bid; quotes 3:59pm ET):**

| Contract | Bid / ask | Stock | Paper P&L at bid | Rule 4 low vs BE | Ramp-sell deadline |
|---|---|---|---|---|---|
| FSLR $175C Nov20 | 8.45 / 8.60 (OI 389, vol 63) | $168.15 (-2.2%) | **-$805** | Piper $251 (Sep 30) vs $191.50, holds (tool $197 is the Bernstein Sell; 30/9/1) | **Wed Oct 28 3:35pm** |
| APP $290C Dec18 | 17.10 / 18.20 (OI 301, vol 18) | $260.70 (+0.2%) | **-$1,030** | Jefferies $375 vs $317.40, holds (tool $325) | Wed Nov 4 3:35pm |
| BABA $110C Dec18 | 3.30 / 3.40 (OI 9,250, vol 210) | $100.27 (+0.6%) | **-$525** | Bernstein $165 (Sep 7) vs $118.55, holds (tool $141.04) | Mon Nov 23 3:35pm |
| CAVA $50C Dec18 | 5.45 / 6.00 (OI 465, vol 21) | $51.50 (-3.7%) | **-$210** | JPM $80 vs $57.55, holds (tool $58, $0.45 over BE) | Mon Nov 2 3:35pm |
| TMUS $160C Nov20 | 1.85 / 2.70 (OI 595, vol 29) | $146.92 (+0.3%) | **-$335** | Tool low $169 (27/4/0, unchanged) vs $165.20, holds | **Tue Oct 27 3:35pm** |
| BURL $270C Dec18 | 7.30 / 8.80 (OI 267, vol 2) | $241.23 (-2.6%) | **-$1,130** | Tool $290 vs $288.60, holds ($1.40 margin; 16/5/0) | Mon Nov 23 3:35pm |
| AVGO $280C Jan15 | 58.10 / 61.40 (OI 883, vol 0) | $329.29 (+2.4%) | **-$280** | Tool $350 vs $340.90, holds (52/3/0) | Wed Dec 9 3:35pm |
| MSTR $120C Nov20 | 22.95 / 24.95 (OI 1,750, vol 564) | $139.84 (-4.2%) | **+$90** | Tool $165 / Barclays $175 vs $142.05, holds | Thu Oct 29 3:35pm |
| NRG $105C Dec18 | 3.50 / 4.00 (OI 519, vol 2) | $93.63 (+1.4%) | **-$360** | Tool $131 (17/4/0) vs $112.10, holds | Wed Nov 4 3:35pm |
| PAAS $40C Jan15 | 3.50 / 3.90 (OI 6,328, vol 45) | $40.315 (+0.4%) | **-$40** | RBC $56 (Oct 14) vs $43.90, holds (tool $51, 6/2/0) | Wed Nov 4 3:35pm |

Paper book at the bid: open **-$4,625** on 10 positions, plus realized BA -$115, LVS +$52, CMG -$123 = **-$4,811** on $18,828 ever deployed (-25.6%; PAAS's $390 added). Today lost **$160** like-for-like (PAAS counted from its Friday entry-night bid): MSTR -$570 (stock -4.2%, the deep-ITM shape again), CAVA -$130, FSLR -$105, BURL -$70, TMUS -$35, against AVGO +$550, APP +$160, NRG +$30, BABA +$10. No Rule 4 floor moved on any of the ten. **TMUS ramp sell is tomorrow, Tue Oct 27 3:35pm** (print Wed Oct 28 PM); LASTCALL closes it at the bid. FSLR Wed Oct 28 3:35pm, MSTR Thu Oct 29 3:35pm follow.

*CMG close (WRAP Oct 21): same rule and same shape as BA on Oct 19. The tool's low target, the floor of record in `research_CMG_paper.md`, went from $35 to $32 under the $33.98 breakeven, and one Buy became a Hold, so it reads as a downgrade with a $32 target. Daytime runs don't search (standing order Oct 21), so the analyst wasn't named; the tool number is what the doc's exit plan keys on. Closed at the $0.25 closing bid. The stock was $31.39 at entry and $28.10 now: Bearxter's -13% and -18% print history never got a chance, the slide did it first.*

Entry notes:
- **BA:** R1 0.18; R2 Oct 27 + 21 = Nov 17 and LY Oct 29 + 21 = Nov 19, both <= Nov 20; 10-Q Nov 9 is 9 trading days before expiry. R6 on six AM prints (+6.06 / -4.37 / -4.37 / -1.56 / +5.53 / +4.76), median 4.56%. Tightest R6 margin of the three (95 cents). Spread 5.3% of mid.
- **CMG:** R1 0.23; stock -4.0% today; R4 margin $1.02 ($35 low vs $33.98 BE). Six PM prints (+1.60 / -13.34 / -18.18 / +1.94 / +3.03 / +12.50), median 7.76%. Spread 4.1% of mid.
- **FSLR (EVENING 1):** R1 ~0.05 (low $168.60). R2 Oct 29 / LY Oct 30 + 21 = Nov 20, passes exactly; 10-Q Nov 9 is 9 trading days before expiry. R3 29/10/1 (the one Sell is Bernstein Underperform $197, which is also the tool's "low target"; it was never a floor). R4 dated via MarketBeat: lowest Buy-side target after the Sep 21-25 leg down is Piper OW $251 (Sep 30); oldest inside 60 days is Evercore Positive $218 (Aug 17). R6 six PM prints (-8.32 / +5.29 / +14.28 / -13.61 / +4.86 / +2.44), median 6.80%. Nearest-OTM $180C / $185C fail R7, so it's one strike in-the-money. Doc: `week-09/research/research_FSLR_paper.md` (EVENING 2). Floor of record $218 (Evercore, ages out Oct 16) then $251 (Piper); Sep 24-25's -10% was a Treasury-yield sector move.
- **APP (EVENING 1):** R1 0.02 ($266.84-$738). R2 Nov 4 verified + 21 = Nov 25 <= Dec 18. R3 32/7/0. R4: the tool's $325 (Sep 11) predates the Sep 28 week's -17%; Jefferies cut to $375 on Oct 8 and kept Buy, which is the post-drop floor. R6 six PM prints (+11.88 / +11.97 / +0.70 / -19.68 / +6.41 / -19.66), median 11.93%. $290C chosen over $280C for the spread (4.9% vs 13%). Doc: `week-09/research/research_APP_paper.md` (EVENING 2). Unread: a "competitor concerns" headline; read it on the next DO run with a search to spare.
- **LVS:** R1 ~0 (at the low); the fund lost $67 on LVS in July (sold late, see binder Tab 5). Six PM prints (+6.49 / +4.31 / +12.39 / -13.96 / -8.62 / +1.72), median 7.55%. Spread 18.6% of mid, the widest of the three.

*LASTCALL (Tue Oct 20, 3:35pm) note: **LVS closed at the $1.87 bid, +$52 (+38.5%).** Hold-vs-sell, written: stock $38.03 vs the $37.50 strike, ITM by $0.53 (1.4%). Of the $1.87 bid, $0.53 is intrinsic and $1.34 is time value and IV (37.2%) that the Wed print crushes. The six-print median move is 7.55%, and two of the six were -8.6% and -14.0%. Hold scenarios, rough: +7.55% (stock ~$40.90) leaves the call ~$3.50; -7.55% (~$35.16) leaves ~$0.35; flat leaves ~$0.80. Average of the up and down cases is ~$1.93 against $1.87 in hand: no edge, all variance, on an ITM margin a one-percent dip erases. No binary flag at entry (paper, no 4/5 meeting for a hold). Default sell. The July LVS lesson (binder Tab 5) was a sell that never happened; this one happened on the minute.*

*LASTCALL (Wed Nov 4, 3:35pm) note: **APP, CAVA, PAAS closed at the 3:36pm bids: -$630, +$620, +$10, net $0.** All three print tonight after the close (`verified: true`, `actual: null` on each, so nothing was already reported). All three ran into the print today (APP +11.1%, CAVA +6.0%, PAAS +8.2%).
- **APP $290C:** OTM by $17.20. Plain ramp sell, nothing to write.
- **CAVA $50C, hold-vs-sell, written:** stock $63.90, ITM by $13.90. The 13.75 bid is *under* intrinsic, and the mid (15.20) carries only $1.30 of time value; the 2.90 spread is the real cost. Delta 0.88, IV 69.5% gets crushed tonight. Holding is a straight bet on direction with almost no option left in the option, the same shape as MSTR on Oct 29. Six-print reactions have run both ways. Sell. Separately, the tool's low target is now $56, under BE.
- **PAAS $40C Jan15, hold-vs-sell, written:** stock $41.42, ITM by $1.42; the 4.00 bid is $1.42 intrinsic + $2.58 time. Rough post-print values on the R6 median (6.32%): up (~$44.04) ~ $5.80, down (~$38.80) ~ $1.90, flat ~ $3.40 after an IV drop of ~7 points (vega 0.07). Average of up and down ~ $3.85 vs $4.00 in hand: no edge, more variance. Sell.
- Realized paper total now: BA -$115, LVS +$52, CMG -$123, TMUS -$325, FSLR -$515, MSTR +$140, APP -$630, CAVA +$620, PAAS +$10 = **-$886**. Open: BABA, BURL, AVGO, NRG, GOOGL ($18,110). Next paper ramp: NRG Fri Nov 6 3:35pm.*

*LASTCALL (Fri Nov 6, 3:35pm) note: **NRG $105C Dec18 closed at the 3:35pm bid, 2.05: -$505.** Q3 prints Mon Nov 9 AM (`verified: true`, `actual: null`), so this was the last trading run before it. NRG bounced +11.7% today ($80.55 -> $89.935), and the contract nearly doubled off Thursday's 1.10 close, but it is still $15.07 OTM and $22.17 under the $112.10 BE against a 13.44% R6 cap at entry. OTM, no binary flag: sell. Paper realized now **-$1,391** (BA -$115, LVS +$52, CMG -$123, TMUS -$325, FSLR -$515, MSTR +$140, APP -$630, CAVA +$620, PAAS +$10, NRG -$505) across 10 closes. Four open: BABA, BURL (both Mon Nov 23 3:35pm), AVGO (Wed Dec 9), GOOGL (Tue Feb 2 2027). Next paper ramp sell: BABA and BURL Mon Nov 23.*

## CLOSED PAPER POSITIONS

| Opened | Closed | Contract | In (ask) | Out (bid) | P&L | Why closed |
|---|---|---|---|---|---|---|
| Dec 5 9:00am | **Dec 8 LASTCALL (3:35pm quote, 20:35:25 UTC)** | SNPS $400C Jan15 | $39.80 | **$34.50** (34.50 / 38.90, OI 359, vol 44, IV 56.0%, delta 0.61) | **-$530** | Ramp sell on its deadline (Q4 Tue Dec 8 PM, `verified: true`, `actual: null`; last trading run before an after-close print). Stock $412.22 (+3.1% vs $399.90), ITM by $12.22 but $27.58 under the $439.80 BE; written hold-vs-sell said sell ($22.28 of the bid is time value going into an IV crush, no binary flag). Rule 4 held throughout (tool 28/1/0 low $475 vs BE $439.80). The stock rose $5.87 from entry ($406.35) and the trade still lost: the 22.3% entry spread plus three days of theta. Bearxter's spread-over-a-short-hold objection, confirmed |
| Oct 12 9:35am | **Nov 18 LASTCALL (3:35pm quote, 20:35:38 UTC)** | BABA $110C Dec18 | $8.55 | **$0.23** (0.23 / 0.26, OI 13,832, vol 2,344, IV 52.4%, delta 0.05) | **-$832** | Ramp sell on its deadline (FQ2 Thu Nov 19 AM, `verified: true`, `actual: null`, re-pulled this run; last trading run before a pre-market print). Stock $84.63 (-2.3% vs $86.65), $25.37 under the $110 strike, OTM, no binary-hold flag, so no hold-vs-sell case. Rule 4 held throughout (Baird $160, then Bernstein $165; tool 45/1/0 low $141.14, stamp Nov 10, vs BE $118.55). The stock went $110.07 at entry -> $111.18 high mark Oct 15 -> $94.34 Nov 12 (-7.1%, China tech risk-off) -> $84.63. Every analyst floor stayed $20+ over BE the whole way down while the stock fell 23%: the book's clearest case of a clean Rule 4 not protecting anything |
| Oct 17 9:00am | **Nov 12 OPEN (9:35am quote, 14:35:47 UTC)** | AVGO $280C Jan15 | $60.90 | **$85.90** (85.90 / 88.95, OI 3,056, vol 0, IV 51.5%, delta 0.91) | **+$2,500** | Pre-earnings profit target (Tab 4 (d)) per the doc's EXIT PLAN: stock **$361.00** (+4.6% at the open vs $345.22), over the $350 target, 19 trading days before the Dec 9 PM print. Written evaluation (below) said close. Rule 4 held throughout (tool low $350 at entry, $400 since Oct 27, 53/2/0 vs BE $340.90). Path: $328.81 entry -> $291.32 Nov 5 low close (-$2,540 at the bid) -> $361. Bearxter's deep-ITM objection stands: this was a delta-0.81-to-0.91 stock bet, so it says little about the cheap OTM shape the real fund buys |
| Oct 13 10:00pm | **Nov 10 WRAP (3:59pm closing quote, 20:59:50 UTC)** | BURL $270C Dec18 | $18.60 | **$11.30** (11.30 / 13.30, OI 305, vol 4, IV 56.1%) | **-$730** | Rule 4 per the doc's exit plan: tool low target $290 -> $270, under the $288.60 BE (16/5/0 -> 16/6/0). Stock $253.94 vs $263.31 at entry. The undated $290 was Bearxter's objection at entry; it broke 10 trading days before the Nov 23 ramp sell |
| Oct 21 8:00pm | **Nov 6 LASTCALL (3:35pm quote, 20:35:19 UTC)** | NRG $105C Dec18 | $7.10 | **$2.05** (2.05 / 2.50, OI 453, vol 22, IV 56.6%) | **-$505** | Ramp sell on its deadline (Q3 Mon Nov 9 AM, `verified: true`, `actual: null`; last trading run before a pre-market print). Stock $89.935 (+11.7% today vs $80.55), $15.07 under the $105 strike, OTM, no binary-hold flag, so no hold-vs-sell case. Rule 4 held throughout (Jefferies $131; tool 17/4/0 low $131, stamp Nov 4, vs BE $112.10). The stock went $99.80 at entry -> $97.53 Oct 30 -> $80.55 Thu Nov 5 close -> $89.94 today; it never got within $12 of breakeven. Bearxter's two-straight-misses objection and Macxter's AI-power correlation objection both showed up |
| Oct 23 6:00pm | **Nov 4 LASTCALL (3:36pm quote, 20:36:10 UTC)** | PAAS $40C Jan15 | $3.90 | **$4.00** (4.00 / 4.40, OI 6,375, vol 41, IV 45.3%) | **+$10** | Ramp sell on its deadline (Q3 Wed Nov 4 PM, `verified: true`, `actual: null`). Stock $41.42 (+8.2% today), ITM by $1.42 but $2.48 under the $43.90 BE; ITM hold allowed, written hold-vs-sell said sell (LASTCALL note below). Rule 4 held throughout (RBC $56; tool 6/2/0 low $51) |
| Oct 12 9:35am | **Nov 4 LASTCALL (3:36pm quote, 20:36:06 UTC)** | CAVA $50C Dec18 | $7.55 | **$13.75** (13.75 / 16.65, OI 478, vol 12, IV 69.5%) | **+$620** | Ramp sell on its deadline (Q3 Wed Nov 4 PM, `verified: true`, `actual: null`). Stock $63.90 (+6.0% today), ITM by $13.90 and $6.35 over the $57.55 BE; ITM hold allowed, written hold-vs-sell said sell (below). Also: tool low target now reads **$56** (20/9/1, stamp Aug 21), under the $57.55 BE; the JPM $80 was the dated floor of record, but the tool low alone would have forced the exit under the real-book reading |
| Oct 9 6:00pm | **Nov 4 LASTCALL (3:36pm quote, 20:36:12 UTC)** | APP $290C Dec18 | $27.40 | **$21.10** (21.10 / 22.90, OI 358, vol 59, IV 75.4%) | **-$630** | Ramp sell on its deadline (Q3 Wed Nov 4 PM, `verified: true`, `actual: null`). Stock $272.80 (+11.1% today), $17.20 under the $290 strike, OTM, no binary-hold flag, so no hold-vs-sell case. Rule 4 held throughout (Jefferies $375; tool 31/8/0 low $325 vs BE $317.40) |
| Oct 19 8:00pm | **Oct 29 LASTCALL (3:35pm quote, 19:35:52 UTC)** | MSTR $120C Nov20 | $22.05 | **$23.45** (23.45 / 24.70, OI 1,774, vol 75, IV 72.1%) | **+$140** | Ramp sell on its deadline (Q3 Thu Oct 29 PM, `verified: true`, `actual: null`). Stock $141.68 (-2.4% vs $145.16), ITM by $21.68 but $0.37 under the $142.05 BE, so the ITM hold was allowed; written hold-vs-sell said sell: of the 23.45 bid, $21.68 is intrinsic and only $1.77 is time value, and IV at 72% gets crushed tonight, so holding is a bet on direction alone, delta 0.85, on a print that is mostly a bitcoin mark-to-market (Bearxter's objection at entry). No binary flag was set, Tab 4 says out by the morning after anyway, and the 'pre-earnings profit target' never fired (stock peaked $153.36 Oct 22, under the $165 floor). Rule 4 held throughout (tool $165 / Barclays $175). Peak bid 34.50 (Oct 22, +56.5%); the +150% line ($55.13) never came close |
| Oct 9 6:00pm | **Oct 28 LASTCALL (3:35pm quote, 19:35:37 UTC)** | FSLR $175C Nov20 | $16.50 | **$11.35** (11.35 / 11.55, OI 388, vol 97) | **-$515** | Ramp sell on its deadline (Q3 Thu Oct 29 PM, `verified: true`, unreported). Stock $174.21 (-0.9%), $0.79 under the $175 strike, OTM, no binary-hold flag, so no hold-vs-sell case to write. Rule 4 held throughout (Piper $251 vs BE $191.50; tool 30/9/1, low $197 is the Bernstein Sell). The stock went $177.82 at entry -> $186.61 peak close Oct 13 -> $168.15 low Oct 26 -> $174.21; it never got within $4.89 of breakeven. 19 days of theta plus a 19.3% entry spread did the rest |
| Oct 12 10:36am | **Oct 27 LASTCALL (3:35pm quote, 19:35:38 UTC)** | TMUS $160C Nov20 | $5.20 | **$1.95** (1.95 / 2.20, OI 597, vol 11) | **-$325** | Ramp sell on its deadline (Q3 Wed Oct 28 PM, verified, unreported). Stock $146.66, $13.34 under the $160 strike, OTM, no binary-hold flag. Rule 4 held throughout (RJ $170 / tool $169 vs BE $165.20); the SpaceX tower-network news (Oct 9, Oct 23) took the stock from $153.17 at entry to $146.66 |
| Oct 9 1:37pm | **Oct 21 WRAP (3:59pm closing quote)** | CMG $32.5C Nov20 | $1.48 | **$0.25** (0.25 / 0.37, OI 6,960) | **-$123** | Rule 4: tool low target $35 -> $32, under the $33.98 BE (Buys 27 -> 26). Stock $28.095 vs $31.385 at entry |
| Oct 9 1:37pm | **Oct 20 LASTCALL (3:35pm quote, 19:35:37 UTC)** | LVS $37.5C Nov20 | $1.35 | **$1.87** (1.87 / 2.08, OI 16,262) | **+$52** | Ramp sell on its deadline (Q3 Wed Oct 21 PM, verified). Stock $38.03, ITM by $0.53 (1.4%), so the ITM hold was allowed; written hold-vs-sell said sell (below) |
| Oct 9 1:37pm | Oct 19 WRAP (3:59pm closing quote) | BA $195C Nov20 | $7.70 | $6.55 | **-$115** | Rule 4 per the doc's exit plan: tool low target $206 -> $195, under the $202.70 BE (stamp unchanged Oct 3) |

## GLOSSARY
- **Paper book:** trades written down as if placed, with no money. Fills are the live ask (buy) and bid (sell) at the time logged.
- **R1-R6:** binder Tab 1 Iron Rules. R1 range percentile, R2 earnings before expiry, R3 analyst consensus, R4 lowest Buy target above breakeven, R5 affordability (dropped here), R6 reachability (breakeven move <= 1.5x median earnings move).
- **BE (breakeven):** strike + premium paid.
- **OI (open interest):** contracts outstanding on that strike; a proxy for whether anyone trades it.
- **Spread % of mid:** (ask - bid) / mid. What you lose just by getting in and out.
- **Ramp sell:** selling before the print into the pre-earnings premium (Tab 4).
- **(f):** earnings date not yet company-verified (`get_earnings_results` verified: false).

*SATURDAY (Sat Oct 31, 9am) notes:* No paper entry. **B $39C Dec18** fails R6 on all six prints (+9.85% vs cap 8.7%; the four-print cap was 10.2%); R1 is really 0.232 and the floor is dated (RBC Outperform $53, Oct 22), so the **$38C** (BE $39.98, +8.1%) is the live question, R7 at 29.5% at the close, ramp would be Fri Nov 6. **TTWO killed:** floor finally dated (BofA Buy $330, Oct 27), but liquid strikes fail R6 against a 7.35% cap and strikes that reach fail R7. **PL gate shut:** no Buy dated after Oct 16. R6 uses every print on the tool from now on. Open paper positions were screened under whatever count was on file then; they are not re-opened for it. Log: `week-09/research/screening_log_oct31_saturday.md`.

*OPEN (Thu Nov 12, 9:35am) note: **AVGO $280C Jan15 closed at the 85.90 bid: +$2,500 (+41.1%).** The doc's EXIT PLAN set a pre-earnings profit target at the stock reaching **$350** (the Buy-side floor at entry). AVGO opened Thursday at **$361.00** (bid 360.13 / ask 360.40, +4.6% vs $345.22), so the written same-run evaluation was due. **Hold case:** the tool's low has since risen to **$400** (53/2/0, stamp Oct 27), so the floor of record is $39 above the stock and the thesis arguably has room; 19 trading days remain to the Dec 9 ramp sell; delta 0.91. **Sell case:** the thesis the entry priced was "recovers to the $350 floor before the print," and it did; at delta 0.91 with ~$5 of extrinsic left (85.90 bid vs $81.00 intrinsic) the remaining position is almost pure stock exposure, the shape Bearxter objected to; the last month swung this line from -$2,615 to +$2,500 on tape moves nobody could explain from the daytime runs; and three of the last four AVGO prints went down 3-13%, so the drift into Dec 9 is not free. Tab 4 (d): "The thesis resolved early." **Decision: close at the bid.** The $400 floor move is noted for the sweep as a question (should a pre-earnings target ratchet up when the floor does?), not acted on. Paper realized now **+$379** across 12 closes (prior -$2,121 + AVGO +$2,500). Open: BABA (ramp Wed Nov 18 3:35pm), GOOGL (Tue Feb 2 2027). BABA opened **$93.74 (-7.7%)**; Rule 4 holds (45/1/0, low $140.92, stamp Nov 10, vs BE $118.55), cause unread. Also fixed the BABA row in the open table to the Nov 19 date (EVENING 3 wrote the date note but left the table on Nov 24).*

*EVENING 1 (Thu Nov 12, 6pm) note: BABA's -7.1% Thursday read as China tech risk-off (weak consumer data, worry about Alibaba's AI and cloud spend); BZ -25%, GDS -11.6%, VNET -11.5% fell the same day. Nothing company-specific found; medium confidence (one search, summary mixed dates). Rule 4 holds (45/1/0, $140.92, stamp Nov 10, vs BE $118.55). Paper ramp sell unchanged: Wed Nov 18 3:35pm.*

*LASTCALL (Wed Nov 18, 3:35pm) note: **BABA $110C Dec18 closed at the 0.23 bid on its ramp deadline: -$832 (-97.3%).** FQ2 re-pulled: Thu Nov 19 AM, `verified: true`, `actual: null`. Stock $84.63, OTM by $25.37, so no hold-vs-sell case. Rule 4 never fired (tool low $141.14 vs BE $118.55). Paper realized now **-$453** across 13 closes (prior +$379, BABA -$832). Open: GOOGL $200C Mar19 only (ramp Tue Feb 2 2027); WRAP marks it. For the sweep: BABA is the second loser (with FSLR) where Rule 4 held the whole time and the stock still fell far from BE, so a high floor is not the same thing as a floor under the price.*
