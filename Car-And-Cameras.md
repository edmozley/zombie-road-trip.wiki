# Car, cameras and HUD

`src/car.js` is the vehicle you're in. It started as "the car" and kept the name, but `setSpec()` re-dresses it as any vehicle in `vehicles.js` (a motorbike, a tank, a helicopter...), each with its own handling: see [Vehicles and helicopters](Vehicles-And-Helicopters) for the vehicles themselves, flying and the parachute. This page is about driving: an arcade model that drifts, jumps off crests and bounces off buildings. It is not a physics engine. It is a handful of rules applied in a fixed order every frame, which keeps it cheap and predictable. `main.js` owns the cameras and shooting, and `hud.js` the dashboard, minimap and NEARBY panel.

![The cockpit camera](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/cockpit.png)

## Constants, and the numbers that come from the vehicle

```js
const G = 28;           // gravity (a bit heavier than real for punchy jumps)
```

Everything else - wheelbase, collision radius, acceleration, top speed, grip, armour - comes from the vehicle's spec. Your car's:

```js
car: {
  name: 'Car', cargo: 2, seats: 3, col: 0xff8a00, radius: 1.9, wheelbase: 2.7, accel: 16, top: 48, grip: 7, steer: 0.55, armour: 1,
  burn: 1, gun: 'mg', ammo: 120, turret: [0, 1.6, -0.4], cam: 1, size: [-1.05, -2.3, 1.05, 2.4], height: 1.6, cockpit: true,
  wheels: [[-1.05, 1.45, 0.42, 0.28, 1], [1.05, 1.45, 0.42, 0.28, 1], [-1.05, -1.45, 0.42, 0.28, 0], [1.05, -1.45, 0.42, 0.28, 0]],
},
```

Every vehicle is a circle for collisions (`radius`). That sounds crude, but against axis-aligned boxes a circle slides smoothly along walls and round corners, where a box would snag.

## Driving: split velocity into forward and sideways

The heart of the handling (`drive()`) is working in the vehicle's own frame:

```js
const fx = Math.sin(this.heading), fz = Math.cos(this.heading);
const rx = -fz, rz = fx;   // right vector
let vF = this.vel.x * fx + this.vel.z * fz;
let vR = this.vel.x * rx + this.vel.z * rz;
```

Then each force acts on the part it should:

```js
// Steering: less lock at speed
const maxSteer = s.tracks ? 1 : s.steer / (1 + Math.abs(vF) * 0.045);
const target = (dead ? 0 : input.steer) * maxSteer;
...
if (throttle > 0) {
  vF += throttle * s.accel * (1 - clamp(vF / s.top, 0, 1)) * dt;
} else if (throttle < 0) {
...
// rolling resistance + drag
vF -= vF * (0.12 + Math.abs(vF) * 0.004) * dt;
// lateral grip (handbrake lets the back slide)
const grip = input.handbrake && !s.tracks ? 1.4 : s.grip;
vR *= Math.exp(-grip * dt);
// turn: tracks spin the hull on the spot; wheels need to be rolling
if (s.tracks) { if (hasFuel) this.heading += this.steer * 1.1 * dt * (vF < -0.5 ? -1 : 1); }
else this.heading += (vF * Math.tan(this.steer) / s.wheelbase) * dt * (input.handbrake ? 1.35 : 1);
```

- **Acceleration tapers** towards the vehicle's `top` (48 m/s, about 107 mph, for the car), so there's a natural top speed without a hard cap.
- **Sideways speed decays exponentially.** With grip 7 it's gone almost at once and the car goes where it points. With the handbrake, grip drops to 1.4, the sideways speed survives, and the car drifts.
- **Turning uses the bicycle model:** turn rate = speed × tan(steer) / wheelbase. A stationary car can't turn, and steering lock shrinks at speed so you don't spin out at 100 mph. A long wheelbase (the lorry's 4.4 m) turns wider than a short one (the motorbike's 1.45 m).
- **Tracks are the exception:** a tank turns its hull on the spot, at the same rate whatever its speed (reversing flips it, as it would on a real tank).

Then the two parts are recombined into world velocity with the *new* heading. That's what makes the car carve round a bend instead of skating.

## Collisions: push out, then bounce

Driving and flying share one collision routine; only the damage threshold differs (`collide(12, 0.8)` on the road, `collide(6, 2.5)` in the air - flying into a building is worse than scraping one):

```js
collide(hard, k) {
  const R = this.spec.radius;
  this.impact = 0;
  const cols = this.chunks.collidersNear(this.pos.x, this.pos.z, R + 1, this._cols || (this._cols = []));
  for (const c of cols) {
    // TRAP: sitting exactly on a roof (helicopters land on them) counts as
  // above it - with a plain `> c.top` it gets pushed off the edge
  if (this.pos.y > c.top - 0.05) continue;      // flew over it (or landed on its roof)
    if (c.bottom !== undefined && this.pos.y + 1.5 < c.bottom) continue;  // underneath it (bridge railings)
    const qx = clamp(this.pos.x, c.x0, c.x1), qz = clamp(this.pos.z, c.z0, c.z1);
    const dx = this.pos.x - qx, dz = this.pos.z - qz;
    const dist = Math.hypot(dx, dz);
    ...
const vn = this.vel.x * nx + this.vel.z * nz;
if (vn < 0) {
  this.vel.x -= nx * vn * 1.35;
  this.vel.z -= nz * vn * 1.35;
  this.vel.x *= 0.7; this.vel.z *= 0.7;
  this.impact = Math.max(this.impact, -vn);
  if (-vn > hard) this.damage((-vn - hard) * k);
```

1. **Closest point on the box.** Clamping the vehicle's position into the box gives the nearest point on it, and the distance to that point is the overlap test. This one trick handles walls and corners alike.
2. **Push out** along the normal by the overlap.
3. **Bounce** only if moving *into* the wall (`vn < 0`): reflect 1.35× the normal speed (a bit of bounce), then lose 30% overall.
4. **Damage** only above 12 m/s of head-on speed, so scraping a wall is free but hitting one at 60 mph hurts. It goes through `damage()`, which divides by the vehicle's armour: the same crash barely scratches a tank.
5. **`top` and `bottom`.** Jump (or fly) high enough and you clear a wall; drive under a bridge and its railings don't stop you.

`collidersNear` also returns `chunks.extra`: the colliders of vehicles you've left behind, which aren't part of any chunk (see [Vehicles and helicopters](Vehicles-And-Helicopters#the-fleet-vehicles-you-left-behind)).

If the centre ends up *inside* a box (a big landing, a fast frame), it leaves through the nearest side rather than being pushed somewhere arbitrary.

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

The body pitches and rolls to match the ground under the wheels, sampled front and back (up to 1.5 m, less on a short motorbike) and 1 m each side. A motorbike also leans into the turn:

```js
const tp = -Math.atan2(hf - hb, L * 2);
let tr = Math.atan2(hl - hr, 2);
// a motorbike leans into the turn (left turn = steer > 0 = left side down)
if (s.lean) tr -= clamp(this.steer * clamp(Math.abs(vF) / 12, 0, 1) * 1.6, -0.6, 0.6);
this.pitch += (tp - this.pitch) * Math.min(1, dt * 12);
this.roll += (tr - this.roll) * Math.min(1, dt * 12);
```

In the air the nose slowly dips. The tilt is visual only and doesn't change the physics.

## The five cameras

```js
const CAMS = [[9, 3.6], [15, 6], [5.5, 2.2], [42, 28], null];   // chase, far, close, drone, cockpit
```

The four outside cameras are just `[distance behind, height above]`, scaled by the vehicle's `cam` (1.35 for the lorry, 2.3 for a helicopter, whose rotor is 12 m across):

```js
// bigger vehicles get the camera further back (a helicopter's rotor is 12 m across)
const view = CAMS[camMode] || CAMS[0], dist = view[0] * car.spec.cam, height = view[1] * car.spec.cam;
```

They glide towards the target position with `1 - exp(-dt * 5)` smoothing - unless it's more than 60 m away (you just took a helicopter that was parked across the airfield), when the camera cuts instead of making a long swoop. They're kept 1.2 m above the ground so they never go under a hill, and look at a point 4 m ahead.

The **cockpit** (`null`) is different, and only the car has one (`cockpit: true` in its spec; V in anything else says so). The eye is a point inside the car's body, transformed by the body's matrix, so it pitches and rolls over every bump with the car. The camera's `up` vector is the car's up, so the horizon tilts when you take a corner on a slope. Switching to it hides the car's exterior and shows the interior, with working dials:

```js
// dials sweep clockwise (as the driver sees them) from -2.3 to +2.3 rad
const mph = this.speed * 2.237;
this.speedNeedle.rotation.z = -2.3 + Math.min(1, mph / 120) * 4.6;
const rev = mph < 1 ? 0.12 : 0.25 + 0.7 * ((mph / 22) % 1);            // fake gear changes every 22mph
```

The rev counter fakes a gearbox: it climbs and drops back every 22 mph.

## Shooting and auto-aim

The vehicle's gun comes from `GUNS` in `vehicles.js` (the car's turret, the armoured car's twin heavy machine gun, the tank's cannon, the army helicopter's chain gun); some vehicles have none. Every one auto-aims:

```js
// Best target in front of the car for auto-aim
findTarget(car, range = 110, cone = 0.6) {
  ...
const cos = (dx * fx + dz * fz) / d;
if (cos < Math.cos(cone)) continue;
const score = d * (2 - cos);
```

Zombies within the gun's range and a 0.6 radian cone ahead are candidates. The score prefers close *and* straight ahead. The gun then checks it has a clear line from its own pivot to the target's chest (`canSee`, using `chunks.rayBlock`), so it never locks on to a zombie behind a building; with no target, the burst stops at the first wall (see [Weapons and gun shops](Weapons-And-Gun-Shops#shots-stop-at-buildings)). The pivot is the spec's `turret` point, turned with the vehicle:

```js
// the gun's pivot in the world: it can't lock on to zombies behind buildings
const ch = Math.cos(car.heading), sh = Math.sin(car.heading), [tx, ty, tz] = s.turret;
_o.set(car.pos.x + tx * ch + tz * sh, car.pos.y + ty + 0.3, car.pos.z - tx * sh + tz * ch);
```

The turret swings towards the target, and each shot sets `zombies.noise`, which makes zombies sense you from further away for a few seconds. The tank's cannon fires a shell instead of a bullet: see [Vehicles and helicopters](Vehicles-And-Helicopters#guns-and-armour).

## HUD

`hud.js` is plain DOM on top of the canvas, not WebGL, so it costs nothing to draw. It has the dashboard (speed - with the height above the ground beside it when you're flying - petrol, armour, the gun's ammo or "NO GUN", cash, kills), the place name from `world.describe()`, a canvas minimap (parked vehicles show as small squares in their own colour, helicopters and tanks bigger), and the **NEARBY** panel. NEARBY lists petrol stations, settlements, sites and gun shops with distance and a direction arrow. Tab cycles through them, and the selected one gets a beacon in the world and an arrow on the cockpit sat-nav.

## Related

- [Vehicles and helicopters](Vehicles-And-Helicopters) - every vehicle, flying, the parachute
- [Chunks and streaming](Chunks-And-Streaming) - `collidersNear`
- [Rivers and bridges](Rivers-And-Bridges) - water drag and bridge railings
