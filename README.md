# Parties and Politics

A browser game about holding a fictional 50-state republic together. You play the
**Arbiter**, a nonpartisan negotiator with no vote and no veto. Your only power is
trust: you convene talks, propose compromises, bundle bills, make public appeals and
mediate crises, while Congress, the President, the courts and the states act each
month under the real US constitutional rules.

**Play:** https://dpharris-llu.github.io/parties-and-politics/

## Status

Stage 4 of 7: **lawmaking and the Arbiter.** Each game generates a new continent from a seed,
with 50 states (named after cities around the world) in 7 regions, a starting government, and
six wellbeing gauges in every state. Each month the economy moves, events strike states, and
Congress, the President and the courts act on 14 national policies and the annual budget. You
have 3 actions a month to steer it. For now the game pauses before the first midterm elections
(October, Year 2); elections come next.

The full plan is in [DESIGN.md](DESIGN.md).

## How to play

- **Briefing**: what happened, your actions left (●●●), party trust, the budget deadline, and
  crises where you can step in (**Mediate**, **Coordinate relief**, …).
- **Bills**: every bill in Congress with its stage, where each party stands, the expected vote
  counts against what is needed, and its effects. Your tools: **Convene talks**, **Compromise**
  (scale back, exempt hard-hit states, add a sunset), **Appeal** to the public, and **Bundle**
  two bills. You can also ask a party to introduce a bill, or broker a governors' compact.
- **Capitol**: the President, Congress, the Court and the parties; **Meet privately** with a
  party for exact vote counts this month.
- **Next month** (or **+6 mo**) advances time; actions refill each month.
- Tap a state to open its profile (gauges, governor, federal laws' effects there).
- **Nation**: national trends, debt and deficit, and a sortable list of all 50 states.
- **Game**: new continent (optionally from a seed), copy the full save, load a save, chronicle.
- Map views: Regions, Terrain, People, Politics, Wellbeing, Votes. Zoom with + and − or a pinch.
- Share a specific continent with a link: `...?seed=your-seed`.

## Technical notes

- One self-contained `index.html`: vanilla JavaScript, no libraries, no network calls.
- Built for iPad Safari (tap only, landscape or portrait).
- Seeded generation (mulberry32 random numbers and value noise), so the same seed
  always gives the same map.
- Autosaves to the browser's local storage.
