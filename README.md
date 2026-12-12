# Parties and Politics

A browser game about holding a fictional 50-state republic together. You play the
**Arbiter**, a nonpartisan negotiator with no vote and no veto. Your only power is
trust: you convene talks, propose compromises, bundle bills, make public appeals and
mediate crises, while Congress, the President, the courts and the states act each
month under the real US constitutional rules.

**Play:** https://dpharris-llu.github.io/parties-and-politics/

## Status

Stage 1 of 8: **the map.** Each game generates a new continent from a seed, with 50
fictional states in 7 regions. Every state has its own terrain, rivers, population,
economy and community mix. House seats and electoral votes are apportioned from
population. Tap any state to see its profile.

The full plan is in [DESIGN.md](DESIGN.md).

## How to play (stage 1)

- Tap a state to open its profile; tap a neighbour chip to jump to it.
- Map views: Regions, Terrain, Population, Communities, Economy, Votes.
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
