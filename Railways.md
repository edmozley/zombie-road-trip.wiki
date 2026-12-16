# Railways

High-speed lines between cities, on viaducts beside the highways, with solid trains you can board.

![A train on its viaduct beside the highway](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/train-viaduct.png)

| | |
|---|---|
| ![The drone camera: your car and the train beside it](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/train-drone.png) | ![At the station](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/train-station.png) |
| The drone camera sees your car - the reason the line moved off the road | A station beside the road, the train in, the lift tower down to the pavement |
| ![Riding the train](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/train-ride.png) | |
| Riding at 117 mph, a camera alongside | |

`src/rail.js` holds all of it: which lines exist, where the track sits, the height of the track, the viaduct and stations (chunk geometry), and the trains (FX buffer lines and faces, to a timetable).

## The rules

```js
// High-speed railways between cities, on viaducts beside the highways.
//
// Rules:
//  - A line joins each city to the next city along the same highway, up to
//    8 junctions (6.4 km) away. It passes over the towns and villages between.
//  - The track follows the highway, because the highway has already solved
//    the terrain: graded through hills, bridged over rivers. It runs on a
//    viaduct 14 m to one side (the west side of a north-south highway, the
//    north side of an east-west one), 8 m up so side streets pass under it.
//    Beside the road, not over it: the high cameras still see your car, the
//    sky stays open, and the train races along next to you.
//  - A railway keeps its strip clear: town blocks beside the line are set
//    back (railClearance), so nothing is built under or through it.
//  - Its height: never under 8 m clearance, high points ramped on 4%,
//    averaged over 120 m, level through stations - so stations at
//    different heights are no problem: the line just climbs or falls gently.
//  - Pillars only at block midpoints (multiples of 50 m plus 25), never
//    where a side street crosses.
//  - A station at each end, 200 m out from the city's junction (so not in
//    the junction). Named after the city and the side: "Dunbridge North".
//    You get up to the road-side platform by the steps at its town end
//    (25 cm risers: low enough to walk up like any slope) or the lift (E at
//    its street door); you wait on the platform and board when the train's
//    in (E). Getting off puts you on the platform at the other end.
//  - One train per line shuttles back and forth to a timetable: up to 70 m/s
//    (about 157 mph), smooth acceleration and braking, 20 s at each end. Its
//    position is worked out from the clock, so it's always where it should
//    be, even when nobody was watching.
//  - You board on foot from the lift door when the train is in; your vehicle
//    stays where you left it.
//
// The track is chunk geometry (like the roads); trains go into the FX
// buffers: lines, and black faces so they're solid (one draw call for all of
// them). South is +z and east +x.
```

The big decision was where the track goes. Railways are hard in a world like this: they need gentle gradients across hills and rivers, and they mustn't plough through towns. The highways had already solved the terrain - graded through hills, bridged over rivers - so the track follows them. That turned "how do we cope with stations at different heights?" into a question about a smooth profile along a line we already have.

**First it ran directly over the road**, because the road corridor was already clear of buildings. It worked, but the drone and far cameras looked down on the deck instead of your car, the sky over the road was gone (no landing a helicopter on the highway), and it isn't how high-speed lines are built. So it moved **14 m to one side**, on the verge, still 8 m up so side streets pass underneath - and the train now races along beside you. The price is a strip that has to be kept clear in towns (below).

## Which lines exist

Cities sit on highway junctions. A line along a highway runs from a city to the next city along the same highway; `railLine` answers "is there a line over this stretch?" for any stretch, cached, and pure (so the map can show lines you've never been near):

```js
export function railLine(world, vertical, c, k) {
  const R = cache(world), key = (vertical ? 'v' : 'h') + c + ',' + k;
  if (R.lines.has(key)) return R.lines.get(key);
  const at = (n) => (vertical ? isCity(world, c, n) : isCity(world, n, c));
  let line = null;
  // the nearest city at or before k, then the next one after it
  for (let a = k; a > k - RAIL.reach; a--) {
    const A = at(a);
    if (!A) continue;
    for (let b = a + 1; b <= a + RAIL.reach; b++) {
      const B = at(b);
      if (!B) continue;
      if (b > k) line = makeLine(world, vertical, c, a, b, A, B);
      break;
    }
    break;
  }
  R.lines.set(key, line);
  return line;
}
```

Each line is a pair of numbers along its highway: `s0` and `s1`, the two station centres, 200 m out from each city's junction (stations in the junction itself would sit on top of the crossroads). Station names come from the city and the side: going east from Rookford, its station is "Rookford East".

## The height of the track

This was the hard part, and it took three goes - worth reading for what *didn't* work.

```js
// Deck height at s. Rules: never less than 8 m above the road anywhere; a
// high point (a bridge, a crest, a city's plateau) pulls the deck up on a 4%
// slope either side, so the line ramps up well before it instead of
// stepping over it; and the whole thing is averaged over 120 m so the line
// flows over small humps instead of following each one.
// Worked out once per line (the road every 5 m from end to end, a forward
// and a backward pass for the slope limit, running sums for the average),
// then it's just a lookup. Stations are held level (see below).
// TRAP: doing this per point with a window broke at the window's edge: a
// high point entering it jumped the deck up in one step (a 51% "slope").
function profile(world, line) {
  if (line.prof) return line.prof;
  const from = line.s0 - 400, n = Math.ceil((line.s1 + 400 - from) / 5) + 1;
  const road = new Float32Array(n), env = new Float32Array(n), ys = new Float32Array(n);
  // the higher of the road and the ground right under the track
  for (let i = 0; i < n; i++) { const [x, z] = railPos(line, from + i * 5), [tx, tz] = trackPos(line, from + i * 5); road[i] = Math.max(world.height(x, z), world.height(tx, tz)); }
  const drop = RAIL.grade * 5;
  for (let i = 0; i < n; i++) env[i] = Math.max(road[i], i ? env[i - 1] - drop : -Infinity);
  for (let i = n - 2; i >= 0; i--) env[i] = Math.max(env[i], env[i + 1] - drop);
  const w = RAIL.smooth / 5, sum = new Float64Array(n + 1);
  for (let i = 0; i < n; i++) sum[i + 1] = sum[i] + env[i];
  for (let i = 0; i < n; i++) {
    const lo = Math.max(0, i - w), hi = Math.min(n - 1, i + w);
    ys[i] = Math.max((sum[hi + 1] - sum[lo]) / (hi - lo + 1), env[i]) + RAIL.lift;   // env >= road, and 4%-limited
  }
  // Stations are level, as real ones are: flat along the platforms at the
  // height that keeps the clearance everywhere on them, and the 4% limit
  // again to ramp the line in and out (only ever raising it, never lowering)
  for (const sc of [line.s0, line.s1]) {
    const a = Math.max(0, Math.floor((sc - 75 - from) / 5)), b = Math.min(n - 1, Math.ceil((sc + 75 - from) / 5));
    let level = -Infinity;
    for (let i = a; i <= b; i++) level = Math.max(level, ys[i]);
    for (let i = a; i <= b; i++) ys[i] = level;
  }
  for (let i = 1; i < n; i++) ys[i] = Math.max(ys[i], ys[i - 1] - drop);
  for (let i = n - 2; i >= 0; i--) ys[i] = Math.max(ys[i], ys[i + 1] - drop);
  return (line.prof = { from, ys, n });
}
```

1. **First go: average the road over 120 m, but at least 8 m above the road right under it.** The test found a 51% "slope": wherever the road itself steps (a bridge abutment, a city's plateau edge), the "right under it" term stepped the deck with it.
2. **Second go: per point, the highest nearby road minus 4% per metre of distance, in a ±90 m window.** Still a jump: a high point entering the window's edge pulled the deck up all at once.
3. **What works: the whole line at once.** The road every 5 m from end to end; a forward and a backward pass so no point is lower than its neighbour minus 4% (the classic way to slope-limit a profile, linear time); running sums for the 120 m average; then the deck is the higher of the average and the slope-limited envelope - both are 4%-limited, so their maximum is too, and the envelope is never below the road, so the clearance holds.

Then **stations are held level** - real platforms are flat - at the height that keeps the clearance along the whole platform, and the slope limit runs once more to ramp the line in and out. Before that, a station on a 4% grade had a flat platform box 5 m out of line with the track at one end.

It's computed once per line (about 1,300 height lookups, the first time a chunk on that line is built) and after that `railY` is a lookup and an interpolation. Tested on the longest line near the start: 8.0 m minimum clearance, 4.0% steepest, stations at 6 m and 17 m, both dead level.

## Keeping the strip clear

Beside the road, the viaduct and its stations would run through the first row of town buildings. So a railway sets the blocks on its side back from the highway - the same `sideClearance` that keeps buildings off the pavement, raised to 21 m where a line runs (enough for the deck and a station's platforms):

```js
// How far a town block must keep back from the highway because a railway
// runs on that side of it: { e, s } for the block's east and south edges
// (the track is on the west side of a north-south highway and the north side
// of an east-west one, so it's the blocks to the west / north that give way).
export function railClearance(world, X0, Z0, X1, Z1) {
  const md = (v) => ((v % HIGHWAY) + HIGHWAY) % HIGHWAY, out = { e: 0, s: 0 };
  const covers = (L, s) => L && s > L.s0 - 90 && s < L.s1 + 90;
  if (md(X1) === 0 && covers(railLine(world, true, X1 / HIGHWAY, Math.floor((Z0 + Z1) / 2 / HIGHWAY)), (Z0 + Z1) / 2)) out.e = RAIL.clear;
  if (md(Z1) === 0 && covers(railLine(world, false, Z1 / HIGHWAY, Math.floor((X0 + X1) / 2 / HIGHWAY)), (X0 + X1) / 2)) out.s = RAIL.clear;
  return out;
}
```

```js
// Rule: a railway keeps its strip clear - blocks on its side of the
// highway are set back far enough for the viaduct and its stations
const rc = railClearance(world, X0, Z0, X1, Z1);
const ce = Math.max(sideClearance(world, true, X1, mz), rc.e), cs = Math.max(sideClearance(world, false, Z1, mx), rc.s);
```

Everything in a block - houses, shops, compounds, trees, boulders - is placed inside the lot, so moving the lot's edge moves all of it. Tested along four lines: nothing taller than 3 m anywhere under the deck or its stations (the only things there are wrecks on side streets passing under, and bridge railings at junctions).

## Which chunk builds it

Collision lookups (`collidersNear`, `blocked`) only search chunks within about 8 m of where you are. So anything solid has to be registered by the chunk it stands in. The track is 14 m west or north of its highway - in the chunk *beside* the one that owns the road's centre line - so that's the chunk that builds it:

```js
export function buildRail(world, b, out, x0, z0) {
  const md = (v) => ((v % HIGHWAY) + HIGHWAY) % HIGHWAY;
  if (md(x0 + CHUNK) === 0) trackChunk(world, b, out, railLine(world, true, (x0 + CHUNK) / HIGHWAY, Math.floor(z0 / HIGHWAY)), z0);
  if (md(z0 + CHUNK) === 0) trackChunk(world, b, out, railLine(world, false, (z0 + CHUNK) / HIGHWAY, Math.floor(x0 / HIGHWAY)), x0);
}
```

This was a real bug for a while: when the track moved off the road it was still built by the highway's chunk, and every pillar, lift tower and platform was a ghost you could drive through (the "nothing in the strip" test read chunk data directly, so it didn't notice; a test that drives a car at a pillar does). The same rule along the line: a station's platform floor and steps are registered piece by piece by whichever chunk each piece stands in (`stationFloors`), because the steps reach 92 m from the station's middle.

## Track, pillars and stations

`buildRail` runs from the chunk that owns the highway's centre line - the same chunk that draws the road - and draws the deck (solid faces, so it hides what's behind), rails, sleepers, the overhead wire and masts:

```js
// pillars at block midpoints, on the verge under the track
for (let s = Math.ceil((lo - 25) / 50) * 50 + 25; s < hi; s += 50) {
  if (s < lo) continue;
  const [x, z] = trackPos(line, s), g = world.height(x, z) - 0.5, top = railY(world, line, s) - 1;
  if (top - g < 1.5) continue;
  b.box(x - 0.7, g, z - 0.7, x + 0.7, top, z + 0.7, C.pillar);
  out.colliders.push({ x0: x - 0.7, z0: z - 0.7, x1: x + 0.7, z1: z + 0.7, top });
}
```

Pillars only at block midpoints (multiples of 50 m plus 25): side streets cross the highway at multiples of 50, so a pillar never blocks one (tested: 472 pillars on four lines, none within 6 m of a street). Each is a collider, on the verge beside the road.

A station is drawn whole by the chunk holding its middle: platforms either side at the train's floor, a yellow line at the edge, a canopy on columns, a sign at each end, and a lift tower straight down from the platform's road-side edge to the pavement. The tower's door is on the pavement (tested: 8.6 m from the centre line - the road is 6 m either side, the pavement 3 m more), and its position goes into `out.platforms` for boarding.

## Trains: a timetable from the clock

```js
// Where a line's train is at `time`: s (metres along), dir of travel, and if
// it's standing at a station, which end and how long until it leaves.
export function trainAt(line, time) {
  const L = line.s1 - line.s0, r = line.run || (line.run = run(L)), D = RAIL.dwell;
  const cyc = 2 * (D + r.T);
  const t = (((time + line.phase) % cyc) + cyc) % cyc;
  if (t < D) return { s: line.s0, dir: 1, end: 0, leaves: D - t, speed: 0 };
  if (t < D + r.T) { const q = t - D; return { s: line.s0 + r.at(q), dir: 1, end: null, arrives: r.T - q, speed: (r.at(q + 0.1) - r.at(q)) * 10 }; }
  if (t < 2 * D + r.T) return { s: line.s1, dir: -1, end: 1, leaves: 2 * D + r.T - t, speed: 0 };
  const q = t - 2 * D - r.T;
  return { s: line.s1 - r.at(q), dir: -1, end: null, arrives: r.T - q, speed: (r.at(q + 0.1) - r.at(q)) * 10 };
}
```

There's no simulation: the train's position is a function of the game clock. Each run accelerates at 1.3 m/s², cruises at 70 m/s if the line's long enough (and peaks lower if it isn't), and brakes into the far station; the cycle is a stop, a run, a stop, a run back. Every line gets its own phase (a hash), so trains aren't in step. Because it's a function, a train you weren't near is exactly where it should be when you arrive, and `nextAt` can say "due in 1:20".

The train - two power cars with long sloping noses, two carriages, a blue stripe, a window line, a pantograph - is drawn into the FX buffer every frame, each point at the track's own height, so it rides over the gradients.

**It's solid.** At first trains were lines only, like everything else that moves, so you could see through them. The FX module now has a second dynamic buffer of black faces next to its line buffer, drawn a touch behind the lines (polygon offset) so the neon edges stay crisp:

```js
this.fpos = new Float32Array(MAXF * 3);
const fg = new THREE.BufferGeometry();
fg.setAttribute('position', new THREE.BufferAttribute(this.fpos, 3).setUsage(THREE.DynamicDrawUsage));
this.faces = new THREE.Mesh(fg, new THREE.MeshBasicMaterial({ color: 0x000000, side: THREE.DoubleSide, polygonOffset: true, polygonOffsetFactor: 1, polygonOffsetUnits: 1 }));
this.faces.frustumCulled = false;
```

`drawTrain` adds a quad for each side of each car, the ends, and the nose - about 108 triangles a train. One extra draw call for every train in view, and a few hundred points rewritten a frame. The same buffer could make the dragon or the figure on foot solid too.

## Getting on: steps, a lift, a platform

![The steps up to a station](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/station-steps.png)

A station is somewhere you walk into. The road-side platform is a floor; steps climb to it from the pavement at its town end; a lift tower stands at its middle. You wait on the platform and board from it.

```js
// Steps from the pavement up to the platform, at its town end (towards the
// city's junction), in line with it, with handrails both sides. Rules: 35 cm
// treads, and risers of 25 cm where there's room, steeper (up to 45 cm) for a
// tall station - side streets cross the highway at multiples of 50 m, so the
// steps get 74 treads (26 m) before the next one. Any rise up to 0.6 m is
// walked like a slope (player.js), and the lift serves anything taller.
// TRAP: colliders are only found in chunks within ~8 m of where you are, so
// a 132 m platform and steps 66-92 m from the station's middle must be
// registered by the chunk each piece stands in - not all by the station's
// chunk - or you walk straight through them.
function stationFloors(world, b, out, line, end, v0) {
  const sc = end ? line.s1 : line.s0, half = 66, top = railY(world, line, sc) + 1;
  const lo = Math.max(v0, sc - half), hi = Math.min(v0 + 100, sc + half);
  if (lo < hi) {
    const pa = railPos(line, lo, -(HIGHWAY_HALF + 5.3)), pb = railPos(line, hi, -(HIGHWAY_HALF + 2.4));
    out.colliders.push({ x0: Math.min(pa[0], pb[0]), z0: Math.min(pa[1], pb[1]), x1: Math.max(pa[0], pb[0]), z1: Math.max(pa[1], pb[1]), top, bottom: top - 2, floor: true, stair: true });   // the steps' top landing
  }
  steps(world, b, out, line, end, sc, half, top, v0);
}

function steps(world, b, out, line, end, sc, half, top, v0) {
  // how high the steps climb: measured where a full flight would land (74
  // treads out), plus a little, so the bottom step meets the pavement
  const [fx, fz] = railPos(line, sc + (end ? 1 : -1) * (half + 74 * 0.35), -(HIGHWAY_HALF + 3.8));
  const H = top - world.height(fx, fz) + 0.5;
  const dir = end ? 1 : -1, rise = Math.min(0.45, Math.max(0.25, H / 74)), tread = 0.35, u0 = -(HIGHWAY_HALF + 5.0), u1 = -(HIGHWAY_HALF + 2.6);
```

Walking up them needed two changes to how floors work:

- **Narrow floors.** `floorAt` normally ignores anything narrower than 3 m (so lamp posts and tree trunks aren't floors). A step is 35 cm deep, so colliders can be marked `floor: true` to count anyway.
- **Steep stairs.** Your body is 90 cm wide and a tread is 35 cm, so the step *after next* is inside your width - and with risers over 30 cm it's more than 0.6 m up, which counted as a wall. On a staircase (`stair: true`, which includes the platform as the top landing) steps up to 1 m above you never block you; your feet still climb one at a time.

```js
// TRAP: a floor you can step up onto is never a wall - and on a
// staircase nor are steps up to 1 m above you: with steep risers the
// step after next is 0.6 m+ up and inside your own width, and it would
// stop you dead. Your feet still climb one step at a time (floorAt).
if (c.floor && c.top <= this.pos.y + (c.stair ? 1.0 : 0.6)) continue;
```

![On the platform, the train in](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/station-platform.png)

Where you are at a station decides what E does:

```js
// Where you are at a station, if you're at one: at the lift's street door
// ('door'), or up on the platform ('platform', with `lift` true when you're
// by the lift's top)
function stationSpot() {
  if (!onFoot || riding || flights.flight || !player.onGround) return null;
  const x = player.pos.x, y = player.pos.y, z = player.pos.z;
  for (const ch of chunks.chunks.values()) for (const p of ch.platforms) {
    const r = p.plat;
    if (r && x > r.x0 && x < r.x1 && z > r.z0 && z < r.z1 && Math.abs(y - p.top) < 0.5) return { p, where: 'platform', lift: Math.hypot(p.lift[0] - x, p.lift[1] - z) < 3 };
    if (Math.hypot(p.x - x, p.z - z) < 3.2 && y < p.top - 3) return { p, where: 'door' };
  }
  return null;
}
const platformNearby = () => { const s = stationSpot(); return s && s.p; };
// the lift: up from the street door to the platform, or back down
function lift(p, up) {
  if (up) { player.pos.set(p.lift[0], p.top, p.lift[1]); hud.message(`${p.name} - trains to ${p.dest}`, 2); }
  else { player.pos.set(p.x, world.height(p.x, p.z), p.z); hud.message('Ground floor', 1.2); }
  player.vel.set(0, 0, 0); player.vy = 0; player.onGround = true;
}
// E at a station: lift up, board, or lift down
function stationKey(spot) {
  const p = spot.p, st = trainAt(p.line, time);
  if (spot.where === 'door') return lift(p, true);
  if (st.end === p.end) return boardTrain(p);
  if (spot.lift) return lift(p, false);
  hud.message(`The train to ${p.dest} is due in ${mmss(nextAt(p.line, p.end, time))}`, 2.5);
}
```

Tested at six stations: up 9 to 27 m of steps in 4-7 s, along the platform, and back down unhurt; and in the game the whole route - street door, lift up, wait, board, ride, step off at the far end.

## Riding

```js
// on the train: you go where it goes
function ride(dt) {
  const L = riding.line, st = trainAt(L, time);
  const [x, z] = trackPos(L, st.s, 0);
  player.pos.set(x, railY(world, L, st.s) + 1.5, z);
  player.vel.set(0, 0, 0); player.vy = 0; player.onGround = true;
  riding.st = st;
}
```

On the train, `ride()` puts you where the train is each frame (so the world streams around you, zombies can't reach you, and the dragon doesn't count it as being in the air), and the camera rides alongside, a little behind and above. The prompt shows the next stop, the time to it and the speed; at a stop it offers **E** to get off, which puts you at the bottom of that station's lift.

## How it was tested

In a throwaway `tools/logic.html` ([Testing](Testing)): 75 lines within 8 km of the start (0.4 to 6 km long); on four lines, the minimum clearance over road and ground (8.0 m), the steepest gradient (4.0%), level stations, nothing tall in the strip, pillars clear of every side street, two stations each, the door on the pavement, chunk build time (3.7 ms) and a solid train (108 triangles); the train never leaving its line, topping out at 157 mph, and never moving more than one frame's worth between frames. In the game (`tools/run.html`): boarding at the door when the train's in, riding at speed, and the pictures above.

## Related

- [Chunks and streaming](Chunks-And-Streaming) - the roads the viaduct follows
- [World generation](World-Generation) - settlements on highway junctions
- [Zombies and effects](Zombies-And-Effects) - the FX buffer the trains are drawn into
