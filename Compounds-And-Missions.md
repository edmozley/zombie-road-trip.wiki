# Compounds and missions

Survivors have walled themselves into town blocks. Zombies can't get in, turrets on the corner towers shoot the ones that crowd the gate, and each compound has a job board: fetch food from a depot, or ferry people between compounds.

![A compound under attack, green tracers from its turrets](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/compound.png)

| | |
|---|---|
| ![The job board](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/job-board.png) | ![A van in a food depot's loading bay](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/food-depot.png) |
| The board checks your vehicle: crates and seats | A food run: stop in the hatched bay to load |

## Files

| File | What it does |
|---|---|
| `src/world.js` | `placeForBlock` (where compounds and depots go - pure rules) and `placesNear` (finding them kilometres away) |
| `src/compounds.js` | Building a compound or a depot into a chunk; the `Turrets` |
| `src/chunks.js` | Calls them from `buildBlock`; `out.compounds`, `out.depots`; `blocked(x, z, forZombies)` |
| `src/missions.js` | The job board and the jobs |
| `src/vehicles.js` | `cargo` and `seats` in each spec |
| `src/main.js` | `compoundAt`, `atPlace`, opening the board (M), paying out, the job line, steering the beacon |

## Where they go: pure rules

```js
// ---- Compounds and food depots -----------------------------------------
// Survivors wall themselves into a whole town block; their food comes from
// depots on the edge of town. Pure rules (no chunk needed), so missions can
// find places kilometres away. Rules:
//  - compounds: town density up to the edge of downtown (towers leave no
//    room for a yard), about one block in 60 (a little more in cities):
//    a town gets one or two, a city a few
//  - depots: the suburbs of any settlement (where lorries could reach a
//    warehouse), about one block in 50
//  - never a block on a highway (petrol stations and through traffic), never
//    by the river, never inside an industrial site's grounds
placeForBlock(bx, bz) {
  const key = bx + ',' + bz;
  let p = this.places.get(key);
  if (p !== undefined) return p;
  p = null;
  const X0 = bx * BLOCK, Z0 = bz * BLOCK, mx = X0 + BLOCK / 2, mz = Z0 + BLOCK / 2;
  const md = (a) => ((a % HIGHWAY) + HIGHWAY) % HIGHWAY;
  const onHighway = md(X0) === 0 || md(X0 + BLOCK) === 0 || md(Z0) === 0 || md(Z0 + BLOCK) === 0;
  const { d, s } = this.densityInfo(mx, mz);
  const r = rand2(bx, bz, this.seed, 71);
  let type = null;
  if (d >= ZONE.TOWN && d < ZONE.DOWNTOWN && r < (d >= ZONE.CITY ? 0.02 : 0.016)) type = 'compound';
  else if (d >= ZONE.SUBURB && d < ZONE.TOWN && r < 0.02) type = 'depot';
  if (type && s && !onHighway && !this.wet(mx, mz, 30)) {
    const site = this.siteForCell(Math.floor(X0 / HIGHWAY), Math.floor(Z0 / HIGHWAY));
    const inSite = site && site.type !== 'wind' && X0 + BLOCK > site.x0 - 15 && X0 < site.x1 + 15 && Z0 + BLOCK > site.z0 - 15 && Z0 < site.z1 + 15;
    if (!inSite) {
      const k = rand2(bx, bz, this.seed, 72);
      // named after their part of town, so two in one city don't clash (south is +z, east +x)
      const ang = Math.atan2(mx - s.x, mz - s.z), far = Math.hypot(mx - s.x, mz - s.z) > s.radius * 0.3;
      const part = !far ? 'Central' : ['South', 'East', 'North', 'West'][Math.round(((ang / (Math.PI / 2)) % 4 + 4) % 4) % 4];
      const name = type === 'compound' ? `${part} ${s.name} ${COMPOUND_NAMES[Math.floor(k * COMPOUND_NAMES.length)]}` : type === 'pit' ? `${part} ${s.name} Robot Pit` : `${part} ${s.name} Food Depot`;
      p = { id: ({ compound: 'c', depot: 'd', pit: 'p' })[type] + key, type, bx, bz, x: mx, z: mz, name, town: s.name };
    }
  }
  this.places.set(key, p);
  return p;
}
```

This lives in `world.js`, not in the chunk builder, for one reason: **missions need to know about places you haven't been near.** A job board offers a depot 2 km away; that depot's chunk has never been built. Because the rule only needs the block's density, the highway grid, the river and the site plan, `placesNear` can scan every block of every settlement in range without building anything:

```js
// every compound and depot within `range` of (x, z), nearest first
placesNear(x, z, range) {
  const out = [];
  const i0 = Math.floor((x - range) / HIGHWAY), i1 = Math.ceil((x + range) / HIGHWAY);
  const j0 = Math.floor((z - range) / HIGHWAY), j1 = Math.ceil((z + range) / HIGHWAY);
  for (let i = i0; i <= i1; i++) for (let j = j0; j <= j1; j++) {
    const s = this.settlementAt(i, j);
    if (!s) continue;
    const R = s.radius * 1.3;
    for (let bx = Math.floor((s.x - R) / BLOCK); bx <= Math.floor((s.x + R) / BLOCK); bx++)
      for (let bz = Math.floor((s.z - R) / BLOCK); bz <= Math.floor((s.z + R) / BLOCK); bz++) {
        const p = this.placeForBlock(bx, bz);
        if (p && !out.includes(p) && Math.hypot(p.x - x, p.z - z) < range) out.push(p);
      }
  }
  return out.sort((a, b) => Math.hypot(a.x - x, a.z - z) - Math.hypot(b.x - x, b.z - z));
```

Names come from the town and the part of town (the compass direction from the centre; "Central" near the middle), because a city has several and "Dunbridge Haven" twice was confusing. In this world south is +z and east +x - the solar panels face +z.

In `buildBlock` the check comes **before anything draws from the block's `rng`**, and before the petrol station roll, so turning a block into a compound changes no other block ([trap 16](Code-Traps#16-drawing-from-the-blocks-rng-adds-randomness-everywhere-after-it)):

```js
// A compound or a food depot takes the whole block (world.placeForBlock has
// the rules). Checked before anything draws from rng, so no other block
// changes. The gate faces a street, as front doors do.
const place = world.placeForBlock(bx, bz);
if (place) {
  const sides = [['n', cn], ['s', cs], ['w', cw], ['e', ce]].filter(([, c]) => c > 2);
  const streets = sides.filter(([, c]) => c < 9);
  const pick = (streets.length ? streets : sides.length ? sides : [['n', 0]]);
  const front = pick[Math.floor(rand2(bx, bz, world.seed, 73) * pick.length)][0];
  ({ compound: buildCompound, depot: buildDepot, pit: buildPit })[place.type](world, b, out, place, lx0, lz0, lx1, lz1, front);
  return;
}
```

Counted from the start: 15 compounds and 16 depots within 4 km. A chunk with a compound builds in 3.6 ms.

## Building one: a frame that turns

```js
// Compound rules:
//  - A whole town block behind a 4.5 m wall, with one gate onto a street
//    (the side with a street, as front doors do - see buildings.js).
//  - A watchtower on each corner, each with an automatic turret.
//  - Tents along the back wall, a water tower in a back corner, sandbags
//    either side of the gate, survivors round a fire: the middle of the yard
//    stays clear so a lorry can turn in it and a helicopter can land.
//  - Zombies can't get in, even through the open gate (the guards see to
//    that): the walls' area is in `out.compounds`, and ChunkManager.blocked
//    treats it as solid for zombies only. The turrets shoot those that crowd
//    the gate.
```

The gate faces whichever side of the block has a street, so the layout has to work facing any of four ways. Everything is placed in a local frame - `u` along the gate side, `v` inward from it - and turned into world coordinates. Because the frame only ever turns by right angles, every box stays axis-aligned (which colliders need):

```js
// A local frame on the lot: u along the front (gate) side, v inward from it.
// Every box is turned into an axis-aligned world box, since the frame only
// ever turns by right angles.
function frame(lx0, lz0, lx1, lz1, front) {
  const W = front === 'n' || front === 's' ? lx1 - lx0 : lz1 - lz0;
  const D = front === 'n' || front === 's' ? lz1 - lz0 : lx1 - lx0;
  const L = (u, v) => front === 'n' ? [lx0 + u, lz0 + v] : front === 's' ? [lx1 - u, lz1 - v]
    : front === 'w' ? [lx0 + v, lz1 - u] : [lx1 - v, lz0 + u];
  const rect = (u0, v0, u1, v1) => {
    const [ax, az] = L(u0, v0), [bx, bz] = L(u1, v1);
    return { x0: Math.min(ax, bx), z0: Math.min(az, bz), x1: Math.max(ax, bx), z1: Math.max(az, bz) };
  };
  return { W, D, L, rect };
}
```

Walls (with razor wire), gate posts and beam, four watchtowers, tents, the water tower, sandbags, a flagpole and the survivors are ordinary chunk geometry: no draw calls of their own. The compound's walled area goes into `out.compounds` with its turrets; a depot's loading bay goes into `out.depots`.

## Zombies can't get in

The gate is open - you drive in through it - so walls alone wouldn't keep zombies out. Instead the whole walled area is solid **to zombies only**:

```js
// Is a point inside any building? (zombies, grenades, shells.) For zombies
// (`forZombies`) a compound's whole area counts too: they can't get in,
// not even through the open gate.
blocked(x, z, forZombies = false) {
  const ch = this.chunks.get(this.key(Math.floor(x / CHUNK), Math.floor(z / CHUNK)));
  if (!ch) return false;
  for (const c of ch.colliders) if (x > c.x0 && x < c.x1 && z > c.z0 && z < c.z1) return true;
  for (const c of this.extra) if (x > c.x0 && x < c.x1 && z > c.z0 && z < c.z1) return true;
  if (forZombies) for (const c of ch.compounds) if (x > c.x0 && x < c.x1 && z > c.z0 && z < c.z1) return true;
```

Zombies pass `true` (moving and spawning); grenades and shells don't, so a grenade thrown inside a compound behaves normally. Tested: a zombie placed in the gateway, walking straight at you in the yard, never gets in.

## Turrets

```js
// only compounds near you run their turrets
update(dt, px, pz) {
  this.active.length = 0;
  for (const ch of this.chunks.chunks.values()) for (const c of ch.compounds) {
    if (Math.hypot(c.x - px, c.z - pz) < 250) for (const t of c.turrets) this.active.push(t);
  }
  const Z = this.zombies;
  for (const t of this.active) {
    t.cool -= dt;
    if (t.target && (t.target.state === 'dead' || Math.hypot(t.target.x - t.x, t.target.z - t.z) > TURRET_RANGE)) t.target = null;
    if (!t.target && t.cool <= 0) {
      // the nearest zombie in range that it has a clear shot at
      let best = null, bd = TURRET_RANGE;
      for (const z of Z.list) {
        if (z.state === 'dead') continue;
        const d = Math.hypot(z.x - t.x, z.z - t.z);
        if (d < bd) { bd = d; best = z; }
      }
      if (best && this.clear(t, best)) t.target = best;
      else t.cool = 0.25;                       // look again in a moment
      }
      ...
```

- **Only compounds within 250 m run.** Everything else is scenery.
- **A scan of the zombie list only when a turret has no target** (and then at most four times a second), plus a `rayBlock` to make sure it has a clear shot. A few thousand distance checks a second in a busy city: nothing.
- **Drawn into the FX buffer:** about 15 lines each (a post, a drum, twin barrels), turning to track.
- **Their kills aren't yours:** `zombies.hit(..., yours = false)` skips the cash and the kill count, so a compound can't farm money for you.

Tested: 8 zombies round the walls, all 8 dead in 8 s, none counted to you.

## The job board

```js
// Missions: jobs from a compound's board (M inside a compound). One job at a
// time; the beacon and the minimap guide you to each step.
//
//  - Food run: load crates at a food depot (stop in its hatched loading bay
//    for 2.5 s) and bring them back. Paid per crate, more for a longer haul,
//    so a van or a lorry earns far more than a hatchback.
//  - Passengers out: take a group from here to another compound.
//  - Passengers in: collect a group from another compound, bring them here.
//    Families stay together: you need a seat for every one of them.
//  - Steps happen when you STOP in the right place, in a vehicle (people and
//    crates don't walk). Wreck the vehicle with them aboard and the job fails.
//  - Swap vehicles mid-job and they come with you - if they fit.
//
// The board offers the same three jobs until you take one (they're picked
// when you first open it), so you can come back with a bigger vehicle.
```

What a vehicle carries:

| Vehicle | Crates | Seats |
|---|---|---|
| Army lorry | 12 | 12 |
| Van | 8 | 2 |
| Helicopter | 4 | 4 |
| Hatchback | 3 | 4 |
| Armoured car | 3 | 6 |
| Your car | 2 | 3 |
| Army helicopter | 2 | 2 |
| Dune buggy | 1 | 1 |
| Motorbike | 0 | 1 |
| Tank | 0 | 0 |

Pay: a food run is `25 + distance / 40` pounds a crate (rounded to £5); people are `30 + distance / 25` each. So a van of 8 crates from a depot 880 m away pays £360, and the board says so before you take it.

Each step is checked every frame:

```js
const [kind, p] = j.steps[j.step];
if (!inVehicle || car.speed > 1.5 || !at(p)) { this.holdT = 0; return 0; }
```

`at(p)` comes from `main.js`: is your vehicle inside that compound's walls, or that depot's loading bay? The step then needs you to stay stopped for a moment (2.5 s to load, 2 s to climb in, 1.5 s to deliver).

The job's current target becomes the HUD's selected place, so the navigation beacon, the arrow and the minimap all point at it without any new code.

## How it was tested

In a throwaway `tools/logic.html` ([Testing](Testing)): placement counts and chunk build time, the compound being solid to zombies only, a zombie at the gate never getting in, turrets clearing the walls without paying you, the board offering all three jobs, a whole food run in a van (8 crates, £360), passengers refusing a motorbike and boarding a lorry, a swap that won't carry the load being refused, and a wreck failing the job. Screenshots from `tools/run.html` scenes.

## Related

- [Vehicles and helicopters](Vehicles-And-Helicopters) - what you carry it all in
- [Zombies and effects](Zombies-And-Effects) - the zombies the turrets shoot, and the FX buffer
- [Buildings and facades](Buildings-And-Facades) - the front-door rule the gate follows
- [World generation](World-Generation) - density and zones
