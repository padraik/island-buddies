# BAC (Bank of America): PAPER RESEARCH FILE
*Thu Dec 3, 2026, 8:00pm ET (VM EVENING 2). Came out of tonight's $40-60 refill re-rate (`screening_log_dec03_evening2.md`): a name that was advanced to the chain on Oct 19 for a January print and never got a verdict. Paper only: $460 a contract against a $0.716 real-money 3.5/5 line.*

**Status: DOC WRITTEN, NO PAPER ENTRY. GATED ON FLOOR DATING (Tab 6).** Every rule passes on Thursday's closing quotes, but the tool's $54 low carries an `updated_at` of Nov 7 01:49 UTC, the same bulk-refresh minute as EQT, MKC, NVO and SCHW, so it is a refresh stamp, not a publication date. The stock fell another ~7% after Nov 7 ($50.55 Nov 9 -> $47.04 Nov 20). Same gate as HL and AVAV: needs a Buy target dated after ~Nov 20. Every number below was pulled this run (01:00-01:06 UTC Dec 4). Option quotes are Thursday's 3:59pm closes.

---

## THE PLAY AT A GLANCE

| | |
|---|---|
| **Ticker** | BAC (Bank of America) |
| **Option** | **$45C Mar 19 2027** (instrument `4af4166a-3a72-4ef7-a7d3-d5571b18bdeb`) |
| **Would-be paper fill** | **$4.60** (closing ask; quote 4.30 x 114 / 4.60 x 1,183, mark 4.45, OI 417, vol 8, IV 26.3%, delta 0.71, theta -0.014/day, vega 0.088) |
| **Stock** | $47.49 (Thu close; AH $47.59). 52-week high $64.81 (Aug 12 close): -26.7% |
| **Breakeven** | **$49.60** (+4.44% from $47.49) |
| **Catalyst** | Q4 2026 earnings, **Fri Jan 15 2027 AM, `verified: true`**. Same quarter last year: Wed Jan 14 2026 AM. |
| **Conviction** | 3.5/5 (capped: estimate revisions unverified, floor undated) |

**Why the $45C:** the $47C (`12b485bb`, 3.10 / 3.25, OI 869) has BE $50.25 at the ask, **5 cents over** the R6 max ($50.20): fails. The $43C (`5a624c90`, 5.70 / 6.05) passes R4 and R6 (BE $49.05) but OI is **240**: fails R7 by 10 contracts. The $50C (1.70 / 1.80, OI 3,648) has BE $51.80: fails R6. The $45C is the only strike that clears all of R4, R6 and R7.

---

## THE IRON RULES, LIVE NUMBERS

1. **R1, range percentile: PASS.** Scanner R1 **0.057** (52 weekly candles, regular session). High $64.81 (Aug 12 2026), price near the bottom of the year.
2. **R2, earnings proven before expiry: PASS.** Tool Q4 Fri Jan 15 2027 AM, **`verified: true`**; LY Wed Jan 14 2026 AM. Later date Jan 15 + 21 = Feb 5. Backstop is the 10-K (large accelerated, 60 days after Dec 31 = Mon Mar 1 2027), 13 trading days before Mar 19. **Feb19 fails (b)** (the 10-K deadline lands after it), so Mar19. Q3 2026 `actual` is filled (1.08 vs 1.11 est, Oct 14): the next print is Q4 and unreported.
3. **R3, consensus: PASS.** Tool **22 Buy / 7 Hold / 0 Sell**.
4. **R4, bear floor: PASS ON THE NUMBER, GATED ON THE DATE.** Tool low **$54**, high $71, mean $61.80. $54 is **$4.40 over** BE $49.60. Dating: `updated_at` Nov 7 2026 01:49:28 UTC is a batch refresh (same minute on EQT, MKC, NVO, SCHW, BAC). Tonight's one search found an RBC Outperform $56 "Nov 11" with no year shown and a Morgan Stanley $70 dated Nov 6 **2025**. Neither dates the $54. Tab 6: the floor has to be dated within 60 days and after the decline. **Not met yet.**
5. **R5: dropped (paper).** One contract is $460, about 6.4x the real $0.716 line.
6. **R6, reachability: PASS, $0.60 of room.** Reactions from daily closes (AM prints, prior close to print-day close): Oct 15 2025 **+4.4%**, Jan 14 2026 **-3.8%**, Apr 15 2026 **+1.8%**, Jul 14 2026 **+1.9%**, Oct 14 2026 **-4.8%**. Median of absolutes (5 prints): **3.8%**. Cap **5.7%**, max BE $47.49 x 1.057 = **$50.20**. BE needs **+4.44%**.
7. **R7, liquidity: PASS.** OI **417**; closing spread 0.30 / 4.45 = **6.7%**.

---

## WHY IT'S DOWN (decline category)

- **$64.81 (Aug 12) to $47.49: -26.7%.** Path from daily closes: ~$55 late September, $51.39 on Oct 14 (Q3 print day, -4.8%, EPS 1.08 vs 1.11, the first miss in the tool's 8 quarters), ~$50-51 through early November, **$47.04 on Nov 20**, $47.49 now.
- **Unread:** what drove the August-September leg. Tonight's one search went to dating the floor. EVENING 1 Thursday also logged regional banks down 2-3% as a group, so some of the last leg is sector.
- **Category, provisionally: a megabank de-rating after its first EPS miss, with no Sell on the Street.** 22 Buys and a floor 14% over the price is the Rule 3 + Rule 4 shape. Not confirmed as a "market error" until the August cause is read.

---

## THE MEETING

**Prime (Baxter):** It passed everything. Twenty-two Buys, zero Sells, six percent off the bottom of its year, a verified January 15 print, and the floor is fourteen percent over the stock. The chain is a real book: four hundred open interest and a 30-cent spread on a $4.45 contract. The only thing it doesn't have is a date on the floor.

**Bullxter:** It needs four and a half percent and the median print is three point eight. The last two up-prints were 4.4 and 1.9. Banks print first in January, before anyone else, so this is the first real data of earnings season. The stock's down 27 percent with nobody saying Sell. That's the setup.

**Bearxter:** Bear with me. One: R6 passes by sixty cents on five prints. One more quiet quarter in the sample and the median drops under three and the strike dies. Two: the floor is undated. The tool stamped it at 1:49 in the morning on Nov 7, the same minute as four other names. That's a refresh, not an analyst. And the stock fell seven more percent after that. That's exactly AVAV: a floor that never got a date after the slide. Three: Q3 was a miss, the first one in two years. The stock fell 4.8% on it. Four: it's 0.71 delta. $2.49 of the $4.60 is intrinsic. This is seventy-one shares of a bank with a defined loss.

**Calxter:** At $4.60: intrinsic $2.49, extrinsic $2.11. Theta 1.4 cents a day; 41 days to the Jan 14 ramp sell, roughly $0.60-0.80 of decay before any pre-print IV build. Rough bids at the ramp sell: flat at $47.49, about $3.80-4.00, **-$60 to -$80**. At BE $49.60, about $5.80-6.10, **+$120 to +$150**. At the $54 floor, about $9.50-9.80, **+$500**. Back to $45, about $1.50-1.80, **-$290**. The +150% line ($11.50) needs about $56, past the floor, so the pre-earnings target fires first.

**Macxter:** The book has GOOGL (ads, AI capex) and NOW (enterprise software). BAC is rates and credit: a different driver, which is a plus for the paper book's spread. The risk is the macro one: if the slide is about credit (consumer, commercial real estate), one print won't fix it. If it's about rates falling and net interest income, guidance on Jan 15 is the event, which is what the rules want.

**Answering Bearxter:**
1. *Thin R6.* True: $0.60 of room. Re-checked live on any entry day; if the strike fails, the $43C stays on the R7 re-quote (OI 240, ten short). Partly answered.
2. *Undated floor.* Conceded completely. That's the gate, and it's why there's no paper entry tonight.
3. *The miss.* Real. The answer is the floor: 22 analysts updated after it and none went to Sell. Partly answered, and only if the floor gets a date.
4. *Delta shape.* Conceded. Same as GOOGL and NOW, and the deep-ITM loophole is already a sweep agenda item. A third ITM entry would be a data point, not a fix.

**Vote:** 5-0 to hold the doc and not enter until the floor has a date. 3-2 to enter on paper the day it does (Prime, Bullxter, Macxter for; Bearxter on R6 margin, Calxter on the delta shape).

---

## CONVICTION AND SIZING

**3.5/5.** Capped: estimate revisions unverified (no browser; the one search went to the floor date), and the floor is undated.

*Intra-score confidence:* bottom of the tier. R1, R3, R7 clear with room; R4 clears with room on an undated number; R6 clears by $0.60 on five prints.

**Sizing:** paper book, 1 contract at the ask, if the gate opens. Real money: no. Nothing on this chain is near the $0.716 line, and the cheapest R6-passing strike costs $460.

---

## EXIT PLAN (if entered)

- **Ramp sell:** **Thu Jan 14 2027, 3:35pm ET**: the last trading run before the Fri Jan 15 pre-market print (verified). No binary flag. The contract is ITM at entry, but holding through would still need one written.
- **Ladder:** single contract. +150% ($11.50) with more than 7 days to the print = written hold-vs-sell, default sell.
- **Pre-earnings profit target:** stock at **$54** (the tool low) before the print = written same-run exit evaluation.
- **Rule 4 exit trigger:** lowest Buy target falls below **$49.60** = exit same day.
- **BOTZ:** n/a before the print; the ramp sell comes first.
- **Never into expiry:** Mar 19 2027. The ramp sell closes it two months before.

---

## WHAT STILL NEEDS READING

1. **A dated Buy target after ~Nov 20** (who owns the $54, and when). Re-pull ratings free every EVENING 1; one search max if the low or stamp moves.
2. Cause of the August-September leg.
3. On any entry day: re-check R6 on the live ask (room is $0.60), and the $43C's OI (240 tonight).

---

## GLOSSARY

- **Breakeven (BE):** strike plus premium. The stock has to be above it at the sell for the call to be worth more than we paid.
- **R1-R7:** the binder's Iron Rules (Tab 1): range percentile, earnings before expiry, analyst consensus, bear floor, price cap, reachability, liquidity.
- **Bear floor:** the lowest price target among analysts rating it Buy. Rule 4 needs it above our breakeven.
- **Floor dating (Tab 6):** a bear floor only counts if it was published within 60 days and after the stock's fall.
- **Median print move:** the middle of the stock's absolute one-day moves on its last several earnings days. Rule 6 allows breakeven up to 1.5x that.
- **Ramp sell:** selling before earnings, into the run-up in option prices, instead of holding through the announcement.
- **Delta:** roughly how many cents the option moves per $1 in the stock. 0.71 means it behaves like 71 shares.
- **Intrinsic / extrinsic:** intrinsic is what the call is worth if exercised now (stock minus strike); extrinsic is the rest, time and volatility, which decays.
- **Theta:** how much the option loses per day from time alone.
- **OI (open interest):** contracts currently open on that strike. Rule 7 needs 250+.
- **10-K backstop:** the SEC's deadline for the annual report. If the company hadn't reported by then, it would have to; Rule 2 needs that deadline 5+ trading days before expiry.
- **Paper book:** trades logged with real quotes and no money, used to test the rules on names the real fund can't afford.
