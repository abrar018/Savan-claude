# CFO's note: Savan Founding Pilot

*Written 2026-12-01. Not financial, tax or legal advice: an accountant should check the structure, GST and whether the commute subsidy is a taxable benefit before any money moves. Sources for every input: [cfo-sources.md](cfo-sources.md).*

**The margin.** Savan earns **$1.80 per completed carpool trip** (20% of a $9 fare: the employer's $6 plus the employee's $3). After the card fee ($0.39) and the ride-home reserve ($0.45), each trip leaves **$0.96 (53%)**. Fixed costs are tiny ($77 a month), so the break-even is **4 trips a day** and the profit margin at plan (60 trips a day) is **50%**. Year 1 makes **$3,831** in operating profit, and **$2,636** after the $1,195 startup spend.

**But read this first: it is only profitable because nobody is paid.** At plan, the whole business earns **$2,268 a month in revenue**. Pay two part-time stipends of $1,000 each and the break-even jumps to **104 trips a day**, nearly double the plan, and year 1 loses **$20,169**. A 20% commission on carpool fares is a hobby-sized income until Savan runs about five busy sites. That is why the per-site fee (rung 3 in [pricing.md](pricing.md)) matters more than any per-trip number.

**The line to watch: rescue rides.** The guaranteed ride home is the biggest per-trip cost. At the assumed 3% of evening rides failing, it costs $0.45 a trip. **If 10% fail at $35 a cab, every trip loses $0.34** (contribution -19%) and year 1 loses $2,612. One pilot's $1,500 pool is 250 trips, so Savan earns **$450** from it. The offer's worst case for rescue rides (20 riders × 2 × $40 = $1,600) is more than three times that. **Measure the failure rate from week 1, and cut the cap (for example to $25 or one per employee) if it runs above ~5%.**

**Cash.** Savan needs **$1,427** before it pays for itself: $1,195 of startup spend plus three months of fixed costs before the first pilot. **$1,000 of that is the estimated broker/lawyer review.** If a university legal clinic or a Techstart mentor does it free, the cash needed falls to about $430. The startup money comes back in **month 10**.

**Ramp: how it was set.** Months 1-3 are 0, because the insurance review and selling happen before any ride. Pilot 1 starts in month 4 at **6 trips a day** (a $1,500 pool is 250 trips over ~40 office days). A second pilot is added in month 6, and the plan grows to 60 trips a day by month 12, as pilots convert to whole-site programs. The buyer panel's 7 of 20 is an upper bound from simulated buyers, so the plan assumes only the three Founding Pilot employers. **If only one pilot happens**, volume stays near 6-12 a day. That still clears the 4-a-day break-even, but it earns roughly $50-$165 a month.

**Three ways to improve the margin (what-ifs run, not guessed):**
1. **Charge the employee share weekly instead of every trip.** The card fee falls from $0.39 to $0.12 a trip, the contribution rises from **$0.96 to $1.23**, and year 1 profit goes from **$3,831 to $5,169**. Payback comes in month 9 instead of month 10.
2. **Raise Savan's take to $2.20 a trip** (an $11 fare, or about 24% of $9). The contribution rises from $0.96 to **$1.36**, the margin at plan from 50% to **59%**, and the break-even falls to 3 a day. The other direction hurts: price -10% ($1.62) cuts year 1 to **$2,939**.
3. **Control rescue rides.** This is the difference between $0.96 and -$0.34 a trip (see above). A lower cap is the cheapest margin protection Savan has.

**The board's money conditions** ([board.md](board.md)):
- [x] *Decide Savan's own fee and the margin per leg*: **met**. 20%, i.e. $1.80 a trip with a $0.96 contribution.
- [~] *A guarantee the CFO can afford*: **met only at a realistic claim rate**. The uptake guarantee and the refunds cost Savan nothing in cash. The ride-home promise is affordable at 3% failures and loses money at 10%, so its caps need tightening as described.
- [ ] *Can the driver mode ever make money?*: **not modelled**. The pilot is carpool only. Model it only if hired drivers come back.
- [ ] *Paying the team*: not a board condition, but it is the real one. At 20% of carpool fares, paying even $2,000 a month needs **104 trips a day**.

---

# Unit economics: Savan: Founding Pilot (coworker carpool, Calgary)

Every number below comes from the input file. Nothing is looked up or guessed.

## One completed one-way carpool trip (one passenger)

| line | per completed one-way carpool trip (one passenger) |
| --- | ---: |
| Price | $1.80 |
| Card fee on the employee's $3.00, charged per trip (Stripe 2.9% + $0.30) | -$0.39 |
| Guaranteed ride home reserve (est.: 3% of evening trips x $30 = 1.5% of all trips x $30) | -$0.45 |
| **Contribution** (what each completed one-way carpool trip (one passenger) leaves to pay the fixed costs) | **$0.96** (53%) |

## The margin that matters

Fixed costs: $77 a month (Team labour (unpaid student team, year 1) $0, Email address (user's figure) $20, Web hosting ($100/yr, user's figure) $8, Apple Developer Program (US$99/yr, est. C$137/yr) $11, Commercial general liability, $2M (est. $450/yr, Zensurance Alberta benchmark) $38).

- **Break-even: 4 completed one-way carpool trip (one passenger)s a day.** Below that you lose money every month.
- **Profit margin at your plan** (60 a day): **50%** of every sale, after every cost.
- Capacity: 120 a day.

## Year 1, month by month

| month | completed one-way carpool trip (one passenger)s a day | revenue | profit | cumulative (after $1,195 startup) |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 0 | $0 | -$77 | -$1,272 |
| 2 | 0 | $0 | -$77 | -$1,350 |
| 3 | 0 | $0 | -$77 | -$1,427 |
| 4 | 6 | $227 | $44 | -$1,383 |
| 5 | 6 | $227 | $44 | -$1,339 |
| 6 | 12 | $454 | $165 | -$1,175 |
| 7 | 12 | $454 | $165 | -$1,010 |
| 8 | 20 | $756 | $326 | -$684 |
| 9 | 30 | $1,134 | $528 | -$156 |
| 10 | 40 | $1,512 | $729 | $573 |
| 11 | 50 | $1,890 | $931 | $1,503 |
| 12 | 60 | $2,268 | $1,132 | $2,636 |

- **Year 1 operating profit: $3,831** on $8,921 of revenue.
- After the $1,195 startup spend: $2,636.
- Startup money earned back: month 10.
- Cash you need before it pays for itself: **$1,427**.

## What if

| scenario | margin at plan | break-even a day | year 1 profit |
| --- | ---: | ---: | ---: |
| Base plan | 50% | 4 | $3,831 |
| Price -10% | 44% | 5 | $2,939 |
| Volume -20% | 49% | 4 | $2,879 |
| Unit costs +15% | 43% | 5 | $3,206 |

No red flags in these numbers. They are only as good as the inputs: check every cost against a real quote.
