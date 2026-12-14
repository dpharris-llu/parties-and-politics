# Parties and Politics — Design Document

Draft 4 · 14 December 2026 · stages 1–4 built

Parties and Politics is an endless, month-by-month domestic strategy game: you steer a
fictional 50-state republic toward a country where every region and community can thrive.
It is a separate game from Geopolitics and shares no code or save format with it.

---

## 1. Vision and player role

You are the **Arbiter**: a trusted, nonpartisan negotiator. You hold no office, cast no vote
and sign nothing. Congress, the President, the courts and the 50 states act on their own each
month under the real constitutional rules. Your only lever is influence:

- **Trust** with each party and each governor, earned by keeping your word and spent to get
  people to the table.
- **Convening**: bringing leaders together on an issue so a deal becomes possible.
- **Compromise and bundling**: proposing amendments to bills, or packaging two bills so each
  side gets something.
- **Public appeals**: going over leaders' heads to the public; powerful, but repeated use
  reads as partisan and burns trust.
- **Mediation**: stepping into crises (strikes, disasters, shutdowns, unrest) to de-escalate.

Good play should feel like real coalition building: you rarely get your first choice, timing
around elections matters, and lifting the weakest states is worth more than polishing the
strongest.

---

## 2. Map and people

Every game generates a new continent from a seed, divided into exactly 50 fictional states
grouped into 7 regions. The same seed always produces the same map, so a game can be replayed
or shared.

### Continent generation (stage 1 — built)

1. **Landmass**: layered value noise, domain warping and an elliptical falloff produce one
   large continent on a 240 × 150 cell grid, with a ragged coastline, bays, inland lakes and a
   few offshore islands.
2. **Terrain**: a major western mountain range, an older eastern range, elevation, moisture
   (wetter in the east, rain shadow east of the western range) and temperature (colder north)
   give plains, dry plains, desert, forest, wetland, hills, mountains and peaks. Rivers drain
   downhill to the sea or lakes (priority-flood drainage with flow accumulation).
3. **States**: 50 seed points are placed with spacing rules — denser where land is
   attractive (coasts, rivers, moist lowlands), sparser in mountains and deserts. States then
   grow outward with weighted costs: mountains and major rivers slow growth and become natural
   borders. In the dry interior some states use "survey" growth that produces straight-line
   borders, as in the real West.
4. **Regions**: states are grouped into 7 contiguous, roughly balanced regions, each named for
   its position and dominant landscape (for example "Northeastern Seaboard", "Western Ranges").
5. **Character**: each state's terrain, coast access, rivers and latitude set its economy mix
   and its communities; population is then assigned (about 331 million in total, from roughly
   0.6 to 39 million per state).
6. **Names**: each state is named after a real city from around the world (outside the US),
   drawn at random from a pool of about 170 (for example Lisbon, Nairobi, Kyoto, Lima).
   Capitals, regions and the country get generated names.
7. **Federal city**: a capital district (3 electoral votes, no senators or voting House
   member) is placed on the coast of the most populous region.

### What every state carries

- Geography: area, coast or inland, terrain shares, region, capital.
- Population, density and urban share; House seats follow from population.
- Economy mix: farming, industry, energy and mining, services and finance, tourism.
- A community mix (shares adding to 100%) drawn from the eight communities below.
- Governor (party, next election, trust in you), legislature seats and control, two senators,
  a House delegation, statewide party support, and the six gauges.

### Communities

Each community weighs the seven issue areas differently, which is where trade-offs between
states come from. Weight 3 = defining issue, 1 = minor.

| Community | Where it lives | Economy | Econ | Health | Educ | Security | Environ | Rights | Taxes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Harbor Cities | Large coastal metros | Finance, trade, services | 2 | 2 | 2 | 1 | 3 | 3 | 1 |
| Heartland Farms | Plains and river valleys | Grain, livestock | 3 | 1 | 1 | 1 | 2 | 1 | 2 |
| Mill Towns | Inland rivers and lakes | Manufacturing | 3 | 2 | 1 | 2 | 1 | 1 | 2 |
| Frontier Range | Mountains and high desert | Ranching, land use | 2 | 1 | 1 | 2 | 1 | 2 | 3 |
| Sunbelt Suburbs | Warm, fast-growing metros | Construction, services | 2 | 2 | 3 | 2 | 1 | 1 | 3 |
| Delta Parishes | Southern lowlands and coast | Fishing, ports, small farms | 3 | 3 | 2 | 1 | 2 | 2 | 1 |
| Campus Corridors | University and tech towns | Research, software | 2 | 2 | 3 | 1 | 2 | 3 | 1 |
| Timber and Mine Hills | Forested uplands | Logging, coal, minerals | 3 | 2 | 1 | 1 | 1 | 1 | 2 |

Communities also lean toward particular parties, so a state's politics follows from its
community mix rather than being assigned directly.

---

## 3. Political system

### The starting government (stage 2 — built)

The game begins the month after a simulated general election, generated from the seed:

- **Votes**: each community has a typical party split; a state's vote is its community mix,
  plus a regional tilt and a state tilt. The national vote is centred between the two big
  parties, then given a small random national mood.
- **House**: each state's seats are split into districts from most rural to most urban, each
  with its own community mix; about 1 in 4 districts has a strong local minor-party candidate.
  Plurality wins.
- **Senate**: each state's two seats sit in different classes (33/34/33 seats), up in
  November of Years 2, 4 and 6. Minor parties are squeezed in statewide races.
- **President**: the Electoral College is tallied state by state (minor parties squeezed hardest);
  the result always produces a 270+ winner. The President may be in a first or second term.
- **Governors**: about 72% are up in November of Year 2, the rest in Year 4. **Legislatures**:
  seat shares exaggerate the vote (winner's bonus); all are up in Year 2.
- **Leadership**: if no party has a majority, the largest party forms a coalition with the
  nearest minor parties by issue positions. The Speaker, minority leaders and Senate leaders are
  drawn from the right parties.
- **Supreme Court**: 9 justices with ages, appointing party and a leaning from "broad" (upholds
  national programs and rights claims) to "restrained" (sides with state power); one is a swing
  justice and one is Chief.
- **Gauges** start from each state's wealth, urban share, economy and communities (for example,
  Delta Parishes and Timber and Mine Hills states start lower on health; campus-heavy states
  higher on education; lopsided one-party states lower on trust). Starting national Wellbeing is
  typically 47–50, with about 5 of 50 states above 60.

The simulation follows the real US Constitution and the main Senate rules. The game starts in
January of Year 1 with a newly elected President and Congress taking office.

| Institution | Size and selection | Term and timing | Key rules in the game |
| --- | --- | --- | --- |
| House | 435 seats, apportioned by population (Huntington–Hill, minimum 1 per state) | All seats every 24 months (November of even years) | Simple majority; Speaker sets the agenda; originates tax and spending bills |
| Senate | 2 per state, 100 total | 6-year terms; one class of about 33 elected every 24 months | Simple majority, but 60 votes to end a filibuster; Vice President breaks ties; confirms justices and cabinet |
| President | Electoral College: House seats + 2 per state + 3 for the federal city = 538; 270 to win | Every 48 months; two-term limit | Signs or vetoes; proposes the budget; nominates justices; executive orders that courts may strike down |
| No Electoral College majority | House picks the President, one vote per state delegation | Rare, possible with five parties | Senate picks the Vice President |
| Supreme Court | 9 justices, appointed for life | Vacancies from retirement or death (age-based monthly chance) | Nomination, hearing and Senate vote (simple majority); rules on challenges to federal and state laws |
| Governors and legislatures | One each per state | 4-year governor terms, staggered; legislatures every 24 months | Set state policy on schools, policing, health delivery, roads; draw House districts after each census |
| Census | National count | Every 120 months | Re-apportions House seats and electoral votes |

**Lawmaking**

- A bill becomes law after passing both chambers in identical form and being signed, or after
  a veto is overridden by two-thirds of both chambers.
- A bill left unsigned for the month becomes law, except at the end of a Congress, when it
  dies (pocket veto).
- Bills not passed by the end of a 2-year Congress expire.

**Budget**

- The fiscal year starts in October. The President proposes a budget in February; Congress
  must pass appropriations by September 30.
- Failure means a continuing resolution if leaders agree, or a shutdown that lowers
  Happiness, Safety and Trust each month it lasts.
- Deficits add to national debt; interest costs then squeeze later budgets.

**Amendments**: proposed by two-thirds of both chambers, then ratified by three-quarters of
state legislatures (38 of 50) within 7 years; each legislature votes on its own timetable.

**Division of powers**

- Federal levers: taxes, national programs, interstate commerce, defence, grants to states
  (with or without conditions).
- State levers: schools, policing, health delivery, land use, election administration,
  district maps.
- Federal laws reaching into state powers can be challenged; the Court's balance decides
  whether they stand. Unfunded mandates cost governor trust.

**Redistricting**: after each census, each legislature draws its House map. A one-party
legislature may gerrymander, shifting seats but lowering that state's Trust (fair
representation). An independent commission, which you can broker, does the opposite.

---

## 4. Parties and issues

Five fictional parties compete. Their names and platforms are fixed and the same in every game.
The Commonwealth and Homestead parties start dominant. Because seats are won by plurality, the
two of them usually hold about 95% of House seats; the three smaller parties start with a
handful of House seats (mostly Forge), the odd senator or governor, and larger shares of the
vote. They matter most when a chamber is close and they hold the balance. They can grow or
fade with events.

| Party (letter) | Start strength | Platform in one line | Strongest communities |
| --- | --- | --- | --- |
| Commonwealth Party (C) | Dominant | Public investment, universal health coverage, civil rights | Harbor Cities, Campus Corridors, Delta Parishes |
| Homestead Party (H) | Dominant | Low taxes, local control, public safety, energy production | Heartland Farms, Frontier Range, Sunbelt Suburbs |
| Forge Party (F) | Minor, regional | Protect industry and jobs, worker health care, trade limits | Mill Towns, Timber and Mine Hills |
| Verdant Party (V) | Minor | Climate action, conservation, clean energy, transit | Campus Corridors, Harbor Cities |
| Concord Party (K) | Minor | Balanced budgets, clean government, election reform | Sunbelt Suburbs, Campus Corridors |

Starting positions on each issue, from −2 to +2:

| Issue (−2 ↔ +2) | C | H | F | V | K |
| --- | --- | --- | --- | --- | --- |
| Economy (markets first ↔ public investment) | +1.5 | −1.5 | +2 | +1 | −0.5 |
| Healthcare (private choice ↔ public coverage) | +2 | −1.5 | +1 | +1.5 | 0 |
| Education (local control ↔ national funding) | +1.5 | −1.5 | 0 | +1 | +0.5 |
| Security (prevention ↔ enforcement) | −0.5 | +1.5 | +1 | −1 | 0 |
| Environment (growth first ↔ strong protection) | +1.5 | −1.5 | −1 | +2 | +0.5 |
| Rights (local norms ↔ federal protections) | +2 | −1 | −0.5 | +1.5 | +0.5 |
| Taxes (lower taxes ↔ fund programs) | +1 | −2 | 0 | +1 | −1 |

Each party has a position on every issue, a leader in each chamber, a
discipline level (how often members vote with leadership), and a separate trust meter with
you. Minor parties can hold the balance in a close chamber.

### Issue areas and trade-offs

Each issue has a set of federal policies; each policy moves gauges by state according to the
state's economy and communities. No policy helps everywhere.

| Issue | Example policy | Gains | Costs |
| --- | --- | --- | --- |
| Economy | Infrastructure program | Wealth and Happiness in inland and rural states; jobs in Mill Towns | Debt; slow to build (years) |
| Economy | Tariffs on manufactured imports | Mill Towns, Timber and Mine Hills | Prices rise; Harbor Cities and farm exports lose |
| Healthcare | Public coverage option | Health in poorer states, Delta Parishes | Taxes rise; Homestead trust falls |
| Healthcare | Rural clinic grants | Health in Frontier and Heartland states | Smaller effect per dollar in cities |
| Education | Teacher pay grants to states | Education in low-scoring states, over years | Federal strings anger some governors |
| Education | College tuition aid | Campus Corridors, Sunbelt Suburbs | Cost; little gain in rural states |
| Security | Police and courts funding | Safety, within months | Trust falls in communities that see over-policing |
| Security | Community violence programs | Safety and Trust in cities | Slower effect; Homestead skeptical |
| Environment | Carbon fee with dividend | Long-run Health; coasts | Energy and mining states lose Wealth now |
| Environment | Disaster resilience fund | Coastal and Delta states during storms | Cost; inland states see little |
| Rights | Voting access act | Trust, fair representation | Federal–state conflict; court challenges |
| Rights | Religious and speech protections | Trust in rural communities | Some urban groups feel excluded |
| Taxes | Broad tax cut | Wealth and Happiness quickly | Debt; services cut later |
| Taxes | Top-bracket increase | Funds programs; wealth gap narrows | Wealthiest in Harbor Cities move money out |

The full game will have 4 to 6 policies per issue, each with a level (for example a tax rate
or funding amount), so compromises can split the difference.

---

## 5. Player actions and trust economy

You get 3 action points (AP) per month. Trust is tracked 0–100 with each of the 5 parties and
each of the 50 governors, plus a national Public Standing meter.

| Action | AP | What it does | Trust effect |
| --- | --- | --- | --- |
| Convene talks | 1 | Brings parties (or governors) together on one issue; raises the chance a related bill moves | Small gain with attendees if talks are fair |
| Propose compromise | 1 | Amends a pending bill (change a level, add a state carve-out or a sunset date); shows predicted support before you commit | Gain with sides that win something; loss if you promised support you can't deliver |
| Bundle bills | 2 | Ties two pending bills into one package so each side gets a priority | Gain if it passes; loss with both if it fails |
| Broker a governors' compact | 2 | Multi-state agreement on a state-power issue (water, policing standards, school funding) | Gain with participating governors |
| Public appeal | 1 | Rallies opinion in chosen states for or against a bill; strong short-term effect | Costs trust with the side you oppose; each use within 6 months of the last costs more and lowers Public Standing |
| Mediate crisis | 1–2 | Handles a strike, shutdown, disaster dispute or unrest; lowers its harm | Large gain if it works, loss if it fails |
| Back-channel meeting | 1 | Private talk with one leader or governor: learn their real red lines and price | Small gain; no public effect |
| Keep a promise | 0 | Automatic: delivering what you said in a deal | Steady gain; broken promises cost about three times as much |

Rules that shape play:

- Leaders attend talks only if their trust in you is above about 30; below 15 they publicly
  criticise you.
- Trust drifts slowly toward 50, so old grudges and favours fade.
- Being seen to favour one party lowers trust with the others.
- In the 3 months before an election, parties take fewer risks and compromises cost more.
- Public Standing above 70 unlocks a once-a-term national address; below 30, appeals stop
  working.

---

### Lawmaking and the Arbiter (stage 4 — built)

**Policies.** 14 national policies, two for each issue area. Each one shifts gauge targets in
each state according to that state's communities and economy, phases in over months
(4 to 48), and costs (or saves) a share of national output each year:

| Issue | Policies |
| --- | --- |
| Economy | Infrastructure program · Tariffs on manufactured imports |
| Health | Public coverage option · Rural clinic grants |
| Education | Teacher pay grants to states* · College tuition aid |
| Security | Police and courts funding · Community violence programs |
| Environment | Carbon fee with dividend · Disaster resilience fund (cuts storm, flood, fire, quake and ice-storm harm by 40%) |
| Rights | Voting access act* · Religious and speech protections |
| Taxes | Broad tax cut† · Top-bracket tax increase† |

\* Reaches into state powers: states sue after 4 months, and the Supreme Court rules at 10
months; a court with a restrained majority is more likely to strike it down.
† Budget reconciliation: needs only 51 votes in the Senate (no filibuster).

**How a bill moves.** Majority leaders and the President introduce bills their party favours
(and repeals of laws they oppose), keeping about four in play. Each month a bill can move one
step: House floor (218), Senate (60 to end a filibuster, or 51 for tax bills; the Vice
President breaks 50–50 ties), the President (sign or veto), then an override vote (290 and 67).
A bill dies if the Speaker or majority leader never schedules it within 8 months, after a House
defeat, or after three failed Senate votes.

**How members vote.** Each of the 535 members weighs their party's position on the bill, how
the bill affects their own state, any talks you convened, any appeal you made, and a personal
lean. So a policy that helps rural states picks up rural votes across party lines.

**The budget.** The President sends a budget each February. It must pass by 30 September.
Otherwise Congress passes a stopgap at last year's levels (less likely when polarization is
high), or the government shuts down. A shutdown lowers Happiness, Trust, Safety and Wealth in
every state, and the damage grows each month, until a budget passes. Opposition resistance
softens as the deadline nears and during a shutdown. Four on-time budgets in a row earn
*Balanced books*.

**Debt.** The deficit is 3.5% of output plus the cost of laws in force. Growth erodes the debt
ratio, so with no new laws the debt settles near 100% of output. Debt above 100% drags on
Wealth in every state.

**The Arbiter's actions (3 a month).**

| Action | Cost | Effect |
| --- | --- | --- |
| Convene talks | 1 | Parties with trust 30+ attend. For 2 months their members lean toward yes (more when trust is high), and leaders bring the bill to a vote. |
| Compromise | 1 | Scale back by 30% (for the budget: trim spending), exempt the 10 hardest-hit states, or add a 4-year sunset. Shows the expected House and Senate counts before you choose. |
| Public appeal | 1 | For or against a bill. Moves wavering members for 2 months. Costs trust with parties on the other side; a second appeal within 6 months is weaker and costs more Public Standing. |
| Bundle | 2 | Ties two bills into one package that starts again in the House. If 3+ parties back it and it passes: *Grand bargain* (+500). |
| Ask a party to introduce a bill | 1 | Any policy (or a repeal), sponsored by a party that favours it and trusts you 40+. |
| Mediate a crisis | 1 | For strikes, protests, closures, disasters, outbreaks and similar. The chance depends on the governor's trust in you and your Public Standing. Success halves the harm, shortens the crisis, and raises the governor's trust (+6); failure lowers it (−3). |
| Meet privately | 1 | Exact whip counts for every bill this month (otherwise you see a range) and +2 trust with that party. |
| Governors' compact | 2 | A region's governors who trust you (40+) join a 2-year program on schools, public safety, jobs or health. |

**Trust.** When a bill you worked on passes, trust rises with the parties that wanted it and
falls slightly with those that opposed it, and Public Standing rises. When it fails, the
parties you were helping lose a little trust in you. Party trust drifts toward 50, governor
trust toward 50, and Public Standing toward 60. If one party gets more than 45% of your help
over a year, the other parties' trust slips.

## 6. Measures, scoring and milestones

Each state has six gauges from 0 to 100. Each gauge moves toward a target set by policy and
conditions, at its own speed, so a health law shows little for years and then keeps paying off.

| Gauge | What it reflects | Speed of change | Main drivers |
| --- | --- | --- | --- |
| Safety | Crime, disorder, disaster readiness | Months (half the gap closes in about 4 months) | Policing and prevention, unrest, disasters |
| Happiness | Mood, jobs, cost of living | Months (about 4) | Wealth trend, taxes, shutdowns, events |
| Wealth | Income, jobs, business health | 1–2 years | Economy policies, trade, infrastructure, energy prices |
| Health | Life expectancy, coverage, access | 5–10 years | Coverage, clinics, environment, wealth |
| Education | School and college outcomes | 5–10 years | School funding, teacher pay, tuition aid, wealth |
| Trust and Cohesion | Polarization, faith in institutions, fair representation | 6–12 months | Gridlock, shutdowns, gerrymanders, broken deals, unrest, bipartisan wins |

**State score** = the average of the six gauges, with any gauge under 40 counted double (a
state cannot thrive while one area is failing).

**National Wellbeing** (gap-weighted):

```
W = Σ wᵢ·Sᵢ / Σ wᵢ,   wᵢ = ((110 − Sᵢ) / 50)²
```

S is a state's score. Every state counts equally regardless of population, and a state at 30
counts about 7 times as much as a state at 80, so lifting the bottom moves the national score
most.

**Low trust consequences**

- Under 40: gridlock; party discipline hardens and compromises need more trust.
- Under 30: protests; Happiness and Safety fall, governors resist federal programs.
- Under 20: unrest events that need mediation, and a chance of a constitutional crisis (for
  example a refusal to certify election results).

**Score and milestones**: the score rises each month by Wellbeing (0–100). Milestones add
bonuses and are recorded in the chronicle.

| Milestone | Condition | Bonus |
| --- | --- | --- |
| No one left behind | Every state's score above 60 for a full presidential term (48 months) | 5,000 |
| Floor raised | Lowest state score above 50 | 1,000 |
| Healthy republic | Every state's Health above 60 | 2,000 |
| Learning nation | Every state's Education above 60 | 2,000 |
| Trust restored | National Trust above 65 for 24 months | 2,000 |
| Grand bargain | A bundle passes with support from at least 3 parties | 500 each |
| Amendment ratified | Any amendment reaches 38 states | 1,500 |
| Smooth transfer | Peaceful change of the President's party with national Trust above 50 | 750 |
| Balanced books | Budget passed on time 4 years in a row | 1,000 |

---

## 7. Turn loop

One turn is one month: you act first, then every institution acts by the rules, then the world
updates and the chronicle records what happened.

1. **Briefing**: month and year, deadlines (budget, elections, ratification windows), pending
   bills with predicted votes, crises, trust changes.
2. **Your actions**: spend up to 3 AP.
3. **Congress**: leaders pick bills to advance; committees, floor votes, filibuster and cloture.
4. **President**: signs, vetoes or lets bills sit; budget in February; executive orders; Court
   nominations.
5. **Courts**: hear challenges to new laws and orders; rulings land months later.
6. **States**: governors and legislatures set state policy, accept or refuse federal grants,
   ratify amendments, redraw maps after a census.
7. **Events**: seeded regional events — storms, droughts, plant closures, booms, scandals,
   strikes, protests.
8. **Gauges update** at their own speeds; Wellbeing and score update.
9. **Elections (when due)**: November of even years — House, one Senate class, some governors
   and legislatures; every fourth year the President. New members take office in January.
10. **Chronicle and autosave**.

A typical month takes 1–2 minutes; a full presidential term about an hour.

---

### Turn engine (stage 3 — built)

- **Gauge movement**: each month every gauge moves part of the way toward its target. Months
  for half the gap to close: Happiness and Safety 4, Trust 6, Wealth 10, Health and Education
  40. A little random noise is added.
- **Targets** start at each state's starting values and shift with:
  - the national business cycle (states heavy in industry, tourism and services feel it most);
  - energy and farm prices (energy and farm states gain when prices are high);
  - knock-on effects: Wealth lifts Happiness, Health and Education; Safety lifts Happiness;
    Happiness lifts Trust;
  - national polarization (drifts upward faster under divided government) lowers Trust;
  - events.
- **Events**: 19 seeded event types, about 1.3 a month nationwide. Harmful: hurricanes (named,
  coastal, June–November), floods, droughts, wildfires, ice storms, earthquakes, plant closures,
  strikes, protests (more likely when Trust is low), governor scandals, outbreaks, crime waves,
  rural hospital closures, teacher shortages. Helpful: new investment, energy booms, tech
  clusters, record harvests, tourist seasons. Some spread to neighbouring states. Each lasts
  2–30 months, hits hardest in its first third, then fades.
- **National**: recessions and recoveries, energy price shocks, the President's approval
  (driven by happiness, the economy and a fading honeymoon).
- **Score**: National Wellbeing is added each month; milestones that need only the gauges are
  live (Floor raised, Healthy republic, Learning nation, Trust restored, No one left behind).
- **Briefing**: what happened this month, what is still in effect, the five lowest states, and
  what is ahead. A January "year in review" goes to the chronicle.
- **Temporary pause**: until elections exist (stage 5), the game pauses in October, Year 2. With
  nobody intervening, Wellbeing drifts slightly downward, leaving room for the Arbiter.

## 8. Tech, platform and save format

- One self-contained `index.html` (vanilla JavaScript, no libraries, no network calls), hosted
  on GitHub Pages, tuned for iPad Safari in landscape.
- **Rendering**: canvas at device pixel ratio; smoothed state borders and coastline built from
  the cell grid; panels in plain HTML.
- **Input**: tap only. Tapping a state selects it; nothing depends on hover. Buttons at least
  44 points tall. Pinch-zoom, drag and +/− buttons are extras, never required (every state can
  also be picked from the list on the Nation tab).
- **Layout**: map on the left, tabbed side panel on the right; stacks in portrait.
- **Seeded generation**: mulberry32 random generator; the seed shows on screen, can be typed
  in, and can be passed in the URL (`?seed=...`).
- **Autosave**: to the browser's local storage after every change (every turn once the turn
  engine exists).
- **Chronicle**: a dated log of laws, elections, rulings, crises, actions and milestones.
- **Copy full save**: one button copies the whole game as JSON text for pasting into a chat; a
  Load box takes it back. The map is regenerated from the seed, so it is not stored.
- **Save format** (version 2): `{ "game": "parties-and-politics", "version": 2, "build", "seed",
  "engine": { month, rng, econ, approval, score, events, milestones, history, ap, trust,
  standing, bills, laws, debt, funded, shutdown, compacts, arbRng, states: [gauges, score
  history, governor trust] }, "chronicle", "summary" }`. The map and starting politics regenerate from the
  seed; everything that changes during play is stored, including the random-number state, so a
  loaded game continues exactly as it would have.

---

## 9. Build plan

Each stage is playable on GitHub Pages before the next begins.

1. **Map of 50 states** *(built)*: seeded continent, terrain, rivers, 50 states, 7
   regions, names, population, economy and communities; tap a state to see its profile; map
   modes; House seats and electoral votes per state; new map and seed entry; copy/load save.
2. **People and parties** *(built)*: party support by community, governors, legislatures, the
   starting Congress, President and Court; the six gauges with starting values; Politics and
   Wellbeing map views; Capitol tab.
3. **Turn engine** *(built)*: monthly loop, gauges at their speeds, events, economy, approval,
   Wellbeing and score, milestones, Briefing tab, chronicle.
4. **Lawmaking and the Arbiter** *(built)*: 14 policies, bills, votes by every member,
   filibuster, veto and override, annual budget, stopgaps and shutdowns, debt, court
   challenges; action points, party and governor trust, Public Standing, and the player
   actions. (The original stages 4 and 6 were built together.)
5. **Elections**: House, Senate classes, Electoral College, governors, census, redistricting;
   ends the October, Year 2 pause.
6. **Courts and amendments**: vacancies, confirmations, rulings, ratification.
7. **Balance and milestones**: tuning through played games you paste back.

### Decisions made

- National Wellbeing counts every state equally (no population weighting). *(12 Dec 2026)*
- The five parties keep fixed names in every game. *(12 Dec 2026)*
- States are named after cities around the world; one turn is one month. *(13 Dec 2026)*
- Lawmaking and the Arbiter's actions are built together as stage 4. *(14 Dec 2026)*

### Open questions

- Is 3 action points per month the right pace, or would fewer, weightier choices be better?
- Keep the Senate filibuster as a rule the parties can abolish by majority vote, as in real
  life?
- Any community types to add or rename (for example tribal nations, border towns, island
  territories)?
