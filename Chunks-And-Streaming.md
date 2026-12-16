# Chunks and streaming

The world is cut into 100m squares called chunks. Each one is built from scratch out of `(seed, cx, cz)`, drawn with at most three draw calls, and thrown away when you drive off. This page covers the builder (`geo.js`), building a chunk (`chunks.js`), streaming (`ChunkManager`) and colliders.

![A city from the drone camera](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/city-drone.png)

## GeoBuilder: one chunk, three buffers

`GeoBuilder` accumulates plain number arrays and only turns them into Three.js geometry at the end. Everything in a chunk (terrain, roads, every building, every tree) is pushed into the same builder:

```js
export class GeoBuilder {
  constructor(ox = 0, oy = 0, oz = 0) {
    this.ox = ox; this.oy = oy; this.oz = oz;
    // Two face layers: normal faces, and "decals" (runways, pads, access
    // roads) that lie just above the ground and must always win against it.
    this.faceLayer = { f: [], m: [], m2: [] };
    this.decalLayer = { f: [], m: [], m2: [] };
    this.layer = this.faceLayer;
    this.l = [];   // line positions
    this.c = [];   // line colours
    this.mat = SURF.NONE;   // surface for faces added from now on
  }
```

So one chunk produces:

| Buffer | Drawn as | What it is |
|---|---|---|
| faces | `Mesh` with the ground shader | Black occluders (buildings, roads) and textured ground. They hide what's behind them, so the wireframe never becomes a see-through tangle |
| decals | `Mesh` with the ground shader, no polygon offset | Flat things 10cm above the ground: runways, launch pads, access roads |
| lines | `LineSegments` with vertex colours | The neon wireframe itself |

### Why the origin is subtracted

```js
tri(a, b, c, ma = this.mat, mb = ma, mc = ma) {
  const { ox, oy, oz } = this;
  const { f, m, m2 } = this.layer;
  f.push(a[0] - ox, a[1] - oy, a[2] - oz, ...);
```

Vertices are stored relative to the chunk corner, and the chunk's `Group` is moved to that corner. GPU positions are 32-bit floats: at 20km from the origin, absolute coordinates would lose centimetres of precision and lines would visibly jitter. Relative coordinates are never more than 100m, so they stay precise anywhere in the endless world.

### Every face carries a surface

Each triangle vertex carries four surface weights (`surf`) and a concrete weight (`surf2`). The ground shader reads them to decide whether that pixel is black, grass, sand, rock, snow, pavement, water or a lit window. Set `b.mat` before adding faces, or use `quadM()` to give each corner its own surface so terrain blends between biomes. The encoding is on [The ground shader](Ground-Shader).

### Shape helpers

`beam(a, c, w0, col, w1)` (added for the cranes) is a solid square tube between any two points, `w0` thick at `a` and `w1` at `c`, so legs can taper and struts can run at any angle:

```js
// A solid beam (square tube) from point a to point c, w0 thick at a and w1
// at c (tapered legs, girders, struts). Works at any angle: the tube's
// sides are found from its direction, and a vertical beam faces x and z.
beam(a, c, w0, col, w1 = w0, faces = true) {
  const dx = c[0] - a[0], dy = c[1] - a[1], dz = c[2] - a[2], L = Math.hypot(dx, dy, dz) || 1;
  const d = [dx / L, dy / L, dz / L];
  // side = d x up (or x if the beam is vertical), up2 = side x d
  let sx = -d[2], sy = 0, sz = d[0];
  let sl = Math.hypot(sx, sz);
  if (sl < 1e-3) { sx = 1; sz = 0; sl = 1; }
  sx /= sl; sz /= sl;
  const ux = sy * d[2] - sz * d[1], uy = sz * d[0] - sx * d[2], uz = sx * d[1] - sy * d[0];
  const ring = (p, w) => [[1, 1], [-1, 1], [-1, -1], [1, -1]].map(([i, j]) => [p[0] + (sx * i + ux * j) * w / 2, p[1] + (sy * i + uy * j) * w / 2, p[2] + (sz * i + uz * j) * w / 2]);
  const r0 = ring(a, w0), r1 = ring(c, w1);
```

`box`, `prism` (any convex footprint, with optional window mullions), `gable` (pitched roofs), `cone` (trees), `ring` and `rect` cover almost everything. The 2D footprint helpers (`rectPoly`, `circlePoly`, `chamferPoly`, `orientedRect`) produce footprints for `prism`. A round skyscraper is just `prism(circlePoly(...), y0, y1, col)`.

## Building a chunk

```js
export function buildChunk(world, cx, cz) {
  const x0 = cx * CHUNK, z0 = cz * CHUNK;
  const b = new GeoBuilder(x0, 0, z0);
  const out = { colliders: [], stations: [], pickups: [], water: [], spinners: [], shops: [], vehicles: [], compounds: [], depots: [], platforms: [], boatyards: [], harbours: [], viewpoints: [], animals: [], coastal: [], detail: [], shows: [] };
  // a chunk always lies inside one 800m highway cell, so it has at most one site
  const site = world.siteForCell(Math.floor(x0 / HIGHWAY), Math.floor(z0 / HIGHWAY));

  buildTerrain(world, b, out, x0, z0, site);
  buildRoads(world, b, out, x0, z0);
  buildRail(world, b, out, x0, z0);      // the viaduct over the highway, where a line runs
  for (let bx = 0; bx < CHUNK / BLOCK; bx++) {
    for (let bz = 0; bz < CHUNK / BLOCK; bz++) {
      buildBlock(world, b, out, Math.round(x0 / BLOCK) + bx, Math.round(z0 / BLOCK) + bz, site);
    }
  }
  if (site) buildSiteChunk(world, b, out, site, x0, z0);
  out.geo = b.build();
  return out;
}
```

Besides geometry, a chunk returns gameplay data: `colliders` (for the car and zombies), `stations` (petrol stations), `pickups`, `water` points for the minimap, and `spinners` (moving machinery such as wind turbine rotors, drawn by `fx.js`) and `shops` (gun shop doors, see [Weapons and gun shops](Weapons-And-Gun-Shops)).

### Terrain: sample once, use many times

The terrain is a 21×21 grid of samples, 5m apart. Each sample is computed once into typed arrays, then reused for faces, grid lines, water and the minimap:

```js
for (let j = 0; j < S; j++) {
  for (let i = 0; i < S; i++) {
    const x = x0 + i * CELL, z = z0 + j * CELL;
    const k = j * S + i;
    H[k] = world.ground(x, z);          // terrain only: bridges are built separately
    D[k] = world.density(x, z);
    ...
```

Grid lines are drawn every 10m (every second sample), with no grid on paved town ground and on site concrete:

```js
// Grid lines every 10m. No grid on paved (urban) ground, and lines are
// trimmed exactly at the highway edge so nothing spills onto the road.
// Under water the grid is drawn on the water surface instead, in blue.
```

### Blocks: each block owns its corners

Every 50m block works out how far its buildings must stay from each side, depending on what runs along that side:

```js
function sideClearance(world, isX, lineCoord, midOther) {
  // isX: line is x = lineCoord
  if (mod(lineCoord, HIGHWAY) === 0) return HIGHWAY_HALF + PAVEMENT + 1;
  const x = isX ? lineCoord : midOther, z = isX ? midOther : lineCoord;
  if (world.density(x, z) >= ZONE.SUBURB) return STREET_HALF + PAVEMENT + 0.5;
  if (world.accessAt(isX, lineCoord, midOther, 25)) return STREET_HALF + 2;   // site access road
  return 2;
}
```

A highway side, a town street, a site access road, or nothing. Blocks are seeded with `mulberry32(hash32(bx, bz, seed * 31 + 5))`, so a block looks the same however the chunks around it were loaded.

## ChunkManager: streaming on a time budget

```js
// Load missing chunks nearest-first within a time budget; unload far ones.
update(px, pz, budgetMs = 6) {
  const pcx = Math.floor(px / CHUNK), pcz = Math.floor(pz / CHUNK);
  const R = this.radius;
  const missing = [];
  for (let dz = -R; dz <= R; dz++) {
    for (let dx = -R; dx <= R; dx++) {
      if (dx * dx + dz * dz > (R + 0.5) * (R + 0.5)) continue;
      const cx = pcx + dx, cz = pcz + dz;
      if (!this.chunks.has(this.key(cx, cz))) missing.push([dx * dx + dz * dz, cx, cz]);
    }
  }
  missing.sort((a, b) => a[0] - b[0]);
  const t0 = performance.now();
  let built = 0;
  for (const [, cx, cz] of missing) {
    if (built > 0 && performance.now() - t0 > budgetMs) break;
    this.load(cx, cz);
    built++;
  }
  // unload with hysteresis
  const U = (R + 1.5) * (R + 1.5);
  for (const [k, ch] of this.chunks) {
    const dx = ch.cx - pcx, dz = ch.cz - pcz;
    if (dx * dx + dz * dz > U) this.unload(k, ch);
  }
  return missing.length - built;
}
```

Four things make this smooth:

1. **A circle, not a square.** Chunks are loaded within radius `R + 0.5`, matching the round fog. A square would waste work on corners you can't see.
2. **Nearest first.** The missing list is sorted by distance, so the chunk you're about to drive into is built before the one at the edge of the fog.
3. **A time budget.** It stops once the frame's budget (5ms from the game loop) is spent, but `built > 0` guarantees at least one chunk per frame, so streaming can never stall completely.
4. **Hysteresis.** Chunks load inside `R + 0.5` but only unload outside `R + 1.5`. Driving back and forth across a chunk boundary doesn't build and destroy the same chunks every frame.

At spawn, `spawnAt()` calls `chunks.update(x, z, 1e9)`, an unlimited budget, so the world is complete before the first frame. That is the `[zrt] 177 chunks ready in 300ms` line in the console.

### Loading and unloading

```js
load(cx, cz) {
  const data = buildChunk(this.world, cx, cz);
  const group = new THREE.Group();
  group.position.set(cx * CHUNK, 0, cz * CHUNK);
  if (data.geo.faces) group.add(new THREE.Mesh(data.geo.faces, this.faceMat));
  if (data.geo.decals) group.add(new THREE.Mesh(data.geo.decals, this.decalMat));
  if (data.geo.lines) group.add(new THREE.LineSegments(data.geo.lines, this.lineMat));
  ...
}
```

All chunks share **three materials** (`faceMat`, `decalMat`, `lineMat`), made once in the constructor. Unloading disposes the geometry but never the materials. `onLoad` and `onUnload` callbacks let `fx.js` pick up the chunk's pickups and spinners.

### Rebuilding one chunk

Parked vehicles are baked into the chunk's geometry. When you take one, its id goes into `TAKEN` and the chunk is simply built again: the placement rules skip taken ids, so the new build doesn't have it.

```js
// Build one chunk again (after a parked vehicle was taken from it)
rebuildAt(x, z) {
  const cx = Math.floor(x / CHUNK), cz = Math.floor(z / CHUNK), k = this.key(cx, cz);
  const ch = this.chunks.get(k);
  if (!ch) return;
  this.unload(k, ch);
  this.load(cx, cz);
}
```

It goes through the normal `unload`/`load`, so the callbacks run and pickups come back as they were (collected ones stay collected). About 2 ms, once, when you press E. See [Vehicles and helicopters](Vehicles-And-Helicopters#parked-vehicles-cost-nothing).

## Colliders

Colliders are axis-aligned boxes: `{x0, z0, x1, z1, top, bottom?}`. Buildings, trees, wrecks, petrol station kiosks, bridge railings, site structures and parked vehicles (tagged `vehicle: id`) all register one.

```js
// Colliders overlapping a circle
collidersNear(x, z, r, out = []) {
  out.length = 0;
  // big site colliders live in every chunk they overlap: return each once
  const stamp = this._stamp = (this._stamp || 0) + 1;
  // road wrecks can poke a few metres outside the chunk that owns them
  const m = r + 8;
  ...
        for (const c of ch.colliders) {
          if (c.x1 < x - r || c.x0 > x + r || c.z1 < z - r || c.z0 > z + r) continue;
          if (c._seen === stamp) continue;
          c._seen = stamp;
          out.push(c);
        }
```

- **The stamp.** A 400m airport terminal's collider is copied into every chunk it overlaps (see [Industrial sites](Industrial-Sites)). Without dedupe, the car would be pushed out of the same wall several times in one frame. Each query gets a new stamp number and marks each collider it returns, which is cheaper than building a `Set` every frame.
- **The 8m margin.** Abandoned cars on the road can poke over the edge of the chunk that owns them, so the query also looks into neighbouring chunks.
- **The reused `out` array.** The car passes in the same array every frame, so there's no garbage for the collector.

 Colliders that belong to no chunk - the vehicles you've left behind, kept by the `Fleet` - live in `chunks.extra`, and `collidersNear`, `rayBlock` and `blocked` check that list as well as the chunks':

```js
for (const c of this.extra) {
  if (c.x1 < x - r || c.x0 > x + r || c.z1 < z - r || c.z0 > z + r) continue;
  out.push(c);
}
```

`rayBlock(o, d, range)` answers "how far does this shot get before a wall?" using the same colliders; see [Weapons and gun shops](Weapons-And-Gun-Shops#shots-stop-at-buildings).

`blocked(x, z, forZombies)` is a cheaper point test for zombies (and grenades and shells). It only checks the zombie's own chunk; see [Code traps](Code-Traps). With `forZombies` it also counts a compound's whole walled area as solid, so zombies can't walk in through the open gate ([Compounds and missions](Compounds-And-Missions#zombies-cant-get-in)).

## Related

- [The ground shader](Ground-Shader) - what the face buffers are drawn with
- [Performance rules](Performance-Rules) - the chunk time budget
- [Buildings and facades](Buildings-And-Facades) - what `buildBlock` puts on a lot
