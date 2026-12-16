# Railways

High-speed lines between cities, on viaducts above the highways, with trains you can board.

![A train on the viaduct over the highway](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/train-viaduct.png)

| | |
|---|---|
| ![At the station platform](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/train-station.png) | ![Riding the train](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/train-ride.png) |
| A level platform, the train in, ready to board | Riding at 117 mph, a camera alongside |

`src/rail.js` holds all of it: which lines exist, the height of the track, the viaduct and stations (chunk geometry), and the trains (FX buffer lines, to a timetable).

## The rules

```js
// High-speed railways between cities, on a viaduct above the highways.
//
// Rules:
//  - A line joins each city to the next city along the same highway, up to
//    8 junctions (6.4 km) away. It passes over the towns and villages between.
//  - The track rides on a viaduct above the highway, because the highway has
//    already solved the terrain: graded through hills, bridged over rivers,
//    and kept clear of buildings. The deck is 8 m above the road, its height
//    averaged over 120 m so the line flows over humps instead of following
//    every one - so stations at different heights are no problem: the line
//    just climbs or falls gently between them.
//  - Pillars stand in the central reservation, only at block midpoints
//    (multiples of 50 m plus 25), never where a side street crosses.
//  - A station at each end, over the highway 200 m out from the city's
//    junction (so not in the junction), with a lift tower down to the
//    pavement. Named after the city and the side it's on: "Dunbridge North".
//  - One train per line shuttles back and forth to a timetable: up to 70 m/s
//    (about 157 mph), smooth acceleration and braking, 20 s at each end. Its
//    position is worked out from the clock, so it's always where it should
//    be, even when nobody was watching.
//  - You board on foot from the lift door when the train is in; your vehicle
//    stays where you left it.
//
// The track is chunk geometry (like the roads); trains are lines in the FX
// buffer (no draw calls of their own). South is +z and east +x.
```

The big decision was where the track goes. Railways are hard in a world like this: they need gentle gradients across hills and rivers, and they mustn't plough through towns. The highways had already solved all three - graded through hills, bridged over rivers, and kept clear of buildings - so the track rides above them. That turned "how do we cope with stations at different heights?" into a question about a smooth profile along a line we already have.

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
  for (let i = 0; i < n; i++) { const [x, z] = railPos(line, from + i * 5); road[i] = world.height(x, z); }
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

## Track, pillars and stations

`buildRail` runs from the chunk that owns the highway's centre line - the same chunk that draws the road - and draws the deck (solid faces, so it hides what's behind), rails, sleepers, the overhead wire and masts:

```js
// pillars at block midpoints, in the central reservation
for (let s = Math.ceil((lo - 25) / 50) * 50 + 25; s < hi; s += 50) {
  if (s < lo) continue;
  const [x, z] = railPos(line, s), g = world.height(x, z) - 0.5, top = railY(world, line, s) - 1;
  if (top - g < 1.5) continue;
  b.box(x - 0.7, g, z - 0.7, x + 0.7, top, z + 0.7, C.pillar);
  out.colliders.push({ x0: x - 0.7, z0: z - 0.7, x1: x + 0.7, z1: z + 0.7, top });
}
```

Pillars only at block midpoints (multiples of 50 m plus 25): side streets cross the highway at multiples of 50, so a pillar never blocks one (tested: 122 pillars on a 6 km line, none within 6 m of a street). Each is a collider, so you can hit one if you drive down the middle of the road.

A station is drawn whole by the chunk holding its middle: platforms either side at the train's floor, a yellow line at the edge, a canopy on columns, a sign at each end, and a lift tower down to the pavement with a walkway across. The tower's door is on the pavement (tested: 7.6 m from the centre line - the road is 6 m either side), and its position goes into `out.platforms` for boarding.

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

## Boarding and riding

```js
// ---- trains: the lines near you, whether you're riding one
let railLines = [], railT = 0, riding = null;
const mmss = (s) => `${Math.floor(s / 60)}:${String(Math.floor(s % 60)).padStart(2, '0')}`;
// the station door you're standing at (on foot, on the pavement)
function platformNearby() {
  if (!onFoot || riding || !player.onGround) return null;
  for (const ch of chunks.chunks.values()) for (const p of ch.platforms) if (Math.hypot(p.x - player.pos.x, p.z - player.pos.z) < 3.2) return p;
  return null;
}
function boardTrain(p) {
  const st = trainAt(p.line, time);
  if (st.end !== p.end) { hud.message(`The train to ${p.dest} is due in ${mmss(nextAt(p.line, p.end, time))}`, 2.5); return; }
  riding = { line: p.line };
  player.active = false;
  unlockMouse();
  mouseFire = false;
  hud.message(`All aboard for ${p.dest}`, 2.5);
}
```

On the train, `ride()` puts you where the train is each frame (so the world streams around you, zombies can't reach you, and the dragon doesn't count it as being in the air), and the camera rides alongside, a little behind and above. The prompt shows the next stop, the time to it and the speed; at a stop it offers **E** to get off, which puts you at the bottom of that station's lift.

## How it was tested

In a throwaway `tools/logic.html` ([Testing](Testing)): 75 lines within 8 km of the start (0.4 to 6 km long); minimum clearance, steepest gradient and level stations on the longest; pillars clear of every side street; a station at each end; the door on the pavement; chunk build time with the viaduct (4.4 ms); the train never leaving its line, topping out at 157 mph, and never moving more than one frame's worth between frames. In the game (`tools/run.html`): boarding at the door when the train's in, riding at speed, and the pictures above.

## Related

- [Chunks and streaming](Chunks-And-Streaming) - the roads the viaduct follows
- [World generation](World-Generation) - settlements on highway junctions
- [Zombies and effects](Zombies-And-Effects) - the FX buffer the trains are drawn into
