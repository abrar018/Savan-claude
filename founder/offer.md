# Offer: the Savan Founding Pilot

Built 2026-12-01 with the Offers lens method (a summary of a published framework; see `founder-board/lenses.md`). Inputs: [board.md](board.md), [competitors.md](competitors.md), [panel/results.md](panel/results.md) (20 simulated employer buyers, 2 buy, 18 pass) and [pricing.md](pricing.md).

**No CFO numbers exist yet** (no `numbers.json`), so delivery costs here are estimates marked *(est.)*. `/founder-cfo` must confirm them before this offer goes to a real buyer.

## 1. The problem list (in the buyer's words)

Sources: **P** = buyer panel (with buyer id), **C** = competitor complaints, **B** = board.

**Before buying**
1. "Who is liable if an employee gets hurt in a coworker's car or a Savan driver's car?" (P006, P010, P017 and 10 more)
2. "I see nothing about driver vetting, commercial insurance or who is liable" (P003)
3. "A student startup with no customers ... will it still exist in a year?" (P001, P008, P019)
4. "There's no named customer" / they want a reference employer they can call (P008, P018)
5. "It's new spend, not a saving ... unless it lets me cut stalls" (P004, P011)
6. "Finance will ask why we're paying this on top of transit passes and parking" (P016)
7. "$5,000 ... I'd start with a smaller pool" (P011, P015, P004 suggested $1,000)
8. "Employer-paid commuting is a taxable benefit ... payroll reporting for a few dollars a trip" (P005)
9. "Who holds home addresses and live location data, and where is it stored?" (P012, P014)
10. "I can't take it to my CEO; I want a pilot I can approve myself" (P002)
11. Unsourced brochure figures ("38% parking reduction in beta offices") would damage trust if checked (B)

**During**
12. "My team is two people and I have no time to run a program" (P001, P005, P008)
13. "Staff ignored two of the three apps I rolled out" (P009, P014)
14. "Will enough of our people actually use it?" (P015, P020)
15. Nobody nearby to match with: "The app has literally no offer/demand." (C, Liftango review)
16. Drivers cancel at the last minute (C, Poparide reviews)
17. No one to call when it goes wrong: "There is no customer service experience" (C)
18. "Who supports this when a driver doesn't show at 7 a.m.?" (P001)

**After**
19. "An employee is stranded downtown at 6 p.m. ... and it lands on my desk." (P007)
20. "What happens to my credits if the company folds?" (P015, P018, P019)
21. "I can't show it saved us money" at budget review (P001)
22. ESG data in a usable form: "CO2 avoided that I could put straight into our ESG disclosure" (P013)
23. Proof at lease renewal of how many stalls can go (P007, P013)

## 2. Solutions, scored and trimmed

Value to the buyer and cost to deliver are each scored 1 to 5. Cost is *(est.)* until the CFO runs.

| # | Solution | Kills problems | Value | Cost | Keep? |
|---|---|---|---:|---:|---|
| A | **Coworker carpool only in the pilot** (no Savan-arranged drivers) | 1, 2, 16 | 5 | 1 | **Core**: removes the commercial-driver liability question and the cost of driver supply |
| B | **Written insurance and liability summary for coworker carpools in Alberta**, reviewed with a broker; nothing starts until the employer's legal/insurance contact is satisfied | 1, 2, 3 | 5 | 2 | **Bonus 1**: must be obtained before the first pitch |
| C | **Data agreement**: data stored in Canada, home addresses never shown to employer or coworkers (pickup area only), deletion at pilot end | 9 | 4 | 2 | **Bonus 1** (bundled with B as the "sign-off pack") |
| D | **Guaranteed ride home**: taxi/Uber reimbursed up to $40, twice per employee, paid by Savan | 16, 18, 19 | 5 | 2–3 | **Bonus 2** |
| E | **Savan runs the rollout**: 20-min kickoff, hand-matching of the first riders, named support contact during 7–9 a.m. / 4–6 p.m. | 12, 13, 15, 17 | 5 | 3 (team time) | **Bonus 3** |
| F | **Smaller pilot**: $1,500 pool, 8 weeks, cancel any month | 7, 10 | 4 | 1 | **Core** |
| G | **Unused credit refunded in full** (on cancellation, at the end, or if Savan stops) | 3, 20 | 4 | 1 (it's the customer's money) | **Core** |
| H | **Monthly report**: rides, riders, estimated stalls not needed, CO2 avoided | 5, 21, 22, 23 | 5 | 2 | **Bonus 3** (with E) |
| I | **Uptake guarantee**: fewer than 10 employees riding by week 4 → pilot ends, everything unused refunded | 13, 14 | 4 | 1 | **Guarantee** |
| J | Remove every unsourced brochure figure | 11 | 4 | 1 | Do it; not an offer element |
| K | Tax note on CRA treatment reviewed by an accountant | 8 | 3 | 3 (unknown) | **Cut for now**: Savan can't promise tax advice. Find out the answer → `/founder-ops` |
| L | Named reference employer | 4 | 5 | n/a | **Can't be faked.** The Founding Pilot is how Savan *gets* one |
| M | Cross-company matching, AI matching, Uber integration | — | 2 | 4 | **Cut** (board condition) |
| N | Swap the parking/transit subsidy for Savan so it isn't extra spend | 5, 6 | 4 | 1 | **Talking point** for the stall case; the employer decides |

## 3. The stack

**Name: the Savan Founding Pilot.**

**Core: "Your office's commute, run for you, for 8 weeks."** Coworker carpool for one Calgary office. $6 per completed one-way trip from a $1,500 credit pool (250 trips). No setup fee, no minimum. Cancel any month, and unused credit is refunded.

**Bonus 1: The sign-off pack.** Written insurance and liability summary for coworker carpools in Alberta, plus a data agreement (Canadian storage, addresses hidden, deletion at the end). Nothing starts until the employer's legal or insurance contact is satisfied. *Kills: liability, data, "can't take it to legal".*

**Bonus 2: Guaranteed ride home.** Taxi or Uber reimbursed up to $40, twice per employee, paid by Savan rather than from the credit pool. *Kills: "stranded at 6 p.m. and it lands on my desk".*

**Bonus 3: Done-for-you rollout and the monthly report.** Kickoff, hand-matching, a named support contact during commute hours, and a monthly report of rides, riders, stalls not needed and CO2 avoided. The employer's only job is one intro email. *Kills: "two-person team", "nobody will use it", "can't show a saving".*

**Guarantee: 10 riders by week 4, or we stop.** If fewer than 10 employees have completed a ride by week 4, Savan ends the pilot and refunds everything unused.

**Urgency (true): first three Calgary employers, signed by March 31, 2027.** Savan can only hand-run a few pilots at once.

### What must be true before this offer is sent (no exceptions)

- [ ] The insurance and liability summary exists and an insurance broker has reviewed it. **If coworker carpools with per-passenger payments are not covered by personal auto policies in Alberta, Bonus 1 cannot be promised as written** → `/founder-ops`
- [ ] Savan's database runs in a Canadian region (check the Supabase project region), and a data-agreement template exists
- [ ] Every unsourced figure is gone from the brochure and site (38%, 62%, $3,200, 1.3 t, "#1 reason", "1 driver per ~3")
- [ ] The team has named who is on call 7–9 a.m. and 4–6 p.m. for each pilot
- [ ] The CFO model confirms the cost of the guarantees per pilot (below)

### Cost of the promises *(est.: check in `/founder-cfo`)*

| Promise | Worst case per pilot | Realistic case |
|---|---|---|
| Guaranteed ride home ($40 cap, 2 per employee) | 20 riders × 2 × $40 = **$1,600** | If 3% of the ~125 evening trips in a $1,500 pool fail, ~4 rides × ~$30 = **~$120** |
| Unused credit refund | $0 to Savan (it is the employer's money; Savan loses only its expected fee) | — |
| Uptake guarantee | Savan's time for 4 weeks with no revenue | — |
| Rollout and support | Team hours: kickoff, hand-matching, on-call 4 h/day × 40 office days | Unknown until ops plans it → `/founder-ops` |

The ride-home worst case is larger than the whole pool, so **the 2-per-employee cap and the $40 cap are what keep it affordable.** The realistic figure has to be measured during the first pilot.

## 4. Value equation (1–10)

| Element | Before (v1 pitch) | After (Founding Pilot) | What moved it |
|---|---:|---:|---|
| Dream outcome | 5 | 7 | The monthly report ties rides to stalls not needed and to ESG data the buyer can use (H) |
| Perceived likelihood | 2 | 5 | Sign-off pack (B, C), uptake guarantee (I), refund (G). Still capped by having no reference customer (L) |
| Time to result | 4 | 6 | 8-week pilot with a check at week 4; hand-matching gets the first rides in week 1 (E) |
| Effort and sacrifice | 3 | 7 | Savan runs the rollout (E), smaller pool the buyer can approve alone (F), ride-home covered (D) |

Likelihood stays the weakest score. Only a real pilot with real numbers can raise it.

## 5. Re-test

The same 20 simulated buyers (seed 169889) saw the new pitch. The old pitch is kept as [pitch-v1.md](pitch-v1.md), and the full results are in [panel-v2/results.md](panel-v2/results.md).

| | v1 pitch | Founding Pilot |
|---|---:|---:|
| **Buy** | **2 / 20 (10%)** | **7 / 20 (35%)** |
| Calgary buyers only (16) | 2 / 16 | 7 / 16 |
| Downtown Calgary HR leads (8) | 2 | **5** |
| Calgary business-park facilities (5) | 0 | **2** |
| Saskatoon (4) | 0 | 0 (2 said "it's Calgary-only") |
| Public sector / institutional (3) | 0 | 0 |
| Passed on **trust** | 15 | **8** |
| Passed on **need** (no cost to cut) | 3 | 3 |

**Who flipped:** P002, P007, P010, P013, P016. Nobody went from yes to no.

**What moved them:**
- **The small, refundable pool you can approve alone.** P002 and P010 can now approve it from their own budget without going to the CEO.
- **Ride home plus "nothing starts until legal is satisfied".** P007: the $40 ride home "answers his first worry, an employee stranded at 6 p.m."
- **The ESG and stall report.** P013 and P002 want the CO2 numbers, and P007 and P013 want stall data ahead of their lease renewal.

**Which objections dropped and which didn't:**
- **Dropped:** "the pool is too big", "stranded at 6 p.m.", "my team has no time", "what happens to my credit".
- **Did not drop: no reference customer** (P001, P008, P014, P018, P019). Every remaining trust "no" asks for a named employer they can call. Only a real pilot fixes this.
- **Shifted, not gone: liability.** Buyers now say a summary written by Savan isn't enough. They want **their own broker or insurer** to confirm in writing (P001, P003, P020), and **Savan to carry its own liability insurance** (P017, P020). Every buyer who said yes names legal or insurance refusing as what would flip them back to no.
- **Did not drop: no cost to cut.** Offices with a free lot (P004, P005, P009) still see "an estimate of stalls not needed" as no saving. The cost case only works where the employer pays for stalls.
- **New: CO2 method.** P002 and P013 will only use the numbers if Savan shows how CO2 is calculated, so publish the method.

**What this says.** The offer moved the panel, so the offer was part of the problem. The market is also part of it: buyers with a free lot, buyers in Saskatoon and public-sector buyers stayed at 0. **Sell the Founding Pilot to downtown Calgary HR leads with paid parkade stalls** (5 of 8 bought) and to buyers with ESG reporting duties. Make the first pilot the reference. Simulated buyers lean agreeable, so read 35% as an upper bound. The real test is the first real HR lead who has to get the Alberta insurance summary past their own broker.

### Changes to make before the offer goes out
1. Turn the insurance summary into **"reviewed by an Alberta broker"**, and price **Savan's own liability policy** → `/founder-ops`, `/founder-cfo`
2. Write up the **CO2 and stalls method** in one page
3. Keep the offer **Calgary-only** for now. Make a Saskatchewan version only after the first Calgary pilot.
