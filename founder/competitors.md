# Competitors: Savan

Researched 2026-12-01 from public sources only. Every fact links to its source. Raw rows are in [competitors.csv](competitors.csv).

**The short version.** Nobody sells a *local, hands-on* coworker carpool program in Calgary or Saskatoon. The tools that do exist are either global enterprise software sold as annual licences (Liftango, RideShark, Commutifi), a ride-hail giant's commute feature (Uber for Business), or municipal programs that appear dormant. That is a gap, but it carries a warning: it may be empty because demand is thin, especially in Saskatoon.

## 1. Who is there (sorted by how directly they compete)

| # | Name | Type | Where | Price for the closest item | Their line |
|---|---|---|---|---|---|
| 1 | [Uber for Business: Commute](https://www.uber.com/us/en/business/solutions/commute/) | Direct | Uber runs in [Saskatoon](https://www.uber.com/global/en/r/cities/saskatoon-sk-ca) and Calgary; the **Commute** program's Canadian availability is not confirmed | Employer covers all or part; no public rate. Average UberX in Saskatoon is **~CA$16** to popular destinations | "Daily rides to work made easy" |
| 2 | [Liftango](https://www.liftango.com/corporate-transport) | Direct | Enterprise SaaS (AU/UK/US); no Calgary or Saskatoon client found | Employer licence, UK public band **£12,000–£250,000/yr** ([G-Cloud](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-14/services/634014397819506)); free for riders | "Simplify your employee transport" |
| 3 | [RideShark](https://apps.apple.com/us/app/rideshark/id1476066967) | Direct | Ottawa-based, sells to governments, employers and campuses | Custom quote; no public price | "RideShark is a quick, secure, and personal way to find all your commuting options." |
| 4 | [Commutifi](https://www.translink.ca/rider-guide/travelsmart/translink-for-organizations/commutifi-program) | Direct | In Canada through a TransLink pilot (Metro Vancouver) | Free baseline survey for up to 3,000 employees via TransLink; no public price | "Power your sustainable commuting program" |
| 5 | [City of Calgary / Carpool.ca ride-match](https://www-prd.calgary.ca/content/dam/www/transportation/tp/documents/data/2008/mobility-monitor-jan.pdf) | Direct | Calgary; latest data found is from **2008** (3,000+ registered, 39 employer partners) | Free | none found |
| 6 | [Poparide](https://apps.apple.com/ca/app/poparide/id1045332129) | Indirect | Canada-wide, **city-to-city** trips rather than daily commutes | Driver sets the seat price; app fee "~15%" per a 2019 review | "#1 Carpool App in Canada" |
| 7 | [Calgary Transit](https://transit-prd.calgary.ca/news/calgary-transit-fares-changing-for-2026.html) (incl. [On Demand](https://www.calgary.ca/content/transit/en/home/rider-information/on-demand.html)) | Indirect | Calgary | Adult monthly pass **$126** (2026); single fare $4.00 | none |
| 8 | [Saskatoon Transit Eco Pass](https://www.saskatoon.ca/sites/default/files/TC-TR_EcoPass_Handbill3.5x8.5_PRINT1.pdf) | Indirect | Saskatoon | Employer and City co-fund a monthly pass; USask staff pay [40% off](https://parking.usask.ca/bus/eco-pass.php). 2026 adult price not found | none |
| 9 | [Commuter Challenge](https://commuterchallenge.ca/calgary) | Indirect | Calgary workplaces; [the site](https://www.calgarycommute.ca) still advertises a 2017 event | **$1.00 per employee** | "walk - cycle - take transit - carpool - telework" |
| 10 | Drive alone + paid parking | Substitute | Downtown Calgary and Saskatoon | Calgary city parkades [$140–$420/month](https://www.calgaryparking.com/flexpass) (2026); [JLL average $366/month](https://dailyhive.com/canada/expensive-city-parking-canada), "most expensive monthly parking rate in Canada". Saskatoon [$125–$200+/month](https://www.parksy.com/costs/ca/sk/saskatoon) (third-party site) | none |
| 11 | Informal coworker carpool | Substitute | Any office | A gas split agreed between coworkers | none |
| 12 | Free employer parking / working from home | Substitute | Suburban and hybrid offices | $0 to the employee | none |

**What I could not find.** No Lyft service in Saskatoon was confirmed ([coverage](https://globalnews.ca/news/4926768/uber-ridesharing-saskatoon) says Lyft held back over insurance). I found no current carpool or vanpool program in Saskatoon or Alberta. An older report called Saskatoon rush-hour carpooling ["non-existent"](https://www.planetizen.com/node/46676); it is undated, so treat it with care. [G2's Liftango reviews](https://g2.com/products/liftango-corporate-shared-mobility-platform/reviews) refused the fetch (HTTP 403).

## 2. Price range (cost to the employee of one one-way trip to work)

Monthly prices are converted to one trip assuming **42 one-way trips a month** (21 office days). This is my assumption: a hybrid worker going in 3 days a week would pay more per trip for a monthly pass.

| Option | Per trip |
|---|---|
| Calgary Transit, monthly pass | **$3.00** (lowest) |
| Calgary Transit, single fare | $4.00 |
| Calgary parking, cheapest city parkade ($140/mo), excluding fuel | $3.33 |
| **Savan, employee share after subsidy (from the brief)** | **$3–$7** |
| Calgary parking, JLL average ($366/mo), excluding fuel | $8.71 |
| Calgary parking, top city parkade ($420/mo), excluding fuel | $10.00 |
| UberX in Saskatoon, average | **~$16** (highest) |

**Low $3.00 · median ≈ $6.36 (the six options other than Savan) · high ≈ $16.** For the employee, Savan's share sits inside the transit-to-parking band, not below it. For the employer, the only public platform price is Liftango's £12k–£250k/yr licence band, against Savan's pay-per-leg model with no minimum.

## 3. Positioning map

Axes: **how much the service owns the outcome** (software only ← → runs the rides and guarantees the trip) × **how local it is** (global/generic ↓ ↑ Calgary/Saskatoon specific).

```
                         LOCAL (Calgary / Saskatoon)
                                   ^
   Commuter Challenge ($1/emp)     |        [ EMPTY: local, managed
   Carpool.ca / City ride-match    |          coworker carpool with a
   (dormant since ~2008)           |          guaranteed ride home ]
   Saskatoon Eco Pass              |   Calgary Transit / On Demand
                                   |
  SOFTWARE ONLY  <-----------------+----------------->  RUNS THE RIDE
                                   |
   RideShark                       |                    Uber for Business
   Commutifi                       |                    (rides, not carpools)
   Liftango (licence; carpool +    |  Poparide (intercity,
   shuttles)                       |  peer-to-peer)
                                   v
                          GLOBAL / GENERIC
```

## 4. What their customers complain about (ranked)

B2B commute platforms have very few public reviews, so most evidence comes from consumer carpool apps (Poparide, Liftango's rider app). Every theme is **thin** in the sense that matters: none comes from a Calgary or Saskatoon commuter using a workplace program.

1. **No support when something goes wrong.** 3 reviews.
   - "There is no customer service experience on the application at all." ([Poparide, App Store](https://apps.apple.com/ca/app/poparide/id1045332129), 2025)
   - "They don't have proper customer support only they do AI chat which take 24hr to get a reply" ([Poparide, Trustpilot, 1★](https://www.trustpilot.com/review/www.poparide.com), Oct 2026)
2. **Drivers cancel or don't show, and the rider is stranded.** 3 reviews.
   - "drivers can cancel on you last minute so then for you to get another driver it will be extreay difficult" ([Poparide, App Store](https://apps.apple.com/ca/app/poparide/id1045332129), 2025)
   - "There is no punishment for drivers claiming to accept passengers only to deny for no reason at the last minute." ([Poparide, Trustpilot, 1★](https://www.trustpilot.com/review/www.poparide.com), Nov 2026)
   - A Moose Jaw→Saskatoon rider was not picked up and still charged ([Trustpilot](https://ca.trustpilot.com/review/www.poparide.com?page=7)).
3. **Fees creep up.** 3 reviews.
   - "the recent significant increase in booking fees is disappointing and makes rides less affordable." ([Poparide, Trustpilot, 4★](https://www.trustpilot.com/review/www.poparide.com), Nov 2026)
   - "The fees seem pretty high though. App fees are ~15%," ([Poparide, App Store, driver](https://apps.apple.com/ca/app/poparide/id1045332129), 2019)
4. **Nobody to match with: the network is empty.** 2 reviews, *thin*, but it goes straight at the core risk.
   - "The app has literally no offer/demand." ([Liftango, App Store AU](https://apps.apple.com/au/app/liftango/id1130634312), 2020)
   - "There is no option to just look at the rides available so you are not able to be flexible with when you leave" ([Liftango, App Store AU](https://apps.apple.com/au/app/liftango/id1130634312), 2020)
5. **Repeat-trip features break.** 1 review, *thin*.
   - "For the last 6 months the button no longer works" (repeat ride, [Liftango, App Store AU](https://apps.apple.com/au/app/liftango/id1130634312), 2023). Liftango's rider app rates **2.9/5 from 32 ratings**.

## 5. The gap

**A local, operated coworker carpool program for one Calgary site, sold to the employer with a guaranteed ride home.** Here is the evidence:

- **No one local is running this.** Calgary's municipal ride-match shows no data newer than 2008, and its commute site still advertises a 2017 event. Saskatoon has a transit pass program (Eco Pass) but no carpool program was found.
- **The global platforms sell software, not outcomes.** Liftango, RideShark and Commutifi are licence- or quote-priced and leave the employer to run the program. The complaints they get are an empty network (#4) and nobody helping (#1). A team that hand-matches the first riders and answers the phone is a different product.
- **Stranding is the top fear across carpool apps (#2)**, and none of the local options promises a way home. Toronto's [Smart Commute](https://www.toronto.ca/services-payments/water-environment/live-green-toronto/smart-commute-toronto/) and [GoManitoba](https://greenactioncentre.ca/wp-content/uploads/2023/02/GoManitoba-NEW-info-sheet.pdf) include an Emergency Ride Home, so buyers elsewhere already expect one. This matches the board's top condition.
- **Downtown Calgary parking is real pain**: the [JLL average of $366/month](https://dailyhive.com/canada/expensive-city-parking-canada) is the highest in Canada. Saskatoon's $125–$200 is much milder. **The evidence points to downtown Calgary before Saskatoon**, which reverses the order in which Savan has done outreach so far.
- **Pay-per-leg with no minimum** is unusual against licence pricing (Liftango starts at £12k/yr in its public band). That makes a pilot an easy yes, but it is also why the board asked what Savan itself earns.

**Where the gap is weak.** It may be empty for a reason. Carpool apps keep hitting empty networks, Saskatoon carpooling was once reported as "non-existent", and suburban offices with free parking (substitute #12) feel no pain at all. `/founder-consumer` needs to test whether employees at a downtown Calgary site actually want to ride together.

## 6. The threat: who could copy this fastest

1. **Uber for Business.** It already bills employers, caps spend by time and place, and operates in both cities. Turning on Commute in Canada with pooled rides would match Savan's "Savan driver" mode overnight, with far more supply. **Do not compete on that mode.**
2. **Liftango or RideShark through a city or a large employer.** Both already have carpool matching, employer dashboards and emissions reporting. One municipal partnership in Calgary (as Commutifi did with TransLink) would bring them to Savan's buyers with a finished product. Savan's defence is the local operation and density at its first sites, not the software.
3. **Poparide.** It has Canadian carpool supply, payments and brand, but on intercity trips. A commute product is a plausible extension; nothing found shows it is planned.
