# Golf

Golf courses sit on the edge of towns: green squares on the minimap, "... Golf Club" in NEARBY. Walk onto any tee, press **E**, and the hole is yours. You pick clubs, aim, and swing the way Ed asked for: **hold to swing back, let go, then click to hit**. Click early and it hooks, late and it slices. It's built to be very forgiving, "so people don't get angry".

| | |
| --- | --- |
| ![Addressing the ball](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/golf-address.png) | ![The top of the backswing](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/golf-top.png) |
| On the tee: the shot's flight drawn ahead, the markers either side | Held at the top - the clubhouse and its carts behind |
| ![A putt](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/golf-putt.png) | ![The course from above](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/golf-course.png) |
| The putter, the roll of the putt drawn to the cup | The clubhouse, the fairways, greens, bunkers and trees |

![The golf panel](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/golf-panel.png)

## Files

| File | What it does |
| --- | --- |
| `src/golfcourse.js` | The course's plan (pure: from the site and the seed): `courseOf`, `surfaceAt` (what's under the ball), `golfGrade` (levels greens and tees, digs ponds), `pondLevel` |
| `src/golf.js` | The rules, and drawing the course: `golfLayout` (the clubhouse, car park, carts, holes, trees) |
| `src/golfplay.js` | The game: `CLUBS`, `SWING`, the lies, the `Golf` class (the swing, the ball's physics, the shot ahead of you, scoring and prizes, the camera, the panel) |
| `src/world.js` | Where courses go (`planSite`), their names, and `graded()` asking `golfGrade` |
| `src/player.js` | `drawGolfer`: side-on to the ball, bent over it, the club on its swing circle |
| `src/vehicles.js` | The golf cart (`SPECS.cart`, `cartModel`) |
| `src/chunks.js` | `blocked(..., forZombies)`: zombies keep off golf courses |
| `src/main.js` | E on a tee, the input while you play (mouse or Space, clubs, aim), `playGolf`, the camera |

## The courses

```js
// Rules:
//  - a course takes a highway cell no other site wanted (its slice of the
//    roll used to mean "no site", so nothing else moved): near a town (golf
//    clubs are on the edge of town), not in the desert or the mountains, and
//    it keeps the natural lie of the land (it isn't levelled)
//  - 9 holes, one to a row, out and back across the course; every green is
//    at the far end of its row, so the next tee is beside the last green
//  - par 36: two par 3s, two par 5s, five par 4s, in an order from the seed;
//    par 3 130-185 m, par 4 280-390 m, par 5 440-525 m
//  - par 4s and 5s bend a little (a dogleg) and have a fairway bunker at
//    about 220 m; every green has a bunker or two beside it; one par 3 has a
//    pond to carry, and one par 4 a pond beside the fairway
//  - trees between the holes, never near a tee or a green
//  - the clubhouse by the gate with golf carts out front
```

Where they go: the slice of the site roll after the derbies (0.76-0.84), which used to mean "no site". A 2,601-cell check against the old code found 49 courses and **0 other sites changed**. The nearest to the start is Bradbridge Golf Club, about 2 km away.

```js
    // GOLF courses take the next slice: on the edge of a town (one within a
    // cell), not in the desert or the mountains (golf.js)
    if (first > 0.76) {
      const bb = this.biome(cx0 + H / 2, cz0 + H / 2);
      if (bb.desert > 0.4 || bb.mountain > 0.3) return null;
      let near = false;
      for (let a = i - 1; a <= i + 2 && !near; a++) for (let c = j - 1; c <= j + 2; c++) { const st = this.settlementAt(a, c); if (st && st.kind !== 'village') { near = true; break; } }
      return near ? this.placeSite(i, j, 'golf', rnd) : null;
    }
```

**One hole to a row, out and back.** The site is 600 × 480 m. Below the clubhouse it's split into nine rows about 43 m deep, and hole *k* runs along row *k*, in alternate directions. Every green sits at the far end of its row, with the tee moved in to make the length right. So the next hole's tee is always beside the last green. The centre line is a quadratic curve: straight on a par 3, bent 5-11 m for a dogleg on the rest. The plan is a pure function of the site, worked out once and cached, so the drawing, the ground and the game always agree:

```js
  for (let k = 0; k < GOLF.rows; k++) {
    const par = pars[k], dir = k % 2 ? -1 : 1, vc = GOLF.top + rowH * (k + 0.5);
    const len = par === 3 ? 130 + rnd() * 55 : par === 4 ? 280 + rnd() * 110 : 440 + rnd() * 85;
    const gu = dir > 0 ? L - GOLF.far : GOLF.far, tu = gu - dir * len;
    const r = 11 + rnd() * 3;
    const green = [gu, vc + (rnd() - 0.5) * 6], tee = [tu, vc + (rnd() - 0.5) * 6];
    // the centre line: a quadratic curve, bent for a dogleg on the longer holes
    const bend = par === 3 ? 0 : (rnd() < 0.5 ? -1 : 1) * (5 + rnd() * 6);
    const mid = [(tee[0] + green[0]) / 2, (tee[1] + green[1]) / 2 + bend];
    const line = [];
    for (let i = 0; i <= 24; i++) {
      const t = i / 24, m = 1 - t;
      line.push([m * m * tee[0] + 2 * m * t * mid[0] + t * t * green[0], m * m * tee[1] + 2 * m * t * mid[1] + t * t * green[1]]);
    }
    const at = (d) => line[Math.min(24, Math.round(24 * d / len))];
```

**What's under the ball:** `surfaceAt(course, x, z)` turns world x/z into the site's (u, v) and checks the hole's row and its neighbours. In order: water, bunker, green, tee, fairway (within the half-width of the centre line), then rough. Off the site it's `out`.

> **TRAP: greens are built level.** The courses keep the natural lie of the land, but the first test green sat on a slope too steep to hold a ball. A pitch landing at the pin rolled 10 m back off it, every time. `world.graded()` now asks `golfGrade`, which blends every green and tee to level over 6 m and digs each pond a hollow 1.4 m below the lowest of its bank. The targets come from `baseHeight`, so there's no recursion.

```js
export function golfGrade(world, s, x, z, h) {
  const c = courseOf(world, s), [u, v] = toSite(s, x, z);
  const k = Math.floor((v - GOLF.top) / c.rowH);
  for (const hole of [c.holes[k - 1], c.holes[k], c.holes[k + 1]]) {
    if (!hole) continue;
    if (hole.gy === undefined) { hole.gy = world.baseHeight(...world.siteToWorld(s, ...hole.green)); hole.ty = world.baseHeight(...world.siteToWorld(s, ...hole.tee)); }
    const dg = Math.hypot(u - hole.green[0], v - hole.green[1]);
    if (dg < hole.r + 7) h = lerp(h, hole.gy, 1 - smoothstep(hole.r + 1, hole.r + 7, dg));
    const dt = Math.max(Math.abs(u - hole.tee[0]) - 5, Math.abs(v - hole.tee[1]) - 3.5, 0);
    if (dt < 5) h = lerp(h, hole.ty, 1 - smoothstep(0, 5, dt));
    for (const p of hole.ponds) {
      const e = Math.sqrt(((u - p[0]) / p[2]) ** 2 + ((v - p[1]) / p[3]) ** 2);     // 1 at the water's edge
      if (e < 1.5) h = Math.min(h, lerp(pondLevel(world, s, p) - 1.4, h, smoothstep(0.8, 1.5, e)));
    }
  }
  return h;
}
```

## The swing

```js
// The swing (Ed's design): press and HOLD to swing back - the power builds -
// and let go; the club comes down, and you click once more to hit. Click as
// the marker crosses the sweet spot and it flies straight; early and it hooks
// (curves left), late and it slices (right).
//
// Rules, and how forgiving it is (people shouldn't get angry):
//  - the right club is picked for every shot (the shortest that reaches the
//    pin; the putter on the green, the sand wedge in a bunker near the
//    green); the wheel or [ ] changes it, 1-8 picks one
//  - you aim at the pin to start with; A/D (or the mouse) turns you, and the
//    ball's flight is drawn ahead of you, with where it'll land - on a putt,
//    the whole roll, slopes and all
//  - the sweet spot is wide (10% of the meter either side), and the worst
//    hook or slice only bends a drive about 15 m; holding at the top costs
//    nothing (no overswing); forget to click and it's a gentle slice
//  - wind is a breeze (under 9 mph); the rough costs 15% of a shot, a
//    bunker 25% (none with the sand wedge)
//  - the cup is 40 cm across (a real one is 11), and anything that stops
//    within half a metre of it on the green is a gimme (a tap-in: anything
//    longer you putt yourself - 1.2 m took the putt away, Ed 16 Dec)
//  - water: dropped on the far bank (the side nearer the pin - kinder than
//    the real rule), one stroke added; out of bounds: dropped back in, one stroke
//  - par + 5 and the ball's picked up: no shame in it
//  - prizes, never fines: par £50, birdie £150, eagle £500, hole in one £1,000
```

```js
export const SWING = { back: 1.1, down: 1.5, sweet: 0.1, worst: 0.18, curve: 2.6, gimme: 0.5, cup: 0.2, cupSpeed: 3.2, over: 5 };
```

In order:

1. **Hold** (mouse or Space): `phase 'back'`. The power climbs from 0 to 1 over 1.1 s and stays at the top, with no overswing.
2. **Let go:** `phase 'down'`. The marker starts at the power you reached and runs back down the meter at 1.5 a second, past 0 (the sweet spot) and on towards −0.3.
3. **Click:** `hit(marker)`.
   - **Straight:** the timing is within ±0.1 of zero, which is a 130 ms window.
   - **Hook:** you clicked early, so the marker was still above the sweet spot. The ball bends left, up to the worst (0.28 past the sweet spot).
   - **Slice:** you clicked late, and it bends right.
   - **Distance:** a miss also costs up to 12% of the distance.
   - **Never clicked:** at −0.3 it hits anyway, as a gentle slice.

```js
  hit(e) {
    const o = this.on, S = SWING;
    // the timing: inside the sweet spot it's straight; beyond it the ball bends,
    // early = a hook (left), late = a slice (right), up to the worst
    const miss = Math.abs(e) <= S.sweet ? 0 : Math.sign(e) * Math.min(1, (Math.abs(e) - S.sweet) / S.worst);
    const club = CLUBS[o.club], lie = LIE[o.lie];
    const lieK = o.lie === 'bunker' && o.club === 6 ? 1 : lie.power;
    const L = this.launch(o.club, o.shot * (1 - 0.12 * Math.abs(miss)) * lieK, miss);
    o.vel.set(...L.v); o.air = L.air; o.curve = L.curve;
    o.from = o.ball.clone();
    o.strokes++;
    o.phase = 'flight'; o.t = 0; o.swing = 0;
    o.trail.length = 0;
    this.message(Math.abs(e) <= S.sweet / 2 ? 'Sweet!' : miss > 0.4 ? 'Hooked it' : miss < -0.4 ? 'Sliced it' : miss ? (miss > 0 ? 'A little draw' : 'A little fade') : 'Nicely struck');
```

The meter on the panel is drawn from −0.3 (left) to 1 (right). The green band is the sweet spot, the fill is your power, and the white mark is the marker.

## The ball

**The launch** comes from the club. A club "carries" 85% of its distance, and the rest is roll. The launch speed comes from the range formula, v = √(carry × g / sin 2·loft), so a driver leaves at about 70 m/s, as a real one does. A putt is all roll: the speed that would carry it 30 m × power on a flat green.

```js
export const CLUBS = [
  { name: 'Driver', dist: 230, loft: 0.2 },
  { name: '3 wood', dist: 205, loft: 0.26 },
  { name: '5 iron', dist: 170, loft: 0.36 },
  { name: '7 iron', dist: 145, loft: 0.46 },
  { name: '9 iron', dist: 115, loft: 0.6 },
  { name: 'Wedge', dist: 85, loft: 0.78 },
  { name: 'Sand wedge', dist: 60, loft: 0.95 },
  { name: 'Putter', dist: 30, loft: 0, putter: true },
];
```

**In the air:**
- gravity
- the hook or slice: a sideways pull of up to 2.6 m/s² across the flight
- the wind: a breeze of at most 4 m/s, pulling at a quarter of that

**Landing** depends on the lie:
- how much it bounces
- how much speed it keeps the first time it lands (most of it goes into the ground), and after that
- how hard a rolling ball slows: 3 m/s² on the fairway, 7 in the rough, 1.1 on the green
- a bunker stops it dead

**Rolling:** friction, plus the slope pulling it downhill at half strength. So putts break, but a ball that's stopped stays stopped.

```js
const LIE = {
  tee: { label: 'Tee', power: 1, bounce: 0.3, first: 0.15, keep: 0.7, roll: 3 },
  fairway: { label: 'Fairway', power: 1, bounce: 0.3, first: 0.15, keep: 0.7, roll: 3 },
  rough: { label: 'Rough', power: 0.85, bounce: 0.15, first: 0.1, keep: 0.45, roll: 7 },
  green: { label: 'Green', power: 1, bounce: 0.2, first: 0.15, keep: 0.8, roll: 1.1 },
  bunker: { label: 'Bunker', power: 0.75, bounce: 0, first: 0, keep: 0, roll: 99 },
};
```

**The cup is 40 cm across.** A ball rolling over it slower than 3.2 m/s drops in, and a faster one lips out.

> **TRAP: drives rolled 70 m.** There's no air drag, so a ball lands still going nearly as fast as it left. The first landing keeps only 15% of its speed on the fairway (`first`), and that is what gives the realistic roll. With 22% kept, a perfect drive went 266 m into a fairway bunker; now it goes about 250 m.

**The shot ahead of you** is drawn while you aim. `predict()` runs the same `step()` with perfect timing (60 steps a second) and draws the flight as a dashed yellow line with a green ring where it lands. For a putt it draws the whole roll, slopes and all. It's cached until you turn, change club, or the power changes.

## Forgiving, on purpose

- **The right club every shot** (`bestClub`): the shortest one that reaches the pin, the putter on the green, the sand wedge in a bunker within 70 m. The wheel, `[` and `]`, or 1-8 change it.
- **You start aimed at the pin.** A/D or the mouse turns you, at a quarter of the speed when putting.
- **A gimme:** a ball that stops on the green within half a metre of the cup is holed (a tap-in). It was 1.2 m, but that took the putt away: Ed's ball stopped near the hole and the hole simply ended (16 Dec). Anything longer, you putt.
- **On to the next hole:** holing out puts the result in big letters in the middle of the screen ("That's a gimme! Par. Lovely. +£50"). 3½ seconds later you're on the next hole's tee, ready to swing. After the 9th, the round's total. E walks you off at any time. The first version quietly handed your gun back after each hole, and left you to find the next tee.
- **Water** drops you on the far bank: the side nearer the pin. The real rule is the near side, but in testing a pond you couldn't carry kept you stuck there until you picked up. It costs one stroke. **Out of bounds** drops you back in where it went out, also one stroke.
- **Picked up at par + 5**, with no shame in it.
- **Prizes, never fines:**

```js
const PRIZES = [[-9, 1000, 'HOLE IN ONE!!! +£1,000 - drinks are on you'], [-3, 1000, 'ALBATROSS! +£1,000'], [-2, 500, 'EAGLE! +£500'], [-1, 150, 'Birdie! +£150'],
  [0, 50, 'Par. Lovely. +£50'], [1, 20, 'Bogey - not bad at all. +£20'], [99, 0, 'Holed! Every round has one of those']];
```

- **Zombies keep off golf courses** (the groundskeepers see to that), so a round is peaceful:

```js
    // Rule: zombies keep off golf courses (the groundskeepers see to that), so a round is peaceful
    if (forZombies) { const s = this.world.siteAt(x, z); if (s && s.type === 'golf' && x > s.x0 && x < s.x1 && z > s.z0 && z < s.z1) return true; }
```

## The golfer

`drawGolfer` in `player.js` stands you side-on to the ball, with the target to your left (a right-hander), bent over it. Your hands go round a circle in front of you: back over your right shoulder at `swing` = −2.3, through the ball at 0, round to the left at +2.3. A putt is the same swing at a fifth of the size. The club runs out from your hands along the same circle, so at address its head sits at the ball. The body is the same [figure](On-Foot#the-figure), posed with a forward bend and the head down:

```js
  drawGolfer(fx, tf, seg) {
    const g = this.golf, hip = 0.92, shY = hip + 0.56;
    const a = g.putt ? g.swing * 0.22 : g.swing;
    const at = (r) => [Math.sin(a) * r, shY - 0.1 - Math.cos(a) * r, 0.25 + (g.putt ? 0.3 : 0.3) * Math.cos(a) * r / 1.45];
    const grip = at(0.5), head = at(1.45), d = [head[0] - grip[0], head[1] - grip[1], head[2] - grip[2]];
    const dl = Math.hypot(...d), lower = [grip[0] + d[0] / dl * 0.09, grip[1] + d[1] / dl * 0.09, grip[2] + d[2] / dl * 0.09];
    const legs = [-0.17, 0.17].map((lx) => ({ hip: [lx * 0.6, hip, 0], knee: [lx, hip - 0.46, 0.07], ankle: [lx, 0.09, 0.02], toe: 0, side: lx > 0 ? -1 : 1 }));
    const elbow = (sh, w, out) => [(sh[0] + w[0]) / 2 + out, (sh[1] + w[1]) / 2 - 0.05, (sh[2] + w[2]) / 2 + 0.08];
    const shL = [0.24, shY - 0.04, 0], shR = [-0.24, shY - 0.04, 0];
    const arms = [{ shoulder: shL, elbow: elbow(shL, grip, 0.06), wrist: grip, side: 1 }, { shoulder: shR, elbow: elbow(shR, lower, -0.06), wrist: lower, side: -1 }];
    drawFigure(fx, { hip: [0, hip, 0], left: legs[1], right: legs[0], armL: arms[0], armR: arms[1] }, tf, g.putt ? 0.45 : 0.32, -0.55);
```

**The camera:** at address it sits behind the ball on the aim line, a little to the right so you see the golfer, looking down the hole. In flight it follows the ball. On the green it's lower and closer.

## How it was tested

- **Placement:** 49 courses in a 40 km square, and no other site moved. A logic page compares every cell against the last commit's `world.js`.
- **The plan:** for all 9 holes, every tee, green and pin reads as itself in `surfaceAt`.
- **A bot round:** a bot plays every hole. It aims at the pin, sets the power from the predicted landing, and times perfectly.
  - First version: 39 on a par 36, including the par 3 where it splashed until it picked up.
  - After the far-bank drop, level greens and gentler slopes: 33 on a par 36.
- **Hook and slice:** the worst hook and the worst slice off the first tee end 17 m left and 14 m right. A perfect drive goes 251 m and stays on the fairway.

## Known gaps

- You're always right-handed.
- Trees don't stop a ball.
- The course has no other golfers.
- There's no hole number on the tee itself (the panel says it).
- The round card is kept for the session only.

Related: [Estates and farms](Estates-And-Farms) (the same slice-of-the-roll trick), [On foot](On-Foot) (the figure), [Vehicles](Vehicles-And-Helicopters) (the cart).
