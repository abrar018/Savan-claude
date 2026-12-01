# Pricing: Savan

Set 2026-12-01 from the employer buyer panel (20 simulated HR, facilities and finance leads), the competitor map, and the board's conditions. The curve is in [pricing-curve.md](pricing-curve.md).

**Read this first.** What the panel priced is **what the employer pays per completed one-way employee trip**. Today that whole amount is a subsidy toward the fare, and **Savan's own fee is undecided**. So this file fixes the price the employer sees, but **not Savan's margin: `/founder-cfo` has not run yet** (there is no `numbers.json`). Every margin figure below is marked as open.

## 1. The price

**$6 per completed one-way trip, all-in to the employer.** One number, no separate platform fee. Out of the $6, Savan keeps a fee and passes the rest toward the fare (the employee pays the remainder of the fare, as today). `/founder-cfo` sets the split.

Why $6:

- **It sits low in the acceptable range.** The panel's range is **$2.02 to $9.00**. The point where as many buyers call it a bargain as call it expensive is **$4.03**. The median "getting expensive" answer is **$8**, and the median "too expensive" is **$12**. $6 is above the bargain point and clearly below "getting expensive", so it leaves room for Savan's fee without crossing a price line.
- **It is below the cost of the parking it replaces.** A downtown Calgary stall averages [$366/month](https://dailyhive.com/canada/expensive-city-parking-canada). That is **$8.71 per one-way trip** for an employee in the office 21 days a month, and **about $14** for a hybrid employee in 3 days a week (~13 days). $6 a trip is cheaper than a stall *only if the employer actually gives stalls up*. That is the cost case the panel asked for (§5).
- **It is below what the global platforms charge in total.** Liftango's public UK band starts at [£12,000/yr](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-14/services/634014397819506). At $6 a trip, a pilot costs the employer what is actually used, with no licence.
- **Drop the $10 option from the brochure.** The current $5–$10 range goes past the panel's $9.00 ceiling. **Trim the top end to $8 per trip.**
- **Margin at $6: unknown.** The fee split, the driver payout, payment processing, insurance and the cost of a guaranteed ride home all have to come out of the $6 → `/founder-cfo`.

## 2. The ladder

| Rung | What the employer gets | Price | Reason to step up |
|---|---|---|---|
| **Pilot** | One team or floor, 8 weeks, coworker carpool only, guaranteed ride home, unused credit refunded, cancel any month | $6 per trip from a **$1,500 credit pool** (250 trips) | The panel asked for "a smaller pilot (say $1,000) I can cancel any month"; the $5,000 pool was too big for most to approve alone |
| **Site program** | Whole office, monthly report of rides, employees using it, and an estimate of **stalls freed and CO2 avoided**, with a support contact | $6 per trip, monthly cap set by the employer | The pilot's numbers are what HR needs to show finance; the report is what ESG leads asked for |
| **Site + lease case** | Everything above, plus a parking analysis Savan prepares ahead of the employer's parkade lease renewal: how many stalls can be dropped and what that saves | $6 per trip **+ a per-site monthly fee** (amount open → `/founder-cfo`, `/founder-offer`) | Ties Savan's revenue to the outcome buyers care about (stalls cut), which the board's Offers lens asked for |

## 3. The opening offer: Founding pilot (ends 2027-03-31)

For the **first three Calgary employers that sign a pilot by March 31, 2027**:

- the guaranteed ride home is included (Savan pays the cab if a carpool falls through), and
- unused credit is refunded in full when the pilot ends.

**This is not a discount**, so it doesn't teach buyers to wait for one. The per-trip price stays $6. It answers the two fears that came up most ("stranded at 6 p.m.", "what happens to my credits if the company folds"). The cap of three and the end date are real: Savan cannot run more than a few hand-matched pilots at once.

**Cost warning:** the guaranteed ride home is a real cost per failed trip, and it comes out of Savan's share of the $6. `/founder-cfo` must say how many rescue rides a pilot can afford before this goes below cost.

## 4. What to test with real buyers

Two all-in prices inside the range: **$6 vs $8 per completed trip.**

- **How:** a one-page pilot proposal in two versions, identical except for the price. Send each to half of the HR and facilities contacts from the Canon Event and outreach list. Measure who books a follow-up call. Also measure whether anyone mentions the price at all; the panel suggests they won't until trust is solved.
- **Before the test:** the insurance and driver-screening one-pager must exist (see §5). Without it, the panel says nobody gets to the price.
- **Bigger test:** the per-site fee (rung 3). Ask the two or three warmest leads: "Would you pay $X a month for a stall-reduction analysis before your lease renewal?" and note the answer word for word.

## 5. The panel's price objections, verbatim

Simulated buyers, not testimonials. These go to `/founder-offer` and `/founder-marketing` to answer.

1. **"It's new spend, not a saving."** *"This is one more cost stacked on parking we already pay for. Unless it lets me cut stalls in the lease renegotiation, I can't show a saving"* (P004)
2. **"Finance will ask why we pay twice."** *"finance will ask why we're paying this on top of the transit passes and parking we already cover."* (P016)
3. **"The tax admin isn't worth a few dollars a trip."** *"an employer paying part of an employee's commute is a taxable benefit in Canada, so I'd have to set up payroll reporting for a few dollars a trip."* (P005; whether that is true needs checking → `/founder-ops`)

**Worth knowing:** 15 of the 18 who passed did so on **trust** (insurance, liability, driver screening, data, whether Savan will survive), not on price. Price comes up only once trust is settled.
