# On foot

Press **E** with the car nearly stopped and you climb out with whatever weapons you own (a pistol to begin with; more from the [gun shops](Weapons-And-Gun-Shops)). This page covers the player (`src/player.js`), the shoulder camera, the three aim settings, how zombies switch from the car to you, and game over.

![On foot with the pistol, facing a horde](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/on-foot.png)

## The decisions behind it

| Decision | Why |
|---|---|
| **Aiming is a setting:** Mouse, Assisted or Auto (default Assisted) | People genuinely differ: some want pure mouse aim, some want help, some want the car's auto-aim. Chosen on the start screen or with O, saved in `localStorage` (`zrt-aim`) |
| **Dying on foot is game over**, with a score and a joke offering resurrection at your car | Being on foot should feel dangerous; the car is your armour. Resurrection keeps the world but starts a new run (score reset) |
| **Any vehicle will be stealable** | Planned for the vehicles step. "Your vehicle" is simply whichever one you last got out of, so the on-foot code doesn't need changing for it |
| **The figure goes into the FX buffer** | No extra draw calls (see [Performance rules](Performance-Rules)) |

## Getting out and back in

```js
// E gets out (only when nearly stopped) on the driver's side - the right,
// it's a UK car - or the other side, behind, or in front if that's blocked.
// In a helicopter in the air, E is a parachute jump: you go, it falls.
// On foot, E gets into whatever you're next to: your own vehicle, one you
// left earlier, or any parked one (that's stealing it).
...
function toggleVehicle() {
  ...
  if (car.speed > 4) { hud.message('Slow down to get out', 1.2); return; }
  const side = s.radius + 0.5, end = Math.max(-s.size[1], s.size[3]) + 1.2;
  let spots = [[rx * side, rz * side], [-rx * side, -rz * side], [-fx * end, -fz * end], [fx * end, fz * end]];
  for (const [dx, dz] of spots) {
    if (player.place(car.pos.x + dx, car.pos.z + dz, car.heading, car.pos.y)) {
      onFoot = true;
      ...
```

The exit spots scale with the vehicle (`radius` and the length from its `size`), so you climb out beside a lorry, not inside it. E on foot gets into whatever is nearest within reach - your own vehicle, one you left earlier, or any parked one - and the vehicle has to be at your level, so you can't climb into a helicopter flying overhead. The prompt says which: **E get in** or **E take the tank**. All of that, and the parachute jump, is on [Vehicles and helicopters](Vehicles-And-Helicopters).

`player.place()` refuses a spot inside a collider or in the river, so you can get out next to a wall and still land somewhere sensible. While you're out:

- the car keeps running its physics with the handbrake on (`parked` input), so it settles on slopes;
- `car.engineOn = false`, so a parked car burns no petrol;
- "Your car" (or "Your tank", "Your motorbike"...) is added to NEARBY and drawn on the minimap as an orange square. Its position is kept live in case it rolls;
- the dashboard shows **HEALTH** (you), **VEHICLE** (its armour, so you know whether it's worth walking back to) and the weapon in your hands with its ammo (**PISTOL 48**, **SHOTGUN 16**...). **CASH** shows all the time.

You can get out of a wreck, or a car that's out of petrol: the "WRECKED" and "OUT OF PETROL" messages now say "press R, or E to get out".

## The player

```js
const G = 22;
const RADIUS = 0.45;
const WALK = 4.2, SPRINT = 7.6;      // m/s (a brisk walk, a flat-out run)
```

### Moving relative to the aim

```js
let tx = (fx * mf + rx * mr) * top, tz = (fz * mf + rz * mr) * top;
// quick to start and stop, but not instant (a little weight to it)
let k = 1 - Math.exp(-(this.onGround ? 12 : 1.5) * dt);
...
this.vel.x += (tx - this.vel.x) * k;
this.vel.z += (tz - this.vel.z) * k;
```

W/S move along the aim direction and A/D strafe across it, like a shooter. The body always faces the aim, so the pistol points where the bullets go. Velocity eases towards the target speed: quickly on the ground, slowly in the air, so you can't change direction mid-jump. You can't sprint backwards, and water cuts your speed to 40%.

### Walls: stop, don't bounce

The same box colliders as the car, through the same `collidersNear`, with the same closest-point test (see [Car, cameras and HUD](Car-And-Cameras)). The difference is the response:

```js
const vn = this.vel.x * nx + this.vel.z * nz;
if (vn < 0) { this.vel.x -= nx * vn; this.vel.z -= nz * vn; }
```

The car reflects 1.35× its speed into the wall (a bounce). A person just loses the part of their velocity going into the wall and keeps the part along it, so you slide along buildings instead of pinging off them.

### Jumping, and not flying off slopes

```js
if (input.jump && this.onGround && !dead && !this.inWater) { this.vy = 6.5; this.onGround = false; }
// an open canopy takes your weight (gravity fades out as it opens)
this.vy -= G * dt * (this.chuteState === 'open' ? 1 - this.chute : 1);
...
this.pos.y += this.vy * dt;
if (this.pos.y <= ground) {
  const hit = -this.vy;
  if (!this.onGround && hit > HARD_LANDING && !dead) this.health = Math.max(0, this.health - (hit - HARD_LANDING) * 9);
  if (this.chuteState) this.chuteState = this.chute > 0 ? 'down' : null;
  this.pos.y = ground; this.vy = 0; this.onGround = true;
}
else if (this.onGround && this.pos.y - ground < 0.6 && this.vy <= 0) { this.pos.y = ground; this.vy = 0; this.onRoof = ground > terrain + 2; }
else this.onGround = false;
```

`ground` is the floor under you: the terrain, or a roof (`ChunkManager.floorAt` - anything wider than 3 m), so you can stand on a skyscraper. Landing faster than `HARD_LANDING` (12 m/s, a fall of about 3 m) hurts, so jumping off a bridge does too. The parachute parts are explained on [Vehicles and helicopters](Vehicles-And-Helicopters#the-parachute).

The middle line is the important one. The car is *meant* to fly off crests. A person walking downhill would fly off every slope without it: when you're on the ground and the ground drops away by less than 0.6m, you're stuck to it. A 6.5m/s jump with gravity 22 peaks at about 1m, enough to clear a low wall (colliders are skipped once you're above their `top`).

### The figure

| | |
| --- | --- |
| ![From behind](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/figure-back.png) | ![From the front](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/figure-front.png) |
| What you see most: pack, bedroll, belt pouches, the goggle strap | The face, goggles pushed up, zip, chest pockets, buckle, knee pads, gloves on the gun |
| ![Running](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/figure-run.png) | ![From the side](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/figure-side.png) |
| Sprinting: the body leans in, the thigh pocket and boots read | Standing, aiming |

It has been rebuilt three times:

1. **Boxes and lines, like a zombie.** That was fine at a distance, but the player is always up close, and it was a box on two sticks.
2. **Square tubes for the limbs,** with a colour per part. That came to about 150 lines and read as a person, but a wireframe one: everything showed through everything.
3. **Now (Ed, 16 Dec: "significantly increase geometry without hammering compute"):** a low-poly body with solid faces, in [`src/figure.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/figure.js).

**How it stays cheap: build once, move every frame.** Every body part is built once, when the game loads, as a template: its points, triangles and outline edges in its own frame. Each frame the parts are only placed. Each limb goes on its bone (thigh from hip to knee, forearm from elbow to wrist), and the rigid parts go on the body. They're written into the FX buffer, the same as before, so there's still no draw call of its own.

```js
// The figure you play, in detail - without costing anything.
//
// Every body part is built ONCE, when the game loads, as a template: points,
// triangles and outline edges in the part's own frame. Each frame the parts
// are only MOVED - each placed on its bone (thigh from hip to knee, forearm
// from elbow to wrist...) or on the body - and written into the FX buffer:
// about 900 triangles and 700 lines, a few thousand vertex sums, no draw
// calls of its own. (The old figure was 150 lines.)
//
// Rules for how it reads (you see it from 3 m behind your shoulder, mostly
// from behind):
//  - solid black faces, like the vehicles, so it's a body, not a bundle of
//    sticks, and things behind it are hidden
//  - outlines only where a real seam or edge would be: hems, cuffs, the belt,
//    pockets, the zip, straps, laces - not every polygon edge, or it's noise
//  - colour by part (jacket, face, trousers, boots, backpack...), as before
//  - the silhouette that says "person": shoulders wider than hips, a waist,
```

**Measured:**

| | The old figure | The new figure |
| --- | --- | --- |
| Lines | about 150 | 686 |
| Solid triangles | none | 1,140 |
| Time to pose it and write it out | | 0.066 ms a frame (on the test machine, which renders in software) |
| Draw calls | none of its own | none of its own |

The FX buffer limits went up to match (48,000 line and 30,000 face vertices). Only the part in use is uploaded each frame, so the extra room costs nothing.

**Limbs are templates along y from 0 to 1, with real radii.** The bone's vector is used as the frame's Y axis, so the same thigh fits a straight leg or a bent one. The frame's front faces forward (for legs) or up (for arms, which point forwards). `side` mirrors the left leg, so its cargo pocket is on the outside too:

```js
// a frame along a bone from a to b: Y runs the bone's length, Z faces the way
// `ref` says (forward for legs, up for arms - whichever isn't along the bone),
// X = the side (times `side`, so a left leg's pocket is on its outside too)
export function boneFrame(a, b, side = 1) {
  const Y = sub(b, a), u = norm(Y);
  let ref = [0, 0, 1];
  if (Math.abs(dot(u, ref)) > 0.8) ref = [0, 1, 0];
  const Z = norm(sub(ref, u.map((c) => c * dot(ref, u))));
  const X = cross(u, Z).map((c) => c * side);
  return { O: a, X, Y, Z };
}
```

```js
// Write one part, placed in frame F (body-local), through `tf` (body-local ->
// world: the heading, and the lying-down pose when you're dead), into the FX buffer
const _w = [];
function put(f, part, F, tf) {
  const { O, X, Y, Z } = F, p = part.p;
  for (let i = 0; i < p.length; i++) {
    const [x, y, z] = p[i];
    _w[i] = tf(O[0] + X[0] * x + Y[0] * y + Z[0] * z, O[1] + X[1] * x + Y[1] * y + Z[1] * z, O[2] + X[2] * x + Y[2] * y + Z[2] * z);
  }
  const t = part.t;
  for (let i = 0; i < t.length; i += 3) f.tri(_w[t[i]], _w[t[i + 1]], _w[t[i + 2]]);
  const l = part.l;
  for (let i = 0; i < l.length; i += 3) { const a = _w[l[i]], b = _w[l[i + 1]]; f.seg(a[0], a[1], a[2], b[0], b[1], b[2], l[i + 2]); }
```

**The joints still come from `player.js`:** the walk cycle (legs swinging by `phase`), the aim (the gun at chest height, tilted with the pitch, kicked back by recoil) and the dead pose (`tf` lays everything on its back). The new parts are the lean when you run (0.16 rad sprinting, 0.06 walking) and the head tipping with your aim:

```js
    // the body leans into a run; the head tips with your aim
    const lean = moving ? (this.speed > WALK + 0.5 ? 0.16 : 0.06) : 0;
    drawFigure(fx, { hip: [0, hip, 0], left: legs[1], right: legs[0], armL: arms[0], armR: arms[1] }, tf, lean, this.pitch * 0.5);
```

**What's in it:**

- **Head:** a rounded, slightly long head on a neck, with eyes, a nose, a mouth and ears, and goggles pushed up on an orange strap.
- **Torso:** a 12-sided loft from the hips to the shoulders, wider at the chest, with a waist. It has a turned-up collar, a zip, chest pockets with flaps, and side and back seams.
- **Belt:** grey, with a yellow buckle and three pouches.
- **Legs:** cargo trousers with a thigh pocket, knee pads and turned-up cuffs.
- **Boots:** a sole, toe box, toe cap and three laces.
- **Arms:** sleeves with shoulder pads and double cuffs, and gloves with fingers and a thumb.
- **Backpack:** a flap, a front pocket and side pockets, a green bedroll across the top, and straps over the shoulders with a chest strap.

**Outlines only where a real seam or edge would be:** hems, cuffs, the belt, pockets, the zip, straps and laces, not every polygon edge. The faces are solid black, so with every edge outlined it would be noise.

The weapon is still drawn from its model in `weapons.js` (see [Weapons and gun shops](Weapons-And-Gun-Shops)), held in the hands and tilted with the aim. It's drawn 30% over real size, or it would be a few thin lines from over the shoulder.

## The shoulder camera

```js
// shoulder offset: you stand left of the crosshair, so you never hide what you're aiming at
// under a parachute the camera hangs further back and higher, so you see the canopy
const ch = player.chuteState === 'open' ? player.chute : 0;
_head.set(player.pos.x + rx * 1.05, player.pos.y + 2.05 + ch * 2.5, player.pos.z + rz * 1.05);
const back = dead ? 7 : 3.1 + ch * 6;
```

The camera sits 1.05m to your right, a little above your head, 3.1m behind (9.1m and higher under an open parachute), and looks at a point 40m along the aim. If it's more than 15m from where it should be - you just bailed out of a helicopter - it cuts there instead of swooping. The first version had the camera straight behind you, and your own back covered the crosshair.

It's pulled in if a wall is in the way. Otherwise backing against a building puts the camera inside it, and the screen fills with black faces:

```js
for (let t = 0.5; t <= back; t += 0.5) {
  const x = _head.x - _aim.x * t, ...;
  if (chunks.collidersNear(x, z, 0.3, _camCols).some((c) => y < c.top && ...)) { reach = t - 0.5; break; }
}
```

### Mouse look

```js
// TRAP: heading grows to the LEFT (forward = (sin h, cos h) and local +x is
// the left side), so moving the mouse right must DECREASE it.
const MOUSE_SENS = 0.0024;
addEventListener('mousemove', (e) => {
if (golf.on) { if (document.pointerLockElement === renderer.domElement) golf.aimBy(-e.movementX * 0.0015); return; }
if (!onFoot || document.pointerLockElement !== renderer.domElement || player.health <= 0) return;
const sens = MOUSE_SENS * (scoped ? camera.fov / 70 : 1);      // through a scope, the mouse is finer
player.heading -= e.movementX * sens;
```

The mouse is captured with pointer lock on the first click (which doesn't fire). Esc releases it; the next click captures it again. The arrow keys also turn and look, for anyone without a mouse.

## Shooting: three aim settings, one ray

Every shot starts from the same ray: from the camera through the centre of the screen, which is exactly where the crosshair is.

```js
camera.getWorldPosition(_o);
camera.getWorldDirection(_d);
const inv = player.inv, w = WEAPONS[inv.current];
if (w.kind === 'throw') target = null;
else if (aimMode === 'auto') target = zombies.findTarget(player, Math.min(w.range, 70), 0.7);
else if (aimMode === 'assist') target = zombies.nearestToRay(_o, _d, w.range);
else target = null;
if (target && !canSee(_o, target)) target = null;     // no locking on through walls
...
// which way the shot goes: the crosshair, unless the aim setting steers it
// to a target (auto always; assisted only if the exact ray misses)
const exact = aimMode === 'auto' ? null : zombies.rayHit(_o, _d, chunks.rayBlock(_o, _d, w.range));
_c.copy(_d);
if (!exact && target) _c.set(target.x - _o.x, target.y + 1.2 - _o.y, target.z - _o.z).normalize();
```

What the shot then does depends on the weapon (one ray, eight pellets, a piercing beam, or a thrown grenade): see [Weapons and gun shops](Weapons-And-Gun-Shops).

| Setting | What happens |
|---|---|
| Mouse | Only an exact hit counts (`rayHit`) |
| Assisted | An exact hit first; if it misses, the zombie nearest the crosshair within about 5° (`nearestToRay`) is hit instead. Its target brackets show while you aim |
| Auto | The same target choice as the car's turret (`findTarget`), in a cone ahead of where you're facing |

The tracer is drawn from the gun's muzzle (not the camera) to the hit point, so it looks right from the shoulder.

### rayHit: a ray against a column

```js
// The ray is tested against each zombie as a vertical column: find where
// the ray passes closest to the zombie's centre line (in plan), then check
// that point is within `r` sideways and between its feet and the top of its
// head. Above 1.5m counts as a head shot.
rayHit(o, d, range, r = 0.38) {
  const hh = d.x * d.x + d.z * d.z;
  ...
    const t = ((z.x - o.x) * d.x + (z.z - o.z) * d.z) / hh;
    if (t < 0 || t > bestT) continue;
    const qx = o.x + d.x * t, qy = o.y + d.y * t, qz = o.z + d.z * t;
    if (Math.hypot(qx - z.x, qz - z.z) > r) continue;
    const h = qy - z.y;
    if (h < 0 || h > 1.9) continue;
    bestT = t; best = { z, t, head: h > 1.5, ... };
```

`t` is where the ray, seen from above, passes closest to the zombie. Checking `t < bestT` both rules out zombies behind you (`t < 0`) and keeps only the nearest hit, so a shot never goes through one zombie into another.

### The weapons

Each weapon's numbers (damage, head damage, rate, range, spread, price, ammo) are in `WEAPONS` in `weapons.js`; see [Weapons and gun shops](Weapons-And-Gun-Shops). You start with a pistol and 48 rounds of 9mm. Shots make noise (`zombies.noise = 4`), so zombies hear you from 160m instead of 70m for four seconds.

## Zombies come for you

`zombies.update()` takes the player as a fifth argument when you're on foot:

```js
// `player` is the person on foot, or null when driving. Zombies chase and
// bite whoever is exposed: the car when you're in it, you when you're not.
update(dt, car, viewDist, time, player = null) {
  const who = player || car;
```

On foot they get much closer (they stop at 0.9m, not 1.6m), and each one biting costs you **14 health a second**, against 6 armour a second on the car. Two zombies kill you in under four seconds. A red glow (`#hurt`) creeps in from the edges as your health falls, and pulses while something is biting.

A car rolling at more than 5m/s still knocks zombies down even when you're not in it.

## Pickups on foot

```js
for (const p of fx.collect(player, (q) => q.type !== 'fuel')) {
  if (p.type === 'ammo') {
    // a crate holds half a pack of whatever you're holding
    const t = WEAPONS[player.inv.current].ammo, n = Math.ceil(AMMO[t].pack / 2);
    player.inv.ammo[t] += n; ...
  }
  if (p.type === 'repair') { player.health = Math.min(100, player.health + 40); ... }
}
```

An ammo crate gives half a pack of ammo for the weapon you're holding, and repair kits heal you. Jerry cans stay where they are, too heavy to carry, so they're still there when you drive back.

## Game over and resurrection

![The game-over screen](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/game-over.png)

When your health hits zero, you fall over, and 1.6 seconds later the score appears:

```js
const score = () => zombies.kills * 10 + Math.floor(run.dist / 100);
```

10 points a kill and 1 per 100m travelled, in the car or on foot, with the best score kept in `localStorage` (`zrt-best`). Distance ignores jumps of more than 50m in a frame, so respawning doesn't count as travelling.

The line under the score is picked at random from `RESURRECT_LINES`. **Resurrect** puts you back in the driver's seat with full health, patches the car to at least 50% armour and 25% petrol, clears zombies within 40m of the car, and starts a new run. You keep your cash and weapons, and the "resurrection kit" includes a pistol and at least 24 rounds, in case you sold yours. **Restart** reloads the game.

## Testing it

| URL option | |
|---|---|
| `?foot=1` | Start on foot |
| `?aim=mouse\|assist\|auto` | The aim setting |
| `?demo=N&foot=1` | Keep firing |

`window.zrt` now includes `player`, `showGameOver` and `resurrect`, so a wrapper page can trigger the game-over screen for a screenshot. The ray maths and walking collisions were checked with a logic page (see [Testing](Testing)):

```
PASS straight ahead at head height hits the head
PASS chest height hits the body, not the head
PASS 0.5m to the side misses
PASS behind you misses
PASS out of range misses
PASS the nearer of two in line is hit
PASS dead zombies are not hit
PASS aiming over its head misses
PASS assist: 0.6m off at 10m (3.4 deg) is caught
PASS assist: 2m off at 10m (11 deg) is not
PASS cannot stand inside a wall
PASS can stand in front of it
PASS walking forward stops at the wall (z=2.55)
PASS and slides along it sideways (x=-2.75)
PASS jumping clears a 0.5m wall (z=9.55)
```

## Known gaps

- **Buildings are solid**, so there's nothing to go inside.

## Related

- [Zombies and effects](Zombies-And-Effects)
- [Car, cameras and HUD](Car-And-Cameras)
- [Code traps](Code-Traps)
