# Car, cameras and HUD

`src/car.js` is an arcade car: it drifts, jumps off crests and bounces off buildings. It is not a physics engine. It is a handful of rules applied in a fixed order every frame, which keeps it cheap and predictable. `main.js` owns the cameras and shooting, and `hud.js` the dashboard, minimap and NEARBY panel.

![The cockpit camera](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/cockpit.png)

## Constants

```js
const G = 28;           // gravity (a bit heavier than real for punchy jumps)
const WHEELBASE = 2.7;
const RADIUS = 1.9;     // collision radius
```

The car is a circle for collisions. That sounds crude, but against axis-aligned boxes a circle slides smoothly along walls and round corners, where a box would snag.

## Driving: split velocity into forward and sideways

The heart of the handling is working in the car's own frame:

```js
const fx = Math.sin(this.heading), fz = Math.cos(this.heading);
const rx = -fz, rz = fx;   // right vector
let vF = this.vel.x * fx + this.vel.z * fz;
let vR = this.vel.x * rx + this.vel.z * rz;
```

Then each force acts on the part it should:

```js
// Steering: less lock at speed
const maxSteer = 0.55 / (1 + Math.abs(vF) * 0.045);
...
if (throttle > 0) {
  vF += throttle * 16 * (1 - clamp(vF / 48, 0, 1)) * dt;
}
...
// rolling resistance + drag
vF -= vF * (0.12 + Math.abs(vF) * 0.004) * dt;
// lateral grip (handbrake lets the back slide)
const grip = input.handbrake ? 1.4 : 7;
vR *= Math.exp(-grip * dt);
// turn
this.heading += (vF * Math.tan(this.steer) / WHEELBASE) * dt * (input.handbrake ? 1.35 : 1);
```

- **Acceleration tapers** towards 48m/s (about 107mph), so there's a natural top speed without a hard cap.
- **Sideways speed decays exponentially.** With grip 7 it's gone almost at once and the car goes where it points. With the handbrake, grip drops to 1.4, the sideways speed survives, and the car drifts.
- **Turning uses the bicycle model:** turn rate = speed × tan(steer) / wheelbase. A stationary car can't turn, and steering lock shrinks at speed so you don't spin out at 100mph.

Then the two parts are recombined into world velocity with the *new* heading. That's what makes the car carve round a bend instead of skating.

## Collisions: push out, then bounce

```js
const cols = this.chunks.collidersNear(this.pos.x, this.pos.z, RADIUS + 1, this._cols || (this._cols = []));
for (const c of cols) {
  if (this.pos.y > c.top) continue;      // flew over it
  if (c.bottom !== undefined && this.pos.y + 1.5 < c.bottom) continue;  // underneath it (bridge railings)
  const qx = clamp(this.pos.x, c.x0, c.x1), qz = clamp(this.pos.z, c.z0, c.z1);
  const dx = this.pos.x - qx, dz = this.pos.z - qz;
  const dist = Math.hypot(dx, dz);
  if (dist >= RADIUS) continue;
  ...
  const vn = this.vel.x * nx + this.vel.z * nz;
  if (vn < 0) {
    this.vel.x -= nx * vn * 1.35;
    this.vel.z -= nz * vn * 1.35;
    this.vel.x *= 0.7; this.vel.z *= 0.7;
    this.impact = Math.max(this.impact, -vn);
    if (-vn > 12) this.health = Math.max(0, this.health - (-vn - 12) * 0.8);
  }
}
```

1. **Closest point on the box.** Clamping the car's position into the box gives the nearest point on it, and the distance to that point is the overlap test. This one trick handles walls and corners alike.
2. **Push out** along the normal by the overlap.
3. **Bounce** only if moving *into* the wall (`vn < 0`): reflect 1.35× the normal speed (a bit of bounce), then lose 30% overall.
4. **Damage** only above 12m/s of head-on speed, so scraping a wall is free but hitting one at 60mph hurts.
5. **`top` and `bottom`.** Jump high enough and you clear a wall; drive under a bridge and its railings don't stop you.

If the car's centre ends up *inside* a box (a big landing, a fast frame), it leaves through the nearest side rather than being pushed somewhere arbitrary.

## Jumping off crests

There is no "jump" code. The car follows the ground only if the ground keeps up with it:

```js
// Vertical: follow the ground, but leave it if the ground falls away
const ground = this.world.height(this.pos.x, this.pos.z);
this.vy -= G * dt;
this.pos.y += this.vy * dt;
if (this.pos.y <= ground) {
  ...
  this.pos.y = ground;
  this.vy = clamp((ground - this.lastGround) / Math.max(dt, 1e-3), -25, 25);
  this.onGround = true;
} else {
  this.onGround = this.pos.y - ground < 0.05;
}
```

On the ground, the vertical speed is set to the ground's own rate of climb. Drive fast up a slope and `vy` becomes large and positive; at the crest the ground drops away, gravity can't pull the car down as fast as the ground falls, and it flies. Steering and throttle only work `onGround`, so you're a passenger in the air.

## Body tilt

The body pitches and rolls to match the ground under the wheels, sampled 1.5m front and back and 1m each side:

```js
const tp = -Math.atan2(hf - hb, 3), tr = Math.atan2(hl - hr, 2);
this.pitch += (tp - this.pitch) * Math.min(1, dt * 12);
this.roll += (tr - this.roll) * Math.min(1, dt * 12);
```

In the air the nose slowly dips. The tilt is visual only and doesn't change the physics.

## The five cameras

```js
const CAMS = [[9, 3.6], [15, 6], [5.5, 2.2], [42, 28], null];   // chase, far, close, drone, cockpit
```

The four outside cameras are just `[distance behind, height above]`. They glide towards the target position with `1 - exp(-dt * 5)` smoothing, are kept 1.2m above the ground so they never go under a hill, and look at a point 4m ahead of the car.

The **cockpit** (`null`) is different: the eye is a point inside the car's body, transformed by the body's matrix, so it pitches and rolls over every bump with the car. The camera's `up` vector is the car's up, so the horizon tilts when you take a corner on a slope. Switching to it hides the car's exterior and shows the interior, with working dials:

```js
// dials sweep clockwise (as the driver sees them) from -2.3 to +2.3 rad
const mph = this.speed * 2.237;
this.speedNeedle.rotation.z = -2.3 + Math.min(1, mph / 120) * 4.6;
const rev = mph < 1 ? 0.12 : 0.25 + 0.7 * ((mph / 22) % 1);            // fake gear changes every 22mph
```

The rev counter fakes a gearbox: it climbs and drops back every 22mph.

## Shooting and auto-aim

```js
// Best target in front of the car for auto-aim
findTarget(car, range = 110, cone = 0.6) {
  ...
    const cos = (dx * fx + dz * fz) / d;
    if (cos < Math.cos(cone)) continue;
    const score = d * (2 - cos);
```

Zombies within 110m and a 0.6 radian cone ahead are candidates. The score prefers close *and* straight ahead. The turret then checks it has a clear line from 1.9m up to the target's chest (`canSee`, using `chunks.rayBlock`), so it never locks on to a zombie behind a building; with no target, the burst stops at the first wall (see [Weapons and gun shops](Weapons-And-Gun-Shops#shots-stop-at-buildings)). The turret swings towards the target, and each shot (every 0.1s) sets `zombies.noise`, which makes zombies sense you from further away for a few seconds.

## HUD

`hud.js` is plain DOM on top of the canvas, not WebGL, so it costs nothing to draw. It has the dashboard (speed, petrol, armour, ammo, kills), the place name from `world.describe()`, a canvas minimap, and the **NEARBY** panel. NEARBY lists petrol stations, settlements and sites with distance and a direction arrow. Tab cycles through them, and the selected one gets a beacon in the world and an arrow on the cockpit sat-nav.

## Related

- [Chunks and streaming](Chunks-And-Streaming) - `collidersNear`
- [Rivers and bridges](Rivers-And-Bridges) - water drag and bridge railings
