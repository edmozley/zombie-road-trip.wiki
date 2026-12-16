# Vehicles and helicopters

Walk up to any parked vehicle and press **E**: it's yours. Motorbikes, hatchbacks and vans in town car parks and at petrol stations, dune buggies in the desert, lorries, armoured cars and tanks at military bases, and helicopters on the airport's and the bases' helipads. Helicopters fly, and jumping out of one in mid-air is a parachute jump.

![The vehicle park at Fort Blackton](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/army-base.png)

This page is about how that's built: one vehicle object re-dressed per vehicle, parked vehicles that cost no draw calls, the placement rules, flight, the parachute, and the guns.

| | |
|---|---|
| ![Every vehicle in a row](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/vehicles.png) | ![The two helicopters parked](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/helicopters-parked.png) |
| Tank, armoured car, lorry, buggy, van, hatchback, motorbike | The airport helicopter and the army one (stub wings, rocket pods) |
| ![Flying the army helicopter](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/helicopter.png) | ![A parachute jump](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/parachute.png) |
| 41 m up, rotor blur ring showing | The camera hangs back under an open canopy |

## Files

| File | What it does |
|---|---|
| `src/vehicles.js` | `SPECS` (handling per vehicle), `GUNS`, the wireframe models, `makeVehicle` / `bakeVehicle` (parked vehicles), `TAKEN`, and the `Fleet` (vehicles you left behind) |
| `src/car.js` | The one vehicle you're in: `setSpec()`, `drive()`, `fly()`, `collide()`, `damage()` |
| `src/chunks.js` | Car parks, petrol station pumps and desert roadsides (the placement rules); `ChunkManager.rebuildAt` and `extra` |
| `src/sites.js` | `T.vehicle`: the military vehicle park and the helipads |
| `src/player.js` | `drop()`, the parachute, falls |
| `src/weapons.js` | `Grenades.fire` (tank shells) and `Grenades.explode` (helicopter crashes) |
| `src/boatyards.js` | Where speedboats are moored - see [Rivers and bridges](Rivers-And-Bridges#boatyards-and-speedboats) |
| `src/main.js` | Taking vehicles (`vehicleNearby`, `takeVehicle`, `toggleVehicle`), vehicle guns (`shoot`), crash explosions, saving the vehicle you're in |

**Fast jets** fly by different rules (throttle, roll, stall, autoland) and have their own page: [Fast jets and the far view](Fast-Jets).

## One vehicle, re-dressed

There is still exactly one `Car` object. Everything in the game already followed "the car" - the chase camera, the HUD, refuelling, zombies clawing at it, pickups - so instead of a new class per vehicle, `setSpec()` swaps what the car *is*:

```js
setSpec(type, colHex = null) {
  for (const o of this.parts.children) o.traverse((m) => { if (m.geometry) m.geometry.dispose(); });
  this.parts.clear();
  this.type = type;
  this.spec = SPECS[type];
  this.col = colHex ?? this.spec.col;
  const s = this.spec, col = rgb(this.col);

  const bb = new GeoBuilder();
  drawVehicle(writer(bb), type, this.col, false);
  this.exterior = makeMesh(bb, this.faceMat, this.lineMat);
  this.parts.add(this.exterior);
```

Wheels, the turret and the rotor are rebuilt as separate moving parts from the spec, the old geometry is disposed, and that's it: the vehicle keeps its position, and `main.js` copies in the fuel, armour and ammo of whatever you took. A spec is just numbers:

```js
// tanks turn on the spot (tracks), crawl, and shrug off almost anything
tank: {
  name: 'Tank', cargo: 0, seats: 0, col: 0x9acd32, radius: 2.4, wheelbase: 4, accel: 7, top: 18, grip: 12, steer: 0, armour: 6, tracks: true,
  burn: 2, gun: 'cannon', ammo: 20, turret: [0, 1.7, -0.2], cam: 1.3, size: [-2.0, -3.9, 2.0, 3.9], height: 2.7,
  wheels: [-2.6, -1.3, 0, 1.3, 2.6].flatMap((z) => [[-1.7, z, 0.38, 0.3, 0], [1.7, z, 0.38, 0.3, 0]]),
},
```

`armour` divides every bit of damage - crashes, claws, blasts - through one method, so a tank shrugs off what would wreck a motorbike (armour 0.5 takes double):

```js
// every bit of damage goes through armour
damage(n) { this.health = Math.max(0, this.health - n / this.spec.armour); }
```

## Parked vehicles cost nothing

A military base parks 24 tanks and 24 lorries and armoured cars. As separate meshes that would be 100 draw calls; [the budget](Performance-Rules) is three per chunk. So a parked vehicle is part of the chunk's merged geometry, exactly like the airliners at the airport. The same model code draws it either way, through a *writer* that moves each point into place:

```js
// Bake a parked vehicle into a chunk being built
export function bakeVehicle(b, out, world, rec) {
  // boats float: they sit at the water's surface, not on the river bed
  // (rec.deck: parked on a deck above the ground - a carrier's flight deck)
  const y = rec.deck ?? (SPECS[rec.type].boat ? (world.waterAt(rec.x, rec.z) ?? world.height(rec.x, rec.z)) : world.height(rec.x, rec.z));
  rec.y = y;
  drawVehicle(writer(b, placer(rec, y)), rec.type, rec.col, true);
  const c = footprint(rec, y);
  c.vehicle = rec.id;
  out.colliders.push(c);
  out.vehicles.push(rec);
}
```

The collider is the rotated footprint's bounding box, tagged with the vehicle's id.

**Taking one** can't edit merged geometry, so it doesn't try: the id goes into `TAKEN`, and the chunk that owned it is built again from scratch. Every placement rule checks `TAKEN` first, so the new build simply doesn't have it:

```js
// swap the vehicle you were in for this one (the old one stays where it is)
function takeVehicle({ rec, from }) {
  fleet.leave(car);
  if (from === 'parked') { TAKEN.add(rec.id); chunks.rebuildAt(rec.x, rec.z); }
  else fleet.take(rec);
  car.setSpec(rec.type, rec.col);
  car.place(rec.x, rec.y ?? world.height(rec.x, rec.z), rec.z, rec.yaw);
  car.fuel = rec.fuel; car.health = rec.health; car.ammo = rec.ammo;
```

```js
// Build one chunk again (after a parked vehicle was taken from it)
rebuildAt(x, z) {
  const cx = Math.floor(x / CHUNK), cz = Math.floor(z / CHUNK), k = this.key(cx, cz);
  const ch = this.chunks.get(k);
  if (!ch) return;
  this.unload(k, ch);
  this.load(cx, cz);
}
```

A rebuild is one chunk, about 2 ms, once - when you press E. The busiest military base chunk builds in 6.2 ms with its vehicles, inside the 8 ms budget.

## Where vehicles are left: the rules

Randomness only picks between what a rule allows ([the house style](Home#the-three-ideas-everything-rests-on)).

**Town car parks** fill with the town's density, and everything parks nose-in:

```js
// A car park: bays along both long sides. Rules for what's left in it:
// the busier the town, the fuller the car park (15% full at the edge of
// town, half full downtown); mostly hatchbacks, some vans and the
// odd motorbike; everything parked nose-in.
// TRAP: bays use their own hash (rand2), never the block's rng - drawing from
// rng shifts every number after it, and adding cars would move buildings
const HATCH_COLS = [0xff3b3b, 0x3d8bff, 0xffe23c, 0xf0f0f4, 0x3cff7a, 0xb04dff, 0x00e5ff];
const VAN_COLS = [0xf0f0f4, 0xffcc00, 0x3d8bff, 0xff4a2a];
const BIKE_COLS = [0xff2a2a, 0x00e5ff, 0xffe23c, 0xff4fd8];
function parkedCivilian(r, x, z) {
  const k = rand2(Math.round(x * 3), Math.round(z * 3), 0, 61);
  if (r < 0.7) return ['hatch', HATCH_COLS[Math.floor(k * HATCH_COLS.length)]];
  if (r < 0.9) return ['van', VAN_COLS[Math.floor(k * VAN_COLS.length)]];
  return ['bike', BIKE_COLS[Math.floor(k * BIKE_COLS.length)]];
}
...
const full = 0.15 + 0.35 * clamp((world.density((ax + bx) / 2, (az + bz) / 2) - ZONE.SUBURB) / (ZONE.DOWNTOWN - ZONE.SUBURB), 0, 1);
for (let x = ax + 4; x + 3 < bx - 3; x += 3) {
  for (const [z, yaw] of [[az + 3.6, Math.PI], [bz - 3.6, 0]]) {
    const cx = x + 1.5, id = `v${Math.round(cx * 10)},${Math.round(z * 10)}`;
    const r = rand2(Math.round(cx * 10), Math.round(z * 10), world.seed, 62);
    if (r >= full || TAKEN.has(id)) continue;
    const [type, col] = parkedCivilian(r / full, cx, z);
    bakeVehicle(b, out, world, makeVehicle(id, type, cx, z, yaw, col));
```

Note the bays use `rand2` on their own position, not the block's `rng`: drawing from `rng` would shift every random number after it, and adding cars would have moved buildings ([trap 16](Code-Traps#16-drawing-from-the-blocks-rng-adds-randomness-everywhere-after-it)).

**Petrol stations:** someone was filling up when it all started.

```js
// Rule: at half the stations someone was filling up when it all started,
// and left their vehicle at the pump. In the desert it's a dune buggy.
const r = rand2(Math.round(cx), Math.round(cz), world.seed, 51);
const id = `v${Math.round(cx * 10)},${Math.round(cz * 10)}p`;
if (r < 0.5 && !TAKEN.has(id)) {
  const desert = world.biome(cx, cz).desert > 0.5;
  const [type, col] = desert ? ['buggy', null] : parkedCivilian(r * 2, cx, cz);
  const px = r < 0.25 ? cx - 4 : cx + 4;
  bakeVehicle(b, out, world, makeVehicle(id, type, px, cz + 2.5, Math.PI / 2, col));
```

**Desert roadsides:** buggies parked along the highway, about one block in ten, with a clear lay-by (no boulders or cacti on top of it).

**Military bases and airports** use the site toolkit, in the site's own `(u, v)` frame ([Industrial sites](Industrial-Sites)):

```js
// a parked vehicle at (u, v), nose pointing along `dir` (+1 = +v)
vehicle(type, u, v, dir, col = null, military = false) {
  const [x, z] = W(u, v), [x2, z2] = W(u, v + dir);
  const yaw = Math.atan2(x2 - x, z2 - z);
  T.add({ a: [x, z], vehicle: makeVehicle(`site${s.i},${s.j}:v${vid++}`, type, x, z, yaw, col, military) });
},
...
// vehicle park: a row of tanks and a row of lorries either side of the
// road, all fuelled and armed (it's the army). Rule: every fourth bay in
// the lorry row holds an armoured car instead.
let bay = 0;
for (let u = 35; u <= L - 35; u += 14) {
  if (Math.abs(u - gateU) < 14) continue;
  T.vehicle('tank', u, 222, -1, null, true);
  T.vehicle(bay++ % 4 === 3 ? 'armoured' : 'truck', u, 248, -1, null, true);
```

What's in the tank follows a rule too: the army keeps its vehicles fuelled and armed; anything civilian has whatever was left (20-80%, from a hash of where it's parked).

Counted over the world near the start: Fort Blackton has 24 tanks, 18 lorries, 6 armoured cars and 2 army helicopters; Witherley International has 2 helicopters on its pads; along the highways of an 8 km square, half of the 241 petrol stations have a vehicle at the pump.

## The Fleet: vehicles you left behind

When you take a new vehicle, the one you were in stays where you left it - you can walk back to it. Those aren't part of any chunk, so the `Fleet` keeps them: one small mesh, rebuilt only when the list changes, plus colliders that `ChunkManager` checks alongside each chunk's own:

```js
// the car you're stepping out of for good
leave(car) {
  this.left.push({
    id: 'left' + (this.n++), type: car.type, col: car.col, x: car.pos.x, z: car.pos.z, y: car.pos.y,
    yaw: car.heading, fuel: car.fuel, health: car.health, ammo: car.ammo,
  });
  if (this.left.length > MAX_LEFT) this.left.shift();
  this.rebuild();
}
```

```js
for (const c of this.extra) {
  if (c.x1 < x - r || c.x0 > x + r || c.z1 < z - r || c.z0 > z + r) continue;
  out.push(c);
}
```

At most 8 are kept; older ones are quietly "towed away". A wreck stays a wreck, drawn grey.

## Flying

Helicopters use `fly()` instead of `drive()`. The rules:

```js
// Helicopters. Rules: lift only once the rotor is up to speed; it hovers
// when you let go (the autopilot holds height); it won't climb above the
// ceiling; no power (no pilot, no fuel, wrecked) and it drops like a stone.
fly(dt, input) {
  const s = this.spec;
  const powered = this.health > 0 && this.fuel > 0 && this.engineOn !== false;
  this.rotorSpeed = clamp(this.rotorSpeed + (powered ? HELI.spinUp : -0.35) * dt, 0, 1);
  const ready = powered && this.rotorSpeed > 0.85;
```

- **Spin-up:** the rotor takes about 1.5 s to reach flying speed; until then Space does nothing.
- **It hovers when you let go.** Lift is a *target* climb rate, and the vertical speed eases towards it - so no input means a target of zero, and it holds its height (3 cm of drift in 2 s, measured).
- **The flare:** the autopilot slows the last few metres of a descent, however hard you hold Shift, so a powered landing never hurts.

```js
let want = (input.lift || 0) * HELI.climb;
if (agl > HELI.ceiling && want > 0) want = 0;
// the autopilot flares before touchdown: the last few metres come down
// slowly however hard you hold descend, so a powered landing never hurts
if (want < 0) want = Math.max(want, -(1.5 + agl * 0.9));
this.vy += (want - this.vy) * Math.min(1, dt * 3);
```

- **No power, no lift.** With nobody at the controls (you jumped), no fuel, or a wreck, the rotor winds down and it falls. Landing faster than 16 m/s with no power is a crash: `crashed` is set, and `main.js` blows it up (`grenades.explode`, radius 10 - zombies underneath included).

```js
// landing: gentle is fine, heavy hurts, and a fall with no power is a crash
const hit = -this.vy;
if (hit > 16 && !powered) { this.crashed = true; this.health = 0; }
else if (hit > 7) { this.damage((hit - 7) * 6); this.impact = Math.max(this.impact, hit * 0.5); }
```

The nose dips as you fly forward and the body banks into turns (visual only), the rotor spins with `rotorSpeed`, and a faint ring appears at the blade tips once it's up to speed - what a spinning rotor looks like.

## The parachute

E in a helicopter more than 0.6 m off the ground is a jump: you leave by the door with the helicopter's speed, and it's left with nobody flying it.

```js
if (s.fly && car.altitude > 0.6) {
  // out of the door in mid-air: the parachute does the rest. The helicopter
  // has nobody flying it, so it comes down (main loop: car.crashed)
  // ... (a jet's ejection seat: see Fast jets)
  if (s.jet) player.drop(car.pos.x, car.pos.y + 4, car.pos.z, car.heading, car.vel.x * k, car.vel.z * k, 800);
  else player.drop(car.pos.x + rx * 1.8, car.pos.y + 0.6, car.pos.z + rz * 1.8, car.heading, car.vel.x, car.vel.z);
  onFoot = true;
  player.active = true;
  car.engineOn = false;
  if (camMode === COCKPIT) camMode = 0;
  wasCockpit = null;
  hud.message(s.jet ? 'EJECT! EJECT!' : car.altitude > 3 ? 'GERONIMO!' : 'Out you hop', 2);
```

The parachute is in `player.js`, and it's rules again:

```js
//  - Roofs are floors: you can stand on anything wider than 3 m (roofs, not
//    lamp posts or tree trunks) - ChunkManager.floorAt.
//  - Parachute (jumping out of a helicopter): a static line opens it 0.7 s
//    after you leave, as paratroopers' do - if there's room (2.5 m+). A
//    square canopy always flies forward: W faster, S slower, A/D slip
//    sideways, the mouse turns. Land on a roof and you bundle it up again:
//    step off the edge and it opens again (base jumping). It's only spent
//    when you land on the ground. Landing hard without one hurts - that's
//    falls in general.
```

```js
// an open canopy takes your weight (gravity fades out as it opens)
this.vy -= G * dt * (this.chuteState === 'open' ? 1 - this.chute : 1);
// the static line: open the canopy a moment after leaving (a helicopter, or
// a roof's edge), if there's room
this.airT = this.onGround ? 0 : this.airT + dt;
if (this.hasChute && this.chuteState !== 'open' && this.airT > CHUTE.line && this.pos.y - ground > 2.5 && (!this.openBelow || this.pos.y - ground < this.openBelow)) this.chuteState = 'open';
if (this.chuteState === 'open') {
  this.chute = Math.min(1, this.chute + dt / CHUTE.open);
  this.vy += (-CHUTE.sink - this.vy) * Math.min(1, dt * 3 * this.chute);
} else if (this.chuteState === 'down') {
  this.chute = Math.max(0, this.chute - dt / 0.8);
  if (!this.chute) this.chuteState = null;
}
```

Gravity fades out as the canopy opens and drag holds you at 4.5 m/s. (The first version kept full gravity and let drag fight it: the two balanced at 11.5 m/s, not 4.5 - the test caught it.) A square canopy always flies forward at about 5.5 m/s; W and S speed it up and slow it down, A and D slip sideways, and the mouse turns. You can shoot on the way down.

Landing faster than 12 m/s hurts - that's any fall, so jumping off a bridge does too - and a fall from 30 m with no canopy is fatal. The canopy is 8 cells of orange and white lines in the FX buffer (no extra draw calls), and after landing it sinks onto you and is gone. While it's open the shoulder camera hangs 6 m further back and 2.5 m higher so you can see it.

## Roofs, and base jumping

![Coming in to land on a skyscraper roof](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/roof-landing.png)

Anything wider than 3 m is a floor - roofs, but not lamp posts, tree trunks or bridge railings. `ChunkManager.floorAt` finds the highest one under a point that you could be standing on:

```js
floorAt(x, z, y, min = 3) {
  let best = -Infinity;
  for (const c of this.collidersNear(x, z, 0.01, this._floor || (this._floor = []))) {
    if (!c.floor && (c.bottom !== undefined || c.x1 - c.x0 < min || c.z1 - c.z0 < min)) continue;
    if (x < c.x0 || x > c.x1 || z < c.z0 || z > c.z1 || c.top > y + 0.6) continue;
    if (c.top > best) best = c.top;
  }
  return best;
}
```

The player's floor and the helicopter's are `max(world.height(), floorAt())`, so a helicopter lands on a 214 m tower exactly as it lands on a field (tested: it settles on the roof in 3.6 s and stays put), you can step out onto the roof - `place()` is given the helicopter's height and refuses any spot that would be off the edge - and a parachute can land there. A square canopy glides forward at 5.5 m/s, so landing on a 29 m roof means holding S (2.5 m/s) and coming in from not too high: a skill, as it should be.

A roof landing bundles the canopy up again (`hasChute` stays true), so walking off the edge is a base jump: the same static line opens it 0.7 s later. It's only spent when you land on the ground. Tested: 214 m down in 48 s, unhurt.

Two traps came with this. Sitting exactly on a roof has to count as *above* it in the helicopter's collision check, or it's pushed off the edge ([Code traps](Code-Traps)). And `floorAt` must skip anything with a `bottom`: bridge railings would otherwise be floors.

## Guns and armour

```js
export const GUNS = {
  mg: { damage: 1, cooldown: 0.1, range: 110, label: 'AMMO', crate: 60 },
  heavy: { damage: 2, cooldown: 0.085, range: 120, label: 'AMMO', crate: 120 },
  chain: { damage: 2, cooldown: 0.06, range: 150, label: 'AMMO', crate: 150 },
  cannon: { cannon: true, cooldown: 1.3, range: 140, blast: 6, speed: 75, label: 'SHELLS', crate: 5 },
};
```

All of them auto-aim like the car's turret always did ([Car, cameras and HUD](Car-And-Cameras#shooting-and-auto-aim)). The tank's cannon fires a shell instead: fast, nearly flat, and it goes off on whatever it hits first - the ground, a wall, or a zombie:

```js
// A tank shell: fast, nearly flat, and it goes off on whatever it hits
// first - the ground, a wall, or a zombie (`near` says if one's in reach)
fire(from, dir, speed, radius) {
  this.list.push({ x: from.x, y: from.y, z: from.z, vx: dir.x * speed, vy: dir.y * speed, vz: dir.z * speed, t: 3, spin: 0, shell: true, r: radius });
}
```

Shells, grenades and crashing helicopters all come back from `Grenades.update` as blasts carrying their own radius, and one loop in `main.js` applies them. One shell into a group of 6 zombies at 34 m killed all 6.

Ammo crates load whatever the vehicle's gun fires (`crate` in `GUNS`: 60 rounds, or 5 shells); a vehicle without a gun leaves the crate for later.

## Saving

The kind of vehicle you're in is saved with your kit, with its fuel, armour and ammo; you start the next visit in it, on the usual starting road - if it belongs there. A saved boat, fighter jet or golf cart gives you the car instead (it made no sense sitting on the highway); cars, bikes, lorries, tanks and helicopters come back. `?vehicle=` still forces any kind, for testing:

```js
// which vehicles make sense parked on the highway where a visit starts
const ROAD_START = (spec, type) => !spec.boat && !spec.jet && type !== 'cart';
```
```js
  // TRAP: you start on the highway, so only bring back what belongs on a road (or can lift off one):
  // a saved boat, fighter jet or golf cart sat on the tarmac making no sense - you get the car instead
  if (!params.get('vehicle') && !ROAD_START(SPECS[type], type)) return;
```

Which parked vehicles you've taken isn't saved: reload and they're all back.

## How it was tested

- `tools/logic.html` (deleted after use, as always - see [Testing](Testing)): 25 checks of the physics - spin-up, climb, hover drift, forward flight, turning, the unpiloted crash, a harmless powered landing, the tank turning on the spot and its armour, top speeds (motorbike 82, car 62, van 48 mph after 6 s), the motorbike's lean, every stage of the parachute, the Fleet's colliders, and that taking a vehicle removes it and its collider.
- A placement sweep counting vehicles at a base, an airport and along highways, with chunk build times.
- In the real game (`tools/run.html`): walking up to a tank and taking it, a shell into a group, the army helicopter's chain gun from 26 m up, saving and reloading in a damaged tank.

## Related

- [Car, cameras and HUD](Car-And-Cameras) - driving, collisions, the cameras
- [On foot](On-Foot) - getting out, walking, aiming
- [Industrial sites](Industrial-Sites) - the site frame the bases and airports use
- [Performance rules](Performance-Rules) - why parked vehicles are baked
- [The dragon](The-Dragon) - what comes for you if you stay up too long
- [Code traps](Code-Traps) - traps 15-19 came from this work
