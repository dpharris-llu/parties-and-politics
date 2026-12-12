# Parties and Politics

A browser game about holding a fictional 50-state republic together. You play the
**Arbiter**, a nonpartisan negotiator with no vote and no veto. Your only power is
trust: you convene talks, propose compromises, bundle bills, make public appeals and
mediate crises, while Congress, the President, the courts and the states act each
month under the real US constitutional rules.

**Play:** https://dpharris-llu.github.io/parties-and-politics/

## Status

Stage 2 of 8: **the map, the people and the starting government.** Each game generates a
new continent from a seed, with 50 fictional states in 7 regions, each with its own terrain,
rivers, population, economy and community mix. A simulated election seats the House, Senate,
President, governors and state legislatures; a 9-justice Supreme Court is appointed; and every
state starts with six wellbeing gauges. The monthly turn and your role as Arbiter come next.

The full plan is in [DESIGN.md](DESIGN.md).

## How to play (so far)

- Tap a state to open its profile; tap a neighbour chip to jump to it.
- Map views: Regions, Terrain, People, Politics, Wellbeing, Votes (most have options
  along the top of the map).
- **Capitol** tab: the President, Congress, Supreme Court, the five parties and the calendar.
- Zoom with the + and − buttons or with a pinch; drag to pan while zoomed.
- The **States** tab lists all 50 states, so tiny ones are easy to reach.
- **Game** tab: make a new continent (optionally from a seed), copy the full save,
  or load one.
- Share a specific continent with a link: `...?seed=your-seed`.

## Technical notes

- One self-contained `index.html`: vanilla JavaScript, no libraries, no network calls.
- Built for iPad Safari (tap only, landscape or portrait).
- Seeded generation (mulberry32 random numbers and value noise), so the same seed
  always gives the same map.
- Autosaves to the browser's local storage.
