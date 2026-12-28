# ISLAND FUND -- PASS TRACKER
*Updated every Monday when the week folder resets. Baxter reads this alongside positions.md. Last un-stalened Dec 28, 2026 (VM EVENING 1; see the WEEK LOG row); before that Dec 21, Dec 14, Dec 7. NEAR-MISS SCORECARD added Dec 3; before that Nov 30, Nov 23, Nov 16, Nov 9, Nov 2, Oct 26, Oct 19, Oct 12, Oct 5 -- previous Sep 7. Header corrected Oct 7: it still said Sep 7 after the Oct 5 pass.*

---

## HOW MONITORING WORKS

Every pass gets an initial decision at entry. Every Monday, each active entry gets one of three outcomes:

- **Keep Watching** -- thesis still intact, catalyst not yet resolved, nothing has changed the decision
- **Stop Watching** -- catalyst window closed, thesis invalidated, or stock moved so far that the setup is gone
- **Create New Pitch** -- something changed that removes the original pass reason; Baxter builds a full research document for the new week

Each entry lists the specific conditions for "Create New Pitch" and "Stop Watching" upfront, so Monday is a check against known criteria -- not a re-argument of the whole thesis.

---

## WEEK LOG

| Week | Start date | Folder reset | Pending review | New pitches created | Notes |
|------|------------|--------------|----------------|---------------------|-------|
| 1 | Jun 1, 2026 | -- (founding week) | STZ | -- | NKE + ABT entered. Pass tracker seeded. |
| 2 | Jun 1, 2026 | week-02 created | STZ | -- | CALM screened out. ONDS + UMAC + JFB added to watch. HITI + CCL entered (AH Jun 1). STZ instrument failed (56% spread). MDT + CHPT + PVH check Jun 3. |
| -- | Aug 19, 2026 | un-stalening, not a new week | LYFT, FUBO, TSLA, DASH, ABNB(puts), RCL, TTD | -- | First real update since Jun 30 (~7 weeks). 9 entries mechanically closed on their own written date triggers (see STOPPED WATCHING). SBUX direction-uncertain entry resolved live (confirmed puts zone, $104.90, 83rd pct). 7 entries still need real attention, listed above. |
| -- | Aug 28, 2026 | un-stalening, not a new week | LYFT (reconciliation still unresolved), FCN (3-month clock expires Sep 1) | -- | 9 days since the last pass, still inside a normal cadence gap. Live price checks against each entry's own written trigger: **UMAC closed** (broke its own $23.38 stop-watching line, now $23.56). **TSLA, DASH, ABNB(puts) closed** -- all three sat "STALE, needs a fresh look or a close" for 9 more days with neither happening; their proposed Aug21 contracts expired unverified, closed rather than left open indefinitely. FCN, JFB, ONDS checked live, neither trigger hit on any -- unchanged. No new pitches from this pass; separate research session same week (Aug 24) found MOMO at 3.5/5, held on a live "no other buyers" liquidity block. |
| -- | Sep 7, 2026 | un-stalening, not a new week | -- | -- | 10 days since Aug 28. Michael asked overnight ("do I buy anything, should I go CMX") -- CMX does not resolve to any Robinhood-tradable instrument (search + fundamentals + quote all came back empty/404); no research possible, flagged for Michael directly rather than guessed at. Live checks against each entry's own trigger: **FCN closed** -- the "three months without a pullback" clock (from the Jun 1 pass date) expired Sep 1 with the stock at $151.70, never touching the $144-146 pullback zone; trigger fired exactly as written. **LYFT reconciliation resolved** -- the real LYFT position that traded elsewhere in the fund (separate thesis, separate entry) fully closed back on Aug 6 (ladder +$90, runner +$26, +$116 total on $180 risked); nothing left to reconcile, this stale pass-tracker thread is superseded by a trade that's already in the books. JFB, ONDS checked live (ONDS $7.61/26th pct, JFB quote still unavailable on Robinhood) -- neither trigger hit, unchanged. No new pitches; no fresh screening batch run (not requested, and tonight's ask was a live-data check-in, not a scan). |
| -- | Oct 5, 2026 | un-stalening, not a new week (VM OPEN run, Era 2) | -- | -- | 28 days since Sep 7. Era 2 rule change matters here: hard limits allow **long calls only**, so the puts entries can't trade. Live checks 9:36am ET: **ONDS $7.55** (neither trigger: not $4-5, not above $15) -> Keep Watching. **JFB** quote still unavailable on Robinhood -> unchanged. **SBUX $94.07** -> Stop Watching: below its own $95 puts line AND puts are off. **KMX $53.73** -> Stop Watching: the $50P Oct16 it was built on expires in 11 days and puts are off. No new pitches from the pass. Fresh scanner batch same run: `week-09/research/screening_log_oct05_open.md`. |
| -- | Oct 12, 2026 | Monday un-stalening (VM OPEN run) | -- | -- | 7 days since Oct 5. Live checks 9:37am ET: **ONDS $6.935** (neither trigger: not $4-5, not above $15) -> Keep Watching. Its doc's contract is now the Dec18 $8C (Nov20 fails the corrected Rule 2: Nov 12 AM (f) / LY Nov 13 + 21 = Dec 4): 0.46 / 0.60, OI 37,622; BE at the ask $8.60 vs R6 max $8.384 (stock x 1.2089) -> fails R6, needs the stock ~$7.11+ at that ask. Back on the research queue. **JFB** no Robinhood quote -> unchanged. No new pitches. Batch same run: `week-09/research/screening_log_oct12_open.md`. |
| -- | Oct 16, 2026 | Friday WRAP (VM), not an un-stalening | -- | -- | Kills and votes from the Friday close. **ALGM Nov20 $35C (paper) killed on R6**: at the close 1.55 / 2.05, BE $37.05 vs $31.61 = +17.2%, over the 15% kill line set Wed (cap 10.5%) for the 3rd straight hour; 14/1/0, low $48 (it was never the floor, it was the clock). **TTWO re-vote:** the Argus $192 (from an Oct 7 search) is dropped as unverifiable after three searches failed to find it; the tool low $270 is stamped Aug 7, 70 days old, so it fails the Tab 6 dating test. TTWO stays parked on R4 dating (needs a Buy target dated after Aug 17); R6 +6.04% vs 7.35%. **ONDS Dec18 $8C** (+37.6% vs 20.89%) and **BTBT Jan15 $1C** (+22.9% vs 8.23%) moved to the queue's watch line, not re-tested hourly. ONDS stays on Keep Watching here with its existing triggers. Log: `week-09/research/screening_log_oct16_wrap.md`. |
| -- | Oct 16, 2026 | Friday EVENING 1 (VM), not an un-stalening | -- | -- | Fresh scan, prints Oct 30 - Dec 4, $25+: 242 bottom-quartile names, 107 with real call volume, 60 pass R3. Ten taken to the chain, all killed: KRMN, IMCR, MP, IONQ, IREN, VERA, XENE, NKTR, RKLB on R6 (needed +10.5% to +19.7% vs caps 2.7-10.9%), MDGL on R7 (Dec18 $450C OI 12; passed R6 +10.5% vs 13.25% and R4 low $543). Six floor searches (RIOT, NRG, NXT, INSM, PL, TTWO): nothing dated after the slides, all stay parked. Log: `week-09/research/screening_log_oct16_evening1.md`. |
| -- | Oct 16, 2026 | Friday EVENING 2 (VM), not an un-stalening | -- | -- | 25 names to the chain. EVENING 1's nine: KKR, BWXT, SMG, VST killed R6; GFS R4 ($51.10 BE vs $51 low); FIGR R4/R6/R7; CENX R7. **FLUT Jan15 $75C** parked (paper): passes R1/R3/R6 (+12.0% vs 18.96%), R4 $85 vs $84.60 by $0.40 undated, **R7 OI 235** (639 traded Friday). **APTV Dec18 $45C** parked on an R7 re-check (OI 0 on every Dec strike; passes R6 +8.3% vs 9.12% and R4 $50). Sub-$25 scan (prints Oct 30 - Dec 4): 173 names, 87 pass R3, 16 fresh ones chained: **CIFR Dec18 $10C advanced (paper), floor gate** (+26.2% vs 28.27%, OI 3,319, spread 4.7%; stock -53% since Sep 22, $18 low undated). Killed: CLSK, CDE, BTU, WULF, CRVS, OCUL, LUNR (R6); GDS, RZLT, AQST, EQX, SANA, MNKD (R6 + R7); SNDX (R7); ATEC (R4 tie + R7). Log: `week-09/research/screening_log_oct16_evening2.md`. |
| -- | Oct 16, 2026 | Friday EVENING 3 (VM), not an un-stalening | -- | -- | New window: **December prints** (Dec 5 - 23) on Jan15 contracts. 19 bottom-quartile names with real call volume: RH, LULU, LEN, KBH, NKE, GIS, OXM, CPB, CAG, FCEL die on R3; VZLA no coverage; ORCL, BIRK, CHWY on R4 at the screen (low target at or under the stock); AVAV and NNE on R6 + R7 at the chain. **UEC Jan15 $7C advanced (paper), floor gate** (+8.3% vs 10.67%, OI 1,881, low $10 undated). **AVGO Jan15 $300C advanced (paper), floor-owner gate** (+5.6% vs 12.17%, OI 3,933; R4 $350 vs BE $347.10; the $350 may be DA Davidson's Neutral). CIFR search: the slide includes an ~$800M+ convertible raise (Oct 14), so its floor now has to be dated after Oct 14. Log: `week-09/research/screening_log_oct16_evening3.md`. |
| -- | Oct 17, 2026 | Saturday deep research (VM), not an un-stalening | -- | -- | Fresh full sweep, prints Oct 21 - Dec 23, all caps, bottom quartile, call volume > 300: 398 names, 369 already through the funnel this month, 20 new. 19 killed: AAL, DQ, GT, HL, KD, O, WU, Z (R3); VRT, BN, JD (R4 at the screen); CEG (R6, 1.77% median print); TTMI (R6 + R7); UCTT, ACMR, BX (R7); BW, HE, NN (no coverage). **MSTR Nov20 $120C** advanced (paper, floor-dating gate; R1 0.245 with the line at $137.90). **AVGO $280C Jan15** paper doc written and entered at Friday's $60.90 closing ask (`research_AVGO_paper.md`); the queue's $300C swapped out for R4 room. UEC and CIFR floor gates hold after one search each. Log: `week-09/research/screening_log_oct17_saturday.md`. |
| -- | Oct 19, 2026 | Monday un-stalening (VM OPEN run) | -- | -- | 7 days since Oct 12. Live checks 9:35am ET: **ONDS $6.205** (neither trigger: not $4-5, not above $15) -> Keep Watching; its Dec18 $8C stays on the queue's watch line (revive >= ~$6.90). **JFB -> Stop Watching:** Robinhood now returns `inactive_instruments: ["JFB"]` on a quote request (Oct 5 and Oct 12 were just "no quote"), so there is no tradeable instrument. No new pitches. Same-run batch: APTV killed (R7, Dec18 $45C OI 2), FLUT's R7 now passes (OI 772) but R4 fails at the opening ask ($85.00 BE vs $85 low), MSTR parked on R1 ($139.94 vs $137.90). Log: `week-09/research/screening_log_oct19_open.md`. |
| -- | Oct 21, 2026 | Wednesday EVENING 1 (VM), not an un-stalening | -- | -- | 20 names to a verdict, 14 killed. **NRG Dec18 $100C/$105C advanced (paper doc next)**: R6 passes (+10.1% / +12.3% vs 13.44%), R7 passes (OI 306 / 511), floor dated by a Siebert Williams Shank Buy $184 initiation ~Oct 15. **GLXY killed on R4 dating** (newest Buys BTIG $45 / Rosenblatt $35 are Aug 5). NG and CTRE structural R6, GHM R7, HDB R6 (first passing expiry Apr 2027). Four scans, 470+ rows: the $2-100 bottom quartile with prints Oct 28 - Jan 15 is fished out. ONDS (Keep Watching) $6.26, no trigger. Log: `week-09/research/screening_log_oct21_evening1.md`. |
| -- | Oct 26, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Oct 19. Live checks at Monday's close: **ONDS $6.165** (neither trigger: not $4-5, not above $15) -> Keep Watching; Q3 still Nov 12 AM `verified: false`, 11/0/0, low $13; Dec18 $8C stays on the queue's watch line (revive >= ~$6.90). No other live entries (everything else is Stopped Watching). No new pitches. Same-run diff refill: Brazil's election shock (EWZ -19.8%) pushed 30 never-screened names into the bottom quartile; 0 advanced, XP / ARCO / MELI / AFYA parked as a Brazil cluster waiting on post-crash dated floors. Log: `week-09/research/screening_log_oct26_evening1.md`. |
| -- | Nov 2, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Oct 26. Live checks at Monday's close: **ONDS $5.765** (-8.8% on the day; neither trigger: not $4-5, not above $15) -> Keep Watching; its Dec18 $8C stays on the queue's watch line, further from revival. No other live entries (everything else is Stopped Watching). No new pitches. Same run: 24 names moved, 0 advanced (TCOM R4; IONS, NNE, AGI R7; APLD, VKTX R6; FPS three prints only). Log: `week-09/research/screening_log_nov02_evening1.md`. |
| -- | Nov 9, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Nov 2. Live check at Monday's close: **ONDS $5.97** (+11.9% on the day; neither trigger hit: not $4-5, not above $15) -> Keep Watching. Its Dec18 $8C stays on the queue's watch line. No other live entries. No new pitches. Same run: SWEEP #4 (no changes), 26 names moved, 0 advanced (ROAD R7, IMSR R2). Log: `week-09/research/screening_log_nov09_evening1.md`. |
| -- | Nov 16, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Nov 9. Live check at Monday's close: **ONDS $4.715** (-8.6% on the day). **The $4-5 price condition fired for the first time.** The other conditions: Q3 already reported Nov 12 AM, so the Dec18 doc is spent. Next print is Q4 Mar 22 AM (f), LY Mar 23, so **Apr16** is the contract month. The income anomaly was answered Oct 7. Verdict: Keep Watching, moved into the December parks (Apr16), no new pitch until spring OI and a dated floor exist. No other live entries. Same run: 20 December parks date-staged, all Apr16. Log: `week-09/research/screening_log_nov16_evening1.md`. |
| -- | Nov 17, 2026 | Tuesday EVENING 1 (VM), not an un-stalening | -- | -- | **NIO added to Keep Watching** after its Dec18 doc died on R2 (Q3 Tue Dec 1 AM, company 6-K Nov 17). Dec24 / Dec31 / Jan15 all clear R2, but the floor gate is still shut (low $3.6996, no dated source). Stop Watching after Mon Nov 30 3:35pm. Same run: 24 band A/B December parks moved (18 staged, OFRM and AFYA killed on the R4 proxy, OTF killed with no listed options, SBSW / BSRT / VCRE dates unusable). Log: `week-09/research/screening_log_nov17_evening1.md`. |
| -- | Nov 23, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Nov 16. Broad up day (GOOGL +6.4%). Live checks at Monday's close: **DOCN $78.97 (+18.3%) and APPS $6.37 (+11.0%) -> Stop Watching**, both on their own R1 lines (0.259 and 0.288). **ONDS $4.03 -> Stop Watching on R6**: Apr16 OI is there now, but median print 8.8% vs ~26% time value (ratio 0.33). **COUR $3.63 -> Keep Watching**: $3C May21 0.80 / 1.15, spread 35.9%, ask over the $1.00 lock. **NIO $2.56 -> Keep Watching**: stamp still Nov 18, gate shut, Stop line Mon Nov 30 3:35pm. No new pitches. Same run: 20 queue names moved, all killed (17 R6 structural, BV R4, GAU and VSH R6 at the chain). Log: `week-09/research/screening_log_nov23_evening1.md`. |
| -- | Nov 23, 2026 | Monday EVENING 2 (VM), not an un-stalening | -- | -- | 25 band B returning parks moved, median-first. 13 killed R6 structural (MDU, TSLX, NLY, BANC, KT, SLM, BTU, IRT, HBAN, NRIX, IREN 7.7%, BXMT, FLG). 11 killed at the chain or the R4 screen: CLBT and HAPN pass R6 at mid only (thin books), MBUU, UTI, AORT, AIP, GLXY, MIR on R6, ADNT R4+R6, ATS and DKNG R4 at the screen. **TAL $10C Feb19 added to Keep Watching, real-money doc written**: R1-R6 pass at the ask (0.55 / 0.70, +10.2% vs 14.0% cap, ask under the $0.716 line), spread 24%. Blocks: R7 OI 177 and floor dating. Log: `week-09/research/screening_log_nov23_evening2.md`. |
| -- | Nov 23, 2026 | Monday EVENING 3 (VM), not an un-stalening | -- | -- | TAL floor dating: gate met (tool low $11.50 refreshed Nov 1, post-print; MS $12 Overweight event-dated after the Oct 29 miss; addendum A in the doc). R7 OI still 177. Re-sweep of prints Feb 13 - Mar 31 (bands A + B): 403 rows, 16 never worked: 8 killed R3/R4 at the screen (HPP, AGRO, NVAX, AIIR, CIG.C, GDOT, AAUC, PGEN), 7 killed R6 structural (GENI, CCEC, PBR.A, KYIV, CMCL, MGTX, KOPN 7.6%), NESR killed at the chain (R6 + R7 spread). OWL, LADR killed R6 structural; LBRT, CX skipped on stale stamps. Log: `week-09/research/screening_log_nov23_evening3.md`. |
| -- | Nov 24, 2026 | Tuesday EVENING 1 (VM), not an un-stalening | -- | -- | **TAL moved to Stopped Watching (R1)**: Tuesday close ~$9.939 (last regular trade 3:59:57pm; every print in the final 5 minutes $9.93-9.95) = 0.253 on the $8.95-$12.86 closing range, over the $9.93 line. Its own Stop trigger fired. Low-IV hunt: new preview scan (bands A+B, $3-15, prints Jan 15 - Mar 31, R1 < 0.25) = 305 rows, 48 under 50% IV; 36 rated: 16 no coverage, 8 R3 (CCAP, CGBD, NMFC, HUN, ARR, MSDL, FSK, CCU), TME R4 proxy, CX stale stamp (2020); 10 passed, 3 already dead R6 (RITM, DX, ECVT), ELE parked (2 prints), 6 killed R6 structural (MNSO 5.5%, JBS 4.2%, SLRC 3.3%, AVBP 3.1%, STWD 1.7%, UMH 1.2%). Log: `week-09/research/screening_log_nov24_evening1.md`. |
| -- | Nov 30, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Nov 23. **NIO -> Stop Watching** (its Mon Nov 30 3:35pm line passed; gate never opened). **COUR $3.71 -> Keep Watching** ($3C May21 0.80 / 1.35, spread 51%, ask over the lock). No new pitches. Same run: eight Jan 15 - Mar 31 scans re-run on Monday's close, 8 never-worked names, all killed (R3 PLPC, ITRN, WERN, GDRX; R6 structural VOXR, SAIA, UGI, AX). **CHRW** crossed its R1 line ($143.675, 0.244) and died at the chain: no Mar19, every Apr16 BE over the $145 low (R4), OI 0-35 (R7). Log: `week-09/research/screening_log_nov30_evening1.md`. |
| -- | Dec 3, 2026 | Thursday EVENING 1 (VM), not an un-stalening | -- | -- | First **NEAR-MISS SCORECARD** (below), answering Michael's Dec 3 question: TAL -$35 and NIO -$37 (real-money blocks saved $72); AVAV +$300 and CHWY ~flat (paper, floor-dating gate). Prints still ahead for AVAV/CHWY. Same run: 23 never-worked crossers rated (bank selloff), 5 banks killed R6 structural, EDU killed R6 + R7 (Apr16 only, OI 0-20). MAMA dropped R7, CRM killed R4 proxy (post-print low $174 under the stock). Log: `week-09/research/screening_log_dec03_evening1.md`. |
| -- | Dec 7, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Nov 30. Keep Watching was empty (COUR stopped Dec 5 on R3). **TAL re-opened** while re-marking its scorecard row: close $9.40 (R1 0.115), $10C Feb19 0.45 / 0.60, **OI 493** (the November block), ask under the $0.716 line, R6 +12.8% vs 14.0%, R4 low $11.50 vs BE $10.60. **One gate: R7 spread 28.6% at the close.** Addendum D in `research_TAL_feb19.md`; OPEN Tue re-checks live. Same run: 28 never-worked crossers, all killed (12 no coverage, 10 R3, CFG / EFSC / HFWA R6 structural, MXL R4 + R6 + R7, INDB R2 + R6 + R7, BLTE R6 + R7). HL / BAC gates shut. Log: `week-09/research/screening_log_dec07_evening1.md`. |
| -- | Dec 14, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Dec 7. Keep Watching is empty: TAL, the one live entry, was bought Dec 8 and lives in positions.md now. Nothing on the active list has a live trigger to check. Near-miss scorecard unchanged (NIO goes FINAL at its Dec 18 expiry). No new pitches. Same run: bank-selloff crossers, 16 names moved, 0 advanced. 11 R3 (9 no coverage, ASB, BBT); BPOP, ONB R6 structural; CUBI, FFBC R6 + R7 at the chain; **PICS May21 $5C** passes R4 ($8 low) and R6 (+25.8% vs 31.2%) but fails R5 (1.25 ask) and R7 (OI 63), so it goes to the weekly R7 re-quote line. 82 worked names re-rated free, no verdict changed. Log: `week-09/research/screening_log_dec14_evening1.md`. |
| -- | Dec 21, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Dec 14. Keep Watching still empty (TAL is held, see positions.md). **NIO $3C Dec18 scorecard row FINAL:** stock closed $2.67 on expiry day, contract expired worthless; the real-money block saved the full $39. No new pitches. Same run: Monday crossers (196 across A-C2, crypto miners, semi equipment and retail leading), 1 never-worked name: **STTK** 11/0/0 low $14, Jun17 the first expiry passing R2, no real book (asks $4.20-4.90, OI 0-200), killed R7 + R5 + R6. **VKTX** (-27.7% on the day) re-worked: R6 structural (median print move 0.96%, cap 1.44%). 23 big decliners re-rated free, no verdict changed. Log: `week-09/research/screening_log_dec21_evening1.md`. |
| -- | Dec 28, 2026 | Monday un-stalening (VM EVENING 1) | -- | -- | 7 days since Dec 21. Keep Watching still empty (TAL is held, see positions.md). Near-miss scorecard: all rows FINAL, nothing to re-mark. No new pitches. Same run: Monday crossers (280 across A-C2, China ADRs, crypto-linked and space leading), 2 never-worked: **FDMT** 11/1/0 low $18, Apr16 passes R2 but median print move 3.14% (cap 4.71%) and no real book (asks $4.90, OI 0-3), killed R6 + R5 + R7; **PDX** (closed-end fund) killed R3. 23 decliners re-rated free, no verdict changed. R7 line re-quoted with full IDs: 0 of 10 pass both R5 and R7. Log: `week-09/research/screening_log_dec28_evening1.md`. |

---

## NEAR-MISS SCORECARD

*Started Dec 3, 2026 (Michael: "Are you tracking any of the plays that we almost made but skipped? That seems like good data to confirm our system is working, or to indicate we need change."). One row per contract we liked and didn't buy because a rule blocked it. "Would have paid" = the ask the day it was blocked. Value = the bid when the row is updated. Each row gets re-marked after its print (or at its ramp-sell date) and then frozen as FINAL. If one rule keeps blocking winners, that becomes a RULE CHANGE REQUEST with these numbers.*

| Contract | Size | Blocked by | Would have paid | Latest bid (date) | P&L at bid | Status |
|---|---|---|---|---|---|---|
| TAL $10C Feb19 | real | R7 OI, then R1 (Nov 24) | 0.70 (Nov 23) | 0.60 (Dec 8 close) | -$10 (-14%) | **BOUGHT Dec 8 @ $0.70** (real money, see positions.md); row closed |
| NIO $3C Dec18 | real | R6 at the ask + floor dating, then R2 (Nov 17) | 0.39 | 0.00 (expired Dec 18, stock $2.67) | -$39 (-100%) | **FINAL** (expired worthless) |
| AVAV $100C Jan15 | paper | floor dating (dropped Dec 2) | 12.90 (Nov 30) | 10.50 (Dec 8 close, stock $104.67) | -$240 (-19%) | **FINAL** at the ramp sell. Printed Dec 8 PM (beat), AH ~$120.90: holding through would have been ~+$800 |
| CHWY $17.5C Jan15 | paper | floor dating (dropped Dec 2) | 2.88 (Dec 1) | 3.45 (Dec 8 close, stock $20.575) | +$57 (+20%) | **FINAL** at the ramp sell (prints Dec 9) |

**Running tally (Dec 21, all rows FINAL):** real-money blocks: NIO +$39 saved (expired worthless Dec 18); TAL was eventually bought (Dec 8). Floor-dating gate at the ramp sell: AVAV +$240 saved, CHWY -$57 forgone, **net +$183**. Note for the sweep: AVAV's print-through would have paid ~+$800 (same night as paper SNPS, see `week-09/research/screening_log_dec08_evening1.md` section 5); that is a ramp-rule data point, not a gate one.

---

## PENDING REVIEW

Entries where the pass condition has already changed. These need a pitch document or an explicit decision before the catalyst date.

**Un-stalening, Aug 19, 2026:** this file's own header says "Updated every Monday" -- it hadn't been touched since Jun 30, roughly 7 weeks. Ran a full pass tonight rather than defer it again. Mechanical closures below are pure date-arithmetic against each entry's own written Stop-Watching trigger -- no live data needed, no judgment call, just "did the date pass." Entries needing a real live check (price, news, or reconciliation against a trade that already happened elsewhere) are listed separately at the bottom of ACTIVE WATCH LIST and were NOT force-closed tonight.

---

### STZ (Constellation Brands) -- MOVED TO STOPPED WATCHING, see bottom of file (Aug 19 un-stalening)
**Status:** STOP WATCHING -- Jun 30 earnings fired. Window closed.
**Pass date:** Jun 1, 2026 | **Original pass reason:** Fund at $200; cheapest Iron Rule option was $145 (72.5% of fund)
**Stock price at pass:** $143.72 | **Current price:** ~$137 (Jun 1) | **Earnings date:** Jun 30, 2026
**Thesis:** Modelo Especial = #1 US beer. World Cup starts Jun 11. Jun 30 is the first earnings call with 19 days of live tournament data. BofA (most bearish) at $152 = +11% above current.

**What happened Jun 1:** Fund grew to $500. Evaluated the chain. Best affordable option ($160C Jul10 at $1.25) had a **$0.70 bid-ask spread (56%)** -- instrument is too illiquid to enter cleanly. The $155C at $1.80 = $180 (the right strike) was $44 over the remaining $136 reserve after HITI filled. CCL was entered instead.

**Create New Pitch if:** Fund grows (post-NKE/ABT resolution) to where $155C Jul10 at $1.80 is affordable with a tighter spread AND earnings setup is still live. The Jul 10 weekly was illiquid -- check the Jul 17 $155C chain at that point.
**Stop Watching if:** Jun 30 earnings pass without entry. Revisit for Q2 FY2027 setup in fall.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $143.72 | -- | Fund $200. Options too expensive. | Pending review |
| Jun 1 (update) | $137.00 | -4.7% | Fund $500. $160C spread 56% -- instrument broken. $155C over budget. CCL entered instead. | Keep Watching |

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $143.72 | -- | Fund too small at $200. Revisit at $500. | Flag: pending review |

---

## ACTIVE WATCH LIST

Passes where the original decision still stands but the catalyst window is open. Reviewed every Monday.

---

### SNAP -- STOPPED WATCHING (Aug 19 un-stalening): Jul 17 expiry passed weeks ago per this entry's own trigger.
**Status:** Keep Watching
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** Conviction 3/5 -- below Island Fund threshold. Not the beaten-down setup we prefer (stock mid-range). No insider buying.
**Conviction at pass:** 3/5 | **Stock price at pass:** $5.91
**Catalyst date:** Jul 16, 2026 (Q2 earnings, same day as ABT) | **Option expiry:** Jul 17, 2026
**Option we'd have taken:** $7C Jul17 @ $0.21 = $21 at risk
**Note:** Patrick's dad entered 3x $7C Jul17 @ $0.21 personally. Exit: sell 1 at 2x, sell 1 at consensus ($7.63), let 1 ride to expiry.

**Create New Pitch if:** Stock falls to $4.50 or below and a new entry catalyst emerges. Not worth re-entering near current price.
**Stop Watching if:** Jul 17 expiry passes. Catalyst window closed.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $5.91 | -- | Below 4/5 threshold. Dad entered personally. World Cup engagement thesis real but not our setup. | Keep Watching |

---

### CMCSA (Comcast) -- STOPPED WATCHING (Aug 19 un-stalening): Q2 earnings (late Jul) passed per this entry's own trigger.
**Status:** Keep Watching
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** 3.5/5 -- Q1 beat-then-fell 13%. Hold consensus (26 analysts). Cord-cutting narrative dominates regardless of World Cup revenue.
**Conviction at pass:** 3.5/5 | **Stock price at pass:** $24.88
**Catalyst date:** Late Jul 2026 (Q2 earnings -- confirm exact date when announced)
**Option we'd have taken:** $27C Aug21 @ $0.86 = $86 at risk

**Thesis:** Telemundo has exclusive Spanish-language broadcast of all 104 World Cup matches. 90% of advertising inventory already sold out under contract before the first game. That revenue is locked. Q2 earnings reports the actual number.

**Create New Pitch if:** Stock dips to $23 or below (better pricing, lower break-even) OR exact Q2 earnings date confirmed with a viable option window. Conviction could reach 4/5 if World Cup ad revenue line is clearly visible in the Q2 setup.
**Stop Watching if:** Stock rallies above $28 before earnings (pricing out the option) OR Q2 earnings pass and the beat-then-fall pattern repeats a second time.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $24.88 | -- | 90% ad inventory sold. Real World Cup catalyst. Beat-then-fall risk real. | Keep Watching |

---

### LYFT -- STOPPED WATCHING, RECONCILED (Sep 7 un-stalening): the real LYFT position traded elsewhere in the fund (separate thesis, separate entry, not this Jun 1 pass) closed completely back on Aug 6 -- ladder +$90, runner +$26, +$116 total on $180 risked. Nothing left to reconcile; this thread is superseded by a trade already closed and booked. See positions.md's closed-positions history for the real numbers.
**Status:** Keep Watching
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** 3/5 -- no insider buying, Q1 EPS missed by 42% with no clear explanation. "Maybe Q1 was one-time" is not a clean enough catalyst.
**Conviction at pass:** 3/5 | **Stock price at pass:** $14.19
**Catalyst date:** Aug 12, 2026 (Q2 earnings) | **Option expiry:** Aug 21, 2026
**Option we'd have taken:** $17C Aug21 @ $0.86 = $86 at risk

**What would change the decision:** A clear explanation of the Q1 EPS miss. If it was stock-based compensation or a one-time item, the underlying business (EBITDA +25%, bookings +19%) is stronger than the headline. If Q2 shows clean EPS alongside the operating metrics, this moves toward 3.5/5.

**Create New Pitch if:** Q1 EPS miss gets publicly explained (SEC filing, analyst note) as a defined one-time item AND stock stays near lows. OR Q2 earnings beat is clean (EPS + bookings).
**Stop Watching if:** Q2 EPS misses again -- the miss is structural, not timing. Or stock falls below $12 (thesis broken). Aug 21 expiry passes.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $14.19 | -- | EBITDA +25%, bookings +19%, but EPS miss unexplained. No insider buying. Below threshold. | Keep Watching |

---

### PYPL (PayPal) -- STOPPED WATCHING (Aug 19 un-stalening): Jul 28 earnings passed per this entry's own trigger.
**Status:** Keep Watching
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** Pure timing structure failure. Options jump from Jul 17 to Sep 18 with nothing in between. Jul 17 expires 11 days before Jul 28 earnings. Sep 18 has a break-even above analyst consensus.
**Conviction at pass:** Would be ~3/5 if instrument existed | **Stock price at pass:** $44.90
**Catalyst date:** Jul 28, 2026 (Q2 earnings)
**Option we'd have taken:** $50C Jul17 @ $0.62 -- but expires before the catalyst

**The specific problem:** If a July 31 expiry existed, the $50C would be a compelling 3/5 trade with break-even below analyst consensus of $52.53. That expiry doesn't exist. The Sep 18 options have a break-even above consensus.

**Create New Pitch if:** A July 31 (or Aug 1) expiry opens in the chain. Check the chain each Monday -- options sometimes appear closer to the catalyst date.
**Stop Watching if:** Jul 28 earnings pass without a new viable option window opening. Or stock rallies above $52 before earnings (thesis already played out).

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $44.90 | -- | Timing structure broken. No expiry captures Jul 28 catalyst. Check chain for new options weekly. | Keep Watching |

---

### VRNS (Varonis Systems) -- STOPPED WATCHING (Aug 19 un-stalening): Jul 28 earnings passed per this entry's own trigger.
**Status:** Keep Watching
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** Insider buying signal is real (CEO, CFO, CTO each bought in Feb at ~$22). Thesis is real. Options too expensive for Iron Rule: cheapest Sep18 option is $150 at risk (75% of $200 fund). At $500 fund, that's 30% -- compliant.
**Conviction at pass:** ~4/5 if options were priced correctly | **Stock price at pass:** $34.75
**Catalyst date:** Jul 28, 2026 (Q2 earnings) | **Insider buy price:** ~$22.00 (insiders up ~58%)
**Option we'd have taken:** $50C Sep18 @ $1.50 = $150 at risk

**Fund size note:** At $500, the $50C Sep18 at $1.50 = $150 = 30% of fund. Iron Rule compliant. This is worth a closer look.

**Create New Pitch if:** Implied volatility drops and option price falls to $1.20 or below ($120 at risk, 24% of fund, more comfortable) OR a cheaper strike in range opens. Check chain weekly.
**Stop Watching if:** Stock runs to $44+ (approaching analyst consensus of $46.71, thesis partially played out already). Or Jul 28 earnings pass.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $34.75 | -- | Strong insider cluster buy. Options too expensive at $200 fund. At $500, borderline compliant. Watch IV. | Keep Watching |

---

### FCN (FTI Consulting) -- STOPPED WATCHING (Sep 7 un-stalening): its own "three months without a pullback" clock expired Sep 1; live price $151.70 (27th pct, MID-OUT) never touched the $144-146 pullback zone. Trigger fired as written.
**Status:** Keep Watching
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** Three C-suite executives bought 14,400 shares combined at $144.21 on the same day (May 13). Strong signal. But: high-priced stock ($153), only 2 analysts cover it, no viable option in range -- cheapest is $165 at risk.
**Conviction at pass:** Strong signal, no instrument | **Stock price at pass:** $153.18
**Insider buy price:** $144.21 | **Analyst consensus:** $174.50

**The specific trigger:** If the stock pulls back to the $144-145 range, the insider buy price becomes a floor again and the thesis resets. At that level, check whether options have improved.
**Note:** No earnings date pinned. Low options liquidity may be permanent on this name.

**Create New Pitch if:** Stock pulls back to $144-146 range AND a viable option (under $100 at risk with break-even below $174.50 consensus) appears in the chain.
**Stop Watching if:** Stock runs above $170 (approaching consensus, signal largely played out). Or three months pass without a pullback and the insider buy becomes stale.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $153.18 | -- | Cluster buy at $144.21. Up 6% since insiders bought. No viable instrument. Watch for pullback. | Keep Watching |

---

### SBUX (Starbucks) -- STOPPED WATCHING (Aug 19 un-stalening): Aug 4 earnings passed per this entry's own trigger. See also the separate "direction uncertain" puts-side entry below, which is a live open question, not resolved by this closure.
**Status:** Keep Watching (validation only)
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** Thesis-level pass, not situational. The turnaround is real but already priced in. Stock at $99 is +27% from its $78 low. We don't buy the after. No viable option with a break-even below consensus.
**Conviction at pass:** Would not score -- setup doesn't meet the criteria | **Stock price at pass:** $99.16
**Catalyst date:** Aug 4, 2026 (Q3 FY2026 earnings)

**Why we're still watching:** This is a validation track, not an entry watch. We want to know if the pass decision was right. If the turnaround stalls and the stock falls back toward $78-85, we'll have missed nothing. If it runs to $120+, we'll know we undervalued the Niccol momentum.

**Create New Pitch if:** Stock pulls back to $82-85 range (turnaround uncertain again, setup returns to "beaten down") AND Q3 data still shows positive comps.
**Stop Watching if:** Aug 4 earnings pass -- the catalyst window closes regardless of outcome. Note the result and archive.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $99.16 | -- | Turnaround already priced in at $99. Not our setup. Tracking to validate the pass. | Keep Watching |

---

### FUBO (FuboTV) -- STOPPED WATCHING, confirmed live (Aug 19 un-stalening): Q3 2026 earnings already reported (Aug 5). Real outcome: North American subs +2% YoY to 5.75M, but ~25K of the ~20K net sequential add came specifically from the World Cup window -- implying the underlying base actually *shrank* outside the tournament. The "confirmed subscriber spike" condition that would have justified a new pitch never materialized cleanly. Good closure, not a missed opportunity.
**Status:** Keep Watching
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** Right position in range (near lows), real World Cup connection (carries FOX/FS1 for all 104 matches). Structural problem: World Cup is entirely in Q3, earnings not until Aug/Sep. Pre-earnings options require 30-40% move with no catalyst anchor.
**Conviction at pass:** Real thesis, no structure | **Stock price at pass:** $10.16
**Catalyst date:** Q3 FY2026 earnings, estimated Aug-Sep 2026

**What we're watching for:** Any mid-quarter subscriber data release. Any media coverage reporting Fubo subscription spikes during World Cup. If subscriber numbers become public before earnings, the trade structure changes.

**Create New Pitch if:** Public subscriber data shows a World Cup spike AND a viable option window exists (an August option opening in the chain). Check chain weekly during World Cup (Jun 11 through Jul 19).
**Stop Watching if:** World Cup ends (Jul 19) with no subscriber data and no chain improvement. Or Q3 earnings pass.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $10.16 | -- | FOX/FS1 exclusive host. Near lows. No earnings in option window. Watch for subscriber data during tournament. | Keep Watching |

---

### ABNB (Airbnb) -- STOPPED WATCHING (Aug 19 un-stalening): Aug 4 earnings passed per this entry's own trigger.
**Status:** Keep Watching (validation only)
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** Stock near 52-week highs (87% of range). No August expiry in chain. Counter-narrative forming on World Cup bookings disappointing hosts before the tournament even started.
**Conviction at pass:** Would not score -- stock not in the right position | **Stock price at pass:** $133.00
**Catalyst date:** Aug 4, 2026 (Q2 earnings)

**Why we're watching:** The counter-narrative on host bookings is interesting. If it materializes and the stock sells off, the setup could invert -- beaten-down on a specific bad-news event, with the next catalyst being Q2. Also watching to confirm our "don't buy near highs" discipline was right.

**Create New Pitch if:** Stock falls to $110-115 range (back near lows) AND August options open in the chain AND the host-booking disappointment story is confirmed but not yet fully priced in.
**Stop Watching if:** Aug 4 earnings pass. Or stock makes new highs above $150 (thesis fully played out, we were right to skip it).

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $133.00 | -- | Near highs. No Aug chain. Counter-narrative forming. Not our setup. Tracking for validation. | Keep Watching |

---

### PENN (Penn Entertainment) -- STOPPED WATCHING (Aug 19 un-stalening): Aug 6 earnings passed per this entry's own trigger.
**Status:** Keep Watching
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** Stock near 52-week highs (89% of range) after Q1 surge. Analyst consensus only 6.5% above current price. No option with a break-even below consensus exists within Iron Rule.
**Conviction at pass:** Would not score -- stock not in the right position | **Stock price at pass:** $18.86
**Catalyst date:** Aug 6, 2026 (Q2 earnings)

*Bearxter said it at the time: "Come back at fourteen."*

**Create New Pitch if:** Stock pulls back to $14-15 range. At $14, the thesis (World Cup sports betting volume, growing interactive segment, iCasino) is unchanged but the setup is right. Check chain at that level.
**Stop Watching if:** Aug 6 earnings pass without a pullback opportunity. Or stock breaks above $21 (new highs, fully priced in, skip it).

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $18.86 | -- | Near highs after Q1 surge. Right business, wrong price. Come back at $14. | Keep Watching |

---

### JFB (JFB Construction Holdings / XTEND)
**Status:** STOPPED WATCHING (Oct 19 un-stalening): Robinhood returns the instrument as inactive; nothing to trade. (Was: Keep Watching -- Macxter active.)
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** No analysts, no price target, no options chain confirmed, construction company identity doesn't match drone business being promoted. "Phase II Qualifier" is a competition, not a contract.
**Conviction at pass:** Would not score -- no instrument | **Stock price at pass:** $5.88
**Catalyst:** XTEND winning Phase II of DoD $1B Drone Dominance Program AND an actual procurement contract announced
**Option we'd have taken:** TBD -- check chain when contract awarded

**What XTEND actually is:** AI robotics drone subsidiary of JFB. Selected May 28 for Phase II Qualifier of the DoD Drone Dominance Program targeting procurement of 200,000+ drones. Also has a £1.93M UK defense order and is building a sovereign manufacturing hub for NATO-aligned autonomous systems. The parent company (JFB Construction Holdings) is a construction roll-up that appears to have acquired or merged with this drone startup -- corporate name mismatch is a yellow flag but the underlying XTEND technology is getting real government attention.

**52-week range:** $2.30 -- $17.55. Stock at $5.88 = 23% of range. Near lows.

**Create New Pitch if:** XTEND formally awarded a DoD contract (not just qualified for a competition) AND options chain exists with usable premiums AND market cap stays under $300M (so there's meaningful upside).
**Stop Watching if:** Phase II results announced and XTEND is not selected. Or stock runs above $15 (near highs -- thesis already priced in).

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $5.88 | -- | XTEND in Phase II of DoD $1B drone program. No analysts, no instrument yet. Watch for contract award. | Keep Watching |

---

### UMAC (Unusual Machines, Inc.) -- STOPPED WATCHING (Aug 28 un-stalening): live price $23.56 breaks the entry's own $23.38 stop-watching trigger (new highs, thesis fully priced in). Re-evaluate from scratch if it ever resets.
**Status:** Keep Watching -- Macxter active
**Last checked:** Jun 1, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** Beta 14.26 makes options unusable at current volatility. "In talks" is not "deal announced." Stock already surged 50% on the news and is mid-range at 54% of 52-week range. No earnings catalyst window.
**Conviction at pass:** Would not score -- instrument is the problem, not the thesis | **Stock price at pass:** $14.84
**Catalyst:** Formal government funding announcement (Office of Strategic Capital equity stake)
**Option we'd have taken:** TBD -- need beta to calm down post-announcement before any chain is usable

**Macxter brief:** WSJ exclusive May 28 -- Trump administration in active talks to fund US drone companies. UMAC specifically named. Pentagon's Office of Strategic Capital is the vehicle (Treasury/DOD program for national security supply chain equity stakes). **Donald Trump Jr. is a shareholder and adviser** -- direct line to the administration, not a random beneficiary. Army contract for 3,500 drone motors already exists. Revenue doubled YoY to $17M. Six analysts at Strong Buy, $25.33 target (+51%). Stock surged 50% on the news (to $23.38), now at $14.84.

**The risk:** "In talks" fails or stalls. Stock revisits $5. No floor beyond the political connection.

**Create New Pitch if:** Formal equity funding deal announced AND beta drops below 5 post-announcement (implying volatility has settled) AND a viable options chain with usable premiums exists. All three required.
**Stop Watching if:** Deal is officially dead (administration statement or company disclosure). Or stock breaks above $23.38 (new highs -- re-evaluate the setup from scratch).

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $14.84 | -- | WSJ confirms Trump admin funding talks. Trump Jr. adviser/shareholder. Beta 14.26 kills the options instrument. Watch for formal deal announcement. | Keep Watching |

---

### ONDS (Ondas Inc.) -- STOPPED WATCHING (Nov 23 un-stalening): R6 structural on the Apr16 contract. Median print 8.8% (cap 13.2%); Apr16 near-money time value is ~26% of the stock (IV 92-107%), ratio 0.33 at mid. Re-screen from scratch if spring IV collapses.
**Status:** Stopped Watching
**Last checked:** Nov 23, 2026 | **Pass date:** Jun 1, 2026
**Pass reason:** No catalyst window (earnings just passed May 14), beta 2.56 makes options expensive, stock mid-range at 58% of 52-week range, financial statements have a non-cash anomaly that needs to resolve.
**Conviction at pass:** Would not score -- setup not there yet | **Stock price at pass:** $9.25
**Catalyst date:** Q3 FY2026 earnings, estimated August-September 2026
**Option we'd have taken:** TBD -- need to see the chain when setup forms

**The business:** Counter-UAS systems (autonomous drone interceptors, Sentrycs cyber/RF detection), autonomous railway systems. Revenue $7M (2024) → $50M (2025) → $96M TTM. Real 10x growth in 18 months in a sector with genuine federal defense money behind it. Eight analysts at Strong Buy, $20.13 price target (+115%).

**The financial flag:** TTM net income of $238M on $96M revenue = 247% margin. Annual 2025 showed a -$137M loss. The $375M swing is almost certainly a non-cash warrant fair-value adjustment or acquisition accounting gain. Do not trust the PE of 18.43. The real business is probably still burning cash on operations. Confirm this in the Q3 filing before building any model.

**Create New Pitch if:** Stock pulls back to $4-5 range AND Q3 earnings setup forms (option chain available with expiry 2-3 weeks post-earnings) AND the financial statements show the non-cash anomaly explained or cleaned up. All three conditions required.
**Stop Watching if:** Stock breaks above $15 (new 52-week highs -- setup gone). Or financial statements reveal something structurally dishonest rather than a standard accounting adjustment.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Jun 1 (seed) | $9.25 | -- | Real defense drone business, explosive revenue growth, but no catalyst window, expensive options, anomalous income statement. Revisit August. | Keep Watching |
| Oct 7 (VM OPEN) | $7.14 | -22.8% | Neither trigger (not $4-5, not above $15). Came back on its own in the Oct 7 scanner slice under current rules: R1 0.21, 11/0/0, low $13, Nov 12 AM unverified, $8C Nov20 0.44/0.48 passes R5/R6 at the ask. Now in research_queue; doc must explain the income-statement anomaly. `week-09/research/screening_log_oct07_open.md` | Keep Watching (in queue) |
| Oct 7 (VM 12:35) | $7.045 | -23.8% | Doc written: `week-09/research/research_ONDS.md`, DOC COMPLETE, blocked only on a company-confirmed Q3 date (Nov 12 AM unverified). The Jun 1 income-statement flag is answered: Q1 2026 +$362.8M net income was a $389.5M non-cash warrant-liability fair-value gain (10-Q); operating loss -$42.7M that quarter, -$162.9M in Q2. Standard accounting, not dishonest, so the Stop Watching clause doesn't fire. | Keep Watching (in queue, DOC COMPLETE) |
| Oct 7 (VM WRAP) | $7.21 | -22.1% | Close mark. $8C Nov20 0.45 / 0.49, max price $0.716 at this stock price, so it passes on price. Nov 12 AM still `verified: false`; ratings unchanged (11/0/0, low $13). Only gate left is the company date. | Keep Watching (in queue, DOC COMPLETE) |
| Oct 8 (VM WRAP) | $6.857 | -25.9% | Close mark (-4.6% on the day). Rule 2 was clarified Oct 8 (expiry 21+ days past the later of tool date / last year's date): the Nov20 $8C now **fails R2** (Nov 12 + 21 = Dec 3). Dec18 $8C is the contract, and it failed R6 at 10:35 and 11:35 (0.54 / 0.56 vs max $0.341 at $6.90). Ratings unchanged (11/0/0, low $13). Gate is now R6 on Dec18: needs the stock back near ~$7.15 at a ~$0.65 ask. | Keep Watching (in queue, DOC COMPLETE, Dec18 R6-blocked) |
| Oct 26 (VM EVENING 1) | $6.165 | -33.4% | Monday un-stalening. Neither trigger. Q3 Nov 12 AM still `verified: false` (LY Nov 13). 11/0/0, low $13. Dec18 $8C still R6-blocked; revive at the stock >= ~$6.90. | Keep Watching (watch line) |
| Nov 16 (VM EVENING 1) | $4.715 | -49.0% | **$4-5 condition met.** Q3 reported Nov 12 AM (EPS -0.10 vs -0.10), so the Dec18 $8C doc is spent. Next print is Q4 Mar 22 AM (f), LY Mar 23: later + 21 = Apr 13, so the contract is **Apr16**. 11/0/0, low $13. Second condition (an earnings setup with a usable chain) waits on spring OI. | Keep Watching (December park, Apr16) |
| Nov 23 (VM EVENING 1) | $4.03 | -56.4% | Apr16 has OI now (3,443-9,127), but R6 is structural. Prints (6 AM, last 7): -2.2 / +25.1 / +19.1 / +8.3 / +26.5 / -8.8 / -7.2, median 8.8%, cap 13.2%. $4C 0.81 / 1.39 (BE $5.39, +33.7%, spread 53%); $5C 0.12 / 1.13; $6C 0.40 / 0.43 (OI 9,127, BE $6.43, +59.6%). Ratio 0.33. 10/0/0 (was 11), low $13, no stamp. | **Stopped Watching (R6)** |

### NIO (NIO Inc., ADR) -- added Nov 17, 2026 (VM EVENING 1) -- STOPPED WATCHING (Nov 30 un-stalening): its own Stop line, Mon Nov 30 3:35pm (the ramp line for the Dec 1 AM print), passed with the floor gate still shut.
**Status:** STOPPED WATCHING (Nov 30)
**Last checked:** Nov 17, 2026 | **Pass date:** Nov 17, 2026 (the Dec18 doc was never bought, then died on R2 at PREMARKET)
**Pass reason:** The real-money doc (`week-09/research/research_NIO_dec18.md`) sat behind a shut floor gate from Nov 9 to Nov 17: the lowest target ($3.6996) has no source dated after the slide. On Nov 17 NIO set Q3 for Tue Dec 1, which put Dec 1 + 21 = Dec 22 past the Dec 18 expiry, so the doc is dead on Rule 2.
**Conviction at pass:** Would not score (floor gate shut) | **Stock price at pass:** $2.81 close (AH $2.83)
**Catalyst date:** Q3 2026, **Tue Dec 1, 2026 AM**, company-announced (6-K Nov 17, Ex. 99.1: "The Company will publish its Q3 2026 Results on Tuesday, December 1, 2026 (Beijing/Hong Kong/Singapore Time)... conference call at... 7:00 a.m. U.S. Eastern Time on December 1, 2026"). Tool: Dec 1 AM `verified: true`.
**Option we'd have taken:** the earliest listed expiry on or after Dec 22: **Dec24** (weekly), then Dec31 and Jan15. All three clear R2 for a 6-K filer (both dates present, no 10-Q test). Strike and R5/R6/R7 not checked: the floor gate blocks first.

**Create New Pitch if:** a Buy target **dated after Nov 5** shows up as the lowest Buy target, above the breakeven of a contract under the R5 line ($0.716 at today's reserve), AND that contract clears R6 and R7 on a live quote, all before the ramp line. An `updated_at` refresh with the same $3.6996 low doesn't count.
**Stop Watching if:** Mon Nov 30 3:35pm ET passes (the ramp line for a Dec 1 pre-market print), or ratings fall under R3 (16/7/1 now; 2+ Sells or Buys < Holds), or the low target drops under the stock.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Nov 17 (VM EVENING 1) | $2.81 | -- | 6-K quoted from EDGAR (acc. 0001104659-26-128778; `week-09/research/nio_6k_nov17.md`). 16/7/1, low $3.6996, high $8.8549, `updated_at` 2026-11-17 01:00Z (refresh, same low). Floor gate shut. | Keep Watching |
| Nov 23 (VM EVENING 1) | $2.56 | -8.9% | Monday un-stalening. 16/7/1, low $3.6963, stamp still 2026-11-18 00:55Z: gate shut. No Stop trigger yet (Mon Nov 30 3:35pm). | Keep Watching |
| Nov 30 (VM EVENING 1) | $2.90 | +3.2% | Stop line Mon Nov 30 3:35pm passed. 16/7/1, low $3.7036, stamp still 2026-11-18 00:55Z: the gate never opened. Q3 prints Tue Dec 1 AM. | **Stop Watching** |

### DOCN (DigitalOcean) -- added Nov 20, 2026 (VM EVENING 2) -- STOPPED WATCHING (Nov 23 un-stalening): closed $78.97 (+18.3% Monday), above the ~$77.70 bottom-quartile line (R1 0.259 on the 252-day close range). Its own Stop trigger fired.
**Status:** Stopped Watching
**Last checked:** Nov 23, 2026 | **Pass date:** Nov 20, 2026 (never pitched)
**Pass reason:** DOCN's Mar19 $75C and $80C are the first contracts in the ratio work to **pass R6 at the ask**. The $80C is 8.80 / 11.50 with BE $91.50, which needs +18.7% against a 20.7% cap (median print 13.8%, prints +28.9 / +18.0 / +40.4 in the last two years). Three things block it. R7: OI is 1-79 on every Mar19 strike from $70 to $100, and spreads are 12-35%. The floor gate: ratings are 16/2/0 with a $100 low, but the record has no `updated_at` stamp, and the stock slid from $146 (Sep 21) to $77. R5: one contract costs ~$1,150 against a $71.60 line, so this is paper only.
**Conviction at pass:** Would not score (R7, floor gate) | **Stock price at pass:** $77.09 close
**Catalyst date:** Q4 2026, tool **Feb 23 2027 AM** `verified: false`; last year Feb 24 AM. Mar19 sits 23 days past the later date. The 10-K deadline holds (Mar 1, 13 trading days before expiry) **only if DOCN is a large accelerated filer**. If it isn't, the contract is May21, and the $80C May21 fails R6 (+22.2%).
**Option we'd have taken:** DOCN $80C Mar19 2027 (paper, 1 contract at the ask).

**Create New Pitch if:** a Mar19 strike near the money shows OI >= 250 and a spread <= 25% on a live quote, AND the low Buy target carries a stamp dated after the slide (after Oct 15) that's still above BE, AND R6 still passes at the ask, AND the filer status is confirmed LA. Then a paper doc.
**Stop Watching if:** the stock leaves the bottom quartile (> ~$77.70 on the 252-day close range, $43.18-$181.29; it's sitting right on the edge at 0.246, rechecked on the scanner's 52-week range), or the ramp line (Fri Feb 19 2027 3:35pm) passes, or ratings fall under R3.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Nov 20 (VM EVENING 2) | $77.09 | -- | Ratio 1.05 at mid on the $80C. Log: `week-09/research/screening_log_nov20_evening2.md`. | Keep Watching |
| Nov 21 (VM SATURDAY) | $66.77 | -13.4% | Fell 13.4% Friday (cause unread). Mar19 at the Friday close: $65C 15.20 / 17.00 (OI 3), $70C 13.10 / 14.80 (OI 3), $75C 10.30 / 13.00 (OI 1), $80C 8.80 / 11.50 (OI 32). Best R6 line is the $65C: BE $82.00 = +22.8% vs 20.7% cap. **R6 now fails at the ask on every near strike**, and R7 is worse (OI 1-32). Ratings 16/2/0, low $100, still no stamp. Stays in the bottom quartile, so no Stop trigger. Log: `week-09/research/screening_log_nov21_saturday.md`. | Keep Watching |
| Nov 23 (VM EVENING 1) | $78.97 | +2.4% | +18.3% Monday (AH $79.42). R1 0.259 > 0.25: Stop trigger. 16/2/0, low $100, still no stamp. | **Stopped Watching (R1)** |

### APPS (Digital Turbine) -- added Nov 21, 2026 (VM SATURDAY) -- STOPPED WATCHING (Nov 23 un-stalening): closed $6.37 (+11.0% Monday), above the ~$5.89 line (R1 0.288 on the $2.74-$15.335 range). Its own Stop trigger fired. The floor gate never opened.
**Status:** Stopped Watching
**Last checked:** Nov 30, 2026 | **Pass date:** Nov 21, 2026 (never pitched)
**Pass reason:** The biggest print-mover in the fund's records: median earnings-day move **35.8%** over the last 7 prints (+56.8 / -14.5 / +23.1 / -5.1 / +38.9 / +38.5 / -35.8), so the R6 cap is 53.7%. The stock fell from $11.30 to $5.74 (-49%) after the Nov 9 PM print. R1 0.238 (intraday 52-week range $2.74-$15.335). R2: fiscal Q3 (Dec quarter, a 10-Q) Feb 2 PM (f), last year Feb 3, so Mar19 clears by 24 days. R3 6/0/0. **The Mar19 $7C** (0.75 / 0.95, IV 96%) needs +38.5% at the ask, which passes R6 by 15 points. Three things block it. **Floor gate:** the $15 low target has no `updated_at` stamp, and one search (Nov 21) found no Buy target dated after the Nov 10 drop, only old cuts. A $15 low on a $5.74 stock reads as a pre-drop number. **R7:** OI 192 (needs 250); spread 23.5% passes. **R5:** $0.95 is over the 3.5/5 line ($0.716), and revisions can't be verified on this machine, which caps the play at 3.5/5. The $8C (0.45 / 0.75, OI 555) is no way out: $0.75 is also over the R5 line, its spread is 50%, and it needs +52.6% (R6 passes by 1.1 points).
**Conviction at pass:** Would not score (floor gate) | **Stock price at pass:** $5.735 close
**Catalyst date:** fiscal Q3 FY27, tool **Feb 2 2027 PM** `verified: false`; last year Feb 3 PM. Ramp line before an announcement: Mon Feb 1 3:35pm.
**Option we'd have taken:** APPS $7C Mar19 2027.

**Create New Pitch if:** a Buy target dated after Nov 10 still sits above the BE, AND the Mar19 $7C (or $8C) shows OI >= 250 and a spread <= 25%, AND the ask fits R5 at the conviction it earns. Then a research doc with the Five-Baxter meeting.
**Stop Watching if:** R1 goes above 0.25 (~$5.89 on the intraday range), or ratings fall under R3, or the ramp line passes.

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Nov 21 (VM SATURDAY) | $5.735 | -- | Ratio 2.4 at mid on the $7C (time value 14.8% of the stock against a 35.8% median). Log: `week-09/research/screening_log_nov21_saturday.md`. | Keep Watching |
| Nov 23 (VM EVENING 1) | $6.37 | +11.1% | R1 0.288 > 0.25: Stop trigger. 6/0/0, low $15, still no stamp. Not re-quoted (stop fired first). | **Stopped Watching (R1)** |

### TAL (TAL Education) -- added Nov 23, 2026 (VM EVENING 2) -- **RE-OPENED Dec 7 (EVENING 1, fresh screen, addendum D; one gate: R7 spread 28.6%)** -- was STOPPED WATCHING (Nov 24 EVENING 1): closed ~$9.939 Tuesday, R1 0.253 on the $8.95-$12.86 closing range, over the ~$9.93 line. Its own Stop trigger fired. R7 OI (189) and R5 (ask 0.85 vs $0.716) were still failing anyway. Re-screen from scratch if it closes back under ~$9.92 with OI >= 250.
**Status:** Stopped Watching (R1). Was Keep Watching (real-money doc written; floor gate met Nov 23 10pm, R7 OI gate never opened)
**Last checked:** Nov 23, 2026 10pm | **Pass date:** Nov 23, 2026
**Pass reason:** $10C Feb19 0.55 / 0.70 (OI 177, IV 37.5%), stock $9.71, BE $10.70 at the ask. Passes R1 (0.194), R2 (6-K; Jan 28 AM (f) / LY Jan 29 + 21 = Feb 19, exactly), R3 (15/3/0), R4 proxy ($11.50 low), R5 (0.70 vs $0.716), R6 (+10.2% vs 14.0%; median 9.3% on +7.3 / +18.0 / -9.3 / +13.3 / +0.8), R7 spread (24%). Blocks: **R7 OI 177 < 250**, and the **floor isn't dated** (the $11.50 low is probably Citi's Neutral $11.54; Buy targets found at BofA $12.50, MS $12, Goldman $13.20, all undated). Citi and Macquarie both downgraded to Neutral after the slide.
**Conviction at pass:** 3.5/5 cap (revisions unverified, downgrades) | **Stock price at pass:** $9.71 close
**Catalyst date:** FQ3, tool **Thu Jan 28 2027 AM** `verified: false`; last year Thu Jan 29 AM.
**Option we'd take:** TAL $10C Feb19 2027, 1 contract, limit at mid, never above the R5 line. Doc: `week-09/research/research_TAL_feb19.md`.

**Create New Pitch (buy) if:** OI >= 250 on a live quote, AND a dated Buy target over BE is written into the doc's addendum, AND the ask is still <= the R5 line with spread <= 25%, AND R1/R2/R6 re-pass that run.
**Stop Watching if:** R1 goes above 0.25 (~$9.93 close), TAL announces a date after Jan 29 (Feb19 fails R2), the ratings fall under R3, a Buy target lands under BE, or the ramp line passes (Wed Jan 27 2027 3:35pm).

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Nov 23 (VM EVENING 2) | $9.71 | -- | First look. Ratio 1.29 at the ask, best on the board. Log: `week-09/research/screening_log_nov23_evening2.md`. | Keep Watching |
| Nov 23 (VM EVENING 3) | $9.71 | 0% | Floor gate met (doc addendum A: tool low $11.50 stamped Nov 1 post-print; MS $12 OW after the Oct 29 miss). 0.55 / 0.70, OI 177 unchanged. | Keep Watching; OPEN checks OI |
| Nov 24 (VM, all day + EVENING 1) | ~$9.939 close | +2.4% | Eight daytime reads flipped across the $9.93 line; OI 189 all day (R7), ask 0.85-0.95 (R5 line $0.716). Close over the line: R1 0.253. Ratings 15/3/0, low $11.50, stamp Nov 1 unchanged. | **Stopped Watching (R1)** |

### COUR (Coursera) -- added Nov 21, 2026 (VM SATURDAY)
**Status:** Stop Watching (Dec 5, 2026: R3, ratings 5/6/0)
**Last checked:** Dec 5, 2026 | **Pass date:** Nov 21, 2026 (never pitched; held Oct 2026, -$30)
**Pass reason:** Median print 13.6% (+13.6 / +36.2 / -12.9 / -1.2 / -11.6 / -14.7 / -25.5), R6 cap 20.4%. R1: $3.43 is a new 52-week closing low. R3 6/6/0 (Buys = Holds, passes). There are no Mar19 or Apr16 expiries, and Feb19 fails R2, so the contract is **May21**. The **$3C May21** (0.80 / 1.05, OI 3,025, IV 74%) needs +18.1% at the ask, which passes R6, and its BE of $4.05 sits under the $4.50 low target. Blocks: **R7 spread** 27.0% (needs <= 25%); **R5** the $1.05 ask is over the $1.00 lock at any tier and over the 3.5/5 line ($0.716); **floor gate** the $4.50 low has no stamp. The $4C May21 (0.40 / 0.55, OI 4,317) needs +32.7% and fails R6.
**Conviction at pass:** Would not score (R5, R7, floor gate) | **Stock price at pass:** $3.43 close
**Catalyst date:** Q4 2026, tool **Feb 4 2027 PM** `verified: false`; last year Feb 5 PM. May21 clears both R2 tests (10-K deadline Mar 31 at the latest).
**Option we'd have taken:** COUR $3C May21 2027.

**Create New Pitch if:** the $3C ask comes in at or under the R5 line with a spread <= 25%, AND a dated Buy target sits above the BE. Then a research doc.
**Stop Watching if:** R1 goes above 0.25 (~$4.68), ratings fall under R3, or the ramp line passes (Wed Feb 3 2027 3:35pm).

| Date | Stock Price | Move from pass | Notes | Decision |
|------|-------------|----------------|-------|----------|
| Nov 21 (VM SATURDAY) | $3.43 | -- | First look since the Oct 28 ramp sell. Log: `week-09/research/screening_log_nov21_saturday.md`. | Keep Watching |
| Nov 23 (VM EVENING 1) | $3.63 | +5.8% | $3C May21 **0.80 / 1.15** (OI 3,015, IV 62%): BE at ask $4.15, needs +14.3% (passes R6, cap 20.4%), under the $4.50 low. Spread widened to 35.9% (R7 fails worse), ask $1.15 over the $1.00 lock and the $0.716 line. $4C 0.40 / 0.55 (BE $4.55 > $4.50 low: R4 fails). 6/6/0, low $4.50, no stamp. R1 ~0.04. | Keep Watching |
| Nov 30 (VM EVENING 1) | $3.71 | +8.2% | $3C May21 **0.80 / 1.35** (OI 3,015, IV 69%): BE at ask $4.35 vs $4.50 low (R4 by $0.15), needs +17.3% (R6 passes, cap 20.4%). Spread **51%** (R7 fails worse), ask over the $1.00 lock and the $0.716 line. 6/6/0, low $4.50, no stamp. R1 ~0.06. | Keep Watching |
| Dec 5 (VM SATURDAY) | $3.90 | +13.7% | Ratings now **5/6/0** (were 6/6/0): Buys under Holds, R3 fails, which is this entry's own Stop Watching line. Low $4.50, high $7, no stamp. Log: `week-09/research/screening_log_dec05_saturday.md`. | **Stop Watching** |

---

## PUTS WATCH LIST (week-04 puts screening, Jun 22)

*These are PUTS plays — the inverted framework. Stock near 52-wk HIGH, not low. Entries screened Jun 22 across 60 names (3 batches). Live chain verification required before any entry. Back-test count: 0 closed puts plays (5/5 not yet available).*

---

### TSLA (Tesla) — PUTS -- STOPPED WATCHING (Aug 28 un-stalening): the Aug 19 note gave this one week to get a fresh look or close; nine more days passed with neither. The proposed Aug21 contract has since expired unverified. Closing rather than let 8-week-old data sit indefinitely -- a fresh TSLA puts screen starts from scratch if the setup returns.
**Status:** WATCH — pending live chain verification + Q2 delivery timing check
**Screened:** Jun 22, 2026 | **Stock price:** $405.04
**Proposed play:** $250P Aug21 at est. $0.97 (NEEDS LIVE CHAIN VERIFICATION via `fetch_puts_chain.py TSLA`)
**Breakeven:** ~$249 | **Required move:** -38.5% | **Conviction:** 3.5/5
**Calxter EV:** +200% on $97 at risk at 10% bear scenario probability. Negative if probability drops below 5%.
**Rule 3:** 5-10+ Sell/Underperform ratings. Passes.
**Rule 4:** Needs highest Sell target below $249 — bears historically at $100-200 range, but updated targets after $400 run need verification.
**Gates before entry:** (1) live chain confirms put ≤$1.50; (2) 52-week high NOT in last 5 days; (3) Q2 delivery numbers released (they come out before earnings — if already priced in, the earnings call has no catalyst).
**See:** `week-04/research/Jun22/research_TSLA.md`

---

### DASH (DoorDash) — PUTS -- STOPPED WATCHING (Aug 28 un-stalening): same closure as TSLA above -- the Aug 19 flag went nine more days without a fresh look, the proposed Aug21 contract has expired unverified. Closing.
**Status:** WATCH — FIRST PRIORITY. Rule 3 and Rule 4 verification required before entry.
**Screened:** Jun 22, 2026 | **Stock price:** ~$172 (last trade, ask was stale at $205)
**Proposed play:** $130P Aug21 at est. $1.00
**Breakeven:** ~$129 | **Required move:** -25.0% | **Conviction:** CONDITIONAL (3.5-4/5)
**Calxter EV:** +$185 at 10% bear scenario probability. Breaks even at 6.5% probability.
**Rule 3:** 2-4 Sells suspected but unverified — analysts have been mixed after $90→$172 run.
**Rule 4:** Highest Sell target must be below $129. Needs current data.
**Specific bear thesis:** Q3 guidance shows order growth below 10% YoY + international GOV below 25% YoY = guide-down repricing from 6.5x to 4-5x revenue.
**See:** `week-04/research/Jun22/research_DASH.md`

---

### ABNB (Airbnb) — PUTS (DIRECTION INVERSION from calls watch) -- STOPPED WATCHING (Aug 28 un-stalening): same closure as TSLA and DASH above -- proposed Aug21 contract expired unverified after nine more stale days.
**Status:** WATCH — SECOND PRIORITY. Was tracking as calls candidate; stock near highs inverts the thesis to puts.
**Original calls pass (Jun 1):** $133. Rule 1 failed — near highs, not lows. Now analyzing as PUTS candidate.
**Screened:** Jun 22, 2026 | **Stock price:** ~$139 (est.)
**Proposed play:** $117P Aug21 at est. $1.28
**Breakeven:** ~$115.72 | **Required move:** -16.7% (SMALLEST of any batch 1 candidate) | **Conviction:** CONDITIONAL
**Calxter EV:** +$86 at 20% bear scenario probability.
**Portfolio note:** Aug 4 earnings conflicts with UBER $90C Aug21 × 2 (same catalyst week). Correlated cap may prevent simultaneous entry with DASH. Priority: enter DASH first.
**Rule 3:** 2-3 Sells suspected but unverified after $100→$139 run.
**Rule 4:** Highest Sell target must be below $115.72.
**Specific bear thesis:** Nights booked growth +3-4% YoY (vs. 8% consensus) + ADR flat = multiple compression from 26x to 20x EBITDA.
**See:** `week-04/research/Jun22/research_ABNB.md`

---

### RCL (Royal Caribbean) — PUTS -- STOPPED WATCHING, confirmed live (Aug 19 un-stalening): real earnings date was Jul 28, 2026 AM, verified true. Passed.
**Status:** CONDITIONAL WATCH — THIRD PRIORITY. Sizing conflict if earnings history cap applies.
**Screened:** Jun 22, 2026 | **Stock price:** ~$230 (est.)
**Proposed play:** $185P Aug21 at est. $0.75 (if 4/5 conviction) OR $180P at est. $0.38 (if 3.5/5)
**Breakeven:** $184.25 or $179.62 | **Required move:** -19.9% or -21.9%
**Key question:** Has RCL beaten EPS estimates AND raised guidance 4+ consecutive quarters? If yes → 3.5/5 cap → only $180P at $38 fits sizing. If beat-only (no raise) → 4/5 available → $185P at $75.
**Rule 3:** Needs verification — 2-3 Sells likely remain but unconfirmed after ATH run.
**Earnings date:** Est. July 25. 27 days to Aug 21 expiry.
**Calxter EV:** +$92 ($185P scenario) or +$137 ($180P scenario) at 18% and 12% bear probability respectively.
**See:** `week-04/research/Jun22/research_RCL.md`

---

### TTD (The Trade Desk) — PUTS -- STOPPED WATCHING, confirmed live (Aug 19 un-stalening): real earnings date was Aug 6, 2026 PM, verified true. Passed.
**Status:** WATCH — FOURTH PRIORITY. Marginally positive EV.
**Screened:** Jun 22, 2026 | **Stock price:** ~$82 (est.)
**Proposed play:** $65P Aug21 at est. $0.77 (if 4/5) OR $60P at est. $0.32 (if 3.5/5)
**Breakeven:** $64.23 or $59.68 | **Required move:** -21.7% or -27.2%
**Calxter EV:** +$24 ($65P at $77 at risk) or +$26 ($60P at $32 at risk). Marginal but positive.
**Rule 3:** 2-3 Sells possible (Pivotal Research, Atlantic Equities) — unverified.
**Specific bear thesis:** CTV ad spend deceleration post-2024 political cycle + cookie deprecation delay reduces UID2 urgency. Q2 organic growth below 20% YoY (consensus 24-28%).
**Note:** Earnings ~Aug 7, 14 days before Aug 21 expiry. Very short post-catalyst window.
**See:** `week-04/research/Jun22/research_TTD.md`

---

### CMG (Chipotle) — PUTS CONDITIONAL -- STOPPED WATCHING (Aug 19 un-stalening): estimated ~Jul 23 earnings has passed.
**Status:** Conditional Watch — Rule 3 gate
**Screened:** Jun 22, 2026 | **Stock price:** ~$55 (post-split) | **Earnings:** ~Jul 23
**Proposed play:** $47P Aug21 at est. $0.65
**Breakeven:** $46.35 | **Required move:** -15.7% (second smallest required move across entire 60-name screen)
**Calxter EV:** Pending Rule 3 confirmation. Bear scenario: same-store comp below 3% vs. consensus 5-7% = stock -15-20%.
**Gate:** Rule 3 (only 1-2 Sell ratings historically — need 2+ confirmed) AND Rule 4 (highest Sell target below $46.35).

---

### SBUX (Starbucks) — DIRECTION RESOLVED (Aug 19 un-stalening): checked live -- **$104.90, 83rd percentile, PUTS zone.** Per this entry's own routing rule ("near $99-105 = puts setup, turnaround failed to materialize"), this is confirmed PUTS territory, not calls. Routing question answered; the actual Rule 3/6 puts case still needs to be built from scratch -- this just tells future-Baxter which direction to build it in, not that it's ready to trade.
**Status:** Recategorized — original Jun 1 entry was calls validation ($99). If stock has pulled back to $88, this may now be in calls territory (bought-down setup) not puts.
**Original calls pass (Jun 1):** $99.16 on validation track. "Create New Pitch if pulls back to $82-85."
**Batch 3 puts screen:** At $88 (~$11 below the Jun 1 price), stock may be approaching calls re-entry territory rather than puts.
**Action needed:** Check current SBUX price. If near $82-85: this is a calls setup (turnaround thesis re-entry), not puts. If near $99-105 (new high): this is a puts setup (turnaround failed to materialize).
**Do not enter puts until current price confirmed near highs (above $95+).**

---

### PLTR — PUTS PASS
**Screened:** Jun 22, 2026 | **Verdict:** PASS — negative EV + structural conflict (earnings history cap + short interest squeeze warning interaction). See `research_PLTR.md`.

### DKNG — PUTS PASS  
**Screened:** Jun 22, 2026 | **Verdict:** PASS — negative EV on all Rule-5-compliant strikes. Revisit as CALLS candidate if stock pulls back to $30-35. Sheldon also independently cooled on DKNG. See `research_DKNG.md`.

### HOOD — PUTS PASS
**Screened:** Jun 22, 2026 | **Verdict:** PASS — negative EV (-$49) on all compliant structures. M&A acquisition risk pending check (would auto-disqualify). Rate environment actually HELPS HOOD (interest income). See `screening_log_batch2_jun22.md`.

### DUOL — PUTS PASS (Rule 5)
**Screened:** Jun 22, 2026 | **Verdict:** PASS — Rule 5 mechanical fail. At $400/share, even 30% OTM puts cost $6+. Stock price is the disqualifier. Same issue as NFLX at $1,050, BKNG at $4,700. Revisit if stock ever splits.

### UAL (United Airlines) — PUTS PASS (Rule 3)
**Screened:** Jun 27, 2026 | **Verdict:** PASS — Rule 3 hard fail. 24 Buy, 2 Hold, **0 Sell** as of June 27, 2026. Citigroup raised target to $171 and Barclays raised to $175 on June 25 — two days before this research. The bear thesis (RASM guide-down, fuel hedge roll-off, corporate travel softening from Warsh rates) is specific and real. But no analyst has a Sell or Underperform. Framework requires 2 minimum. REVISIT: if any analyst adds a Sell before July 15-17 earnings, the IV timing argument (entering before the spike) becomes urgent.
**See:** `week-04/research/Jun27/research_UAL.md`

### KMX (CarMax) — PUTS PASS
**Screened:** Aug 31, 2026 | **Conviction:** 3.5/5 | **Full research:** `week-08/research/research_KMX.md`
**Play offered:** $50.00P Oct16 at $0.90 ($90 total), breakeven $49.10, needed -21.0%.
**Michael skipped it Aug 31.** Brought back Sep 8 (misremembered as "CMX," corrected to KMX) after noticing the premium had dropped -- checked live: stock $60.98 (barely moved, -1.9%), same $50.00P Oct16 now $0.85 ($85), breakeven $49.15, needs -19.4% (85.5% of the Rule 6 cap vs 93% before -- a small, real improvement, not just decay). Flagged plainly that the improvement is pure theta decay, not a stronger thesis -- Rule 4's softness (bull-ceiling target not fully pinned) and Rule 3's shrinking-bear-camp tension are unchanged and now 8 days staler. **Michael passed again ("probably skipping this one").** Correct call given the fund's own Aug 26 standing rule (no new plays until one clears every rule with real margin) -- this one still doesn't.
**Verdict:** PASS, twice, same reasons both times. Re-open only if Rule 4 gets a clean, dated fill (which of the 3 confirmed Sells is actually lowest) or the thesis strengthens beyond decay-driven premium changes.

### CVNA (Carvana) — PUTS PASS (Rule 3 + triple structural fail)
**Screened:** Jun 27, 2026 | **Verdict:** PASS — three simultaneous failures. (1) Rule 3: 0 Sell/Underperform ratings. BofA downgraded in April 2026 to Neutral, not Sell. 0% Sell, 0% Strong Sell across all 22 analysts. (2) Short interest 12-13% of float — above 10% threshold, squeeze warning active, minimum 4/5 conviction required. (3) 5+ consecutive beat-and-raise quarters (Q4 2025 EPS $4.22 vs consensus $1.13) — conviction capped at 3.5/5. Items 2+3 are irreconcilable (same structural conflict as PLTR). Item 1 alone disqualifies. Same category as PLTR: the framework is working as designed — hard pass.
**See:** `week-04/research/Jun27/research_CVNA.md`

---

## STOPPED WATCHING

Entries removed from active monitoring. Reason and final outcome recorded.

| Date stopped | Ticker | Original pass reason | Reason stopped | Final outcome |
|--------------|--------|---------------------|----------------|---------------|
| Oct 5, 2026 | SBUX (puts) | Direction unresolved, then puts zone | $94.07 is below the entry's own $95 puts line; long puts not allowed under Era 2 hard limits | Never built |
| Oct 5, 2026 | KMX (puts) | Rule 4 softness; Michael skipped twice | $50P Oct16 expires Oct 16; puts not allowed under Era 2 hard limits | Stock $53.73 Oct 5, still above the $49.15 breakeven: the pass was right so far |
| Aug 19, 2026 | STZ | Options too illiquid at pass time | Jun 30 earnings fired, window closed | Not checked -- pre-existing internal note, formalized here |
| Aug 19, 2026 | SNAP | 3/5, below threshold | Jul 17 expiry passed | Not checked -- mechanical date closure |
| Aug 19, 2026 | CMCSA | 3.5/5, World Cup ad revenue thesis | Late Jul earnings passed | Not checked -- mechanical date closure |
| Aug 19, 2026 | PYPL | Timing structure failure | Jul 28 earnings passed | Not checked -- mechanical date closure |
| Aug 19, 2026 | VRNS | Insider cluster buy, expensive options | Jul 28 earnings passed | Not checked -- mechanical date closure |
| Aug 19, 2026 | SBUX (calls validation) | Turnaround priced in at $99 | Aug 4 earnings passed | Not checked -- mechanical date closure |
| Aug 19, 2026 | ABNB (calls validation) | Near highs, no Aug chain | Aug 4 earnings passed | Not checked -- mechanical date closure |
| Aug 19, 2026 | PENN | Near highs after Q1 surge | Aug 6 earnings passed | Not checked -- mechanical date closure |
| Aug 19, 2026 | CMG (puts) | Rule 3 gate pending | ~Jul 23 estimated earnings passed | Not checked -- mechanical date closure |
| Aug 19, 2026 | FUBO | World Cup broadcast rights, near lows | Q3 earnings reported Aug 5 -- confirmed live | Base shrank outside World Cup window (~25K of ~20K net add was tournament-only). Pass validated as correct -- no clean spike materialized. |
| Aug 19, 2026 | RCL (puts) | Beat-then-guide-down thesis | Jul 28 earnings, confirmed live (was estimated, now verified) | Not checked further -- window closed |
| Aug 19, 2026 | TTD (puts) | CTV deceleration thesis | Aug 6 earnings, confirmed live (was estimated, now verified) | Not checked further -- window closed |
| Aug 28, 2026 | UMAC | Trump admin funding talks, Trump Jr. adviser | Broke its own $23.38 new-highs stop-watching line (now $23.56) | Not checked further -- thesis fully priced in per its own trigger |
| Aug 28, 2026 | TSLA (puts) | Overvaluation/delivery-miss thesis | 8-week-stale Jun 22 data, proposed Aug21 contract expired unverified | Closed on staleness, not a live signal -- re-screen from scratch if revisited |
| Aug 28, 2026 | DASH (puts) | Guide-down repricing thesis | Same staleness closure as TSLA | Re-screen from scratch if revisited |
| Aug 28, 2026 | ABNB (puts) | Nights-booked deceleration thesis | Same staleness closure as TSLA/DASH | Re-screen from scratch if revisited |
| Sep 7, 2026 | FCN | C-suite cluster buy at $144.21, no viable option at pass | 3-month no-pullback clock expired Sep 1; stock $151.70, never reached $144-146 | Thesis never got a cheap enough entry; insider buy price now 5%+ below market with no re-test |
| Sep 7, 2026 | LYFT (Jun 1 pass entry) | 3/5, unexplained EPS miss, below threshold | Superseded -- a separate, real LYFT trade (different thesis) fully closed Aug 6 | +$116 on $180 risked, already booked in positions.md -- this entry was tracking the wrong thread |

**Still not closed, real work still needed:** JFB, ONDS remain genuinely open-ended (no date trigger) and weren't touched beyond tonight's live price check (ONDS $7.61/26th pct, JFB quote unavailable on Robinhood).

---

## ARCHIVED OUTCOMES

Catalyst resolved. What actually happened vs. what we expected.

*None yet.*

| Ticker | Pass date | Pass price | Catalyst date | Price at catalyst | Outcome | Was the pass right? |
|--------|-----------|------------|---------------|-------------------|---------|---------------------|
| | | | | | | |
