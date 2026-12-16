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
  // Rule: rivers dwindle away entering a town centre
  const d = this.density(x, z);
  const town = 1 - smoothstep(0.15, 0.3, d);
  const half = (6 + 7 * (this.nRiverWidth(x * 0.002, z * 0.002) * 0.5 + 0.5)) * raw.mask * town;
  if (half < 2 || raw.dist > half + RIVER_BANK + 25) return null;
  // Water level follows a smoothed version of the land, 3m below it
  ...
  return { dist: raw.dist, half, W: smooth - 3 };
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
  const outer = r.half + RIVER_BANK;
  h += Math.max(0, r.W + 1 - h) * (1 - smoothstep(outer, outer + 25, r.dist));
  if (r.dist < outer) {
    const bed = r.W - 0.6 - 0.8 * Math.max(0, 1 - r.dist / r.half);
    h = lerp(bed, h, smoothstep(r.half * 0.6, outer, r.dist));
  }
  return h;
}
```

1. **Levees.** Near the river, land is raised to at least 1m above the water, fading back to normal over 25m. Without this, wherever the smoothed water level sits above the real land, water would "spill" across the countryside.
2. **The bed.** Inside the channel the ground dips to 0.6m below the water at the bank and 1.4m in the middle, blending up the 10m bank slope (`RIVER_BANK`).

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
// Rivers: wading through water drags the car almost to a stop
const water = this.world.waterAt(this.pos.x, this.pos.z);
this.inWater = water !== null && this.pos.y < water - 0.2;
if (this.inWater) {
  const k = Math.exp(-2.2 * dt);
  this.vel.x *= k; this.vel.z *= k;
  ...
}
```

`exp(-k × dt)` is frame-rate independent drag: the car loses the same speed per second whether the game runs at 30 or 144fps.

## Related

- [World generation](World-Generation) - the height layers
- [The ground shader](Ground-Shader) - how water is drawn
