# Fast jets and the far view

Helicopters are for pottering about a city. For going high and fast, every airport keeps two fighter jets on the apron behind its helipads. You fly one yourself, and **L** lands it for you: a real approach to the nearest airport, not a teleport. Because the world only exists for 500 m around you, flying high needed a second piece, **the far view**: a coarse version of the land out to 14 km.

| | |
| --- | --- |
| ![Low over Dunbridge](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/jet-low.png) | ![High over the home country](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/jet-land.png) |
| 140 m up over the capital: the real world, chunk by chunk | 3 km up: the far view, with highways and town lights |
| ![Out over the sea](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/jet-high.png) | ![The cockpit](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/jet-cockpit.png) |
| 3.5 km up, heading out to sea: islands and the coastline | V: the cockpit, rolling with the jet |

## Files

| File | What it does |
| --- | --- |
| `src/vehicles.js` | `SPECS.jet` (one seat, armour 1.5, the `jetgun` cannon, `jet: true`), `jetModel` |
| `src/car.js` | `JET` (the numbers) and `jetFly` (the flight model); the afterburner flame |
| `src/sites.js` | Two jets parked at every airport |
| `src/flights.js` | `planLanding` (autoland) and `landingDir` |
| `src/far.js` | The far view: `FarView`, `FAR` |
| `src/player.js` | `drop(..., openBelow)`: the ejection seat's free fall |
| `src/main.js` | Autoland (`toggleAutoland`, `stepAutoland`), `jetCamera`, refuelling at airports, the sonic boom, the fog drawn back with height |

## Flying it

```js
// Fast jets: thrust and drag give about 420 m/s flat out (Mach 1.2) and
// 130 m/s at a whisper of throttle; `lift` to leave the ground, `stall` below
// which it drops its nose; `touch` the most it may sink at touchdown
const JET = { thrust: 16, drag: 16 / (420 * 420), lift: 70, stall: 60, roll: 1.6, level: 0.9, pitch: 0.75, ceiling: 9000, touch: 6, brake: 9 };
```

```js
  // Fast jets. Rules: W/S set the throttle and it stays where you leave it;
  // A/D roll it, it turns while it's banked, and it levels itself when you
  // let go; Space pulls the nose up, Shift pushes it down - pull in a bank and
  // the turn tightens. Climbing costs speed and diving gains it. It needs
  // 70 m/s to leave the ground (pull up to go); slower than 60 in the air and
  // it stalls: the nose drops until it has speed again. It only lands gently:
  // sinking under 6 m/s, nearly level, under 110 m/s - anything else (or a
  // building at speed) is a crash. On the ground S with the throttle shut brakes.
  jetFly(dt, input) {
    if (this.autopilot) return;                       // main.js is flying it (autoland)
    const s = this.spec, J = JET;
    const powered = this.health > 0 && this.fuel > 0 && this.engineOn !== false;
    this.throttle = powered ? clamp(this.throttle + input.throttle * 0.5 * dt, 0, 1) : 0;
    let v = this.v;
    if (this.onGround) {
      const brake = input.throttle < 0 && this.throttle === 0 ? J.brake : 0.5;
      v += (this.throttle * J.thrust - J.drag * v * v - brake * Math.sign(v)) * dt;
      // the nose wheel steers, less and less as it speeds up
      if (v > 0.3) this.heading += input.steer * 0.5 * clamp(v / 6, 0, 1) * Math.min(1, 25 / v) * dt;
      this.bank += -this.bank * Math.min(1, dt * 4);
      this.gamma = 0;
      if (v > J.lift && input.lift > 0) { this.onGround = false; this.gamma = 0.06; this.pos.y += 0.3; }
    } else {
      v += (this.throttle * J.thrust - J.drag * v * v - 9.81 * Math.sin(this.gamma)) * dt;
      // roll (A banks left = the left side down = negative roll), level off when let go
      if (input.steer) this.bank = clamp(this.bank - input.steer * J.roll * dt, -1.4, 1.4);
      else this.bank -= Math.sign(this.bank) * Math.min(Math.abs(this.bank), J.level * dt);
      // the turn: a right bank (positive) turns right, and heading grows to the LEFT
      const stalled = v < J.stall;
      const pull = stalled ? 0 : (input.lift || 0) * J.pitch;
      this.heading -= ((9.81 / Math.max(v, 40)) * Math.tan(this.bank) + pull * Math.sin(this.bank)) * dt;
      this.gamma += pull * Math.cos(this.bank) * dt;
      if (stalled) this.gamma -= (J.stall - v) * 0.03 * dt + 0.3 * dt;
      this.gamma = clamp(this.gamma, -1.4, 1.4);
    }
    v = Math.max(0, v);
    if (powered) this.fuel = Math.max(0, this.fuel - (0.04 + this.throttle * 0.25) * s.burn * dt);
    const ch = Math.cos(this.gamma), fx = Math.sin(this.heading) * ch, fz = Math.cos(this.heading) * ch, fy = Math.sin(this.gamma);
    this.vel.set(fx * v, 0, fz * v);
    this.vy = fy * v;
    this.pos.x += fx * v * dt; this.pos.z += fz * v * dt; this.pos.y += fy * v * dt;
    if (this.pos.y > J.ceiling) { this.pos.y = J.ceiling; this.gamma = Math.min(this.gamma, 0); }
    this.collide(25, 4);
    if (this.impact > 25) { this.crashed = true; this.health = 0; v = 0; }
    else if (this.impact > 4) v = Math.hypot(this.vel.x, this.vel.z);
    const g = this.floor();
    if (this.pos.y <= g) {
      const sink = -this.vy;
      const gentle = sink < J.touch && Math.abs(this.bank) < 0.3 && v < 110;
      if (!this.onGround && !gentle) { this.crashed = true; this.health = 0; v = 0; }
      this.pos.y = g; this.gamma = 0; this.vy = 0; this.onGround = true;
    } else if (this.onGround) {
      if (this.pos.y - g > 1.5) this.onGround = false;     // off the end of something: flying (or falling)
      else this.pos.y = g;
    }
    this.v = v;
    this.wade(dt);
    // the model: pitch is nose-DOWN positive; slow, it flies a little nose-up
    const aoa = this.onGround ? 0 : clamp(4 / Math.max(v, 30), 0, 0.12);
    this.pitch = -(this.gamma + aoa);
    this.roll = this.bank;
  }
```

Things to notice:

- **It keeps its own state.** `v` is the airspeed along the nose and `gamma` the climb angle of the flight path. `bank` is the roll. `vel` and `vy` are only written out for the rest of the game (the HUD, the zombies, collisions) to read.
- **The turn is a coordinated one.** The heading changes at g·tan(bank)/v, so the same bank turns tightly when slow and gently when fast: 79° at 400 m/s is about 20° a second. Pulling in a bank adds `pull × sin(bank)` to the turn.
- **Pitch is nose-DOWN positive** on the car's body, as for every other vehicle, so `this.pitch = -(gamma + aoa)`. The body's Euler order is the root's heading, then pitch about the turned X axis, then roll about the nose. That's exactly an aircraft's heading-pitch-roll, so no extra rotation maths was needed.
- **The first thrust was 25 m/s²:** the jet climbed almost straight up to 6 km in 25 s. At 16 it's still past Mach 1 flat out.
- **Taking off** needs 70 m/s and Space. A light jet needs about 170 m, so a straight road will do.

The model is a six-sided fuselage tapering to a pointed nose, with a canopy, swept wings with a red missile under each, tailplanes, twin fins leaning out, intakes, the nozzle and the gear. The afterburner flame (orange and yellow lines out of the nozzle) grows with the throttle and flickers.

**Parked:** two at every airport, at u = L − 110 and L − 50, v = 152, noses to the taxiway.

> **TRAP: where they're parked.** The first spot was nose-out in the hangar doors. That half-buried them in the hangar's solid box, so only the nose showed. Anything within 18 m of the taxiway's line is also swept by the airliners' wingtips. Their parked collider is only the fuselage (`size` ±1.4 m), so you can duck under a wing to reach the cockpit.

```js
  // Rule: every airport keeps two fast jets (an air force detachment) on the
  // open apron behind the helipads, noses to the taxiway - clear of the pads
  // and of the airliners' wingtips (18 m either side of the taxiway's line).
  // Last in the layout, so no roll before them moved anything.
  for (const hu of [L - 110, L - 50]) T.vehicle('jet', hu, 152, 1, null, true);
```

**Ejecting:** E in the air. You're thrown up and clear at no more than 20 m/s (not the jet's 300), falling free until 800 m above the ground, then the parachute opens. With the old static line, a jump at 9 km would have meant half an hour under the canopy.

```js
  // openBelow: an ejection seat falls free until this high above the ground
  // (out of a jet at 9 km a canopy would take half an hour to come down)
  drop(x, y, z, heading, vx, vz, openBelow = 0) {
```

**At an airport**, stopped, it refuels, rearms and is patched up (like a petrol station). Going past 343 m/s puts up SONIC BOOM and shakes the camera.

## The camera

```js
// Behind the jet along its flight path, rolled a little with it, so a dive
// looks like a dive and a turn like a turn. TRAP: the OFFSET is smoothed, not
// the position - at 400 m/s a lagging camera would fall hundreds of metres behind
const _jOff = new THREE.Vector3(), _jWant = new THREE.Vector3(), _jF = new THREE.Vector3(), _jU = new THREE.Vector3();
```

The camera sits 30 m behind along the nose and 7 m up along the jet's own "up". So it dives with you, and leans half-way into a bank (the up vector is world up and the jet's up mixed half and half). C changes the distance: far ×1.7, close ×0.7, drone ×3.2. V is the cockpit: up over the canopy, looking along the nose, rolling with the jet, with the jet itself hidden.

## Autoland

L in the air hands the jet to `planLanding(world, from, B)`: the same samples, speed passes and attitude as an [airliner flight](Flights). `main.js` sets the jet's pose from the plan each frame (`car.autopilot` stops `jetFly`). Its pitch and roll are eased from where they were over the first second.

```js
// Autoland (the jet: L). From where the jet is now - position, heading,
// height, speed - one Bezier onto the final approach of the airport's runway,
// down the glide slope, the landing roll, and off onto the taxiway, where it
// stops and hands back to you. The same samples and passes as a flight.
// Rules: the runway is used the way that suits where you're coming from; the
// curve is stretched until it's long enough to come down at 20% (a fighter
// can); from your height it eases onto the glide path (down at 20% at most,
// up at 5%), never closer to the ground than the flight's rule; it flies at
// 200 m/s or more until it has to slow, at 5 m/s/s out of sight of the
// airport (airbrakes) and 2.5 near it.
const LAND = { descent: 0.2, speed: 200 };
```

**Coming down from high up:** at 20% the jet needs (height − the final approach fix's height) / 0.2 metres of path. If the direct curve is shorter, its control arms are stretched by 35% at a time until it's long enough. From 9 km up that's about 58 km and 6 minutes, and from 3 km about 21 km and 2½ minutes.

```js
  let k = Math.max(1500, Math.hypot(F[0] - P0[0], F[1] - P0[1]) * 0.35), curve = bez(k);
  for (let it = 0; it < 12 && curve.L < need; it++) { k *= 1.35; curve = bez(k); }
```

> **TRAP: even spacing.** The smoothing counts samples, not metres. Where the curve (40 m apart) met the final approach (20 m apart), a 22 m stub made a 31% dip. The curve and the final approach are now one line, resampled evenly:

```js
  // the curve and the final approach as ONE line, evenly spaced (the smoothing
  // counts samples: a short stub where they joined made a dip)
  const air = resample([...curve.out, TD], FLIGHT.air);
  let left = 0;
  const kinds = air.map((p, i) => { if (i) left += Math.hypot(p[0] - air[i - 1][0], p[1] - air[i - 1][1]); return left; });
  const total = left;
  for (let i = 0; i < air.length; i++) add([air[i]], total - kinds[i] <= FLIGHT.faf + 1 ? 'final' : 'air', null);
```

**Checked** from four starting points: 60 m up 9 km off, 9 km up, 3 km up at 400 m/s, and 300 m up right beside the airport. Each descends at 20% or less, stays at least 30 m above the ground until the last 500 m, touches down at 67 m/s and stops at the end. In the game, it hands back stopped on the taxiway and refuels.

![Autoland on the final approach](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/auto-final.png)
![Stopped on the taxiway, handed back](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/auto-end.png)

## The far view

```js
// The far view: what you see from high up. The real world only exists for
// 500 m round you, so without this a jet at 3 km would look down on fog. This
// draws a coarse version of the land out to 16 km: hills, the sea, the
// coastline, highways and the lights of towns.
//
// Rules:
//  - it only shows when you're high enough to see past the near world:
//    main.js widens the fog with height, and below ~150 m it hides all of it
//  - 2 km tiles, a sample every 200 m (baseHeight: no rivers or roads cut in),
//    built nearest-first within a time budget, each in a fixed slot of ONE
//    line buffer and ONE face buffer - two draw calls however many tiles
//  - it gives way to the real world: a hole round wherever the chunks are
//    loaded (the last streaming centre), and it sits 3 m low
//  - colours like the ground shader's: grass, desert, rock and snow lines
//    over dark faces; the sea dark blue; the coastline bright; highways on
//    the 800 m grid in amber; towns as clusters of lights (cities biggest)
import * as THREE from 'three';
```

```js
export const FAR = { tile: 2000, step: 200, radius: 16000, slots: 230, hole: 450, sink: 3, fog: 14000 };   // fog: as far as you see - short of the tiles, so their edge never shows
```

**One buffer, many tiles.** Each tile has a fixed slot: 1,800 line vertices and 600 face vertices. Building a tile writes its slot, fills the unused end with zeros, and uploads just that range (`addUpdateRange`). Freeing a tile zeros its slot. 230 slots cover a 16 km disc of 2 km tiles. A tile costs 0.17 ms to build (121 samples of `coast`, `baseHeight` and `biome`), so the whole disc is about 35 ms, spread over frames at 2 ms a frame.

**Giving way to the real world:** the shader drops every fragment within 450 m of the last streaming centre, and the land sits 3 m low:

```js
        if (distance(vXZ, holeC) < holeR) discard;      // the real world is here
```

> **TRAP: the hole follows the streaming centre, not the camera.** On an airliner at cruise nothing streams, so the loaded chunks stay at the airport you left, and the hole stays with them. A hole following the camera would open onto nothing.

**Precision:** vertices are stored relative to an origin that resets more than 60 km away (the world goes on for ever, and float32 doesn't).

**Reading it from above:**

- **Lines every 400 m, faces every 200 m.** At 200 m it looked like graph paper.
- **Higher ground is brighter.**
- **Highways** are amber on the 800 m grid.
- **The coastline** is traced where the coast value crosses zero round each cell.
- **Towns are clusters of lights:** 60 for a city, 22 for a town, 6 for a village.

**How far you see:** `main.js` draws the fog back with height:

```js
  // The higher you are, the further you see: the fog draws back with height
  // (from the usual 475 m at 150 m up to 14 km by 2.1 km up) and the far view
  // fills in the land beyond the loaded world
  const near = viewDist() * 0.95;
  const camH = camera.position.y - world.height(camera.position.x, camera.position.z);
  const want = camH < 150 ? near : Math.min(FAR.fog, near + (camH - 150) * 7);
  range = range ? range + (want - range) * Math.min(1, dt * 1.5) : near;
  scene.fog.far = range;
  scene.fog.near = range < near * 1.05 ? near * 0.3 : range * 0.35;
  if (Math.abs(camera.far - (range + 300)) > 1) { camera.far = range + 300; camera.updateProjectionMatrix(); }
  far.update(camera.position.x, camera.position.z, holeX, holeZ, range > near * 1.15);
```

- **The fog's limit is 14 km**, short of the tiles' 16 km, so their edge never shows. The first version showed a hard edge against the sky.
- **The camera's far plane** follows the fog.
- **The sky dome** follows the camera's far plane.
- **The far view costs two draw calls.** A whole frame at 3 km up was 7-9 draw calls, against about 100 at street level.

## Related

[Flights](Flights), [Vehicles and helicopters](Vehicles-And-Helicopters), [Chunks and streaming](Chunks-And-Streaming), [The dragon](The-Dragon) (a jet's cannon reaches 700 m), [Performance rules](Performance-Rules).
