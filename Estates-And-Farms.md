# Estates and farms

Two kinds of countryside life, built in very different ways:

- **Billionaire estates** are a **site type** (like airports and power stations): `world.js` decides where one goes, `sites.js` lays it out in the site's local (u, v) frame. Everything in one is static geometry baked into the chunks, plus real vehicles and a one-off cash pickup.
- **Farm animals** are **moving things**, so they are not in the chunk meshes at all. A chunk only lists its *pens* (`out.animals`); `animals.js` keeps the animals of the pens near you alive and draws them into the FX buffer every frame, like the trains and the dragon.

| | |
|---|---|
| ![An estate from the air](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/estate-aerial.png) | ![A farm: cows, pigs, sheep, wheat](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/farm-aerial.png) |

## Estates

### Where: the leftover part of the roll

Every 800 m highway cell rolls once to decide whether it gets an industrial site (45% did). Estates take **the next 15% of that same roll**, and only where the land suits them (racetracks and derby stadiums later took the slices after that, the same way - see [Racing and the derby](Racing-And-Derby)):

```js
const first = rnd();
// Rule: billionaire ESTATES only take cells that no industry wanted (the
// next 15% of the roll), so adding them moved no airport or power station;
// RACETRACKS and DERBY stadiums take the slices after that, the same way
if (first > 0.84) return null;
const H = HIGHWAY, cx0 = i * H, cz0 = j * H;
const corners = [this.settlementAt(i, j), this.settlementAt(i + 1, j), this.settlementAt(i, j + 1), this.settlementAt(i + 1, j + 1)];
// GOLF courses take the next slice: on the edge of a town (one within a
// cell), not in the desert or the mountains (golf.js)
if (first > 0.76) {
  const bb = this.biome(cx0 + H / 2, cz0 + H / 2);
  if (bb.desert > 0.4 || bb.mountain > 0.3) return null;
  let near = false;
  for (let a = i - 1; a <= i + 2 && !near; a++) for (let c = j - 1; c <= j + 2; c++) { const st = this.settlementAt(a, c); if (st && st.kind !== 'village') { near = true; break; } }
  return near ? this.placeSite(i, j, 'golf', rnd) : null;
}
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
if (first > 0.45) {
  // out in the countryside: no town or city at any corner, not in the
  // desert, not up in the mountains
  const bb = this.biome(cx0 + H / 2, cz0 + H / 2);
  if (corners.some((c) => c && c.kind !== 'village') || bb.desert > 0.45 || bb.mountain > 0.35) return null;
  return this.placeSite(i, j, 'estate', rnd);
}
```

**Golf courses** (16 Dec) took the next slice the same way (0.76-0.84): see [Golf](Golf).

Why it's written this way: adding a new site type to the weighted pick (`opts`) would have changed which type lots of existing cells rolled, and so moved airports, power stations and bases that players already know. Taking only cells that rolled "no site" before leaves every existing site exactly where it was. The test proved it: 53 of 53 old sites unchanged in a 22 x 22 km square, and 8 estates added (the nearest, Oakwick Manor, about 2.3 km from the start).

The old body of `planSite` was split: the type choice stays in `planSite`, and finding room (try each side for the gate, check `siteOk`, lay the access road) moved into `placeSite(i, j, type, rnd)`, which estates call directly. The estate's footprint is 260 x 220 m and it is flat but **not paved** (`paved: flat && type !== 'solar' && type !== 'estate'`), so the lawns are natural grass.

### The gate lines up with the front door

```js
// an estate's drive runs straight up to the front door, so its gate
// keeps 95m from each corner (room for the wings and the grounds)
const m = type === 'estate' ? 95 : 40;
c = clamp(c, Math.ceil((lo + m) / BLOCK) * BLOCK, Math.floor((hi - m) / BLOCK) * BLOCK);
```

The drive runs straight from the gate to the house, so the house is centred on the gate. Keeping the gate 95 m from each corner (40 m for other sites) guarantees room either side for the wings (43 m out), the garages and tennis court (up to 91 m out) and the cottages (66 m out).

### Layout, gate to back

```js
// A billionaire's country estate. Front to back (v): the lodge and gates, an
// avenue of trees up the drive, a formal garden round a fountain, the house
// (a portico at the front, a wing either side), then the terrace and the
// pool behind it. Rules:
//  - the drive runs straight from the gate to the front door (world.js keeps
//    the gate 95m from each corner, so the house always fits round it)
//  - the FAR side of the drive (the side with more room) has the toys: the
//    tennis court, the garages with the supercars, the helipad
//  - the NEAR side has the staff: the servants' cottages, the kitchen
//    garden, and the lodge by the gate
//  - the bunker hides in the back corner on the near side, behind the pool,
//    with the family's cash stash (£1,000, once) waiting at its blast door
function estate(T, s, rnd) {
```

The near/far split is two little helpers: `F(a)` is `a` metres along the gate side towards the roomier side, `N(a)` the other way:

```js
const sd = mu <= L / 2 ? 1 : -1;                 // which way is "far"
const F = (a) => mu + sd * a, N = (a) => mu - sd * a;
```

| v (m from the gate) | What |
|---|---|
| 0 | Stone wall with a coping all round (`estateWall`); gate piers with gold balls, the gold gates swung open under a gold arch, the lodge just inside (`estateGate`) |
| 18 - 100 | The avenue: a tree every 14 m either side of the drive (`formalTree`) |
| 28 - 57 | Far side: the tennis court. Near side: the servants' cottages (a terrace of four) and their kitchen garden |
| 25 - 109 | Gold lamp posts along the drive (`lampPost`) |
| 72 - 100 | The formal garden: squares of box hedge either side of the avenue (`hedge`), a statue in each (`statue`) |
| 118 | The forecourt and the fountain (its jets are an FX spinner, `kind: 'fountain'`) |
| 118 | Statues either side of the forecourt |
| 126 - 178 | The house (`grandHouse` in `mansion.js`): portico and steps, main block of three floors with the dome, a pavilion wing either side. Far side: the garages with three supercars in front |
| 177 - 200 | The terrace and its balustrade, the pool (`pool`) with loungers, the temple pool house (`poolTemple`) |
| 188 - 210 | Far side: helipad and helicopter. Near side: the bunker |
| side and back walls | A belt of parkland trees 6 m inside |

### The house (`mansion.js`)

The first house was a box with window outlines. The brief became "make it look magnificent": if a view can hold a whole city of buildings, one house can afford far more detail. It can: the lines all go into the chunk's one static mesh, so a house of ~15,000 lines costs about the same as a few city blocks. The only limit is chunk build time. With the house split into items anchored where they stand, the worst estate chunk takes 5.3 ms to rebuild (8.3 ms the very first time, which includes laying out the whole estate).

| | |
|---|---|
| ![The portico](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/estate-portico.png) | ![The house at night](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/estate-night.png) |

```js
// The billionaire's house, and the luxuries round it.
//
// A classical country house built the way the town buildings are (a wall
// frame: metres along the wall, height, metres out from it), but with all
// the trimmings: a rusticated ground floor, string courses, quoins, a deep
// cornice with dentils, a balustrade with urns along the roof, sash windows
// in moulded surrounds with pediments, a hipped slate roof with dormers and
// chimney stacks, a dome on a windowed drum with a lantern, a portico of six
// fluted columns on a flight of steps, and pavilion wings with pilasters.
//
// Everything is drawn in the site's local frame through T.P(u, y, v) (see
// sites.js). Rules:
//  - the front faces the gate (small v); the house is centred on the drive
//  - windows sit in an odd number of bays so a middle bay lines up with the
//    door, and nothing is drawn where the portico stands
//  - the first floor is the grand one (piano nobile): tallest windows, each
//    under a pediment, triangular and segmental in turn
//  - most windows are lit (the family is home); glass is a lit decal
//  - the big parts are separate items anchored where they stand, so a chunk
//    only builds its share of the house
```

It's built the way the town buildings are: on **wall frames**. A face is a start corner, a direction along it and a direction out of it, so "1.5 m along, 4 m up, 0.1 m out" is one call whichever way the wall faces:

```js
// The four faces of an axis-aligned rectangle in (u, v): o = start corner,
// d = along the wall, n = out of the wall
export function faces(u0, v0, u1, v1) {
  return {
    front: { o: [u0, v0], d: [1, 0], n: [0, -1], len: u1 - u0 },
    back: { o: [u1, v1], d: [-1, 0], n: [0, 1], len: u1 - u0 },
    left: { o: [u0, v1], d: [0, -1], n: [-1, 0], len: v1 - v0 },
    right: { o: [u1, v0], d: [0, 1], n: [1, 0], len: v1 - v0 },
  };
}
// point on a wall: a metres along, height y, out metres in front of it
export const at = (T, F, a, y, out = 0.05) => T.P(F.o[0] + F.d[0] * a + F.n[0] * out, y, F.o[1] + F.d[1] * a + F.n[1] * out);
```

A window is lit glass, glazing bars, a surround, a sill and, on the grand first floor, a pediment:

```js
// a sash window: lit glass, glazing bars (six over six), a moulded surround,
// a sill, and (piano nobile) a pediment: 'tri' or 'seg'
export function sash(b, T, F, a, w, y0, y1, lit, ped) {
```

`facade()` dresses one face of a block, bottom to top: rusticated joints on the ground floor, string courses, quoins up both corners, windows in an odd number of bays (the middle one lines up with the door), the cornice with dentils, and the balustrade with urns on piers:

```js
// One face of a block: rustication, string courses, quoins, windows,
// cornice and dentils, the roof balustrade with urns.
// skip(a, floor) leaves a window out (the portico, a door).
export function facade(b, T, F, y, floors, rnd, o = {}) {
```

The house itself: the body, then each face as its **own item** anchored on that face, so the front's lines are built by the chunk the front stands in:

```js
// o (for the capitols built from it, capitol.js): floors, the portico's
// column count, a dome or not, wings or not. The defaults are the estate's house.
export function grandHouse(T, mu, rnd, o = {}) {
  const { floors = 3, cols: nCols = 6, dome: hasDome = true, wings = true } = o;
  const y = T.y0;
  const M = [mu - 26, 140, mu + 26, 162], top = y + floors * FH;
  const half = 11 * (nCols - 1) / 5;
  const P0 = mu - half, P1 = mu + half;                   // the portico's span
  const MF = faces(...M);
  const cols = [];
  // main block: the body, then each face as its own item (spreads the build)
  T.at(mu, 151, (b) => {
    const r = T.aabb(...M);
    b.box(r.x0, y - 0.5, r.z0, r.x1, top, r.z1, K.stone);
    // a plinth course round the bottom
    for (const F of Object.values(MF)) slab(b, T, F, -0.3, F.len + 0.3, y - 0.3, y + 0.5, 0, 0.3, K.trim, false);
  }, [T.col(...M, top + 1)]);
  T.at(mu, 140, (b) => facade(b, T, MF.front, y, floors, rnd, { skip: (a, f) => { const u = M[0] + a; return u > P0 - 0.5 && u < P1 + 0.5; } }));
  T.at(mu, 162, (b) => facade(b, T, MF.back, y, floors, rnd, { french: true }));
  for (const side of ['left', 'right']) T.at(side === 'left' ? M[0] : M[2], 151, (b) => facade(b, T, MF[side], y, floors, rnd, { bay: 3.6 }));
```

Then: the hipped slate roof with dormers and chimney stacks; a dome on a 16-sided drum with lit windows, gold ribs, a lantern and a gold ball; pavilion wings with giant pilasters and a pediment; and the portico. The portico is six fluted 12-sided columns with bases, capitals and volutes, an entablature with triglyphs and dentils, a pediment with a gold roundel and urns, and the gold double door under a lit fanlight. Its steps are real: each one is a collider marked `floor` and `stair`, so you walk up them, and the top step is the podium you walk on to the front door. Each step's collider runs from its tread back to the house, matching the block that is drawn, and the six columns are solid:

```js
const PORTICO = { v0: 126, v1: 140, pod: 1.2, steps: 4, sv: 1.0, ch: 9.6 };
// a step's footprint: its tread at the front, then back under the steps
// above it to the house (the top step is the podium you walk to the door on)
const stepBox = (P0, P1, k) => { const { v0, v1, steps, sv } = PORTICO, w = 1 + (steps - k) * 0.3; return [P0 - w, v0 + k * sv, P1 + w, v1]; };
const columnU = (P0, P1, k, n) => lerp(P0 + 0.9, P1 - 0.9, k / (n - 1));
// What you bump into and stand on: each step a floor (stair: you can climb
// it), and the six columns
function porticoCols(T, mu, P0, P1, y, cols, n = 6) {
  const { v0, pod, steps, sv, ch } = PORTICO, ey = y + pod + ch, cv = v0 + steps * sv + 1.2;
  for (let k = 0; k < steps; k++) {
    const top = y + (k + 1) * (pod / steps);
    cols.push({ a: T.W(mu, v0 + k * sv + 0.5), cols: [Object.assign(T.col(...stepBox(P0, P1, k), top), { floor: true, stair: true })] });
  }
  for (let k = 0; k < n; k++) {
    const u = columnU(P0, P1, k, n), [x, z] = T.W(u, cv);
    cols.push({ a: [x, z], cols: [T.col(u - 0.7, cv - 0.7, u + 0.7, cv + 0.7, ey)] });
  }
}
```

**Fixed 16 Dec:** until then you walked straight through the steps and the columns. The colliders were pushed from inside the portico's draw callback, but `T.at` only stores that callback (it runs when the chunk is built), so `grandHouse` had already added an empty list. They are now made before the drawing is stored:

```js
  // the portico. TRAP: its colliders are made HERE, not inside the draw
  // callback - T.at only stores that callback (it runs when the chunk is
  // built), so colliders pushed from inside it arrived after T.add had
  // already gone through an empty list: you walked through the steps and
  // the columns, and there was no floor up to the front door
  porticoCols(T, mu, P0, P1, y, cols, nCols);
  T.at(mu, 134, (b) => portico(b, T, mu, P0, P1, y, nCols), null);
  for (const c of cols) T.add(c);
```

The capitols are built by the same `grandHouse`, so their porticos were fixed too.

Round the house, `sites.js` places `lampPost` (gold, with lit lanterns) along the drive, a `statue` in each hedged garden and either side of the forecourt, a `balustrade` along the terrace with a gap for the steps to the pool, the `poolTemple`, and a gold overthrow arch over the gates.

### The bunker and its stash

The bunker is a turfed frustum (a ring at the ground, a smaller one 3.2 m up, faces between) with a concrete portal and the blast door swung open in hazard stripes. The portal is a solid block, so the stash sits **just outside the door**, not inside, where it would be hidden in the box:

```js
// the bunker: a grassy mound with a concrete portal facing the house, the
// blast door open, air vents on top - and the stash waiting at the door
bunker(T, ...span(N, 40, 66), 188, 210);
T.pickup(N(60), 183, 'ammo');
const [bx, bz] = T.W(N(53), 183.5);
T.add({ a: [bx, bz], pickup: { id: `site${s.i},${s.j}:stash`, x: bx, z: bz, type: 'cash', amount: 1000 } });
```

A `cash` pickup is new. Ordinary crates come back two minutes after you take them; the stash doesn't (until you reload the game):

```js
// Rule: crates come back after two minutes; a billionaire's cash stash
// is gone for good once you've had it (until you reload the game)
if (t && (p.type === 'cash' || performance.now() - t < RESPAWN_MS)) continue;
```

and `main.js` pays it out whether you walk over it or drive over it:

```js
if (p.type === 'cash') { player.inv.cash += p.amount; hud.message(`THE BUNKER STASH! +£${p.amount}`, 3); }
```

### The supercar

A new vehicle spec, so everything else (taking it, leaving it, saving which one you're in) works as for any vehicle:

```js
// a billionaire's toy: the fastest thing on wheels, low and twitchy, and
// it won't take much of a beating
supercar: {
  name: 'Supercar', cargo: 1, seats: 2, col: 0xff2a2a, radius: 1.9, wheelbase: 2.6, accel: 30, top: 75, grip: 8.5, steer: 0.55, armour: 0.7,
  burn: 1.4, gun: null, ammo: 0, cam: 0.9, size: [-1.1, -2.3, 1.1, 2.35], height: 1.15,
  wheels: [[-1.05, 1.45, 0.36, 0.3, 1], [1.05, 1.45, 0.36, 0.3, 1], [-1.08, -1.4, 0.38, 0.36, 0], [1.08, -1.4, 0.38, 0.36, 0]],
```

Top speed 75 m/s (about 168 mph) against the car's 48, the quickest acceleration of anything with wheels, and the least armour. The model is a wedge (`supercarModel`): the nose almost on the road, a glass canopy set back, intakes in the flanks and a rear wing on struts.

## Farms

### Which blocks: a farm and its fields

Farms were already there: about 3% of countryside blocks (`roll > 0.97`, not desert, not by a river) are a farmyard with a farmhouse, barn and silo. Now every countryside block **next to** a farmyard becomes one of its fields. A block can't see its neighbours' random numbers, so `farmAt` repeats `buildBlock`'s tests for a neighbour:

```js
// Is block (bx, bz) a farmyard? The same tests buildBlock makes, cheapest
// first (it must agree with buildBlock exactly, or fields would ring a farm
// that isn't there)
function farmAt(world, bx, bz, site) {
  if (mulberry32(hash32(bx, bz, world.seed * 31 + 5))() <= 0.97) return false;
  const X0 = bx * BLOCK, Z0 = bz * BLOCK, mx = X0 + BLOCK / 2, mz = Z0 + BLOCK / 2;
  if (world.density(mx, mz) >= ZONE.SUBURB || world.biome(mx, mz).desert >= 0.5 || world.wet(mx, mz, 30)) return false;
  // TRAP: the neighbour can be in the next highway cell - ask for ITS site
  const s = site && Math.floor(X0 / HIGHWAY) === site.i && Math.floor(Z0 / HIGHWAY) === site.j ? site : world.siteAt(mx, mz);
  if (s && (s.type === 'wind' || (X0 + BLOCK > s.x0 - 15 && X0 < s.x1 + 15 && Z0 + BLOCK > s.z0 - 15 && Z0 < s.z1 + 15))) return false;
  return true;
}
function farmNear(world, bx, bz, site) {
  for (let i = -1; i <= 1; i++) for (let j = -1; j <= 1; j++) if ((i || j) && farmAt(world, bx + i, bz + j, site)) return true;
  return false;
}
```

**TRAP:** `farmAt` must agree with `buildBlock` exactly. If one more condition is added to the farm branch in `buildBlock` and not here, fields will ring farms that aren't there. The cheapest test (the hash roll) comes first, so the eight neighbour checks cost almost nothing: chunk build time was 1.43 ms against 1.41 ms before.

### What a field holds

```js
// A field next to a farm. Rules: up on the hills it's sheep; in the
// lowlands cows, sheep or a crop (wheat or something green), by a hash of
// the block. Pastures get a water trough; the animals come from animals.js.
function field(world, b, out, ax, az, bx, bz, ibx, ibz, bio) {
  if (bx - ax < 12 || bz - az < 12) return;
  const r = rand2(ibx, ibz, world.seed, 91);
  const kind = bio.mountain > 0.35 ? 'sheep' : r < 0.42 ? 'cow' : r < 0.62 ? 'sheep' : 'crop';
```

Pastures get a trough and a pen record; the number of animals follows the field's size (one cow per ~380 m², one sheep per ~170 m²):

```js
const area = (bx - ax) * (bz - az);
const n = Math.max(2, Math.round(area / (kind === 'cow' ? 380 : 170) * (0.7 + rand2(ibx, ibz, world.seed, 93) * 0.6)));
out.animals.push({ id: `f${ibx},${ibz}`, kind, x0: ax, z0: az, x1: bx, z1: bz, n });
```

The farmyard itself gains a pig pen (in the corner by the house, with a tin shelter) and a chicken run with a coop on the other side, each only if the barn and silo leave room. In a 4 x 4 km test square that made 143 cow fields, 159 sheep fields, 70 pig pens and 70 chicken runs - and every hill field (84) held sheep, none cows.

## Animals (`animals.js`)

### Pens in, herds out

```js
addChunk(ch) { if (ch.animals && ch.animals.length) this.pens.set(ch, ch.animals); }
removeChunk(ch) {
  const list = this.pens.get(ch);
  if (!list) return;
  for (const p of list) this.herds.delete(p.id);
  this.pens.delete(ch);
}

// every animal near (x, z): for tests and the debug line
near(x, z, r) {
  const got = [];
  for (const h of this.herds.values()) for (const a of h.list) if (Math.hypot(a.x - x, a.z - z) < r) got.push(a);
  return got;
}

herd(pen) {
```

A pen's animals are made the first time you come within 160 m of it (`herd(pen)`, from a seed built from the pen's corner), and forgotten when its chunk unloads. Nothing is saved: come back and they've moved, which is what animals do.

### The rules

```js
// Rules:
//  - they wander inside their pen: pick a spot, walk there, graze a while
//  - they run from you - on foot when you get close, much sooner from a
//    vehicle (and the faster it's going, the sooner)
//  - sheep keep together: each one's next spot is pulled towards the flock
//  - chickens dart about in short quick bursts, pecking in between
//  - only pens within 160 m are animated, and animals are drawn within 120 m
```

Each kind is a row of numbers:

```js
export const KINDS = {
  cow: { len: 2.2, wid: 0.8, body: 0.85, leg: 0.75, head: 0.5, walk: 1.0, run: 4.5, turn: 1.6, scare: 9, graze: [4, 12], hop: 14, col: rgb(0xf0f0f4), patch: rgb(0x8a8aa8) },
  sheep: { len: 1.25, wid: 0.75, body: 0.65, leg: 0.45, head: 0.32, walk: 0.8, run: 4.0, turn: 2.2, scare: 14, graze: [3, 9], hop: 8, col: rgb(0xfff3c4), face: rgb(0x9a9ab8) },
  pig: { len: 1.35, wid: 0.62, body: 0.6, leg: 0.28, head: 0.34, walk: 0.7, run: 3.0, turn: 2.0, scare: 6, graze: [3, 10], hop: 5, col: rgb(0xff8fc8) },
  chicken: { len: 0.38, wid: 0.26, body: 0.28, leg: 0.22, head: 0.15, walk: 0.8, run: 3.2, turn: 7, scare: 4, graze: [0.4, 1.8], hop: 2.5, col: rgb(0xf8f8ff), comb: rgb(0xff3b3b), beak: rgb(0xffd23c) },
};
```

Running away, and what happens at the fence:

```js
const scare = me.vehicle ? k.scare * 1.6 + me.speed * 1.2 : k.scare;
let want = null, speed = 0;
if (d < scare && d > 0.01) {
  // run directly away - and if that's into the fence, along it instead
  let ax = dx / d, az = dz / d;
  if ((a.x <= x0 + 0.5 && ax < 0) || (a.x >= x1 - 0.5 && ax > 0)) ax = 0;
  if ((a.z <= z0 + 0.5 && az < 0) || (a.z >= z1 - 0.5 && az > 0)) az = 0;
  if (ax === 0 && az === 0) { ax = a.x < (x0 + x1) / 2 ? 1 : -1; }      // cornered: bolt across
  want = Math.atan2(ax, az);
  speed = k.run * (1 - d / scare * 0.4);
  a.wait = 0.5 + rnd() * 1.5;          // then stop and stare a moment
  a.tx = a.x; a.tz = a.z;
  a.scared = true;
```

Every move is clamped to the pen (inset 1 m from the fence), so an animal can never leave it, whatever the frame rate. In the test, five cows left alone for a simulated minute all moved and none was ever outside the pen; a cow approached to 4 m on foot ran to 9 m; sheep at 25 m ignored a person on foot but scattered from a car at 20 m/s.

### Drawing

`main.js` calls `animals.update(dt, me, f)` inside the FX callback, so the animals are drawn into the same dynamic buffers as the player, the dragon and the trains - no extra draw calls. Each animal is a body box and a head box (edges as lines, black faces within 80 m, wireframe beyond), four legs that swing in diagonal pairs, and a few lines for its kind (a cow's patches, horns and tail; a pig's snout, ears and curly tail; a hen's comb, beak and tail; a sheep's dark face and ears):

```js
// P(along, side, up) in the animal's frame: forward is (sin h, cos h), and
// local +side is LEFT, as everywhere else in the game
function framer(a) {
  const s = Math.sin(a.h), c = Math.cos(a.h);
  return (al, sd, up) => [a.x + s * al + c * sd, a.y + up, a.z + c * al - s * sd];
```

The heading convention is the game's usual one (forward = (sin h, cos h), local +side is LEFT). The FX buffers were raised for this: 32,000 line vertices and 18,000 face vertices. Only the used part is uploaded each frame, so a bigger buffer costs memory, not time.

| | |
|---|---|
| ![Chickens by the coop, cows beyond](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/farm-chickens.png) | ![A cow close up](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/farm-cow.png) |

## Testing it

- **No site moved:** the logic page imports the previous commit's `world.js` (from `git archive HEAD src`) beside the new one and compares every site cell by cell.
- **Estates in play:** the stage page spawns you on foot by the bunker door (cash £100 to £1,100) and beside the garages, presses E, and checks you're in a `supercar`.
- **Timing:** estate chunks average 2.2 ms (worst 5.3 ms with the first-time layout), farm country 1.43 ms.

See [Testing](Testing) for the PHP sink these tests post their results to.

## Known gaps

- The bunker can't be entered (the portal is solid; the stash waits at the door), and the stash only stays taken until you reload.
- The pool is a decal: you can drive over it. The house is solid like every building (you can climb the portico steps, not go in).
- Animals can't be hurt (shots and cars pass through them), zombies ignore them, and they have no colliders. Field fences are drawn but don't stop you.

## Related

- [Industrial sites](Industrial-Sites) - the site frame, toolkit and placement that estates reuse
- [Vehicles and helicopters](Vehicles-And-Helicopters) - specs, taking and leaving vehicles
- [Zombies and effects](Zombies-And-Effects) - the FX buffer the animals draw into
- [Chunks and streaming](Chunks-And-Streaming) - `buildBlock` and the countryside
