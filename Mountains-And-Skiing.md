# Mountains and skiing

Ed (16 Dec): "please can you add mountain ranges to large land masses and then add ski resorts with hotels, ski lifts and long ski runs that you can do either on skis or a snowboard. hotels should have outdoor terraces with stunning views down into the city below"

| | |
| --- | --- |
| ![A range](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/mountains.png) | ![The bottom station](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/ski-bottom.png) |
| 600 m up: snowfields, rock on the steep faces | Go skiing (start 9): the bottom station |
| ![On the lift](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/ski-lift.png) | ![Skiing down](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/ski-run.png) |
| Up the chairlift | Down a blue run, 28 mph, 0:17 on the clock |
| ![Snowboarding](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/ski-board.png) | ![The terrace at night](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/ski-terrace.png) |
| B: the snowboard | The hotel terrace at night: string lights, the chairs, the valley below |

| File | What |
| --- | --- |
| [`src/world.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/world.js) | `RANGE`, `SNOW`, `rangeEnv`, `ridged`, `roadEnds`; towns, rivers and roads that respect the ranges |
| [`src/skiplan.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/skiplan.js) | Where resorts, lifts, hotels and runs go (pure: world.js levels their pads through it) |
| [`src/ski.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/ski.js) | Building them (chunk geometry) and playing them (`Skiing`) |
| [`src/player.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/player.js) | `drawSkier`: skis, board, on the lift, fallen |

## The ranges

Each continent already had a gentle "spine" of highlands (45-90 m). The range stands on top of it:

```js
export const RANGE = {
  width: 3600,          // envelope = exp(-(off/width)^2), off = distance from the spine's axis
  inland: [3000, 8000], // it rises from this far inland to its full height (3000: where the spine starts - no step)
  massif: 350,          // the whole range stands this high at its axis...
  peaks: 1500,          // ...with ridged peaks on top, up to this (about 1800 m in all)
  spacing: 3800,        // about this far between peaks
  decay: 0.36,          // each finer octave of the ridges this much smaller (slopes measured: half under 28 deg, 1 in 10 over 55, 1 in 100 over 68)
  town: 0.14,           // no town is founded where the envelope is above this
  road: 0.3,            // highways end where it's above this (roadEnds)
  river: [0.04, 0.12],  // rivers fade away between these (they rise in the foothills)
};
export const SNOW = [100, 125];   // the snowline: snow starts at this height (m), complete at this
```

How far into the range a point is - its envelope, 0 to 1 - comes from the distance to the spine's axis and how far inland you are, and it swells and dips along its length:

```js
rangeEnv(x, z, cont, raw) {
  if (cont === undefined) { this.coast(x, z); cont = this._who; raw = this._raw; }
  if (!cont || raw < RANGE.inland[0]) return 0;
  const dx = x - cont.cx, dz = z - cont.cz, sn = Math.sin(cont.ridge), cs = Math.cos(cont.ridge);
  const off = dx * sn - dz * cs, along = dx * cs + dz * sn;
  if (Math.abs(off) > RANGE.width * 2.6) return 0;
  const swell = 0.72 + 0.28 * this.nRidge(along / 11000, cont.I * 7.3 + cont.J * 3.1);
  return Math.exp(-((off / RANGE.width) ** 2)) * smoothstep(RANGE.inland[0], RANGE.inland[1], raw) * swell;
}
```

The peaks are ridged noise: sharp crests where the noise crosses zero, each finer octave weighted by the one before, so the detail sits on the crests:

```js
ridged(x, z) {
  let sum = 0, amp = 1, f = 1 / RANGE.spacing, w = 1, norm = 0;
  for (let o = 0; o < 4; o++) {
    let n = 1 - Math.abs(this.nRidge(x * f + o * 17.1, z * f - o * 9.7));
    n = n * n * w;
    w = clamp(n * 1.8, 0, 1);
    sum += n * amp; norm += amp;
    amp *= RANGE.decay; f *= 2.05;
  }
  return sum / norm;
}
```

The first try (2600 m apart, each octave half the last) made walls: half the range steeper than 27 degrees and the odd 77 degree cliff - a car on a vertical rock face. The numbers in `RANGE` came from measuring slopes across the home range. The first tuning (half under 19 degrees, peaks ~1100 m) went too far the other way - Ed (17 Dec): "the mountains don't seem very steep". Measured again for four settings; now the peaks reach ~1800 m, half the range is steeper than 28 degrees, 1 in 10 steeper than 55, 1 in 100 past 68 (crags, drawn as bare rock), and the resorts still get a mix of blue, red and black runs.

**What the range changes:**

- **No towns up there:** a settlement isn't founded where the envelope is over `RANGE.town`.
- **Rivers rise in the foothills:** their width fades to nothing as the envelope goes from 0.04 to 0.12 (a river's channel is cut to its valley water level - in a range that would be a 1000 m slot).
- **Roads end at a range, like at the coast:** `roadEnds` is asked by the chunk builder's highway loop, the ground shader's road band, petrol stations, traffic and railway planning. The alternatives were worse: highways climbing 1000 m peaks, gorges cut through every 800 m (a grid of notches), or tunnels (a second road surface under the mountain - skiers and walkers above would fall into it).

```js
roadEnds(x, z, margin = 15, slack = 0) {
  if (this.coast(x, z) < margin) return true;
  return this.rangeEnv(x, z, this._who, this._raw) > RANGE.road - slack;
}
```

- **Snow** is a snowline now (`SNOW`, 100-125 m), the same everywhere, and steep faces show bare rock even above it; no trees up there (the tree line was already 73 m) and no farms on the snow.
- **The view opens out on a mountain:** how far you see used to grow with your height above the ground under you - on a summit that's a couple of metres, so a hotel terrace would have been street level. It's measured from the lowlands (`LOWLAND`) now, and on a mountain it opens out faster.
- **The far view sinks deeper in a range** (`FAR.rangeSink`): it samples every 200 m, misses ridges, and its coarse surface poked up through the real mountain nearby.

## Ski resorts: where they go (skiplan.js)

```js
// Rules:
//  - a resort belongs to a town or city in the foothills of a mountain range
//    (RANGE envelope at the town between SKI.foothill), and only one in any
//    SKI.apart cells round it (a city first, then the luck of the draw): a
//    handful per range, on their own mountains
//  - the summit: the highest point 2.5-5.5 km from the town, up towards the
//    range's axis, that's gentle enough to build on (it's levelled anyway)
//  - the bottom station is where the snow starts on the way up (or just
//    past the town's edge, if the snow is further: the runs bring their own)
//  - one chairlift, straight from the bottom station to the summit. Towers
//    every 100 m or so, raised wherever a ridge would come too close to the
//    cable (SKI.clear)
//  - the hotel stands at the summit facing the town, its terrace hanging
//    out over the slope towards it: the view is down the valley to the
//    town's lights
//  - 3-4 runs from the summit to the bottom station, each following the fall
//    line with a pull towards the bottom and its own swing out to one side;
//    coloured by how steep they are (blue, red, black) and named
//  - the summit and the bottom station each stand on a levelled pad
//    (padAt), easing into the mountain over SKI.ease
//  - everything comes from (seed, town): nothing is stored
```

A resort belongs to a foothill town, and only one in any 4 cells round it - a city first, then the luck of the draw - so each has its own mountain (the first try put 19 near home, several sharing the same peaks):

```js
  // the one resort town round here: cities first, then the luck of the draw
  const pri = (t) => rand2(t.i, t.j, world.seed, 91) + (t.kind === 'city' ? 1 : 0);
  const mine = pri(s);
  for (let a = s.i - SKI.apart; a <= s.i + SKI.apart; a++) for (let b = s.j - SKI.apart; b <= s.j + SKI.apart; b++) {
    const t = world.settlementAt(a, b);
    if (!t || t === s || t.kind === 'village') continue;
    const e = world.rangeEnv(t.x, t.z);
    if (e >= SKI.foothill[0] && e <= SKI.foothill[1] && pri(t) > mine) return null;
  }
```

**The top station goes beside the hotel, never behind it.** First it went behind, out of the way - and the cable ran up over the hotel and straight through the terrace's view. Now it's on the side the bottom station is, pushed out until the cable clears the hotel and terrace:

```js
  const liftSide = lat(base.x, base.z) >= 0 ? 1 : -1;
  const hu0 = 6 - SKI.hotel.D / 2 - 4, hu1 = 6 + SKI.hotel.D / 2 + SKI.hotel.terrace + 4, hv = SKI.hotel.L / 2 + 5;
  let st = null;
  for (const out of [34, 44, 60, 80]) {
    const c = { x: hc.x + px * liftSide * out - view.x * 8, z: hc.z + pz * liftSide * out - view.z * 8 };
    let clear = true;
    for (let t = 0; t <= 1 && clear; t += 0.01) {
      const x = lerp(c.x, base.x, t), z = lerp(c.z, base.z, t), u = fwd(x, z), v = lat(x, z);
      if (u > hu0 && u < hu1 && Math.abs(v) < hv + 3) clear = false;
    }
    st = c;
    if (clear) break;
  }
  resort.liftSide = liftSide;
  resort.lift = liftLine(ground, { x: base.x, z: base.z, y: baseY }, { x: st.x, z: st.z, y: topY });
```

**The lift towers clear the ridges:** towers every ~100 m, and any stretch where the sagging cable would come within 7 m of the ground raises the towers at both ends, until it all clears.

**The runs** follow the fall line with a growing pull towards the bottom station and a swing out to one side of their own; one that wanders off down the wrong valley (more than 2.2 times the direct distance) is dropped:

```js
function runPath(world, ground, S, base, swing, rnd) {
  let x = S.x, z = S.z, dx = base.x - x, dz = base.z - z;
  const L0 = Math.hypot(dx, dz);
  if (L0 < 300) return null;
  const px = -dz / L0, pz = dx / L0;       // the run's own "side"
  let hx = dx / L0, hz = dz / L0;
  const path = [[x, ground(x, z), z]];
  let len = 0;
  for (let k = 0; k < 1500; k++) {
    const toX = base.x - x, toZ = base.z - z, d = Math.hypot(toX, toZ);
    if (d < 30) break;
    // a run that wanders off down the wrong valley is no run
    if (len > L0 * 2.2) return null;
    // the pull to the bottom grows with the way you've come (it gets home)
    const prog = clamp(Math.max(1 - d / L0, len / (L0 * 1.6)), 0, 1);
    const e = 6, gx = ground(x + e, z) - ground(x - e, z), gz = ground(x, z + e) - ground(x, z - e), gl = Math.hypot(gx, gz) || 1;
    // fall line, the pull to the bottom (stronger as you get there), the swing (gone by the end)
    const sw = swing * Math.sin(Math.PI * Math.min(1, prog * 1.25));
    let wx = -gx / gl * 0.9 + toX / d * (0.5 + 1.5 * prog * prog) + px * sw;
    let wz = -gz / gl * 0.9 + toZ / d * (0.5 + 1.5 * prog * prog) + pz * sw;
    const wl = Math.hypot(wx, wz) || 1; wx /= wl; wz /= wl;
    // smooth turns: a piste doesn't zigzag
    hx = hx * 0.75 + wx * 0.25; hz = hz * 0.75 + wz * 0.25;
    const hl = Math.hypot(hx, hz) || 1; hx /= hl; hz /= hl;
    x += hx * SKI.step; z += hz * SKI.step; len += SKI.step;
    path.push([x, ground(x, z), z]);
  }
  path.push([base.x, ground(base.x, base.z), base.z]);
  return path.length > 10 ? path : null;
}
```

They're coloured by their 85th percentile slope: under 0.32 blue, under 0.5 red, steeper black. The snow is groomed all the way down each one (the terrain builder asks `pisteNear` for every vertex in a chunk with a resort in it), even below the snowline.

**The summit and the bottom station stand on levelled pads**, eased into the mountain over 40 m. `world.graded` asks `skiPadAt` - safe, because the planning only ever reads `baseHeight` (the same rule as golf courses and the sites). The summit pad ends at the hotel's front wall, so the terrace hangs out over the slope on posts.

## Which way (17 Dec)

Ed: "it's not clear which way to go". Every run's edges are lines in its colour on the snow with a pole every 24 m; a signpost by the top station has a board pointing at each run's start gate; each gate has an arrow on the snow. While you ski, `guide()` finds the run you're on - it sticks, so a run crossing another doesn't flip you onto it - and the point 45 m further down it:

```js
  guide() {
    const S = this.st;
    if (!S) return null;
    const near = (run) => {
      const P = run.path; let best = null;
      for (let k = 1; k < P.length; k++) {
        const ax = P[k - 1][0], az = P[k - 1][2], ex = P[k][0] - ax, ez = P[k][2] - az, L2 = ex * ex + ez * ez || 1;
        const t = clamp(((S.x - ax) * ex + (S.z - az) * ez) / L2, 0, 1), d = Math.hypot(S.x - ax - ex * t, S.z - az - ez * t);
        if (!best || d < best.d) best = { d, k };
      }
      return best;
    };
    let run = S.run, n = run && near(run);
    if (!n || n.d > SKI.half + 25) {
      run = null; n = null;
      for (const u of S.r.runs) { const m = near(u); if (!n || m.d < n.d) { n = m; run = u; } }
      S.run = run;
    }
    const P = run.path, on = n.d < SKI.half + 4;
    const k = on ? Math.min(P.length - 1, n.k + Math.round(SKIING.ahead / SKI.step)) : n.k;
    return { run, on, d: n.d, x: P[k][0], z: P[k][2], left: (P.length - 1 - n.k) * SKI.step };
  }
```

That drives the HUD's big arrow (`hud.guideWp`: it shows over any sat nav waypoint and never "arrives") - the run's name and the distance left, or "Back to ..." off piste - and chevrons on the snow. **The chevrons first sat 5-14 m ahead and were never seen:** the camera looks over your shoulder down the slope, so that patch of snow is right behind your body on screen (and at +0.25 m the 5 m terrain grid buried them). They're 16-34 m ahead and 0.9 m up now; the big arrow is what you'll use.

![The big arrow down the run](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/ski-run.png)

## Skiing (ski.js)

```js
//  - E at a bottom station rides the lift: a chair takes you up the cable
//    (hold Space to hurry it along). At the top you step off on your skis,
//    or your board - B swaps between them, any time.
//  - Skiing: gravity pulls you down the fall line; your edges (A/D carve)
//    turn the way you're pointing, and sliding sideways scrubs off speed. W
//    tucks (less drag: faster) - and on the flat, it's skating and poling
//    you along (SKIING.push) - S digs in (a snowplough, or a hockey stop
//    on a board), Space jumps. The ground falling away faster than you do
//    throws you into the air; land pointing the way you're going or you fall.
//    A snowboard turns a little slower and slides a little more.
//  - Snow is anywhere above the snowline, and all the way down every piste
//    (groomed, even below the snowline). Off the snow you grind to a stop.
//  - You fall if you hit anything solid, land badly or land from too high.
//    Ski into a zombie and it goes down (your kill).
//  - Which way: every run's edges are lines in its colour on the snow, with
//    a pole every 24 m; a signpost at the top station points to each run's
//    start gate; and while you ski, chevrons on the snow ahead of you point
//    down the run you're on (or back to it, off piste) - the prompt names it
//  - A run is timed from the summit to the bottom station: your time and top
//    speed when you get there. E takes your skis off anywhere; E on the
//    summit's pad (or the terrace) puts them back on.
//  - The hotel stands on the summit facing the town; its terrace (a floor:
//    you can walk out on it) hangs out over the slope with tables, parasols,
//    loungers, a telescope and strings of lights.
```

The physics, a frame of it: gravity down the slope, then your edges - speed along your skis stays, sliding sideways dies away - then friction and drag:

```js
      // gravity down the slope
      const e = 1.5, gx = (h(S.x + e, S.z) - h(S.x - e, S.z)) / (2 * e), gz = (h(S.x, S.z + e) - h(S.x, S.z - e)) / (2 * e);
      const k = 1 + gx * gx + gz * gz;
      S.vx -= G * gx / k * dt; S.vz -= G * gz / k * dt;
      // your edges: speed along the skis stays, sliding sideways dies away
      const fx = Math.sin(S.heading), fz = Math.cos(S.heading);
      let vf = S.vx * fx + S.vz * fz, vs = S.vx * fz - S.vz * fx;
      if (tuck && vf < K.pushTo) vf += K.push * dt;          // skating, poling along
      vs *= Math.exp(-K.grip[m] * (brake ? 1.8 : 1) * dt);
      // friction (snow, or not), drag, digging in
      const onSnow = this.snowy(S.x, S.z, S.y);
      const dec = (onSnow ? K.snow : K.grass) * G + (tuck ? K.tuck : K.drag) * vf * vf + (brake ? K.brake : 0) + (vf < 0 ? 2 : 0);
      vf = Math.sign(vf) * Math.max(0, Math.abs(vf) - dec * dt);
      S.vx = fx * vf + fz * vs; S.vz = fz * vf - fx * vs;
```

Taking off and landing: on the ground you follow it; where it drops away faster than gravity can pull you down, you fly; you land on the way you're pointing (or go over):

```js
    // up and down: follow the ground, or fly where it falls away faster than you can
    const g = Math.max(h(S.x, S.z), this.chunks.floorAt(S.x, S.z, S.y));
    if (S.air) {
      S.vy -= G * dt; S.y += S.vy * dt;
      if (S.y <= g) {
        const fx = Math.sin(S.heading), fz = Math.cos(S.heading), sp2 = Math.hypot(S.vx, S.vz);
        const along = sp2 > 1 ? (S.vx * fx + S.vz * fz) / sp2 : 1;
        S.y = g; S.air = false;
        if (S.vy < -K.hard || (sp2 > 6 && along < 0.4)) this.fall(S, hud, S.vy < -K.hard ? 'Too high - you crash down' : 'You land sideways and go over');
        else { S.vx = fx * sp2 * Math.max(0, along); S.vz = fz * sp2 * Math.max(0, along); }   // you ski on the way you're pointing
        S.vy = 0;
      }
    } else {
      const follow = (g - S.y) / Math.max(dt, 1e-3);
      if (follow < S.vy - G * dt * 1.5 && sp > 7) { S.air = true; S.y += S.vy * dt; }   // the ground drops away: airborne
      else { S.vy = clamp(follow, -30, 30); S.y = g; }
    }
```

A snowboarder stands across the board facing its left: the figure's own frame is turned a quarter (`B = (x, y, z) => T(z, y, -x)`) and the board is drawn along the way you're going.

## Traps

- **The top station never goes behind the hotel** (the cable crossed the terrace's view).
- **The hotel is squared to the grid:** colliders are axis-aligned boxes; a hotel at an angle would have walls you walk through. It still faces within 45 degrees of the town.
- **`skiplan.js` can't import `world.js`** (world.js imports it to level the pads): it keeps its own copy of `HIGHWAY`, marked TRAP.
- See [Code traps](Code-Traps).

## Not done yet

- Highways don't cross a range (no passes or tunnels yet); from the valley floor you only see a range up close (the fog).
- No other skiers, no lift passes or rentals (it's free), one straight chairlift per resort, the hotel has no inside, run records last the visit only.

Related: [World generation](World-Generation) · [The dragon](The-Dragon) · [On foot](On-Foot) · [Getting around](Getting-Around)
