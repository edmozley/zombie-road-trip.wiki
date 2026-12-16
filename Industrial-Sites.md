# Industrial sites

Airports, spaceports, military bases, power stations, solar farms and wind farms - and billionaire estates, which reuse all of this (see [Estates and farms](Estates-And-Farms)). The work is split cleanly:

- **`world.js` decides where** a site goes and what type it is (`planSite`).
- **`sites.js` decides the layout** inside it (`layoutSite` and one function per type).

| | |
|---|---|
| ![A coal power station with cooling towers](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/power.png) | ![A spaceport in the desert](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/spaceport.png) |
| A power station: switchyard and pylons at the front, turbine hall, chimneys, cooling towers at the back | A spaceport: only built where no settlement is nearby |
| ![A fortified military base](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/military.png) | ![Wind turbines on the hills above a town](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/wind.png) |
| A military base: walls and watchtowers | Wind farms like hills; the rotors turn (they are "spinners", see [Zombies and effects](Zombies-And-Effects)) |

## Where: one site per 800m square, at most

```js
siteForCell(i, j) {
  const key = i + ',' + j;
  let s = this.sites.get(key);
  if (s !== undefined) return s;
  this.sites.set(key, null);            // guard: planning must never recurse
  s = this.planSite(i, j);
  this.sites.set(key, s);
  return s;
}
```

The guard line is important. `null` is written into the cache **before** planning starts. If anything inside `planSite` asks "is there a site here?" (for example through `graded()`, which levels sites), it gets `null` instead of recursing forever. Planning must use `baseHeight` and `river`, never `graded`, `ground` or `height`. See [Code traps](Code-Traps).

### The type follows the land

```js
const remote = corners.every((s) => !s);
const b = this.biome(cx0 + H / 2, cz0 + H / 2);

const opts = [];
if (b.desert > 0.45) {
  opts.push(['solar', 3], ['military', 2]);
  if (remote) opts.push(['spaceport', 4]);
  if (nearTown) opts.push(['airport', 2]);
} else if (b.mountain > 0.35) {
  opts.push(['wind', 4], ['military', 2]);
} else {
  opts.push(['military', 2], ['power', 3], ['wind', 1], ['solar', 1]);
  if (nearTown) opts.push(['airport', 4]);
  if (remote) opts.push(['spaceport', 2]);
}
```

The rules build a weighted list of what's *allowed*, then one roll picks from it:

- **Airports serve towns:** only allowed where a town or city is within one square.
- **Spaceports are remote:** only where none of the four corners has a settlement.
- **Solar in the desert, wind on the hills.**

### Placement: try each side for the gate

```js
// footprint: L along the gate side, D deep
const DIMS = { airport: [580, 320], spaceport: [520, 500], military: [420, 360], power: [360, 320], solar: [380, 340], wind: [600, 600], estate: [260, 220], race: [520, 340], derby: [240, 200] };
```

It tries up to 16 placements, cycling the gate through north, east, south and west, until `siteOk()` passes: clear of towns plus a buffer, flat (within 24m, except wind farms), and dry. Each placement gets an **access road** from the nearest highway to the gate, snapped to the 50m street grid so it meets the highway at a proper T-junction, and that road must not cross a river either.

### Power stations look for water

```js
if (type === 'power') {
  // is there a river just behind the back fence? (cooling water)
  site.thermal = this.riverBehind(site);
  if (!site.thermal && !fallback) { fallback = site; continue; }
}
```

A power station prefers a placement with a river behind it. If it finds one, it is `thermal`: a coal station with cooling towers and intake pipes to the river. If no side works, it falls back to the first valid placement and is built as a gas plant, with storage tanks instead of cooling towers. The name follows: "Crowwick Power Station" or "Millport Gas Plant".

## Layout: the local (u, v) frame

```js
// Map a site's local frame (u along the gate side, v inward from the gate)
// to world x/z. Everything inside a site is laid out in this frame.
siteToWorld(s, u, v) {
  if (s.g === 'n') return [s.x0 + u, s.z0 + v];
  if (s.g === 's') return [s.x0 + u, s.z1 - v];
  if (s.g === 'w') return [s.x0 + v, s.z0 + u];
  return [s.x1 - v, s.z0 + u];
}
```

This is what makes `sites.js` readable. Every layout is written as if the gate were at the bottom: `v = 0` is the gate, and `v` grows inward. Whichever side the gate actually faces, the same code produces a correctly rotated site. The rule that follows from it:

> The front of a site (gate, car park, offices) is always small `v`. The big, noisy or dangerous parts (runways, launch pads, cooling towers) are always at the back.

## The toolkit

`toolkit()` wraps the frame into helpers every site type shares:

```js
const T = {
  W, P, aabb, gy, y0,
  add(item) { list.push(item); return item; },
  // something drawn by the chunk containing local point (u, v)
  at(u, v, draw, cols, extra = {}) { return T.add({ a: W(u, v), draw, cols, ...extra }); },
  col(u0, v0, u1, v1, top, bottom) { ... },
  // a parked vehicle at (u, v), nose pointing along `dir` (+1 = +v)
  vehicle(type, u, v, dir, col = null, military = false) { ... },
  pickup(u, v, type) { ... },
  ...
};
```

`T.vehicle` places a real vehicle you can take (see [Vehicles and helicopters](Vehicles-And-Helicopters)). `buildSiteChunk` bakes it into the chunk that owns its anchor - unless it's been taken - and skips the ordinary draw-and-collider path for it, or a taken tank would leave an invisible wall behind:

```js
if (it.vehicle) {
  // a real vehicle you can take: drawn (with its collider) until you do.
  // TRAP: `continue` - the ordinary path below would push its collider
  // too, and a taken tank would leave an invisible wall behind
  if (ax >= x0 && ax < x1 && az >= z0 && az < z1 && !TAKEN.has(it.vehicle.id)) bakeVehicle(b, out, world, { ...it.vehicle });
  continue;
}
```

| Helper | What it does |
|---|---|
| `T.W(u, v)` | Local to world `[x, z]` |
| `T.P(u, y, v)` | Local to a world `[x, y, z]` point |
| `T.at(u, v, draw, cols)` | Register a drawing anchored at `(u, v)`, plus its colliders |
| `T.col(u0, v0, u1, v1, top)` | A collider box in local coordinates |
| `T.decal(...)` | A flat tarmac or concrete pad, split into ~25m tiles |
| `T.line(...)` | A long line (fences, pipes), split into ≤25m pieces so each lands in one chunk |
| `T.building(...)` | A box building with a callback to decorate it |

### Laid out once, drawn per chunk

A site is up to 600m across, so it spans many chunks. The layout is built **once** per site (lazily, the first time any of its chunks loads) as a list of items, each anchored at a point:

```js
export function siteItems(world, s) {
  if (!s.items) s.items = layoutSite(world, s);
  return s.items;
}

// Draw the parts of a site that belong to this chunk
export function buildSiteChunk(world, b, out, s, x0, z0) {
  const items = siteItems(world, s);
  const x1 = x0 + CHUNK, z1 = z0 + CHUNK;
  for (const it of items.list) {
    const [ax, az] = it.a;
    if (ax >= x0 && ax < x1 && az >= z0 && az < z1) {
      if (it.draw) it.draw(b);
      ...
    }
    if (it.cols) {
      for (const c of it.cols) if (c.x1 > x0 && c.x0 < x1 && c.z1 > z0 && c.z0 < z1) out.colliders.push(c);
    }
  }
}
```

Two different rules here, and both matter:

- **Drawing** happens in exactly one chunk: the one containing the item's anchor. A terminal building is drawn once, by one chunk, so it never appears twice.
- **Colliders** are added to **every** chunk they overlap. A 240m terminal sits across three chunks; if only its anchor chunk held the collider, you could drive into its far end from a neighbouring chunk. `collidersNear` dedupes them again (see [Chunks and streaming](Chunks-And-Streaming)).

That's also why long lines go through `T.line`, which splits them into ≤25m pieces: each piece is drawn by the chunk it sits in, so nothing disappears when the anchor chunk unloads.

The layout uses its own seeded PRNG, `mulberry32(hash32(s.i, s.j, world.seed * 13 + 77))`, so the same site is laid out identically every time.

## The six types

| Type | Layout, gate to back |
|---|---|
| Airport | Car park, glass terminal with canopy and a lit DEPARTURES door, jet bridges, apron with parked planes in different liveries (the middle stand is kept free: it's the gate your own [flight](Flights) uses), taxiway, runway. "Nothing taller than a windsock in the runway strip". Helicopters on the pads at the far end are real: take one and fly. The airliner model is `airlinerModel` in `flights.js`, shared with the plane you fly in |
| Spaceport | Assembly building and control centre at the front; a crawlerway to two launch pads at the back, well apart and far from everything else |
| Military base | Concrete walls, a watchtower on every corner, a gate you drive under with a chicane behind it. Barracks by the gate, a vehicle park in the middle (a row of tanks, a row of lorries with an armoured car in every fourth bay - all real, fuelled and armed), hangars with army helicopters on the pads in front, then radar and ammo bunkers at the back |
| Power station | Switchyard and transmission pylons at the front (power leaves by road), turbine hall and boiler house, red and white chimneys with warning lights; then coal stores and cooling towers by the river (thermal) or turbine sheds and tanks (gas) |
| Solar farm | Rows run east-west and every panel tilts towards the equator. Rows are spaced so one never shades the next; inverter sheds at the row ends |
| Wind farm | Turbines in staggered rows on open hills, at least 200m apart (over three rotor diameters), all facing the prevailing westerly wind. No fence, just a small fenced substation by the gate. It doesn't need flat ground, and skips turbines that would land in town |

| Billionaire estate | Only in cells no industry took. Walls, lodge and gate piers, a tree avenue, formal hedges and a fountain, the house with a portico and wings, pool, tennis court, cottages, garages with supercars, helipad, bunker with a cash stash. See [Estates and farms](Estates-And-Farms) |

Each also places pickups: a site is worth driving into for ammo, petrol or repairs. And `zombies.js` spawns extra zombies inside site fences (see [Zombies and effects](Zombies-And-Effects)).

## Related

- [World generation](World-Generation) - `graded()` levels sites and their access roads
- [Code traps](Code-Traps) - the re-entry guard
- [Estates and farms](Estates-And-Farms) - the seventh type
- [Government districts](Government-Districts) - the eighth, inside a city
