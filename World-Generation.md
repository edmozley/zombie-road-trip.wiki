# World generation

Everything here lives in `src/world.js` and `src/noise.js`. Neither file touches Three.js: they answer "what is at `(x, z)`?" and nothing else.

## Determinism: the one rule

The world is a pure function of `(seed, x, z)`. That is what lets a chunk be thrown away when you drive off and rebuilt identically when you return, with nothing saved anywhere.

`noise.js` gives three tools, and each has its job:

```js
// Integer hash of up to three ints -> uint32
export function hash32(a, b, c = 0) { ... }

// Deterministic random number in [0,1) for an integer cell + salt
export function rand2(x, z, seed, salt = 0) {
  return hash32(x, z, (seed * 7919 + salt * 104729) | 0) / 4294967296;
}

// Small sequential PRNG for when one cell needs many random numbers
export function mulberry32(a) { ... }
```

- **`rand2(i, j, seed, salt)`** - one random number for one grid cell. Different `salt` values give independent numbers for the same cell (the settlement code uses salts 11, 12, 13 and 14 for "is there a town", "how big", and the two halves of its name).
- **`mulberry32(hash32(i, j, ...))`** - when one cell needs a whole sequence, for example laying out an airport. Seed it from the cell, then call it as often as you like.
- **`createNoise2D(seed)`** - smooth simplex noise, and `fbm()` to stack octaves of it.

`Math.random()` is **never** used for the world. It's fine for zombies, tracers and other things that don't need to be the same next time.

## Settlements sit on highway intersections

Highways run every 800m in both directions. Each intersection rolls once for nothing, a village, a town or a city, so every settlement is on the road network:

```js
settlementAt(i, j) {
  const key = i + ',' + j;
  let s = this.settlements.get(key);
  if (s !== undefined) return s;
  const r = rand2(i, j, this.seed, 11);
  const r2 = rand2(i, j, this.seed, 12);
  s = null;
  // Always put a town at the spawn intersection so the start is lively.
  const forced = i === 0 && j === 0;
  // Rule: nobody founds a town in the middle of a river, or in the sea
  const rv = this.riverRaw(i * HIGHWAY, j * HIGHWAY);
  const flooded = (rv && rv.mask > 0.2 && rv.dist < 200) || this.coast(i * HIGHWAY, j * HIGHWAY) < 300
    || this.rangeEnv(i * HIGHWAY, j * HIGHWAY) > RANGE.town;   // and nobody builds a town up in the mountains
  if (forced || (r < 0.55 && !flooded)) {
    let kind, peak, radius;
    if (forced || r < 0.1) { kind = 'city'; peak = 0.95 + r2 * 0.1; radius = 420 + r2 * 160; }
    else if (r < 0.3) { kind = 'town'; peak = 0.45 + r2 * 0.2; radius = 240 + r2 * 120; }
    else { kind = 'village'; peak = 0.26 + r2 * 0.1; radius = 130 + r2 * 60; }
    // Rule: a town near the sea sprawls down to it (seaside towns grow
    // along the seafront): up to 350 m bigger within 1.2 km of the coast
    const cst = this.coast(i * HIGHWAY, j * HIGHWAY);
    if (cst < 1200) radius += (kind === 'village' ? 150 : 350) * (1 - Math.max(0, cst - 300) / 900);
    // names in the country's own style (home: English)
    const country = this.countryAt(i * HIGHWAY, j * HIGHWAY), pool = country.names || [PREFIX, SUFFIX];
    const name = pool[0][Math.floor(rand2(i, j, this.seed, 13) * pool[0].length)] +
      pool[1][Math.floor(rand2(i, j, this.seed, 14) * pool[1].length)];
    s = { i, j, x: i * HIGHWAY, z: j * HIGHWAY, kind, peak, radius, name };
  }
  this.settlements.set(key, s);
  return s;
}
```

The result is cached in a `Map`, including `null` for "no settlement here", so each intersection is only ever rolled once per session. The name is a prefix plus a suffix (Dun + bridge, Black + moor), each picked with its own salt.

## Urban density: the number everything follows

For any point, `d` is how "urban" it is, from 0 (countryside) to about 1 (the heart of a city):

```
d = peak × (1 − distance / radius')^1.3
```

where `radius'` is the settlement's radius wobbled by noise so towns aren't perfect circles. Because settlements sit on the 800m grid and a radius is under 600m, only the four corners of the current highway square can reach a point:

```js
densityInfo(x, z) {
  const i0 = Math.floor(x / HIGHWAY), j0 = Math.floor(z / HIGHWAY);
  let best = 0, bestS = null;
  const wobble = 1 + 0.28 * this.nEdge(x * 0.004, z * 0.004);
  for (let di = 0; di <= 1; di++) {
    for (let dj = 0; dj <= 1; dj++) {
      const s = this.settlementAt(i0 + di, j0 + dj);
      if (!s) continue;
      const dx = x - s.x, dz = z - s.z;
      const t = Math.sqrt(dx * dx + dz * dz) / (s.radius * wobble);
      if (t >= 1) continue;
      const d = s.peak * Math.pow(1 - t, 1.3);
      if (d > best) { best = d; bestS = s; }
    }
  }
  return { d: best, s: bestS };
}
```

Zones are just thresholds on `d`:

| d | Zone | What appears |
|---|---|---|
| < 0.12 | Countryside | No pavements. Trees or cacti, boulders, farms, masts, roadside petrol stations |
| ≥ 0.12 | Suburbs | Streets every 50m with pavements, houses with gardens |
| ≥ 0.25 | Town centre | Shops |
| ≥ 0.45 | City | Offices and flats |
| ≥ 0.70 | Downtown | Skyscrapers |

The same `d` also sets building height (see [Buildings and facades](Buildings-And-Facades)), how many zombies spawn, whether rivers survive, and whether the ground is flattened.

## Biomes blend, they don't switch

```js
biome(x, z) {
  const t = this.nTemp(x * 0.00045, z * 0.00045);
  const m = this.nMount(x * 0.0006, z * 0.0006);
  return {
    desert: smoothstep(0.15, 0.45, t),
    mountain: smoothstep(0.2, 0.6, m) * (1 - smoothstep(0.15, 0.45, t) * 0.7),
  };
}
```

Both values are 0..1 and smooth, so grassland fades into desert ("The Wastes") or highlands over hundreds of metres. Mountains are damped in the desert, so you don't get snow-capped dunes.

## The four height layers: use the right one

This is the most important table in the codebase. There are four functions that all return "a height at `(x, z)`", each building on the one before:

| Function | What it is | Used for |
|---|---|---|
| `baseHeight` | natural land, plus a plateau under cities | site planning only |
| `graded` | `baseHeight` with highways and site access roads graded flat, and sites levelled | |
| `ground` | `graded` with river channels carved in | the terrain mesh |
| `height` | `ground` or a bridge deck, whichever is higher | anything you stand or drive on: car, zombies, roads, props |

### baseHeight: land, flattened under towns

```js
baseHeight(x, z) {
  const b = this.biome(x, z);
  let h = fbm(this.nHeight, x * 0.0022, z * 0.0022, 4) * (14 + 70 * b.mountain);
  h += this.nDetail(x * 0.02, z * 0.02) * (0.9 - 0.5 * b.desert);
  // desert dunes: long smooth ridges
  if (b.desert > 0) h += b.desert * 3 * Math.abs(this.nDetail(x * 0.006 + 50, z * 0.012));
  // Cities are built on flattened ground
  const d = this.density(x, z);
  if (d > 0.01) {
    const plateau = this.nPlateau(x * 0.0008, z * 0.0008) * 12;
    h = lerp(h, plateau, smoothstep(0.01, 0.16, d));
  }
  return h;
}
```

The mountain factor scales the hills from ±14m to ±84m. The dunes use `abs()` of noise, which turns smooth waves into sharp-crested ridges. Towns blend towards a very slow "plateau" noise as density rises, so cities sit on gently rolling flat ground instead of being draped over hills.

### graded: roads cut into the land

Highways are graded flat across their width, blending back to the land over 32m:

```js
const X0 = Math.round(x / HIGHWAY) * HIGHWAY;
const dx = Math.abs(x - X0);
if (dx < 32) h = lerp(h, this.baseHeight(X0, z), 1 - smoothstep(HIGHWAY_HALF + PAVEMENT, 32, dx));
```

The trick is sampling `baseHeight(X0, z)`: the height **on the centre line**. Everything within the tarmac gets the same height, so the road is level side to side but still follows the land along its length. Industrial sites are levelled to a platform `s.h0`, and their access roads ease into it over the last 60m before the gate.

### ground: rivers carved in

`ground()` adds levees and a riverbed. See [Rivers and bridges](Rivers-And-Bridges).

### height: what you actually stand on

```js
height(x, z) {
  const g = this.ground(x, z);
  const BW = HIGHWAY_HALF + 1.2;
  const X0 = Math.round(x / HIGHWAY) * HIGHWAY, Z0 = Math.round(z / HIGHWAY) * HIGHWAY;
  let h = g;
  if (Math.abs(x - X0) < BW) h = Math.max(h, this.deck(X0, z));
  if (Math.abs(z - Z0) < BW) h = Math.max(h, this.deck(x, Z0));
  return h;
}
```

Where a highway crosses a river, the bridge deck is higher than the riverbed, so `max()` puts you on the bridge. The terrain mesh uses `ground()` (it must dip under the bridge), and everything that moves uses `height()`.

## Compounds and depots: per-block rules

`placeForBlock(bx, bz)` decides whether a 50 m block is a survivors' compound (town density, about one block in 60) or a food depot (the suburbs, about one in 50) - never on a highway, by the river or in a site's grounds. It's here, as pure rules, so the job board can find places kilometres away without building their chunks (`placesNear`). See [Compounds and missions](Compounds-And-Missions).

## describe(): the place name in the HUD

```js
describe(x, z) {
  const { d, s } = this.densityInfo(x, z);
  const zone = this.zoneName(d);
  if (zone && s) return `${s.name} — ${zone}`;
  const site = this.siteAt(x, z);
  if (site && this.siteOutside(site, x, z) < 20) return site.name;
  const r = this.river(x, z);
  if (r && r.dist < r.half + 15) return 'The River';
  const b = this.biome(x, z);
  if (b.desert > 0.5) return 'The Wastes';
  if (b.mountain > 0.5) return 'The Highlands';
  if (this.forest(x, z) > 0.5) return 'The Woods';
  return 'Open road';
}
```

The order is the priority: a town beats a site, a site beats a river, and so on.

## The sea

The land is lifted 18 m (`LAND_LIFT`) above sea level and, within 700 m of the coast, blends into a beach or a cliff; settlements aren't founded within 300 m of the sea, and seaside towns sprawl down to it. All of that is on [The sea and the coast](The-Sea-And-Coast).

## Related

- [Rivers and bridges](Rivers-And-Bridges)
- [Industrial sites](Industrial-Sites) - `siteForCell` and its re-entry guard
- [Code traps](Code-Traps) - the height-layer recursion trap
