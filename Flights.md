# Flights

Every airport has a lit **DEPARTURES** door at the front of its terminal. Press **E** there, pick a destination, and you fly there in an airliner. You get the whole trip: pushback, taxi, take-off, a climb up through the clouds, the cruise above them, the descent, the landing, and the taxi to the gate at the other end. Then you walk out of that terminal's front door. Nothing teleports.

All of it is in [`src/flights.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/flights.js), plus about 60 lines in `main.js`, the cloud deck in `sky.js`, and two small changes to the airport layout in `sites.js`. The same machinery lands the [fast jet](Fast-Jets) by itself (`planLanding`).

![The departures board](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/flight-departures.png)

## The rules

```js
// Rules:
//  - DESTINATIONS: airports in your own country 15-40 km away (the nearest
//    one to a point 25 km off in each of 8 directions, so they're spread
//    round you, the four nearest of those), your own capital's airport, and
//    the capital airports of the neighbouring countries within 90 km.
//    International flights go to capitals (that's where the government
//    district and the national arena are)
//  - a country's capital airport is the airport nearest its capital city
//  - fares: £40 plus £2 a km, to the nearest £5
//  - RUNWAYS: landing over clear ground first (approachBlock); otherwise used the way that suits the trip - take off pointing towards
//    where you're going, land carrying on the way you came (the wind is light
//    round here; taking off into a westerly turned a 26 km hop into 46 km)
//  - the ROUTE: straight out along the runway for 3 km while climbing, one
//    smooth curve (a Bezier) onto the final approach 6 km out from the other
//    runway, then straight down the glide slope
//  - HEIGHTS: climb at 12%, cruise 900 m above the higher airport with a cloud
//    deck 260 m below you, descend at 6% to the final approach (280 m up,
//    4 km out), then 7% - four degrees, steep but it's a short runway - and
//    never closer to the ground than a few metres a hundred metres out,
//    rising to 30 m (the land round an airport isn't levelled)
//  - TAXIING at a real airliner's 10 m/s (22 mph), pushback at 2.5
//  - SPEEDS: 70 m/s to lift off, 250 m/s (560 mph) cruise - faster on long
//    trips so none takes much over 5 minutes gate to gate - 90 m/s on the
//    final approach, and hard braking on the 540 m runway. Within 8 km of an
//    airport the plane speeds up and slows down gently; beyond that, up above
//    the clouds where nobody can see, twice as hard
//  - the plane only exists while you're on it, drawn into the FX buffer (no
//    draw calls). It leaves from and arrives at each airport's middle stand,
//    which is kept empty for it
```

And the numbers:

```js
export const FLIGHT = {
  push: 2.5,         // m/s on the pushback
  taxi: 10,          // m/s on the taxiways (22 mph: a real airliner's taxi speed - Ed: people won't mind)
  turnG: 3,          // m/s/s sideways on the taxiway bends
  lift: 70,          // m/s: the wheels leave the runway
  rollAcc: 7,        // m/s/s down the runway (it's only 540 m long, so a light load)
  airAcc: 2.5, airDec: 2.5,          // near an airport
  highAcc: 5, highDec: 5, near: 8000, // further out than `near`, above the clouds
  brake: 5.0,        // m/s/s after touchdown (reverse thrust and the brakes, hard)
  cruise: 250,       // m/s (560 mph): a real airliner...
  maxCruise: 400,    // ...up to this on long trips (a generous tailwind)
  target: 300,       // seconds, gate to gate, that a trip should not go much over
  approach: 90,      // m/s down the final approach
  touch: 72,         // m/s over the touchdown zone
  climb: 0.12, descent: 0.06, glide: 0.07,
  faf: 4000,         // the final approach starts 4 km out
  high: 900,         // cruise this high above the higher airport
  deck: 260,         // the cloud deck, this far below the cruise
  climbOut: 3000,    // straight ahead after take-off before turning
  board: 4,          // seconds at the gate before the pushback
  ground: 5, air: 40,          // sample spacing (m)
  range: [15000, 40000],       // domestic flights
  abroad: 90000,               // international flights: capitals within this
  fare: (d) => Math.round((40 + 2 * d / 1000) / 5) * 5,
};
```

Why these numbers:

- **Taxiing is at real speed.** The first version taxied at 20 m/s and pushed back at 5 m/s, to keep every trip near 5 minutes. People won't mind the taxiing (Ed, 16 Dec), so it's back to 10 m/s (22 mph) with a 2.5 m/s pushback. Trips take about 5½-6 minutes at home and 6½-7 abroad.
- **The westerly wind rule went.** Real airports take off and land into the wind. Here, though, a 26 km hop north became a 46 km path with a U-turn at each end. Runways are used the way that suits the trip, unless the approach to one end is blocked (see [Landing over clear ground](#landing-over-clear-ground)).
- **The plane changes speed twice as hard out of sight.** Slowing from 400 m/s to 80 m/s at 2.2 m/s² takes 35 km, so the cruise speed made no difference: no flight ever reached it. Beyond 8 km from both runways, up above the cloud deck, the plane speeds up and slows down at 5 m/s².
- **The take-off roll is steep, at 7 m/s².** The runway is only 540 m long, and terrain past its end can be a few metres higher than the levelled airfield. Lifting off about 150 m before the end leaves room to climb.

## Where you can fly

```js
// Where you can fly from airport A: [{ site, d, fare, abroad, country, way }]
export function destinations(world, A) {
  if (A._dests) return A._dests;
  const home = world.countryAt(A.cx, A.cz), seen = new Set([A]), dom = [], intl = [];
```

- **Domestic:** for each of 8 directions it looks for the nearest airport to a point 25 km away. `nearestAirport` searches outwards ring by ring, and stops once no further ring could hold a nearer one. A direction is skipped if that point is in the sea or abroad. The 4 nearest results are kept.
- **Capitals:** `capitalAirport(world, c)` is the airport nearest `world.capitalOf(c)`, cached on the country. The neighbouring countries come from the hex grid of continents. Odd rows are shifted half a step, so the four diagonal neighbours depend on whether the row is odd.
- **Cost:** about 0.3 s the first time at a new airport (finding the neighbouring capitals), 30-50 ms after that. It runs when the board opens. Every destination's whole flight is planned then too, so the board can show how long it takes.

Sites abroad are named in their country's style, as towns already were. `finishSite` still makes the same two rolls, so nothing else moved:

```js
    // Rule: named like the towns round it - abroad, in that country's own style
    const c = this.countryAt((s.x0 + s.x1) / 2, (s.z0 + s.z1) / 2), pool = (c && c.names) || [PREFIX, SUFFIX];
    const P = pool[0][Math.floor(rnd() * pool[0].length)], S2 = pool[1][Math.floor(rnd() * pool[1].length)];
```

## Planning the whole trip

`planFlight(world, A, B)` turns the trip into a list of samples: a point every 5 m on the ground and every 40 m in the air, each with a `kind`.

| kind | where | |
| --- | --- | --- |
| `push` | the stand back onto the taxiway, swinging round | runs backwards (`rev`): the nose points the other way |
| `taxi` | along the taxiway to the connector at the end you take off from, onto the runway | |
| `roll` | down the runway | lift-off is wherever the speed reaches 70 m/s |
| `air` | 3 km straight out, then one cubic Bezier to the final approach fix | |
| `final` | straight down the extended centre line, 4 km | |
| `land` | the landing roll to the far connector | |
| `in` | back along the taxiway, nose-in to the middle stand | |

The airport's layout numbers are named once, so the route and the layout agree:

```js
export const AIRPORT = { runway: 255, taxiway: 185, stand: 129, desk: 44, ends: 20, connector: 40 };
```

The ground legs are polylines in the site's own (u, v) frame. Their corners are rounded with a quadratic curve, then resampled every 5 m:

```js
  // departure: back off the stand, swing round onto the taxiway, taxi to the
  // end you take off from, line up, roll
  const Lh = a.L / 2, tdir = -td, uc = td > 0 ? N.connector : a.L - N.connector, ue = td > 0 ? a.L - N.ends : N.ends;
  add(toW(a, resample(rounded([[Lh, N.stand], [Lh, N.taxiway], [Lh - tdir * 36, N.taxiway]], 18), FLIGHT.ground)), 'push', a, true);
  const taxi = resample(rounded([[Lh - tdir * 36, N.taxiway], [uc, N.taxiway], [uc, N.runway], [ue, N.runway]], 25), FLIGHT.ground);
  add(toW(a, taxi.filter(([u, v]) => Math.abs(v - N.runway) > 0.01 || Math.abs(u - uc) < 25)), 'taxi', a);
  add(toW(a, taxi.filter(([u, v]) => Math.abs(v - N.runway) <= 0.01 && Math.abs(u - uc) >= 25)), 'roll', a);
```

The air leg is a single cubic Bezier. It leaves along the runway (tangent `d0`) and arrives lined up with the other runway (tangent `dB`). Its control points sit a third of the distance out (at least 2.5 km), so even a destination behind you is reached with one wide turn:

```js
  // the air: straight out, the curve, the final approach
  const end = a.W(ue, N.runway), d0 = [a.ux * td, a.uz * td];
  const ut = ld > 0 ? N.ends + 6 : b.L - N.ends - 6, tdu = ut + ld * 50;
  const TD = b.W(tdu, N.runway), dB = [b.ux * ld, b.uz * ld];
  const F = [TD[0] - dB[0] * FLIGHT.faf, TD[1] - dB[1] * FLIGHT.faf];
  const P1 = [end[0] + d0[0] * FLIGHT.climbOut, end[1] + d0[1] * FLIGHT.climbOut];
  const k = Math.max(2500, Math.hypot(F[0] - P1[0], F[1] - P1[1]) * 0.35);
  const C1 = [P1[0] + d0[0] * k, P1[1] + d0[1] * k], C2 = [F[0] - dB[0] * k, F[1] - dB[1] * k];
  const curve = [end];
  for (let i = 0; i <= 600; i++) {
    const t = i / 600, m = 1 - t, w = [m * m * m, 3 * m * m * t, 3 * m * t * t, t * t * t];
    curve.push([w[0] * P1[0] + w[1] * C1[0] + w[2] * C2[0] + w[3] * F[0], w[0] * P1[1] + w[1] * C1[1] + w[2] * C2[1] + w[3] * F[1]]);
  }
  add(resample(curve, FLIGHT.air), 'air', null);
  add(resample([F, TD], FLIGHT.air / 2), 'final', null);
```

> **TRAP: the pushback's heading.** A reversing sample takes its heading from the way it came, not the way it's going. The cusp, where the pushback stops and the taxi starts, is the last reversing sample. If it looked ahead it would see the taxi leaving the other way, add 180° for reversing, and the plane would spin round for one frame. `measure()` is shared with autoland:

```js
// Distances and headings. A pushback runs backwards (the nose points the
// other way) and takes its heading from the way it came, so the sample where
// it stops - the cusp - still faces the right way
function measure(pts) {
  let s = 0;
  const last = pts.length - 1;
  pts.forEach((p, i) => {
    if (i) s += Math.hypot(p.x - pts[i - 1].x, p.z - pts[i - 1].z);
    p.s = s;
    const back = (p.rev && i > 0) || i === last, o = back ? pts[i - 1] : p, q = back ? p : pts[i + 1];
    p.hd = Math.atan2(q.x - o.x, q.z - o.z) + (p.rev ? Math.PI : 0);
  });
  for (let i = 1; i < pts.length; i++) {             // unwrapped, so headings can be blended
    let d = pts[i].hd - pts[i - 1].hd;
    while (d > Math.PI) d -= 2 * Math.PI;
    while (d < -Math.PI) d += 2 * Math.PI;
    pts[i].hd = pts[i - 1].hd + d;
  }
}
```

## Landing over clear ground

The land round an airport isn't levelled. Past some runway ends it rises 18 m within 200 m, and the clearance rule (below) would lift the plane over the hill and then dive it onto the runway at 42%. So before choosing which end to land from, each approach is checked for land poking up through the glide path:

```js
// Rule: land over clear ground. How far the land in the last 2 km before
// touchdown pokes up through the glide path, landing along direction ld; the
// way that suits the trip is kept unless it's blocked and the other is less so
// (the land round an airport isn't levelled, and a hill past one end would
// mean a dive onto the runway)
function approachBlock(world, f, ld) {
  const N = AIRPORT, ut = ld > 0 ? N.ends + 6 : f.L - N.ends - 6, [tx, tz] = f.W(ut + ld * 50, N.runway);
  let worst = -Infinity;
  for (let d = 150; d <= 2000; d += 50) worst = Math.max(worst, world.ground(tx - f.ux * ld * d, tz - f.uz * ld * d) - (f.h + FLIGHT.glide * d - 10));
  return worst;
}
function landingDir(world, f, dx, dz) {
  const want = runwayDir(f, dx, dz), a = approachBlock(world, f, want);
  if (a <= 0) return want;
  return approachBlock(world, f, -want) < a ? -want : want;
}
```

## Speeds: two passes

This works like the racetrack's speed limits in [Racing and derby](Racing-And-Derby):

1. **Limits:** each sample gets a speed limit.
   - the taxi speed, or v = √(sideways g × radius) on a bend
   - the cruise, or the approach speed
   - 72 m/s over the touchdown point
   - 0 at the gate, at the cusp and at the far gate
2. **A forward pass** works out how fast the plane can be going at each sample, starting from a standstill.
3. **A backward pass** works out how fast it can be going and still slow down in time.
4. **Times** come from the speeds: Δs over the mean of the two speeds. The plane is moved by **time**, so standing still at the cusp is fine.

An autoland starts in the air at the jet's own speed (`plan.startV`), with no runway behind it.

```js
function speeds(plan, cruise) {
  const P = plan.pts, n = P.length;
  // how far each sample is from the nearer runway: out of sight of both, the
  // plane changes speed twice as hard
  let rollEnd = -1;
  for (let i = 0; i < n; i++) if (P[i].kind === 'roll') rollEnd = i;
  const s0 = rollEnd < 0 ? -1e9 : P[rollEnd].s, s1 = P[plan.tdIndex].s;     // (an autoland starts in the air: no runway behind it)
  const far = (p) => (p.kind === 'air' || p.kind === 'final') && Math.min(p.s - s0, s1 - p.s) > FLIGHT.near;
  const acc = (p) => (far(p) ? FLIGHT.highAcc : ACC[p.kind]), dec = (p) => (far(p) ? FLIGHT.highDec : DEC[p.kind]);
  for (let i = 0; i < n; i++) {
    const p = P[i];
    let lim = { push: FLIGHT.push, taxi: FLIGHT.taxi, roll: 120, air: cruise, final: FLIGHT.approach, land: 120, in: FLIGHT.taxi }[p.kind];
    if (p.kind === 'taxi' || p.kind === 'in' || p.kind === 'push') {
      // round the bends at a sensible lick: v = sqrt(sideways g x radius)
      const o = P[Math.max(0, i - 1)], q = P[Math.min(n - 1, i + 1)];
      const turn = Math.abs(Math.atan2(Math.sin(q.hd - o.hd), Math.cos(q.hd - o.hd))), ds = Math.max(0.5, q.s - o.s);
      if (turn > 0.01) lim = Math.min(lim, Math.max(3, Math.sqrt(FLIGHT.turnG * ds / turn)));
    }
    if (i === plan.tdIndex) lim = FLIGHT.touch;
    if (i === 0 || i === n - 1 || i === plan.cusp) lim = 0;
    if (i === 0 && plan.startV) lim = plan.startV;             // an autoland starts at the jet's speed
    p.v = lim;
  }
  for (let i = 1; i < n; i++) { const ds = P[i].s - P[i - 1].s; P[i].v = Math.min(P[i].v, Math.sqrt(P[i - 1].v ** 2 + 2 * acc(P[i]) * ds)); }
  for (let i = n - 2; i >= 0; i--) { const ds = P[i + 1].s - P[i].s; P[i].v = Math.min(P[i].v, Math.sqrt(P[i + 1].v ** 2 + 2 * dec(P[i + 1]) * ds)); }
  let t = 0;
  P[0].t = 0;
  for (let i = 1; i < n; i++) { t += (P[i].s - P[i - 1].s) / Math.max(0.4, (P[i].v + P[i - 1].v) / 2); P[i].t = t; }
  plan.total = t;
}
```

**The cruise speed is chosen per trip.** It tries 250 m/s first. If the whole trip takes longer than `FLIGHT.target` (300 s), a bisection finds the slowest cruise up to 400 m/s that gets it in on time. With taxiing back at real speed, most trips now cruise at the top speed:

```js
  // the fastest cruise you'd need (up to the limit) to get there in time
  let cruise = FLIGHT.cruise;
  speeds(plan, cruise);
  if (plan.total > FLIGHT.target) {
    let lo = cruise, hi = FLIGHT.maxCruise;
    for (let it = 0; it < 8; it++) { const m = (lo + hi) / 2; speeds(plan, m); if (plan.total > FLIGHT.target) lo = m; else hi = m; }
    cruise = hi;
  }
  speeds(plan, cruise);
  plan.cruise = cruise;
```

## Heights

The height is the lowest of three curves: the climb, the cruise, and the descent worked backwards from the touchdown point. Each eases onto the runway over 150 m (`ramp`), so there's no kink at the wheels. A clearance rule then keeps the plane off the land around the airport:

```js
function heights(plan) {
  const P = plan.pts, n = P.length, ha = plan.a.h, hb = plan.b.h;
  let lift = P.findIndex((p) => (p.kind === 'roll' || p.kind === 'air') && p.v >= FLIGHT.lift);
  if (lift < 0) lift = P.findIndex((p) => p.kind === 'air');
  plan.liftIndex = lift;
  const sl = P[lift].s, std = P[plan.tdIndex].s;
  const fafY = FLIGHT.glide * FLIGHT.faf;
  for (let i = 0; i < n; i++) {
    const p = P[i];
    if (i < lift) { p.y = ha; continue; }
    if (i >= plan.tdIndex) { p.y = hb; continue; }
    const up = ha + ramp(p.s - sl, FLIGHT.climb), dd = std - p.s;
    const down = hb + (dd <= FLIGHT.faf ? ramp(dd, FLIGHT.glide) : ramp(FLIGHT.faf, FLIGHT.glide) + (dd - FLIGHT.faf) * FLIGHT.descent);
    p.y = Math.min(up, down, plan.cruiseY);
    // Rule: clear of the ground - a few metres 100 m from the wheels, 30 m from 600 m
    p.clear = plan.world.ground(p.x, p.z) + Math.min(30, 0.05 * Math.min(p.s - sl, dd));
    p.y = Math.max(p.y, p.clear);
  }
```

The top of the climb and the top of the descent are softened with a 13-sample moving average, well clear of the ground.

> **TRAP: smoothing over a hilltop dips into it.** The average of samples on either side of a crest is lower than the crest. After smoothing, the clearance height wins again (`Math.max(sum / c, P[i].clear)`). Without that, one trip came within 9 m of a hilltop.

**Pitch** is the slope, plus 3° of the wing's angle of attack in the air. On top of that, the nose comes up over the last 120 m of the take-off roll, and comes down over 150 m after touchdown.

**Bank** comes from how fast the heading turns: atan(v² × turn per metre / g), up to 26°. Heading grows to the left, so a left turn is a negative roll of the +sd (left) wing.

**Checked** by simulating every flight from the home airport at 0.05 s steps:
- no NaNs
- at most 1.2° of heading change a step (while taxiing)
- at least 21 m above the ground until the last 400 m

## The flight

`Flight` moves a cursor through the samples by time and blends between neighbours (`sample(t)`). The phase in words (boarding, pushback, taxiing, take-off, climbing, cruising, descending, final approach, landing, taxiing to the gate, arrived) triggers the cabin crew's lines in `main.js`.

**Drawing:** the plane is drawn into the FX buffer at its pose, so it costs no draw calls. It uses the same `airlinerModel` as the parked airliners. The plane's axes come from the heading, pitch and bank:

```js
  // the plane's axes: F forward, U up, S its +sd side (both with pitch and bank)
  axes() {
    const { h, pitch: th, bank: ph } = this.pose;
    const F = [Math.sin(h) * Math.cos(th), Math.sin(th), Math.cos(h) * Math.cos(th)];
    const S0 = [Math.cos(h), 0, -Math.sin(h)];
    const U0 = [-Math.sin(th) * Math.sin(h), Math.cos(th), -Math.sin(th) * Math.cos(h)];
    const c = Math.cos(ph), s = Math.sin(ph);
    const S = [S0[0] * c + U0[0] * s, S0[1] * c + U0[1] * s, S0[2] * c + U0[2] * s];
    const U = [U0[0] * c - S0[0] * s, U0[1] * c - S0[1] * s, U0[2] * c - S0[2] * s];
    return { F, U, S };
  }
  // model point -> world (the pose is at the main wheels, 19 m back from the nose)
  Q(ax) {
    const { F, U, S } = ax, o = this.pose;
    return (a, up, sd) => { const f = 19 - a; return [o.x + F[0] * f + U[0] * up + S[0] * sd, o.y + F[1] * f + U[1] * up + S[1] * sd, o.z + F[2] * f + U[2] * up + S[2] * sd]; };
```

It also gets:
- nav lights: red on the left wingtip, green on the right
- a white strobe on the tail every 1.2 s
- contrails above the cloud deck
- landing gear, which retracts above 250 m

**Cameras** (C):
- **chase:** behind and above, following the heading but not the bank
- **window:** a window seat ahead of the left wing
- **cockpit:** over the nose
- **flyby:** picks a spot ahead and to the side, and moves to a new one once the plane is well past

## The world during a flight

In `main.js` you're on foot but inactive, as on a train:

```js
// in the plane: you go where it goes (hold Space to speed up, except while
// it's close to the ground and moving fast - the world has to keep up)
function fly(dt) {
  const f = flights.flight, o = f.pose;
  const fast = keys.has('Space') && (o.agl > 500 || (!o.air && o.kind !== 'roll' && o.kind !== 'land'));
  const ph = f.update(dt * (fast ? 4 : 1));
  if (ph) cabin(ph, f);
  player.pos.set(o.x, o.y + 4, o.z);
  player.vel.set(0, 0, 0); player.vy = 0; player.onGround = true;
  if (f.done) arrive(f);
}
```

- **Streaming:** the world only loads around the plane while it's within 520 m of the ground. When the plane drops below that on the approach, the ground under it streams in nearest-first within the usual 5 ms budget.
- **The far view:** at cruise height the fog draws back to about 6 km, so the [far view](Fast-Jets#the-far-view) shows the land below through gaps in the cloud deck: hills, woods, rivers, highways, coastlines and towns as blocks. Over the sea it's open water with faint wave crests (until 16 Dec it was a plain grid, land and sea alike).
- **The cloud deck** (`sky.setDeck`): 150 flat clusters (icosahedron detail 0) in a 2.4 km field that wraps round the camera, 260 m below the cruise. It's built the first time you fly, and fades in and out over 4 s.
- **Switched off while you fly:**
  - zombies, above 300 m
  - shooting, races and pickups
  - the dragon's damage and its "aloft" timer (you're a passenger)
  - R

![Above the deck, the land below](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/flight-cruise-land.png)
![Climbing out](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/flight-climb.png)
![The window seat](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/flight-window.png)
![The flyby camera on the approach](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/flight-flyby.png)

## The airport

> **TRAP: the free stand still rolls its dice.** `airport()` makes two `rnd()` calls per stand, for the scale and the livery. The middle stand is kept free for your plane, but it still makes both calls. If it skipped them, every helicopter after it would change.

```js
    const scale = k === 2 ? 0.7 : 0.95 + rnd() * 0.1;
    const livery = C.livery[Math.floor(rnd() * C.livery.length)];     // (rolled even for the free stand, so nothing after it moves)
    if (k !== 1) airliner(T, su, 110, 1, scale, livery);
```

The DEPARTURES door is drawn lit cyan on the terminal front. The desk spot is 4 m in front of it (`AIRPORT.desk`), and counts within 4.5 m. Arriving, you walk out of that door facing the car park. Two [fast jets](Fast-Jets) are parked last in the layout, so they moved nothing either.

## Testing

- `zrt.fly(i)` starts flight `i` from the airport nearest you, on the house.
- `zrt.flights.flight.t = 140` jumps to any time. The cursor only moves forward, so only jump forward.
- `zrt.flightCam(0-3)` picks the camera.
- `zrt.flights.flight.plan` has the samples and the indices of the cusp, lift-off, top of climb, top of descent and touchdown.

![At the gate](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/flight-gate.png)
![The door](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/flight-door.png)

Related: [Fast jets and the far view](Fast-Jets), [Industrial sites](Industrial-Sites) (the airport layout), [The sea and coast](The-Sea-And-Coast) (countries), [Racing and derby](Racing-And-Derby) (the same speed-limit passes), [Performance rules](Performance-Rules).
