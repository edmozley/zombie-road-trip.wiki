# Traffic and the sky

Ed (16 Dec): "In the suburbs would be good to have more vehicles parked here and there. They are quite hard to find! Also would be good to have actual traffic so the place feels more alive. Not a huge amount but just enough that it doesn't feel dead. Also can we have passenger aircraft flying by high in the sky here and there. Also trucks delivering goods to/from depot stations just outside the city or between the harbour/ports and there." And: "Please give vehicles like hatchback, van trucks lots more geometry if possible."

| | |
| --- | --- |
| ![Town traffic](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/traffic-town.png) | ![On the road](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/traffic-road.png) |
| A hatchback through the junction, a van coming the other way | Out of town: a lorry, hatchbacks, a van and a bike about |
| ![An airliner by day](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/airliner-day.png) | ![An airliner by night](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/airliner-night.png) |
| An airliner overhead: contrail by day | ...and its lights at night |
| ![Old hatchback and van](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/vehicles-old.png) | ![New hatchback and van](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/vehicles-detail.png) |
| The hatchback and van before (253 lines) | After: lofted bodies, glass, doors, lights, plates (659 lines, 398 faces) |
| ![The delivery lorry](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/lorry.png) | |
| The new delivery lorry | |

Four pieces:

| File | What |
| --- | --- |
| [`src/traffic.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/traffic.js) | Traffic and delivery lorries |
| [`src/overhead.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/overhead.js) | Airliners crossing high overhead |
| [`src/chunks.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/chunks.js) `driveway()` | A car on the drive beside suburban houses |
| [`src/vehicles.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/vehicles.js) | `loft` in the writer; the new hatchback, van and lorry models |

## Traffic: the rules

```js
// Traffic: a few cars, vans and delivery lorries going about their business,
// so the towns don't feel dead. Not many - a handful round you at a time.
//
// Rules:
//  - they drive the real roads: highways on the 800 m grid, town streets on
//    the 50 m grid wherever the town is (roadKind mirrors chunks.js: no
//    street through water or a government district, no road into the sea)
//  - on the correct side of the road for the country they're in
//  - at each junction a car picks straight on, left or right among the roads
//    that are there (U-turn only at a dead end); they slow for the corner
//  - they keep their distance: slow down and stop behind each other, behind
//    your vehicle, and for you on foot
//  - zombies in the road get knocked down (not your kills: no cash)
//  - delivery lorries have somewhere to go: a food depot or a harbour. At
//    each junction they take the road that heads that way; there they stop at
//    the kerb with the hazards on to unload, then set off for the next one
//  - they appear out of your sight (behind you, or beyond the fog) and are
//    dropped when they get far away; nothing about them is saved
//  - a traffic vehicle that's stopped next to you can be taken (E): the
//    driver legs it
```

The numbers, all in one place:

```js
export const TRAFFIC = {
  max: { low: 6, medium: 9, high: 12 },   // vehicles round you at once
  lorries: 3,                              // of which delivery lorries (if there's anywhere to deliver)
  spawnMin: 90, keep: 1.3,                 // appear at least this far away; dropped beyond view x keep
  every: 0.6,                              // seconds between spawn attempts
  speed: { st: 10, hw: 21 }, turn: 5, accel: 3, brake: 9,   // m/s, m/s/s
  gap: 6, look: 20,                        // stop this far behind; look this far ahead
  lane: { st: 2.0, hw: 3.0 },              // lane centre off the road's centre line
  follow: 4,                               // how fast the drawn car catches its lane position (1/s)
  unload: 12, reach: { depot: 45, harbour: 90 },   // a lorry's stop: seconds; how close counts as there
  hit: 1.8,                                // a zombie this close to the bumper goes down
};
```

### Only the few near you exist

There's no city-wide simulation. Traffic is created out of your sight (behind you, or beyond the fog) and dropped once it's far away, so only the 6-12 vehicles round you are ever worked out - a few hundred sums a frame, less than the zombies. Nothing is saved: drive away and come back, and it's different traffic.

### What road is on a grid line

Traffic never builds a road graph. `roadKind` asks the same questions `chunks.js` asks when it lays the tarmac, so a car only ever drives where a road is drawn:

```js
export function roadKind(world, vertical, c, v) {
  const x = vertical ? c : v, z = vertical ? v : c;
  if (world.roadEnds(x, z)) return null;          // the coast, a mountain range
  if (mod(c, HIGHWAY) === 0) return 'hw';
  if (mod(c, BLOCK) !== 0) return null;
  if (world.density(x, z) < ZONE.SUBURB) return null;
  if (world.wet(x, z, STREET_HALF + 4) || world.govAt(x, z, 3)) return null;
  return 'st';
}
```

### Giving way: why not "give way to the right"?

Ed asked whether a car could give way to anyone coming from its right. For two cars it works; for four arriving at a crossroads together, every car has someone on its right and all four wait forever. The rule used instead is **whoever is nearest the middle of the junction goes**; ties go by a fixed order of ids. There is always exactly one car that goes first, so it can't deadlock:

```js
        // give way at a junction to whoever's nearer to its middle (ties: the older one goes)
        if (toJ > 0 && toJ < 14) {
          const jx = t.vertical ? t.c : J, jz = t.vertical ? J : t.c, mine = Math.hypot(t.x - jx, t.z - jz);
          for (const o of this.cars) {
            if (o === t || (o.vertical === t.vertical && o.c === t.c)) continue;      // same road: the following rule
            const d = Math.hypot(o.x - jx, o.z - jz);
            if (d < 11 && (d < mine - 0.5 || (Math.abs(d - mine) <= 0.5 && o.id < t.id))) { target = 0; break; }
          }
        }
```

(The id comparison is a string comparison, so "t10" sorts before "t9". That doesn't matter: any fixed order breaks ties without a loop.)

Tested in a logic page (180 s at 30 steps a second, several starting points): no two cars closer than 4 m (two passing in opposite lanes), no NaNs, 18-184 turns a run.

### Delivery lorries

A lorry is given a goal (a food depot, or a harbour) when it appears. At each junction it takes whichever choice ends nearest the goal, with a little randomness so two lorries don't follow each other forever; on arrival it stops at the kerb with the hazards flashing to unload, then picks the next goal.

## Airliners overhead

```js
// Airliners crossing high overhead, now and then, so the sky isn't empty.
// They're scenery: no airport, no route, no colliders - a straight line
// across the sky, a contrail by day, blinking lights at night.
//
// Rules:
//  - at most OVERHEAD.max at once, a new one every 30-90 s, 2.5-4.5 km up,
//    passing 4-14 km to one side of you, from 25 km out to 25 km beyond
//  - TRAP: they're far beyond the fog and the camera's far plane (both under
//    1 km at street level), so each is DRAWN nearer, along its true direction
//    and scaled down to match: the same size and place on screen, inside the
//    camera's range. Own buffers with fog off, so the fog can't hide them
//  - the airliner is flights.js's own model, at OVERHEAD.scale (real ones
//    are a few pixels at 7 km; the contrail is what you'd really spot)
```

```js
export const OVERHEAD = {
  max: 2, every: [30, 90], first: 12,         // seconds
  alt: [2500, 4500], pass: [4000, 14000], from: 25000,   // metres (low enough to cross the band of sky the chase camera sees)
  speed: 230, scale: 3.5, trail: 4000,        // m/s; model size; contrail length (m)
  near: 0.85,                                 // drawn this far into the camera's range
};
```

## A car on the drive

The suburbs were short of vehicles to take: the car parks are in the middle of town. Now about half the suburban houses have something on the drive. `house()` in `buildings.js` returns the rectangle it stands on, and `driveway()` parks in the wider gap beside it, nose to the street:

```js
// A car on the drive: in the gap beside a house, nose to the street. Most
// suburban houses have one, fewer in town (people walk to the shops).
// TRAP: its own hash (rand2), never the block's rng - see parking() above
const DRIVEWAY = { suburb: 0.45, town: 0.2 };
function driveway(world, b, out, ax, az, bx, bz, [x0, z0, x1, z1], front, d) {
  const along = front === 'n' || front === 's';                // the drive runs along z (n/s) or x (e/w)
  // the wider gap beside the house, across the drive
  const g0 = along ? x0 - ax : z0 - az, g1 = along ? bx - x1 : bz - z1;
  const gap = Math.max(g0, g1);
  const id0 = Math.round((ax + bx) * 5), id1 = Math.round((az + bz) * 5);
  const r = rand2(id0, id1, world.seed, 63);
  if (r >= (d < ZONE.TOWN ? DRIVEWAY.suburb : DRIVEWAY.town) || gap < 2.7) return;
  const type = r < 0.33 ? 'hatch' : r < 0.4 ? 'van' : r < 0.43 ? 'bike' : 'hatch';
  const len = SPECS[type].size[3] - SPECS[type].size[1];
  if (type === 'van' && gap < 2.9) return;
  // across: the middle of the gap; along: from the plot's street edge back, beside the house
  const c = g1 >= g0 ? (along ? (x1 + bx) / 2 : (z1 + bz) / 2) : (along ? (ax + x0) / 2 : (az + z0) / 2);
  const out0 = { n: az, s: bz, w: ax, e: bx }[front], dir = front === 'n' || front === 'w' ? 1 : -1;
  const a = out0 + dir * (1.2 + len / 2);                      // back from the street, inside the fence
  const x = along ? c : a, z = along ? a : c;
  if (world.wet(x, z, 3)) return;
  const yaw = { n: Math.PI, s: 0, w: -Math.PI / 2, e: Math.PI / 2 }[front];     // nose out to the street
  const id = `v${Math.round(x * 10)},${Math.round(z * 10)}`;
  if (TAKEN.has(id)) return;
  const k = rand2(id0, id1, world.seed, 64);
  const cols = type === 'van' ? VAN_COLS : type === 'bike' ? BIKE_COLS : HATCH_COLS;
  bakeVehicle(b, out, world, makeVehicle(id, type, x, z, yaw, cols[Math.floor(k * cols.length)]));
}
```

Around four city spots, parked vehicles went from 284 to 503; in a suburb from 69 to 227. Chunk geometry at High grew 18%.

## The new vehicle models

`writer` gained `loft`: rings of points joined into a skin, with faces, so a body can be shaped section by section instead of built from boxes:

```js
    loft(secs, col, faces = true) {
      for (const S of secs) w.ring(S, col);
      for (let k = 1; k < secs.length; k++) {
        const A = secs[k - 1], B = secs[k];
        for (let i = 0; i < A.length; i++) {
          const j = (i + 1) % A.length;
          w.line(A[i], B[i], col);
          if (faces) w.quad(A[i], A[j], B[j], B[i]);
        }
      }
      if (faces) for (const S of [secs[0], secs[secs.length - 1]]) for (let i = 1; i + 1 < S.length; i++) w.tri(S[0], S[i], S[i + 1]);
    },
```

The hatchback is seven body sections from nose to tail plus a glasshouse loft on top; the side windows sit on the sloping glass so they aren't hidden inside it. The van is a lofted cab on a load box with a sliding door and split rear doors; the delivery lorry is a cab-over in the livery colour with a white box body, roller shutter, side guards and mudflaps.

## Traps

- **Traffic is drawn where its display position is, not its lane position:** the drawn car chases the lane at `TRAFFIC.follow` per second, so a turn is a curve, not a jump.
- **Overhead planes are drawn nearer than they are** (see the rules above): fog and the far plane would hide them otherwise.
- **Driveways use their own hash** (`rand2`), never the block's rng, or every house after the change would move.
- See [Code traps](Code-Traps).

## Not done yet

- No traffic lights or indicators; cars don't overtake; ramming one doesn't shunt it; traffic never leaves the road grid; a lorry's load isn't cargo you can take.
- The airliners never land or take off, and don't match the airports' flights.

Related: [Vehicles and helicopters](Vehicles-And-Helicopters) · [Getting around](Getting-Around) · [Flights](Flights) · [People](People)
