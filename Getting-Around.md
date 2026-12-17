# Getting around

Four things added together on 16 Dec (Ed: "a landing screen where you can choose where to begin", "a setting so zombies run away from you", "not clear how to get into the Colosseum", "a satnav... search by name and filter by category... a clear big arrow... within a 100km radius and offer you a teleport... never land you somewhere crazy"):

- **the start screen** asks where you want to begin
- **the sat nav** (N) searches everything within 100 km, points a big arrow or teleports you
- **a seat at the robots**: E at any arena or robot pit
- **the zombie setting** (Z): they hunt you, or run away

| | |
| --- | --- |
| ![The start screen](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/nav-start.png) | ![The sat nav](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/nav-satnav-golf.png) |
| Where do you want to begin? 1-9, and the zombie and dragon settings | "golf": every golf club, nearest first, with Go and Teleport |
| ![The big arrow](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/nav-arrow.png) | ![A seat at the Colosseum](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/nav-begin-robots.png) |
| Go: the big arrow, the distance and the place | E at the arena: high in the stands, looking down on the show |

## Files

| File | What it does |
| --- | --- |
| `src/satnav.js` | The index (100 km, built a ring at a time), the window (search, categories, the list), `safeSpot` (where a teleport lands), `nearestSite`, `siteGate` |
| `src/main.js` | `teleportTo`, `begin` (the start screen's choices), the seat (`takeSeat`, `seatCamera`, `leaveSeat`), `setZombieMode`, `setDragonMode`, the keys (N, Z, X, E) |
| `src/hud.js` | `poiAll` (everything nearby, for the sat nav), `colour`, the big arrow |
| `src/zombies.js` | The `flee` state |

## The sat nav

```js
// The sat nav (N): search everything within 100 km by name, filter by
// category, and pick one - a big arrow on screen points the way, with the
// distance - or teleport there.
//
// Rules:
//  - the index covers 100 km round you: every town and city (and village),
//    and every site - airports, golf clubs, arenas, racetracks, derbies,
//    estates, government districts, bases, power stations and the rest. It's
//    built a ring of 800 m cells at a time, a few milliseconds a frame,
//    nearest first (about 15 s to reach 100 km; the list fills in as it goes);
//    open sea far from land is skipped
//  - nearby things only the loaded world knows - petrol stations, gun shops,
//    compounds, robot pits, stations, harbours, forts - come from NEARBY
//  - TELEPORT never lands you anywhere daft (safeSpot): you arrive on a road
//    - a site's gate, a town's central crossroads - on dry land, outside every
//    building, never on a roof; if that spot fails, the nearest point along
//    the highways that passes. If you're in a vehicle it comes with you, on
//    its wheels (a plane or helicopter set down on the road); on foot, you go
//    alone and your vehicle stays where you left it
```

**The index is a generator.** It works through rings of 800 m highway cells outwards from you, asking each cell for its settlement and its site. It yields after each ring, and the main loop runs it for 3 ms a frame (8 ms while the window is open). From the start it found 23,280 places within 100 km: 7,369 villages, 5,849 towns, 2,914 cities, 902 golf clubs, 545 airports, 14 national arenas, 14 government districts and the rest. It starts again if you go more than 30 km from where it began.

```js
  *scanner(ci, cj) {
    const w = this.world, capitals = new Set();
    for (let r = 0; r < NAV.rings; r++) {
      for (let i = ci - r; i <= ci + r; i++) for (let j = cj - r; j <= cj + r; j++) {
        if (Math.max(Math.abs(i - ci), Math.abs(j - cj)) !== r) continue;
        const X = i * HIGHWAY, Z = j * HIGHWAY;
        if (w.coast(X + HIGHWAY / 2, Z + HIGHWAY / 2) < -2500) continue;          // open sea
        const st = w.settlementAt(i, j), c = w.countryAt(X, Z);
        if (st) {
          if (c && !capitals.has(c)) { capitals.add(c); const cap = w.capitalOf(c); if (cap) c._capitalName = cap.s.name; }
          const capital = c && c._capitalName === st.name && w.capitalOf(c) && w.capitalOf(c).s === st;
          this.add({ id: `s${i},${j}`, name: st.name, kind: st.kind, x: st.x, z: st.z, arrive: 80, country: c && c.name, capital, size: st.radius * 1.6 });
        }
        const s = w.siteForCell(i, j);
        if (s) { const g = siteGate(s); this.add({ id: `x${i},${j}`, name: s.name, kind: s.type, x: g.x, z: g.z, heading: g.heading, arrive: 30, country: c && c.name, cx: s.cx, cz: s.cz, size: Math.max(s.L, s.D) }); }
      }
      this.radius = r * HIGHWAY;
      yield r;
    }
  }
```

**Search** matches the name, the kind ("golf club", "airport") and the country. **Categories** group the kinds: Towns, Airports, Golf, Robots v zombies, Racing, Estates, Capitals, Military, Industry, and Nearby (petrol stations, gun shops, compounds, robot pits, stations and so on, which come from NEARBY's own list, `hud.poiAll`). The list shows the 80 nearest matches.

**Go** sets the HUD's waypoint, the same one Tab and NEARBY use. Its readout is now a big arrow at the top of the screen. It turns with you (relative to where you're facing), and shows the distance and the name. It clears when you arrive.

## The preview: see it before you go

Ed asked whether the sat nav could show what a place looks like, "but maybe it can't as it has to be generated when you are close". It can: the world is a pure function of the seed, so any place's chunks can be built anywhere, at any time.

| | |
| --- | --- |
| ![Dunbridge Colosseum](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/nav-preview-colosseum.png) | ![Bradbridge Golf Club](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/nav-preview-golf.png) |
| ![Ashchester International Airport](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/nav-preview-airport.png) | ![A compound in town](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/nav-preview-city.png) |

```js
//  - the PREVIEW shows what the place you've picked actually looks like: the
//    world is a pure function of the seed, so its chunks can be built
//    anywhere, any time - a second, small ChunkManager builds the ground
//    round the place (a few milliseconds a frame, nearest first) into its own
//    scene, and its own little renderer circles it from the air. Nothing of
//    it touches the world you're in; it's all thrown away when you close
```

`Preview` (in `satnav.js`) builds the view in steps:

1. **Its own world:** a second `ChunkManager`, with its own scene and its own small `WebGLRenderer` (like the gun shop's turntable).
2. **Where to look:** for a site, its centre and size. For a town, its centre and radius. For a nearby thing, 60 m round it.
3. **How much to build:** the camera stands back 0.85 × the place's size (110-560 m). The preview builds 2-4 chunks round the place, 6 ms a frame, nearest first, so it fills in within a second or two.
4. **The view:** the camera circles slowly from the air, starting on the gate side. Small places in town are looked down on steeply (1.3 × as high as it is far), or the towers round them get in the way.
5. **The look:** fog and the background take the main sky's horizon colour.
6. **Clean up:** closing the sat nav unloads every preview chunk.

```js
  // a new place: where to look, how far out, how much of the world to build
  show(e, sky) {
    if (!e) { this.e = null; return; }
    if (this.e && this.e.id === e.id) return;
    this.e = e;
    const size = e.size || 60;
    this.cx = e.cx ?? e.x; this.cz = e.cz ?? e.z;
    this.dist = Math.max(110, Math.min(560, size * 0.85));
    this.chunks.radius = Math.max(2, Math.min(4, Math.ceil((size * 0.55 + this.dist * 0.4) / CHUNK)));
    this.a = Math.atan2(e.x - this.cx, e.z - this.cz) || 0.6;        // start looking from the gate side
    if (sky) { this.scene.fog.color.copy(sky); this.renderer.setClearColor(sky); }
    this.scene.fog.near = this.dist * 0.9; this.scene.fog.far = this.dist + this.chunks.radius * CHUNK * 0.9;
    this.cam.far = this.scene.fog.far + 200; this.cam.updateProjectionMatrix();
    this.ready = false;
  }
```

## Teleport, and never somewhere daft

```js
// Rule: arrive somewhere sensible. Dry land (not the sea, not a river), not
// inside anything (a building, a wall, a parked vehicle), not on a roof; and
// if (x, z) won't do, the nearest point along the two highways through the
// nearest crossroads that will (roads have nothing built on them). The chunks
// round (x, z) must be loaded first (the caller does it).
export function safeSpot(world, chunks, x, z, heading = 0) {
  const ok = (px, pz) => {
    if (world.coast(px, pz) < 10 || world.wet(px, pz, 2)) return false;
    const g = world.height(px, pz);
    for (const [dx, dz] of [[0, 0], [1.5, 0], [-1.5, 0], [0, 1.5], [0, -1.5]]) if (chunks.blocked(px + dx, pz + dz)) return false;
    return chunks.floorAt(px, pz, g + 200) <= g + 0.5;
  };
  if (ok(x, z)) return { x, z, heading, moved: false };
  const X0 = Math.round(x / HIGHWAY) * HIGHWAY, Z0 = Math.round(z / HIGHWAY) * HIGHWAY;
```

A site's spot is its **gate**: the end of its access road, facing in. A town's spot is its **central crossroads**. Both are on roads, and nothing is built on roads. `teleportTo` in `main.js` does the rest, in order:

1. **Ends whatever you're doing:** golf, a seat, a train, autoland. It won't take you off a plane or out of a race.
2. **Loads the world there first,** because the safety checks need the chunks.
3. **Puts you down,** with your vehicle if you're in one, on its wheels.
4. **Clears the zombies and the dragon** from where you were.

**Tested:** 40 teleports, three of every kind of place, from villages to spaceports. Every one landed on dry land, outside every collider, not on a roof, and on the ground.

## The start screen

`begin(kind)` in `main.js`:

| Choice | Where you start |
| --- | --- |
| Drive into town | As before: on the highway into the capital |
| Play golf | On the first tee of the nearest course, the hole started, club in hand |
| Robots v zombies | Seated in your capital's national arena (Dunbridge Colosseum) |
| Catch a flight | On foot at the nearest airport's DEPARTURES door |
| Fly a fighter jet | In a jet at the end of the nearest airport's runway |
| Go racing | On the start line of the nearest racetrack (the race is offered: E) |
| Demolition derby | In the middle of the nearest derby arena (E to start) |
| A billionaire's estate | At the nearest estate's gate |

Each one starts with `teleportTo` to the site's gate, so the same safety rules apply. Then it moves you to the exact spot. Races and derbies swap a helicopter, boat or tank for a car. 1-9 picks a choice and Enter drives. 9, Go skiing (17 Dec), puts you on foot at the bottom of the nearest ski lift, your car parked a little way back - see [Mountains and skiing](Mountains-And-Skiing). Clicking the background no longer starts the game.

## A seat at the robots

The arenas were hard to get into, and the floor is meant to be watched from the stands anyway. So at any national arena (within about three floor-widths of its centre) or robot pit, on foot, the prompt says **E take a seat**. You're put high in the stands, looking down at the floor. A/D look round (the view drifts slowly on its own), and E takes you back to where you were standing. Nothing bites you in the stands.

> **TRAP: sit on the stands, not in them.** The first seat was a fixed 26 m up at a fixed distance, which on the short side of the Colosseum is inside the 46 m stands, so the screen went black. The tiers rise evenly from the floor's edge to the outer wall. So the seat goes 45% of the way out (40 × 26 m floor, 100 × 84 m wall: deeper on the short sides), 45% of the way up, and 6 m above that.

```js
  // TRAP: sit ON the stands, not in them. The tiers rise evenly from the
  // floor's edge to the outer wall (a national arena: 40 x 26 m floor, 100 x
  // 84 m wall, 46 m high - deeper on the short sides), so a seat 45% of the way
  // out is 45% of the way up; the eye goes 6 m above that
  const f = 0.45, out = (r, long) => 1 + f * ((long ? 100 / 40 : 84 / 26) - 1);
  const longX = st.rx >= st.rz, kx = grand ? out(st.rx, longX) : 1.9, kz = grand ? out(st.rz, !longX) : 1.9, up = grand ? 46 * f + 6 : 10.5;
```

## The zombie setting

On the start screen (ZOMBIES: Hunt you / Run away), and **Z** in the game. It's saved. Running away is for exploring in peace: a zombie that would have chased you runs from you a little faster instead, and never bites. You can still run them over or shoot them.

```js
      // AI. The setting (main.js, Z): they hunt you, or - for exploring in
      // peace - they run from you instead, and never bite
      if (dist < sense) z.state = this.flee ? 'flee' : 'chase';
      else if ((z.state === 'chase' || z.state === 'flee') && dist > sense * 1.5) z.state = 'wander';
      if (this.flee && z.state === 'chase') z.state = 'flee';
```

**Tested:** with 20 zombies dropped in front of you on foot and the setting on, all 20 near you were fleeing a few seconds later, and your health was untouched.

## Testing

- `zrt.begin('golf' | 'robots' | 'airport' | 'jet' | 'race' | 'derby' | 'estate')` runs a start-screen choice from a page that hasn't started.
- `zrt.teleportTo(x, z, heading, name)` teleports.
- `zrt.satnav.entries` is the index.
- `zrt.setZombieMode('flee' | 'hunt')` sets the zombie setting.
- `zrt.seat()` is the seat you're in.

Related: [Amphitheatres](Amphitheatres), [Zombies and effects](Zombies-And-Effects), [Golf](Golf), [Flights](Flights), [Fast jets](Fast-Jets), [Racing and derby](Racing-And-Derby).
