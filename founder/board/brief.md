# Board brief: Savan

This brief stands on its own. Everything below comes from the founders' own materials (an internal project overview dated Dec 1 2026 and a four-page employer brochure). Figures marked "claimed" or "projected" have no supporting data behind them.

# Savan (savanride.com)

- What it is: an employer-paid commute benefit that matches office employees into shared rides to work, either carpooling with coworkers or riding in a pooled vehicle with a driver Savan arranges.
- Who it is for: corporate offices with hybrid or return-to-office staff, parking pressure and employees who find commuting costly or unreliable (the employer pays; employees ride; some employees drive). Initial markets: Calgary and Saskatoon.
- What it sells, at what price: pay-per-use ride subsidy. The employer picks $5-$10 per completed ride leg, with a per-employee daily cap or a company monthly cap; no signup fee, no monthly minimum. The employee pays the rest (about $3-$7 per leg with a pooled Savan driver). Pilot package: a $5,000 credit pool (up to 1,000 legs at $5). Savan's own fee, driver payout and margin are NOT yet decided.
- Where and how: React Native mobile app plus an employer dashboard (planned). Found through direct employer outreach and events (e.g. Canon Event booth, Calgary, Nov 15 2026). Delivered by coworker drivers or Savan-arranged drivers in 7-9 a.m. / 4-6 p.m. windows.
- Budget and constraints: student-led project (Techstart UCalgary), six-person team led by a product manager. No confirmed pilots, rides, revenue, driver supply, insurance or provider agreement yet. Budget not stated.

## More detail from the founders' materials

**Origin.** Savan narrowed down from "Chetoride", a broader consumer ridesharing idea, to one recurring trip with a known destination (the office), a group of employees who might travel together, and an employer willing to pay part of it.

**Two ride modes.**
- Coworker carpool: an employee already driving offers seats to colleagues on a similar route and gets a contribution per passenger. The plan also allows matching with staff at neighbouring offices ("cross-company carpooling").
- Savan-assigned driver: when no coworker match exists, Savan arranges a driver who picks up several employees, who split the fare. This mode depends on driver supply; who the drivers are, how they are paid, and how they are insured is not settled. One competitor raised the question of commercial insurance for drivers who sign up through an open network.

**Three customers.** Employers (sponsor and pay), riders, drivers. Some employees ride on one day and drive on another.

**The employer's pitch (from the brochure).** Pay only for completed rides; set the subsidy and a cap; credit applies automatically at checkout. Claimed benefits: easier return to office, lower parking demand, Scope 3 emissions reporting for ESG, a more social culture, and commuter benefits that may be tax-deductible in some jurisdictions. Brand line: "Commute with coworkers, covered by your company."

**Worked pricing examples.**
- $10 daily cap split $5 morning / $5 evening; a work-from-home day costs the employer $0.
- A $24 pooled ride with 3 riders = $8 each; with a $5 subsidy each, the employer pays $15 and each employee pays $3.
- Pilot pool: $5,000 covers 1,000 legs at $5, or 500 at $10. A round trip is two legs.

**Projected (not measured) pilot at a 250-person employer** (a June 2026 planning exercise): 150 registrations, 88 active riders, 686 supported office days a month, 1,372 ride legs a month, $6,860 a month in subsidy at $5/leg (more than the $5,000 pool). Also assumed: ~19 parking spaces freed per day, 94% trip completion, 91% on-time, 61% repeat use, 70% route coverage, 4.6/5 satisfaction.

**Brochure claims with no study, baseline or named pilot behind them:** "38% parking demand reduction in beta offices", "62% CO2 reduction per matched pair", "$3,200/yr average employee savings", "1.3 tonnes CO2/month", "commute is the #1 reason employees avoid the office", "1 driver for every ~3 riders".

**Product and team.** Six-person student team (product, engineering, business). React Native app, Django backend, Supabase auth/database, CI via GitHub Actions/Docker/Expo EAS. The pitch describes AI-assisted matching on route direction, timing and detour; the plan is to match the first 20-50 users by hand first. Employer dashboard (Next.js), notifications and mapping are planned; release status unverified. Trip chat avoids sharing phone numbers; company-email verification gates the coworker network. The team explored the Uber API as a possible integration; no agreement exists.

**Go-to-market so far.** Employer outreach centred on Saskatoon; a booth at the Canon Event in Calgary (Nov 15 2026) with a waitlist asking "What's your biggest commuting frustration?" Signup totals unknown. Discovery ideas: interview offices and property managers about parking capacity, current commuter spend, who approves a pilot, what would justify renewal.

**What is not known.** No signed pilot, no completed rides, no revenue, no confirmed driver supply, no insurance policy, no decided Savan fee or driver pay, no market size, no customer acquisition cost.
