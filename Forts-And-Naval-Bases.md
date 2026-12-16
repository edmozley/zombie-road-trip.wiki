# Forts and naval bases

The big countries guard their coasts. `navy.js` places and builds two things along the mainland shore:

- **Coastal forts**, every few kilometres: star forts with bastions, a rampart you can climb, cannons facing the sea.
- **Naval bases**, rare: a quay with an aircraft carrier moored alongside, submarines at a pier and in a concrete pen, cranes, and a fenced yard of buildings and vehicles.

| | |
|---|---|
| ![A naval base from the air](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/navy-aerial.png) | ![A coastal fort](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/fort.png) |
| ![The carrier from the sea](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/navy-carrier.png) | ![Submarines at the pier](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/navy-subs.png) |

## The rules

```js
// The coast's defences: star forts every few kilometres along the shores of
// the big countries, and naval dockyards with an aircraft carrier and
// submarines.
//
// Fort rules:
//  - only on a mainland coast (never on the little islands), out in the
//    countryside, 55 m back from the water, on ground that's level enough
//  - about one every 2-3 km of coast: a chunk on the shore wins a hash
//    contest with every candidate within 1.3 km
//  - a bastion fort: four arrowhead bastions joined by curtain walls, sloped
//    outside, a rampart walk on top (a floor) reached by steps inside;
//    cannons on the seaward ramparts pointing out to sea; the gate on the
//    landward side; a keep, a powder magazine and the flag inside
//
// Dockyard rules:
//  - much rarer: one chunk wins within 5 km, on a low (not cliff) mainland
//    shore in the countryside with deep water off it
//  - built square to the compass: a straight quay is man-made, and it keeps
//    the carrier's deck and hull as clean boxes you can land and walk on
//  - the fit is tested, not assumed: the land behind the quay must be dry,
//    clear of towns, rivers and highways (and so the railways beside them),
//    and the sea in front deep enough for a carrier, a submarine pen and a
//    pier; the quay line slides in and out until it fits, or there's no yard
//  - quay (u along it, v out to sea): the carrier moored alongside, the
//    submarine pen at one end, a pier with two submarines at the other,
//    gantry cranes; behind a fence: HQ, barracks, warehouses, fuel tanks,
//    radar, helipads, army vehicles
//  - you can climb the carrier's gangway (or land on it): the flight deck is
//    a floor, and its two helicopters are real
```

## Only the mainland

Islands are small and come from a different noise. `coast()` already keeps the continent's own outline distance before the coastline wiggle (`_raw`), and that stays close to zero along a mainland shore:

```js
// a mainland shore (not an island): the continent's own outline is near
const mainland = (world, x, z) => { world.coast(x, z); return world._raw > -1400; };
```

## Fit first, then the contest

Like the clifftop viewpoints, one chunk wins a hash contest against its neighbours. The first version ran the contest *before* checking the spot: the winner was often on ground too steep or too near a road, failed, and left a long stretch of coast with no fort at all (2 forts in a 28 km square). Now a chunk only enters the contest if a fort really fits there:

```js
// Can a fort stand at chunk (cx, cz)? The whole fit, cached: a chunk only
// enters the contest if a fort really fits there (TRAP: a contest won by a
// spot that then failed its checks left kilometres of coast with no fort)
function fortSpot(world, cx, cz) {
```

```js
// The fort of chunk (cx, cz), if it has one: it fits, and it beats every
// other spot within 1.3 km on a hash
export function fortFor(world, cx, cz) {
  const key = cx + ',' + cz;
  if (FC.has(key)) return FC.get(key);
  let F = null;
  const v = rand2(cx, cz, world.seed, 131);
  if (Math.abs(world.coast(cx * CHUNK + 50, cz * CHUNK + 50)) < 150 && fortSpot(world, cx, cz)) {
    F = fortSpot(world, cx, cz);
    for (let dx = -13; dx <= 13 && F; dx++) for (let dz = -13; dz <= 13; dz++) {
      if ((dx || dz) && rand2(cx + dx, cz + dz, world.seed, 131) > v && Math.abs(world.coast((cx + dx) * CHUNK + 50, (cz + dz) * CHUNK + 50)) < 150 && fortSpot(world, cx + dx, cz + dz)) { F = null; break; }
    }
  }
  FC.set(key, F);
  return F;
}
```

That gave 10 forts in the same square, the closest two 1.6 km apart. Dockyards use the same pattern (`dockSpot`, then `dockFor` with a 5 km contest).

## The fort

The trace is four arrowhead bastions joined by curtain walls:

```js
// the bastion trace: for each corner, a shoulder, the arrowhead tip, a shoulder
function trace() {
  const pts = [];
  for (let k = 0; k < 4; k++) {
    const th = (45 + 90 * k) * Math.PI / 180, d = 17 * Math.PI / 180;
    pts.push([Math.cos(th - d) * 23, Math.sin(th - d) * 23], [Math.cos(th) * 34, Math.sin(th) * 34], [Math.cos(th + d) * 23, Math.sin(th + d) * 23]);
  }
  return pts;
}
```

The walls are built in 4 m pieces (each a floor collider, so the rampart is walkable), but drawn as one wall. The first version drew every piece at its own ground height with its own edges, and the fort looked like a ring of separate blocks. The rule now:

```js
// Rule: the rampart is level all the way round - 5.5 m above the highest
// ground under the walls (so on a slope the low side's walls are taller)
const top = Math.max(...pts.map(([u, v]) => G(u, v))) + 5.5;
F.top = top;
```

and upright edges are only drawn at the trace's corners and the gate. Inside: 22 steps up to the seaward rampart (each rise sized to reach the level top, `stair` floors), a keep with battlements and arrow slits, a vaulted powder magazine, the flag, ammo and a repair kit. Cannons stand on every other seaward wall piece, barrels out over a gap in the parapet (`cannonAt`).

## The naval base

### Square to the compass, on reclaimed land

A quay is man-made, so it doesn't have to follow the coast. Turning the yard to the nearest compass direction keeps everything axis-aligned, which matters because colliders are boxes on the world axes: the carrier's deck becomes a row of clean floor boxes you can land on and walk.

A straight 470 m quay rarely fits a wiggly coastline, though: of 1,191 coastal chunks, 5 passed the first fit. So the yard is **reclaimed land**:

```js
// Rules for the fit:
//  - everything that floats (carrier, pen, pier and submarines) has water at
//    least 3 m deep under it
//  - the yard behind the quay is reclaimed: wherever it's sea or low beach
//    it's a concrete platform 3 m above the water, so the coastline doesn't
//    have to be straight - but its back fence must stand on land, and it
//    keeps clear of towns, rivers and highways
//  - to find a fit the quay slides out and in, along the coast, and may be
//    built mirror-image (pen and pier swap ends)
```

```js
// ---- the quay along the water's edge, and the reclaimed platform: solid
// concrete from the sea bed, a floor at 3 m, wherever the ground is lower
for (let u = LAND.u0; u < LAND.u1; u += 20) for (let v = LAND.v0; v < 0; v += 16.5) {
  const v1 = Math.min(0, v + 16.5), quay = v1 === 0;
  let low = quay;
  for (const [a, c] of [[0, 0], [20, 0], [0, v1 - v], [20, v1 - v], [10, (v1 - v) / 2]]) if (world.height(...L(u + a, v + c)) < 3.2) low = true;
  if (!low) continue;
```

The yard's ground is never below the platform, and anything placed on it (vehicles, pickups) uses that height:

```js
// the yard's ground: the land, or the reclaimed platform at 3 m
const G = (u, v) => Math.max(3, world.height(...L(u, v)));
```

Two small engine changes came with it: a parked vehicle can carry a `deck` height (`bakeVehicle`), and a pickup its own `y` (`fx.addChunk`).

### The carrier

```js
// ---------------------------------------------------------------- the carrier
// 300 m long, bow towards +u, moored with its hull 25 m off the quay. Hull
// sections every 15 m (waterline, knuckle, flight deck), the flight deck
// with an angled landing area towards the quay side, catapults at the bow,
// the island on the sea side with radars, parked jets and two helicopters.
function carrier(items, P, L, R, vehicle) {
```

Each 15 m hull section is a waterline, a knuckle and the deck edge on both sides, with faces between them, portholes along the hangar deck, and one floor collider the width of the deck:

```js
const sec = (u, t) => ({
  wl: [P(u, vc - hb(t), 0.2), P(u, vc + hb(t), 0.2)],
  kn: [P(u, vc - Math.max(hb(t), 1) - 2, 13), P(u, vc + Math.max(hb(t), 1) + 2, 13)],
  dk: [P(u, vc - dw(t), DECK), P(u, vc + dw(t), DECK)],
});
```

The gangway is 38 `stair` steps along the ship's side from the quay (3 m) to the deck (20 m), then a landing. The two army helicopters on deck are real: `vehicle('gunship', ..., DECK)`.

![On the flight deck](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/navy-deck.png)

### The submarines

```js
// A submarine moored along v (from v0 to v1) at u, mostly under water: the
// casing above the waterline, the sail with its planes, the rudder fin, and
// a row of missile hatches. The pen's two boats are the same model.
function submarine(items, P, L, R, u, v0, v1) {
```

The hull above water is five lines per section from a spindle profile, with a floor collider along it, so you can walk the casing from the pier.

### The cranes

The first cranes stood on single lines and looked like they'd fold under a container. They're now built like the real thing, from solid beams (`GeoBuilder.beam`, see [Chunks and streaming](Chunks-And-Streaming#shape-helpers)):

```js
// A ship-to-shore container crane, built to look like it holds its load.
// Rules (a real one's shape):
//  - two rails along the quay (v -14 landside, v -2 waterside); on each rail
//    two legs 16 m apart joined at the foot by a sill beam on wheeled bogies,
//    so lorries drive along the quay between the rails, under the portal
//  - legs are box sections, 2 m square at the foot tapering to 1.4 m, with
//    stiffening bands, X-braced in the plane of their rail
//  - heavy box girders across the tops of the legs; an A-frame above, with
//    stays down to the boom; the boom is a trussed girder reaching 58 m out
//    over the water and 32 m back (the back reach carries the machinery house)
//  - the trolley runs under the boom with the driver's cab (lit) below it,
//    hoist ropes down to the spreader and a container on it
function stsCrane(add, P, R, u) {
```

The legs taper from 2 m to 1.4 m square, with a stiffening band every 5 m:

```js
for (const [du, dv] of legs) {
  b.beam(P(u + du, dv, Y + 1.5), P(u + du, dv, top), 2.0, K, 1.4);
  for (let y = Y + 5; y < top - 1; y += 5) {
    const w = 2.0 - (y - Y - 1.5) / (top - Y - 1.5) * 0.6 + 0.25;
    b.beam(P(u + du, dv, y), P(u + du, dv, y + 0.35), w, K);                      // stiffening bands
```

| | |
|---|---|
| ![A container crane at the naval base](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/navy-crane.png) | ![A town harbour's portal jib crane](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/harbour-crane.png) |

The town harbours' cranes (in `seaside.js`) got the same treatment: four splayed box-section legs on concrete footings, X-braced on every side, a turntable, the cab with a counterweight, and a lattice jib.

## Building it per chunk

Everything is a list of items, each anchored where it stands. A chunk draws the items anchored in it, but registers the colliders of every item that crosses it, so a 300 m deck is found from wherever you stand on it (`collidersNear` only looks about 8 m round you):

```js
// Draw the items of a fort or dockyard that belong to this chunk: drawn by
// the chunk their anchor is in, colliders registered by every chunk they cross
function buildItems(world, b, out, items, x0, z0) {
  const x1 = x0 + CHUNK, z1 = z0 + CHUNK;
  for (const it of items) {
    const [ax, az] = it.a, mine = ax >= x0 && ax < x1 && az >= z0 && az < z1;
    if (it.vehicle) { if (mine && !TAKEN.has(it.vehicle.id)) bakeVehicle(b, out, world, { ...it.vehicle }); continue; }
    if (mine) {
      if (it.draw) it.draw(b);
      if (it.spinner) out.spinners.push(it.spinner);
      if (it.pickup) out.pickups.push(it.pickup);
      if (it.station) out.stations.push(it.station);
    }
    if (it.cols) for (const c of it.cols) if (c.x1 > x0 && c.x0 < x1 && c.z1 > z0 && c.z0 < z1) out.colliders.push(c);
```

Farms, fields, trees and boulders stay out of a fort or yard: `buildBlock` (and `farmAt`, which must agree with it) ask `coastalClaim()`.

## Tested

- 10 forts and 1 naval base in a 28 x 28 km square round the start. The nearest fort, Fort Greyhaven, is 2.8 km from the start; the base, Ironcliff Naval Base, 5.2 km.
- Dropped onto a fort's rampart: the player stands on it (32.7 m, ground 26.1 m).
- Dropped onto the carrier: the player stands on the deck at 20 m over 12 m deep water. Pressed E by a deck helicopter: in a gunship at 20 m.
- Chunk builds: average 1.9-2.4 ms. The very first fort chunk takes 12-17 ms while the browser compiles the new code; with it compiled, the worst chunk is 6.6 ms.

## Known gaps

- The carrier, submarines and cannons are scenery: they don't sail, dive or fire.
- No road leads to a naval base; you drive across country to its gate.

## Related

- [The sea and the coast](The-Sea-And-Coast) - `coast()`, `_raw`, harbours and the viewpoint contest this copies
- [Vehicles and helicopters](Vehicles-And-Helicopters) - taking a parked vehicle
- [Chunks and streaming](Chunks-And-Streaming) - colliders, `collidersNear` and `floorAt`
