# Racing and the demolition derby

Two kinds of place pay prize money for driving well:

- **Racetracks:** three laps against five AI rivals.
- **Demolition derby stadiums:** five AI wreckers, last car running wins.

`arena.js` lays the places out (they're sites, like airports and estates). `events.js` runs the racing and the derby.

| | | |
|---|---|---|
| ![A racetrack](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/race-circuit.png) | ![On the grid](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/race-grid.png) | ![The derby](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/derby.png) |

## Where they go

Like [the estates](Estates-And-Farms#where-the-leftover-part-of-the-roll), they take only the part of each map cell's roll that used to mean "no site", so adding them moved nothing. All 62 existing sites in the test square stayed put:

```js
if (first > 0.6) {
  const bb = this.biome(cx0 + H / 2, cz0 + H / 2);
  if (bb.mountain > 0.35) return null;                         // they need level ground
  if (first > 0.71) {
    // a derby stadium draws its crowd from a town: one within a cell
    let near = false;
    for (let a = i - 1; a <= i + 2 && !near; a++) for (let c = j - 1; c <= j + 2; c++) { const st = this.settlementAt(a, c); if (st && st.kind !== 'village') { near = true; break; } }
    return near ? this.placeSite(i, j, 'derby', rnd) : null;
  }
  return this.placeSite(i, j, 'race', rnd);
}
```

The first racetrack was 620 x 400 m and never fitted. Every candidate touched a town, the coast or a river, or was in the mountains. At 520 x 340 m there are 3 racetracks and 10 stadiums in a 22 km square round the start; the nearest are 4.5 km and 3.3 km away.

## The circuit

```js
// Racetrack rules:
//  - a closed circuit drawn through control points with a smooth curve
//    (Catmull-Rom), 14 m of tarmac, sampled every 3 m - the samples are
//    what the AI racers drive along
//  - the main straight runs past the gate side, with the start/finish line
//    under a gantry and the starting grid behind it; grandstands face it
//  - every point of the track has a speed limit worked out from how sharply
//    it curves (sideways grip) and from the braking needed for what comes
//    next - so the AI brakes before a corner, not in it
//  - red and white kerbs and tyre walls where the track bends hard
```

A smooth closed curve through twelve control points, resampled every 3 m:

```js
// the circuit, as fractions of the site (u across, v in from the gate)
const CIRCUIT = [[0.30, 0.16], [0.62, 0.15], [0.86, 0.20], [0.92, 0.42], [0.84, 0.62], [0.66, 0.60], [0.56, 0.76], [0.70, 0.88],
  [0.42, 0.90], [0.16, 0.82], [0.08, 0.52], [0.12, 0.24]];
```

The speed limits are what make the AI drive like racers. Grip through each bend gives a limit (v = sqrt(grip x radius)). Then a backward pass makes sure every point is slow enough to brake for whatever comes next:

```js
// speed limits: sideways grip through each bend, then a backward pass so
// the car can brake in time for what's coming
function speedLimits(pts) {
  const n = pts.length, v = new Array(n);
  for (let i = 0; i < n; i++) {
    const a = pts[(i - 3 + n) % n], b = pts[i], c = pts[(i + 3) % n];
    const h1 = Math.atan2(b[1] - a[1], b[0] - a[0]), h2 = Math.atan2(c[1] - b[1], c[0] - b[0]);
    const dh = Math.abs(Math.atan2(Math.sin(h2 - h1), Math.cos(h2 - h1)));
    const R = dh < 1e-4 ? 1e9 : (TRACK.step * 3) / dh;
    v[i] = Math.min(TRACK.top, Math.sqrt(TRACK.grip * R));
  }
  for (let pass = 0; pass < 2; pass++) for (let i = n - 1; i >= 0; i--) {
    const nxt = v[(i + 1) % n];
    v[i] = Math.min(v[i], Math.sqrt(nxt * nxt + 2 * TRACK.brake * TRACK.step));
  }
  return v;
}
```

The result: a 1,323 m lap, 8 m/s through the hairpin, 60 m/s on the straights, and no two parts of the track closer than 21 m. The layout hands the track to the racing as `s.track` in world coordinates: points, directions, limits, the start line and the grid slots.

## The race

```js
// Race rules:
//  - drive onto the starting grid in a car and press E: three laps against
//    five rivals; your car is put on the grid and held there through the
//    countdown
//  - rivals follow the racing line at the track's speed limits (so they
//    brake for corners), each with its own skill; they ease off a little
//    when far ahead of you and push harder when far behind, so a race stays
//    a race; a rival stuck behind another swaps lanes to pass
//  - your progress counts only along the track: cut across the infield and
//    you gain nothing
//  - prize money by finishing place: 1st £2,000, 2nd £1,000, 3rd £500
//  - get out, wreck the car or wander off the track for long and the race
//    is abandoned
```

The rivals, each frame: the speed limit just ahead, times their skill, times a rubber band from how far they are from you:

```js
const p = this.pointAt(t, r.d), lim = Math.min(t.lim[p.i], t.lim[(p.i + 2) % t.n]);
const gap = r.d - E.pd;
const band = gap > 80 ? 0.9 : gap > 30 ? 0.96 : gap < -80 ? 1.08 : gap < -30 ? 1.03 : 1;
let target = lim * r.skill * band;
// stuck behind another rival in the same lane? go round it
for (const o of E.rivals) if (o !== r && o.d > r.d && o.d - r.d < 9 && Math.abs(o.lane - r.lane) < 2.5) { r.baseLane = -r.baseLane || 3.5; target = Math.min(target, o.v); }
r.lane += clamp(r.baseLane - r.lane, -2 * dt, 2 * dt);
r.v += clamp(target - r.v, -16 * dt, 8 * dt);
r.d += r.v * dt;
```

Your progress isn't your distance driven but your position along the track, from the nearest track point (searched near the last one). A step counts only if it's small and you're on the tarmac:

```js
// Rule: only progress made on the track counts (no cutting corners)
if (Math.abs(step) <= 12 && bd < t.width) E.pd += step * t.step;
```

## The derby

```js
// Derby rules:
//  - drive into the arena and press E: five wreckers, last car running wins
//  - wreckers pick a target (mostly you), charge it, back off after a hit and
//    come again; the wall bounces them back in
//  - damage depends on who hit whom: the car doing the ramming takes far
//    less than the one being rammed; side-on hits hurt most
//  - £300 for every wrecker that goes out after you've hit it, £1,000 more
//    for being the last car running; wrecked, out of the car or out of the
//    arena and you're out
```

Who takes the damage when a wrecker and your car meet:

```js
const vr = Math.sin(r.h) * r.v * nx + Math.cos(r.h) * r.v * nz;      // the rival driving into you
const vp = -(car.vel.x * nx + car.vel.z * nz);                         // you driving into the rival
r.hit = (r.hit || 0) - dt;
if (vr + vp > 1.5 && r.hit <= 0) {
  r.hit = 0.6;                                                         // one knock per contact
  // Rule: the rammer takes much less than the rammed; side-on hurts most
  const side = Math.abs(Math.sin(r.h) * nz - Math.cos(r.h) * nx);      // 1 = hit square in the side
  car.damage(1 + Math.max(0, vr) * 0.9);
  r.hp -= 3 + Math.max(0, vp) * (2 + side * 2);
  if (vp > 1) r.touched = true;
```

## Drawing the AI cars

Rivals and wreckers are drawn into the per-frame FX buffer with the same models as every other vehicle (`drawVehicle` through an adapter), so they cost no extra draw calls. Wrecked or badly damaged ones are drawn dark, with smoke curling off the bonnet. Only unarmed models are used: the car with a turret on its roof isn't a racer.

## Tuning, and what the tests showed

A logic test drives a scripted car round the track at a fixed share of the speed limits, and rams wreckers in the arena:

- **Bumps first counted on every frame of contact.** A 75% driver was wrecked within 45 s by touching rivals. Now each rival gives one knock per contact (`r.bump`), and the same driver finishes P6.
- **The derby first went both ways.** Wreckers died in 7 s; then, ganging up, they wrecked you in 7 s. Now there's one knock per contact per wrecker, and wreckers have 200 health. A perfect rammer wins in about 11 s with a fifth of its health left; a human, dodging and lining up hits, takes longer.
- **In the game:** the offer appears on the grid, E puts your car on the grid with five rivals and starts the countdown, and the derby starts the same way. No errors.
- **Chunk builds:** 1.9 ms worst (racetrack), 2.1 ms (stadium).

## Known gaps

- Rivals and wreckers are drawn, not solid. Bumps are worked out by distance, and rivals never crash or spin.
- Every racetrack has the same circuit shape.
- No lap records, betting or entry fees.

## Related

- [Industrial sites](Industrial-Sites) - the site frame and placement
- [Vehicles and helicopters](Vehicles-And-Helicopters) - the car models the AI uses
- [Zombies and effects](Zombies-And-Effects) - the FX buffer
