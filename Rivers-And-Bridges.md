# Rivers and bridges

Rivers are the cleverest maths in the game, because a river has to be a *line* (with a width and a distance from it), but noise gives you a *field*. This page shows how one becomes the other, and how highways bridge them.

![A river beside the highway in open country](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/bridge.png)

## A river is where noise crosses zero

Take one slow noise field. Wherever it crosses zero is a smooth, winding, never-ending curve. That curve is the river's centre line. The problem is the width: noise near zero is not "metres from the river", so a river would be thin where the noise changes quickly and fat where it changes slowly.

The fix is a first-order distance estimate: divide the noise value by how steeply it is changing (its gradient). That turns "noise units" into metres:

```js
riverRaw(x, z) {
  const f = RIVER_FREQ;
  const n = this.nRiver(x * f, z * f);
  if (Math.abs(n) > 0.07) return null;            // quick reject: far from any river
  const e = 2;
  const gx = (this.nRiver((x + e) * f, z * f) - n) / e;
  const gz = (this.nRiver(x * f, (z + e) * f) - n) / e;
  const dist = Math.abs(n) / Math.max(Math.hypot(gx, gz), 1e-7);
  const mask = smoothstep(-0.1, 0.2, this.nRiverMask(x * 0.00025, z * 0.00025));
  return { dist, mask };
}
```

- **The quick reject** matters for speed. Almost every point in the world is far from a river, and `|n| > 0.07` throws those out after one noise call instead of three.
- **The gradient** is taken by finite differences, 2m each way.
- **The mask** is a second, even slower noise. Where it is low, the river fades away. That's how rivers rise from a source and peter out, instead of every zero-line in the world being a river.

## From raw distance to a real river

```js
river(x, z) {
  const raw = this.riverRaw(x, z);
  if (!raw || raw.mask <= 0) return null;
  const sc = this.coast(x, z);
  if (sc < -20) return null;                        // it has reached the sea
  // Rule: rivers rise in the foothills of a range (no gorges through the peaks)
  const E = this.rangeEnv(x, z, this._who, this._raw);
  if (E >= RANGE.river[1]) return null;
  // Rule: rivers dwindle away entering a town centre
  const d = this.density(x, z);
  const town = 1 - smoothstep(0.15, 0.3, d);
  const half = (6 + 7 * (this.nRiverWidth(x * 0.002, z * 0.002) * 0.5 + 0.5)) * raw.mask * town * (1 - smoothstep(RANGE.river[0], RANGE.river[1], E));
  if (half < RIVER_MIN || raw.dist > half + RIVER_BANK + 25) return null;
  // Water level follows a smoothed version of the land, 3m below it
  const b = this.biome(x, z);
  let smooth = this.nHeight(x * 0.0022, z * 0.0022) * 0.533 * (14 + 70 * b.mountain);
  if (d > 0.01) smooth = lerp(smooth, this.nPlateau(x * 0.0008, z * 0.0008) * 12, smoothstep(0.01, 0.16, d));
  // rivers run down to meet the sea: their water level falls to just
  // above sea level over the last 1.5 km
  const W = lerp(SEA + 0.3, smooth + LAND_LIFT - 3, smoothstep(0, 1500, sc));
  return { dist: raw.dist, half, W };
}
```

- **Half-width** is 6-13m, set by a third noise, then scaled by the mask (rivers narrow as they fade) and by density (they dwindle away entering a town centre, so towns aren't cut in half).
- **The water level `W`** follows a *smoothed* copy of the terrain: the same height noise with only its first octave, 3m below it. Real rivers don't climb every bump, and this stops the water surface following each little hill.

## Carving the channel

`ground()` takes the graded land and shapes it around the river in two steps:

```js
ground(x, z) {
  let h = this.graded(x, z);
  const r = this.river(x, z);
  if (!r) return h;
  const land = h, outer = r.half + RIVER_BANK;
  h += Math.max(0, r.W + 1 - h) * (1 - smoothstep(outer, outer + 25, r.dist));
  if (r.dist < outer) {
    const bed = r.W - 0.6 - 0.8 * Math.max(0, 1 - r.dist / r.half);
    h = lerp(bed, h, smoothstep(r.half * 0.6, outer, r.dist));
  }
  // TRAP: a river dwindling into a town centre stops dead once it's under
  // 2 m wide (river() gives null) - so its channel must fade out to the
  // land before that, or it ends in a sheer 3-4 m wall across the streets
  return lerp(land, h, smoothstep(RIVER_MIN, RIVER_MIN + 2, r.half));
}
```

1. **Levees.** Near the river, land is raised to at least 1m above the water, fading back to normal over 25m. Without this, wherever the smoothed water level sits above the real land, water would "spill" across the countryside.
2. **The bed.** Inside the channel the ground dips to 0.6m below the water at the bank and 1.4m in the middle, blending up the 10m bank slope (`RIVER_BANK`).
3. **Fading out (16 Dec).** A river dwindles as it enters a town centre and is gone once it's under `RIVER_MIN` (2 m) half-width. Its channel used to stay 3-4 m deep right up to that point, so it ended in a sheer wall - across the streets of Dunbridge's town centre, where a car tipped over on what looked like flat road. Now the whole river effect fades to the plain land as the half-width goes from 4 m down to 2 m.

## Drawing the water

In `chunks.js`, any terrain cell that has a vertex below the water level gets a flat quad at water level. It deliberately overshoots onto the banks, because the banks are higher and hide the overshoot:

```js
// Water surface: a quad at water level over every cell that touches water.
// It overshoots onto the banks, but the banks are higher, so they hide it.
if (anyWater) {
  b.mat = SURF.WATER;
  ...
}
```

`SURF.WATER` tells the [ground shader](Ground-Shader) to draw drifting ripples and a cheap fresnel sheen instead of grass. Under water, the terrain grid lines are drawn *on the water surface* in blue, so the wireframe stays readable.

## Bridges

Only highways get bridges. Town streets stop at the riverbank:

```js
// Rule: town streets stop at the riverbank (only highways get bridges)
if (kind === 'st' && urban[k] && world.wet(X(0, v), Z(0, v), half + 4)) urban[k] = false;
```

### The deck: a humped bridge in one line

```js
// The deck sits 4.5m above the water over the channel and slopes down at
// 12% beyond it until it meets the road: a classic humped bridge.
deck(rx, rz) {
  const r = this.river(rx, rz);
  if (!r) return -Infinity;
  return r.W + 4.5 - Math.max(0, r.dist - r.half) * 0.12;
}
```

`height()` takes `max(ground, deck)` across the highway's width (see [World generation](World-Generation)). Far from the river the deck has sloped below the road and `max()` ignores it. Near the river it rises above the road and you drive up onto the bridge. There is no "bridge object": the bridge exists wherever the deck formula wins.

### Building it: wherever the road is lifted

The road builder in `chunks.js` notices the lift and builds a bridge slice for that 5m segment:

```js
// Bridge: wherever the highway surface is lifted above the terrain
let onBridge = false;
if (kind === 'hw') {
  const ga = world.ground(X(0, va), Z(0, va)), gb = world.ground(X(0, vb), Z(0, vb));
  const da = pts[2][k][1] - 0.25, db = pts[2][k + 1][1] - 0.25;
  if (da > ga + 0.3 || db > gb + 0.3) {
    onBridge = true;
    urb = false;     // no pavements, lamps or wrecks on the bridge
    bridgeSeg(world, b, out, X, Z, va, vb, da, db, ga, gb, k);
  }
}
```

### Three types, chosen by the river's width

```js
// terrain below ga/gb. The river's width picks the engineering:
//   narrow (half < 8.5m)  -> concrete beam bridge on pillars
//   medium (half < 11m)   -> stone arch with solid spandrel walls
//   wide                  -> red steel through-truss you drive inside
const style = half < 8.5 ? 'beam' : half < 11 ? 'arch' : 'truss';
```

The **arch** rises from the banks to just under the deck at mid-river, an ellipse in the river's own distance:

```js
// y = W + (deck - T - W) * sqrt(1 - (dist / span)^2)
const archY = (v, deckY) => {
  const r = world.river(X(0, v), Z(0, v));
  if (!r) return deckY - T;
  const t = Math.min(1, r.dist / (r.half + 5));
  return r.W + (deckY - T - 0.4 - r.W) * Math.sqrt(1 - t * t);
};
```

The **truss** only goes over the water itself, with diagonals that alternate direction every 5m slice (`k % 2`) and overhead bracing high enough (6.5m) to drive under. Its approach spans sit on pillars like a beam bridge.

### Railings you can scrape along

Every slice registers a collider for each railing, with a `bottom` as well as a `top`:

```js
out.colliders.push({
  x0: ..., x1: ..., z0: ..., z1: ...,
  top: Math.max(da, db) + 1.2, bottom: Math.min(da, db) - 1.5,
});
```

The car skips a collider when it is entirely above `top` (flew over it) or below `bottom`. That `bottom` is what lets you drive along the riverbed *under* a bridge without hitting its railings. See [Car, cameras and HUD](Car-And-Cameras).

## Driving into the river

```js
// Rivers: wading through water drags it almost to a stop
const water = this.world.waterAt(this.pos.x, this.pos.z);
this.inWater = water !== null && this.pos.y < water - 0.2;
if (this.inWater) {
  const k = Math.exp(-2.2 * dt);
  this.vel.x *= k; this.vel.z *= k;
  ...
}
```

`exp(-k × dt)` is frame-rate independent drag: the car loses the same speed per second whether the game runs at 30 or 144fps.

## Boatyards and speedboats

![A boatyard on the river](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/boatyard.png)

`src/boatyards.js` puts a boatyard about every kilometre along the rivers, and the speedboats moored there are ordinary parked vehicles you can take.

```js
// Boatyards on the rivers, with speedboats you can take.
//
// Rules:
//  - Roughly one every kilometre of river, out in the countryside (a town
//    keeps its river for itself - and rivers narrow to nothing in town
//    centres anyway). A chunk gets one only if the river runs close to its
//    middle, is wide enough for boats, and the chunk beats every other river
//    chunk within 500 m on a hash - so they're spread out, never clustered.
//  - Never by a highway (bridges, traffic) and never in an industrial site.
//  - Laid out across the river: a boathouse up on the bank facing the water,
//    a gangway down to a floating jetty that reaches a third of the way out
//    (the rest stays clear for boats to pass), one or two speedboats moored
//    alongside it, pointing along the river. A fuel pump at the jetty (stop
//    beside it to refuel), a supply crate by the boathouse door, a flag.
//  - Countryside trees and boulders keep clear of it (out.avoid).
//
// Everything is chunk geometry, like any other building; the boats are
// parked vehicles (bakeVehicle), taken like any other.
```

**Spacing without a plan.** Nothing knows where a river goes as a whole - it's a noise field - so the yards can't be laid out along it. Instead each chunk asks a local question: is the river near my middle and wide enough, and do I beat every other such chunk within 500 m on a hash? Exactly one chunk in any neighbourhood wins, so yards come out spread along the river at roughly regular intervals, from purely local rules:

```js
if (r && v > 0.35 && world.density(x, z) < ZONE.SUBURB) {
  // the best river chunk within 500 m wins
  let best = true;
  for (let dx = -5; dx <= 5 && best; dx++) for (let dz = -5; dz <= 5; dz++) {
    if ((dx || dz) && rand2(cx + dx, cz + dz, world.seed, 91) > v && riverHere(world, cx + dx, cz + dz)) { best = false; break; }
  }
  if (best) yard = layout(world, cx, cz, x, z, r);
```

Tested over a 10 x 10 km square: 30 yards, about one per 1.2 km of boatable river, the closest two 752 m apart; checking the rule for all 10,000 chunks takes 10 ms.

**Which way is the bank?** The river only gives a distance to its middle line, so the yard works out "away from the river" as the gradient of that distance, steps back by the distance to find the middle, and lays everything out across the river from there: the boathouse on the bank at `half + 10`, the jetty from the bank a third of the way out (the rest stays clear for boats to pass), the boats moored alongside it pointing along the river.

**A jetty that runs diagonally.** Colliders are boxes on the world's axes, and one box round a diagonal jetty would be a huge invisible wall - with the moored boats inside it. So the jetty is built in 2.5 m pieces, each with its own small box: together they hug the jetty whatever its angle, and they're a floor (`floorAt`) you can stand on.

### Speedboats

![A speedboat at speed](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/speedboat.png)

A speedboat is a vehicle like any other (`SPECS.boat`), parked at the water's surface rather than on the river bed, and driven by `Car.sail`:

```js
// Speedboats. Rules: water only - wherever the river is too shallow (the
// bank, a sandbar, the land) you run aground: you stop dead, and it hurts
// if you were going fast. A rudder needs water flowing past it, so the
// boat only turns when it's moving, and it slides through a corner. The
// bow lifts as it speeds up; it bobs on the water when it's still.
sail(dt, input) {
  const s = this.spec;
  const alive = this.health > 0, hasFuel = this.fuel > 0 && alive && this.engineOn !== false;
  const fx = Math.sin(this.heading), fz = Math.cos(this.heading);
  let vF = this.vel.x * fx + this.vel.z * fz;
  let vR = this.vel.x * -fz + this.vel.z * fx;
  const throttle = hasFuel ? input.throttle : 0;
  if (throttle > 0) vF += throttle * s.accel * (1 - clamp(vF / s.top, 0, 1)) * dt;
  else if (throttle < 0) vF = Math.max(vF + throttle * (vF > 0.5 ? 18 : 6) * dt, -6);   // reverse is slow
  vF -= vF * (0.25 + Math.abs(vF) * 0.01) * dt;                                       // water drag
  vR *= Math.exp(-s.grip * dt);
  this.steer += ((alive ? input.steer : 0) * s.steer - this.steer) * Math.min(1, dt * 6);
  this.heading += this.steer * clamp(Math.abs(vF) / 8, 0, 1) * 1.6 * dt * Math.sign(vF || 1);
  if (hasFuel) this.fuel = Math.max(0, this.fuel - (0.03 + Math.max(0, throttle) * 0.3) * s.burn * dt);
  const nfx = Math.sin(this.heading), nfz = Math.cos(this.heading);
  this.vel.x = nfx * vF - nfz * vR;
  this.vel.z = nfz * vF + nfx * vR;
  const ox = this.pos.x, oz = this.pos.z;
  this.pos.x += this.vel.x * dt;
  this.pos.z += this.vel.z * dt;
  // aground? (no water here, or too shallow for the hull)
  const w = this.world.waterAt(this.pos.x, this.pos.z);
  if (w === null || this.world.height(this.pos.x, this.pos.z) > w - 0.5) {
    const hit = this.speed;
    this.pos.x = ox; this.pos.z = oz;
    this.vel.multiplyScalar(-0.15);
    if (hit > 10) { this.damage((hit - 10) * 1.5); this.impact = Math.max(this.impact, hit * 0.4); }
    }
    ...
```

- **Water only.** After every move it checks there's water under it, deep enough for the hull (0.5 m); if not, it's aground: back to where it was, the speed bounced away, and damage over 10 m/s. Tested: rammed into the bank at 22 m/s it stops dead and loses 22% health; driven for 20 s down the river it never left the water.
- **A rudder needs speed.** The turn rate scales with forward speed up to 8 m/s, so a stopped boat doesn't turn at all (tested), and low grip lets it slide through corners.
- **Bridges.** Bridge railings have a `bottom`, so a boat at water level passes under them.
- **The wake** is a V of foam lines from the stern into the FX buffer, longer the faster you go.
- **Getting off.** From a boat `toggleVehicle` tries a ring of spots round it at three distances; `place()` refuses water, so you step onto the jetty or the bank, and stays put if there's nowhere ("pull up at the bank or a jetty").

## Related

- [World generation](World-Generation) - the height layers
- [The ground shader](Ground-Shader) - how water is drawn
