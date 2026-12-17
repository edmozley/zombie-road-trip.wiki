# The dragon

Stay in the air too long and something comes for you.

![The dragon on a pass at a helicopter, breathing fire](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/dragon.png)

`src/dragon.js` is one creature: when it comes, how it hunts, how it breathes fire, how it dies, and how it's drawn - in lines, into the shared FX buffer, so it costs no draw calls of its own.

## The rules

```js
// The dragon. Rule: the sky belongs to it. Stay in the air too long - a
// minute in a helicopter or under a parachute - and it comes for you.
//
//  - It arrives from behind and above, and it's faster than any helicopter
//    (55 m/s against 46): you can't outrun it, only fight or land.
//  - It makes passes: it flies at you, overshoots, and swings round again,
//    breathing fire whenever it's lined up within ~38 m (a 1.4 s burst, then
//    3 s to draw breath).
//  - Land (or reach the ground) and it loses interest after 8 s and leaves.
//  - Shoot it down for £500: vehicle guns lock on to it first, shots and
//    grenades on foot hit it, a tank shell that gets near goes off.
//  - When it dies it tumbles out of the sky and explodes where it lands.
```

The numbers, all in one place:

```js
export const DRAGON = {
  after: 60,       // seconds in the air before it comes
  speed: 55,       // m/s (a helicopter tops out at 46)
  turn: 1.4,       // how hard it can turn
  health: 100,
  reach: 38,       // fire reaches this far...
  cone: 0.42,      // ...within this angle of its nose (radians)
  burn: 22,        // damage per second of fire to a vehicle (before armour)
  burnFoot: 45,    // ...and to you on foot
  bounty: 500,
  bored: 8,        // seconds on the ground before it gives up
  clearance: 6,    // it never flies lower than this above roofs and ground
  escort: { r: 45, up: 12, turn: 0.55, show: 7 },   // friendly: circles you this far out, this far up, this fast (rad/s); fire for show every ~7 s
};
```

A passenger on a [flight](Flights) doesn't count, and can't be burned: the dragon hunts people who fly themselves.

**"In the air"** is worked out in `main.js` each frame: more than 4 m above whatever is below you (the ground or a roof), in a helicopter or on foot - so a parachute jump counts, and so does a base jump. Time on the ground counts back down three times as fast, so hopping down for a second doesn't reset it.

```js
// the dragon: it counts how long you've been up, chases, burns, leaves
const aloft = started && !flights.flight && (onFoot ? !player.onGround && player.pos.y - player.floor() > 4 : !!car.spec.fly && car.altitude > 4);
const burned = dragon.update(dt, onFoot ? player : car, aloft);
if (burned > 0 && !flights.flight) {
  if (onFoot) player.health = Math.max(0, player.health - DRAGON.burnFoot * burned);
  else car.damage(DRAGON.burn * burned);
  shake = Math.max(shake, 0.12);
}
for (const e of dragon.events) {
  if (e.type === 'arrive') hud.message(dragon.friendly ? 'A dragon - a friendly one. It keeps you company' : 'A DRAGON! Land, or shoot it down', 3.5);
  if (e.type === 'leave') hud.message(dragon.friendly ? 'The dragon flies off home' : 'The dragon has lost interest. For now.', 2.5);
  if (e.type === 'killed') { player.inv.cash += DRAGON.bounty; hud.message(`DRAGON DOWN! +£${DRAGON.bounty}`, 3); }
  if (e.type === 'crash') grenades.explode(e.x, e.y, e.z, 12);
}
dragon.events.length = 0;
```

The dragon never touches health itself: `update()` returns how many seconds of fire landed this frame, and `main.js` turns that into damage - through the vehicle's armour (an army helicopter takes half), or straight to you on foot at twice the rate. Its arrival, leaving, death and crash come back as `events` for `main.js` to turn into messages, cash and an explosion.

## How it hunts

```js
  // a pass: close in, overshoot, swing round (it can't hover)
  if (dist < 16) this.passT = 1.6;
  if (this.passT > 0) { this.passT -= dt; _w.copy(this.dir); }
  else _w.copy(_v);
  if (dist > 160) speed *= 1.4;           // catching up from a long way off
  this.boredT = aloft ? 0 : this.boredT + dt;
  if (this.boredT > DRAGON.bored) { this.state = 'leaving'; this.stateT = 0; this.events.push({ type: 'leave' }); }
  // fire: lined up and close enough, a burst, then a breath
  const cosA = this.dir.dot(_v);
  this.cool -= dt;
  if (dist < DRAGON.reach && cosA > Math.cos(DRAGON.cone) && this.cool <= 0) { this.breath = 1.4; this.cool = 3.2; }
  if (this.breath > 0 && dist < DRAGON.reach && cosA > Math.cos(DRAGON.cone * 1.3)) burned = dt;
}
this.dir.lerp(_w, Math.min(1, DRAGON.turn * dt * 2)).normalize();
this.pos.addScaledVector(this.dir, speed * dt);
// never through the ground or a tower: pull up over them
const floor = this.floorAt(this.pos.x, this.pos.z);
if (this.pos.y < floor) { this.pos.y = floor; if (this.dir.y < 0.25) { this.dir.y = 0.25; this.dir.normalize(); } }
```

- **It can't hover, so it makes passes.** Within 16 m it holds its heading for 1.6 s and overshoots, then turns back. That's what makes it read as a big flying animal rather than a homing missile - and it gives you a moment to shoot at its flank.
- **It turns by blending its direction towards where it wants to go** (`lerp` then `normalize`), at a fixed rate. Big, sweeping turns; no snapping.
- **Fire needs it lined up:** within 38 m and 0.42 rad of its nose. Then a 1.4 s burst and 3.2 s to draw breath, so being burnt comes in bursts you can see coming.
- **It never flies into the city.** Its floor is the tallest roof under it plus 6 m (`floorAt` with a huge height finds the top of any building), and it pulls up over anything in the way.
- **It catches up from a long way off** at 1.4× speed, and arrives 260 m behind you and 60 m up: tested against a helicopter flying flat out in a straight line, it caught it and started burning after 19 s.

## The body: a rope

The spine is 16 joints. The head goes where the flight code says; every other joint is pulled along behind the one in front at a fixed distance, like a rope:

```js
// the spine follows the head like a rope
follow() {
  this.joints[0].copy(this.pos);
  for (let i = 1; i < N; i++) {
    const a = this.joints[i - 1], b = this.joints[i];
    _w.subVectors(b, a);
    const L = _w.length() || 1;
    b.copy(a).addScaledVector(_w, SEG / L);
    }
}
```

That one loop is the whole animation of the neck and tail: on a turn they swing out and snake back in by themselves. Each joint then gets its own frame (forward = towards the joint in front, side = forward × up, up = side × forward), and the body is drawn as flattened six-sided rings joined by lines, thickest at the chest:

```js
// body thickness along the spine: head, neck, chest, belly, tail to a point
const RAD = [0.75, 0.6, 0.7, 1.0, 1.35, 1.5, 1.45, 1.3, 1.1, 0.9, 0.7, 0.55, 0.42, 0.3, 0.2, 0.1];
```

The wings hang off the shoulder joint and flap on a sine wave (slower while it breathes fire): an arm and a long finger bone, two more fingers, and a trailing edge drawn as scallops between the finger tips - each edge pulled a little towards the elbow, which is what makes it read as a membrane and not a triangle. The jaw drops open while it breathes, the eyes are yellow, and there are horns and spines down the back. A whole dragon is about 220 lines.

## Fire

Each flame is a particle: it flies out of the mouth at 38 m/s with some spread, slows (`exp(-1.6 dt)`), rises a little (heat), and lives 0.8 s. It's drawn as a star of three lines at its own random angles, growing and flickering, from white-hot through yellow and orange to a dull red:

```js
// fire: white-hot at the mouth, through yellow and orange to a dull red,
// each flame growing and flickering as it goes
for (const f of this.fire) {
  const a = 1 - f.life / f.max, s = (0.35 + a * 2.6) * (0.75 + 0.25 * Math.sin(this.t * 30 + f.seed));
  const c = a < 0.15 ? [1, 1, 0.75] : a < 0.45 ? [1, 0.85 - (a - 0.15) * 1.3, 0.2] : [1.1 - a, 0.45 * (1 - a), 0.05];
  const p = f.p;
  for (const d of [f.a, f.b, f.c]) fx.seg(p.x - d[0] * s, p.y - d[1] * s, p.z - d[2] * s, p.x + d[0] * s, p.y + d[1] * s, p.z + d[2] * s, c);
}
```

The first version drew every flame as three lines along the x, y and z axes. A stream of those looked like scaffolding, not fire - the random angles were the fix.

## Shooting it down

- **Vehicle guns** pick the dragon before any zombie if it's in range and in sight (`canSee` from the gun's pivot). The tank's shells go off if they pass within 3 m of it.
- **On foot**, `rayHit` tests the shot against each joint of the body as a sphere, and the dragon wins if it's nearer than the zombie the shot would hit. Assisted and auto aim lock on to it when it's near the crosshair (or anywhere in range, on auto): it's the thing trying to kill you.
- **Blasts** (grenades, shells) hurt it if any of the front ten joints is within the radius plus 2 m.

At 100 health that's about 3 seconds of the army helicopter's chain gun, 10 of the car's turret, or a long time with a pistol under a parachute. Killed, it rolls over and tumbles out of the sky, still trailing fire, and explodes where it lands (`grenades.explode`, radius 12).

## Testing it

`?dragon=N` brings it after N seconds in the air instead of 60. The checks that were run (in a throwaway `tools/logic.html`, see [Testing](Testing)): it arrives on time, catches a helicopter flying flat out, burns in bursts (4.7 s of fire in 40 s), never drops below its clearance over the city, dies and crashes when shot, and leaves 8 s after you land. The screenshot above was set up by placing the dragon and its fire stream by hand, letting the game draw one frame, then pausing and moving the camera to the side.

## Files

| File | What it does |
|---|---|
| `src/dragon.js` | `DRAGON` numbers, the `Dragon` class: `update`, `arrive`, `follow`, fire, `hit` / `rayHit` / `near` / `blast`, `draw` |
| `src/main.js` | Counting time in the air, applying the burn, events (messages, £500, the crash), dragon-first aiming for vehicle guns and on foot |
| `src/hud.js` | The flashing red diamond on the minimap, pinned to the edge when it's further off |
| `src/chunks.js` | `floorAt`, which keeps it above the rooftops |

## Related

- [Vehicles and helicopters](Vehicles-And-Helicopters) - flying, the parachute, roofs
- [Weapons and gun shops](Weapons-And-Gun-Shops) - what you shoot it with on foot
- [Zombies and effects](Zombies-And-Effects) - the FX buffer it's drawn into

## A friendly dragon (17 Dec)

Ed: "let's have a toggle to make the dragon friendly not". A setting on the start screen (DRAGON: Hostile / Friendly), **X** in the game, saved in `localStorage` (`zrt-dragon`).

![The friendly dragon circling a helicopter](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/dragon-friendly.png)

```js
//  - Or it's friendly (a setting: the start screen, or X in the game): it
//    still comes when you've been up a minute, but to keep you company - it
//    circles round you (DRAGON.escort), breathes fire into the sky now and
//    then for the show, never at you, and it's no target: your guns don't
//    lock on to it and your shots go through. It leaves when you land.
```

It still comes after a minute in the air, but instead of making passes it circles you, a little above:

```js
      } else if (this.friendly) {
        // keeping you company: round and round you, a little above
        const a = this.t * DRAGON.escort.turn;
        _w.set(tx + Math.cos(a) * DRAGON.escort.r - this.pos.x, ty + DRAGON.escort.up - this.pos.y, tz + Math.sin(a) * DRAGON.escort.r - this.pos.z);
        const d = _w.length();
        _w.divideScalar(d || 1);
        speed = Math.min(DRAGON.speed * 1.3, 18 + d * 0.9);
        this.boredT = aloft ? 0 : this.boredT + dt;
        if (this.boredT > DRAGON.bored) { this.state = 'leaving'; this.stateT = 0; this.events.push({ type: 'leave' }); }
        // fire for the show, straight ahead, never at you
        this.cool -= dt;
        if (this.cool <= 0 && dist > 25 && this.dir.dot(_v) < 0.5) { this.breath = 1.2; this.cool = DRAGON.escort.show + Math.random() * 3; }
```

It's no target: the guns' lock-on asks `dragon.target` (not `dragon.alive`), `rayHit` returns nothing and `hit` is refused, so grenades and shells can't hurt it either:

```js
  get target() { return this.alive && !this.friendly; }
```

Tested over 60 simulated seconds each way: friendly - a steady 48 m from you, 0 s of fire on you, fire for show, not a target; hostile - passes from 3 m to 481 m, 3.4 s of fire on you, a target.

