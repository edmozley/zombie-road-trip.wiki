# Weapons and gun shops

Kills earn cash. Gun shops in town centres sell five weapons and their ammo, and buy them back at half price. This page covers `src/weapons.js` (the weapons, their models, grenades), `src/shop.js` (the shop page), where shops are built, and how each weapon fires.

![Inside Dunbridge Arms: the laser rifle on the turntable](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/shop-laser.png)

## The decisions behind it

| Decision | Why |
|---|---|
| **Money is pounds**, £10 a walker and £15 a runner, in the car or on foot. You start with £100 | UK setting; runners are harder to hit |
| **Shops buy back at half price** (`SELL_RATE = 0.5`), weapons and ammo alike | The classic shop rule: selling is a way out of a jam, not a way to make money |
| **Each weapon has its own ammo**, bought in packs. A new gun comes with one pack | So a new gun works straight away, and cheap guns stay useful when the dear ones run dry |
| **Gun shops only in town and city centres** | They're shops: they belong where the shops are |
| **The shop page pauses the game** | You're inside, browsing |
| **One model per weapon, used in the hands and the shop** | It looks the same in both places, and there's only one to maintain |
| **The shop's 3D view gets its own renderer, created on open and disposed on close** | It costs the game nothing while you're driving about |

## The weapons

All the numbers live at the top of `weapons.js`:

```js
export const WEAPONS = {
  pistol: {
    name: 'Pistol', kind: 'ray', ammo: '9mm', price: 150,
    damage: 1, head: 3, cooldown: 0.22, range: 80, spread: 0,
    ...
  },
  shotgun: {
    name: 'Shotgun', kind: 'spread', ammo: 'shells', price: 450,
    pellets: 8, damage: 1, head: 2, cooldown: 0.85, range: 35, spread: 0.07, knock: 14,
    ...
```

| Weapon | Price | Ammo (pack, price) | Kind | In short |
|---|---|---|---|---|
| Pistol | £150 | 9mm (24, £20) | `ray` | Two body shots or one head shot |
| Shotgun | £450 | shells (8, £30) | `spread` | Eight pellets in a 0.07 rad cone, 35 m range, big knockback |
| Machine gun | £900 | 5.56 (60, £45) | `ray` | 13 shots a second with a little spread |
| Hand grenades | - | grenades (3, £75) | `throw` | Lobbed, 2.2 s fuse, kills everything within 7.5 m |
| Laser rifle | £2,000 | power cells (12, £90) | `beam` | Pierces every zombie in line, 140 m |

Grenades are their own ammo: "owning" them just means having at least one (`owns()`).

`stats` on each weapon (0..1) only drive the bars in the shop. The text beside each bar comes from the real numbers.

## The sniper rifle (17 Dec)

Ed: "can you then add a sniper rifle as a weapon". £1,400 at any gun shop (the shop lists `WEAPON_ORDER`, so it's there with no shop code), .308 rounds in tens.

| | |
| --- | --- |
| ![The sniper rifle](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/sniper-rifle.png) | ![Through the scope](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/sniper-scope.png) |
| On foot with it (the white scope on top) | Right mouse held: 6x, red crosshair and range marks, the HUD still on top |

```js
  sniper: {
    name: 'Sniper rifle', kind: 'ray', ammo: 'rifle', price: 1400,
    damage: 4, head: 8, cooldown: 1.4, range: 500, spread: 0, knock: 22, pierce: 3, scope: 6,
    blurb: 'Bolt action, with a 6x scope (hold the right mouse button). One shot drops anything, out to half a kilometre, and the round goes on through the next two in line.',
    stats: { damage: 1, rate: 0.08, range: 1, area: 0.3 },
  },
```

**`pierce`:** a round goes on through the first three zombies in line, up to a wall:

```js
  if (w.pierce) {
    // a rifle round goes on through the first few zombies in line, up to a wall
    const reach = chunks.rayBlock(_o, _c, w.range), hits = zombies.rayHitAll(_o, _c, reach).slice(0, w.pierce);
    for (const h of hits) zombies.hit(h.z, h.head ? w.head : w.damage, _c.x * w.knock, 3, _c.z * w.knock);
    const dh = dragon.rayHit(_o, _c, reach);
    if (dh !== null) dragon.hit(w.damage * 3);
    _end.copy(_o).addScaledVector(_c, hits.length === w.pierce ? hits[hits.length - 1].t : reach);
    fx.tracer(_muzzle, _end, RIFLE, 0.12);
    shake = Math.max(shake, 0.12);
    return;
  }
```

**The scope:** while the right mouse button is held, the camera moves to your eye (no shoulder offset), the field of view is divided by `scope`, the mouse moves finer by the same ratio, and your figure isn't drawn (you're behind the camera). The `#scope` overlay is the HUD's first child, so the HUD draws over its black surround.

Tested with four zombies in a line 100-109 m out: through the scope, one round dropped three and the fourth came on. On a slope the round goes straight on - through the first one's chest and over the heads of the rest, as a real one would.

## The models

Each model is a list of line segments in "model space": metres, `+z` along the barrel, `+y` up, `+x` to the left (the same handedness as the player and the car), origin where the right hand holds it. A small builder gives `box`, `tube` and `ringZ`:

```js
laser() {
  const { s, box, seg, tube, ringZ } = builder();
  box(-0.035, -0.03, -0.2, 0.035, 0.07, 0.18, C.steel);         // body
  tube(0, 0.02, 0.18, 0.62, 0.016, 8, C.dark);                   // barrel
  for (let z = 0.24; z <= 0.52; z += 0.07) ringZ(0, 0.02, z, 0.04, 10, C.laser);   // focusing coils
  ringZ(0, 0.02, 0.62, 0.026, 10, C.glow);                       // emitter
  ...
```

The models are real size. Two places use them:

- **In the hands** (`player.draw`), each segment is scaled 1.3×, tilted by the aim pitch, moved to the hands, and written into the FX buffer. At real size a gun is a few thin lines from over the shoulder, so the hands cheat, as most games do.
- **In the shop**, `weaponMesh(id)` turns the same list into one `LineSegments`, and the turntable scales it to fit: most weapons to 2.4 units, the pistol to 1.6, the grenade to 1.1 (blown up to rifle size it looks like a giant pineapple).

## Firing: one ray, four kinds

Every shot starts from the camera through the centre of the screen, where the crosshair is. The aim setting decides what happens when that ray misses. The weapon's `kind` decides what the shot does:

```js
const exact = aimMode === 'auto' ? null : zombies.rayHit(_o, _d, chunks.rayBlock(_o, _d, w.range));
_c.copy(_d);
if (!exact && target) _c.set(target.x - _o.x, target.y + 1.2 - _o.y, target.z - _o.z).normalize();

if (w.kind === 'beam') {
  // the laser burns through everything in line - up to the first wall
  const reach = chunks.rayBlock(_o, _c, w.range);
  for (const h of zombies.rayHitAll(_o, _c, reach)) zombies.hit(h.z, w.damage, _c.x * 4, 3, _c.z * 4);
  ...
}
const n = w.kind === 'spread' ? w.pellets : 1;
for (let i = 0; i < n; i++) {
  jitter(_c, w.spread, _p);
  const reach = chunks.rayBlock(_o, _p, w.range);       // shots stop at buildings
  const hit = zombies.rayHit(_o, _p, reach);
  ...
```

- **`ray`** (pistol, machine gun): one `rayHit`, with `jitter` adding the machine gun's spread.
- **`spread`** (shotgun): the same, eight times, each pellet jittered within the cone.
- **`beam`** (laser): `rayHitAll` returns *every* zombie the ray passes through, nearest first, and hits them all. The tracer stays for 0.14 s and is drawn as three lines, so it reads as a beam.
- **`throw`** (grenade): no ray at all. See below.

### jitter: a random direction in a cone

```js
function jitter(dir, spread, out) {
  if (!spread) return out.copy(dir);
  _u.set(-dir.z, 0, dir.x).normalize(); _v.crossVectors(dir, _u);
  const a = Math.random() * Math.PI * 2, r = spread * Math.sqrt(Math.random());
  return out.copy(dir).addScaledVector(_u, Math.cos(a) * r).addScaledVector(_v, Math.sin(a) * r).normalize();
}
```

`_u` and `_v` are two directions at right angles to the shot. The pellet is pushed a random angle round the cone and a random distance out. The `sqrt()` matters: without it, pellets bunch in the middle of the cone, because a uniform random radius puts as many pellets in the tiny inner circle as in the big outer ring.

## Grenades

![A shotgun blast into the horde](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/shotgun-firing.png)

`Grenades` keeps a list of grenades in flight and the blasts going off:

```js
throw(from, dir, speed = 17) {
  this.list.push({
    x: from.x, y: from.y, z: from.z,
    vx: dir.x * speed, vy: dir.y * speed + 6.5, vz: dir.z * speed,     // +6.5: a lob, not a toss
    t: WEAPONS.grenade.fuse, spin: 0,
  });
}
```

Each frame a grenade falls under gravity, bounces off the ground keeping 35% of its upward speed and 60% of its forward speed, and is stopped by walls. When the fuse runs out, `main.js` handles the blast. The same loop handles the tank's shells and crashing helicopters ([Vehicles and helicopters](Vehicles-And-Helicopters#guns-and-armour)): every blast carries its own radius `r`.

```js
for (const b of grenades.update(dt, shellNear)) {
  const R = b.r;
  zombies.blast(b.x, b.y, b.z, R);
  ...
  if (onFoot && dp < R) player.health = Math.max(0, player.health - 120 * (1 - dp / R));
  ...
  if (dc < R) car.damage(45 * (1 - dc / R));
```

`zombies.blast()` kills every zombie in the radius and throws it outwards and upwards, harder the closer it was. The blast hurts you too: 120 × (1 - distance / 7.5), so it kills you within about 1.2 m and takes a third of your health at 5 m. It also damages the vehicle, through its armour. The fireball is five rings of lines and ten spikes, orange fading to red over 0.6 s, drawn into the FX buffer.

## Cash

```js
// every kill pays, in the car or on foot (a runner is worth more)
zombies.onKill = (z) => { player.inv.cash += z.runner ? KILL_CASH.runner : KILL_CASH.walker; };
```

`Zombies.hit()` calls `onKill` whenever something dies, whatever killed it: a bullet, a grenade, or the car's bumper. The inventory lives on the player, so it carries across getting in and out of the car. The dashboard shows **CASH** all the time.

TRAP: this line must come *after* `zombies = new Zombies(...)` in `main.js`. The first version set it next to the player, before the zombies existed, and the game didn't start.

## Where gun shops go

![A gun shop in Dunbridge](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gun-shop.png)

```js
// Rule: gun shops trade in town and city centres, roughly one block in
// seven (a little more in cities), at most one per block, in a shop unit
let gunShop = d >= ZONE.TOWN && rand2(bx, bz, world.seed, 41) < (d >= ZONE.CITY ? 0.18 : 0.14);
```

The block rolls once (seeded, so it's always the same block), and the first shop unit built in that block becomes the gun shop. Its name is the town's name plus one of Arms, Guns & Ammo, Armoury, Firearms or Outfitters ("Dunbridge Arms"). Around the start city that gives about 11 gun shops in the 169 chunks nearest the spawn: a couple per town.

A gun shop is an ordinary `shop()` with a `gun` argument. The building is the same, but:

- the sign is dark red with **GUNS** in red neon letters;
- the door glows red (this one's open);
- the door is recorded in the chunk's `out.shops`, 1.6 m out from the wall, with the wall's outward direction:

```js
const d = fp(F, doorU, base, 1.6);
out.shops.push({ id: ..., name: gun.name, x: d[0], y: d[1], z: d[2], nx: F.n[0], nz: F.n[1] });
```

Shops come and go with their chunks, like petrol stations. `main.js` checks every frame whether you're within 2.8 m of a door, and if so shows **E enter Dunbridge Arms**. Gun shops are also in NEARBY (up to two at a time, like petrol stations) and on the minimap as red squares.

### Neon letters, and the mirrored-sign trap

```js
// TRAP: a wall's `along` direction runs to the LEFT of someone standing in
// front of it looking at it (see boxFaces), so text is laid out with u
// DECREASING as you read, or every sign comes out mirrored.
function wallText(b, f, uc, y0, h, text, col, out = 0.35) {
```

`GLYPHS` is a tiny stroke font: each letter is a few polylines in a 0.6 × 1 box. Only G, U, N and S exist so far; add letters there as signs need them.

## The shop page

`shop.js` is a DOM overlay (`#shop` in `index.html`, styled in `style.css`) with one WebGL canvas in the middle.

| Part | What it shows |
|---|---|
| Header | The shop's name, your cash, Leave |
| Tabs | Buy (everything in stock) and Sell (your weapons and ammo) |
| Left | The list, with prices and Owned / ×3 badges |
| Middle | The turntable |
| Right | Blurb, stat bars, the price with Buy or Sell, and the ammo for it |

The **Buy** button is disabled with a reason ("You need £1,480 more") rather than hidden. The shopkeeper greets you and comments on each sale.

![The Sell tab](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/shop-sell.png)

### The turntable

```js
startViewer() {
  ...
  this.renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
```

A second, transparent `WebGLRenderer`, made when the shop opens and destroyed (with `forceContextLoss()`) when it closes. Its scene is a turntable of rings and spokes, the weapon, and a **reflection**: the same geometry with `scale.y = -1` under the table at 16% opacity. The weapon turns slowly and bobs; drag it to spin it.

The glow is CSS, not WebGL:

```css
#shop-view canvas { ...
  filter: drop-shadow(0 0 4px rgba(120, 240, 255, 0.9)) drop-shadow(0 0 14px rgba(60, 232, 255, 0.45)); }
```

Two drop shadows on the transparent canvas give every line a neon halo for free. Bloom in WebGL would need post-processing passes.

The page uses a clean sans font ("Segoe UI"), unlike the monospace HUD, so it reads like a slick online shop rather than part of the dashboard. The glass is `backdrop-filter: blur()` over the paused game, with a gradient sheen across the top.

![Hand grenades in the shop](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/shop-grenades.png)

### Keys

While the shop is open it has the keyboard (the game's keydown handler hands everything to `shop.key()`): ↑ ↓ to choose, ← → or Tab to switch between Buy and Sell, Enter to press the main button, E or Esc to leave.

## Switching weapons

On foot: **Q** or the mouse wheel cycles through the weapons you own; **1-6** pick one directly (in the car, 1-3 still set the quality). A crate on foot gives half a pack of whatever you're holding.

## Testing it

Headless Chrome runs too few frames to watch a shot land, so `window.zrt.fireOnce()` fires one shot of the current weapon immediately. Three test pages were used:

- **Shop (9 checks):** opens and pauses; buying a shotgun (cost, owned, comes with shells, button turns to Owned); buying ammo; the laser too dear with "You need £1,480 more"; grenades; selling back at half; selling ammo; Esc leaves. All pass, clicking the real buttons.
- **Walls and saves (14 checks, logic page):** a wall 10m ahead stops a shot at 10m; a short shot goes its full range; shots over a wall clear it; a bridge railing only blocks at its own height; a diagonal shot; a steep upward shot; a ray starting inside a box ignores it; a save round-trips; a junk save is cleaned; an unknown version or no save gives a fresh kit.
- **In the game (8 checks):** a laser aimed through Dunbridge Arms at five zombies behind it kills none, and the same aim at a queue in the open street kills four (the control); the kit survives a reload and shows on the start screen; Forget wipes it.
- **Grenades (7 checks):** goes off at 2.2 s; lands about 17 m away; arcs up to 2.4 m; ends on the ground; stopped by a wall; kills the three zombies inside 7.5 m but not one at 9 m; throws them outwards. All pass.
- **Firing into a horde:** each weapon uses its own ammo and each kill pays £10; two laser shots killed four zombies in a line.

![The laser burning through a queue](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/laser-firing.png)

## Shots stop at buildings

Every bullet, pellet and laser beam is cut short at the first wall, and the impact spark lands on the wall. `ChunkManager.rayBlock(o, d, range)` returns how far a ray gets before it enters a collider (or `range` if nothing's in the way):

```js
for (const c of ch.colliders) {
  let ta = (c.x0 - o.x) * ix, tb = (c.x1 - o.x) * ix;
  if (ta > tb) { const t = ta; ta = tb; tb = t; }
  let tc = (c.z0 - o.z) * iz, td = (c.z1 - o.z) * iz;
  if (tc > td) { const t = tc; tc = td; td = t; }
  if (Math.max(ta, tc) < 0 && Math.min(tb, td) > 0) continue;   // starts inside this box: ignore it
  const tin = Math.max(ta, tc, 0), tout = Math.min(tb, td);
  if (tin > tout || tin >= best) continue;
  // height where the ray is inside the box: entering and leaving
  const yin = o.y + d.y * tin, yout = o.y + d.y * tout;
  if (Math.min(yin, yout) > c.top) continue;                       // over it
  if (c.bottom !== undefined && Math.max(yin, yout) < c.bottom) continue;   // under it
  best = tin;
}
```

This is the **slab method**. A box is the overlap of an x band and a z band. The ray is inside the x band between `ta` and `tb` and inside the z band between `tc` and `td`, so it's inside the box from the later entry (`tin`) to the earlier exit (`tout`); if those cross, it misses. Then the height check: a shot that passes over a wall, or under a bridge railing, isn't stopped. Only the chunks under the ray's path are searched (at most a 3×3 patch for a 140m laser), so it's cheap enough to run for every pellet.

The weapons pass the result on as the range:

```js
const reach = chunks.rayBlock(_o, _p, w.range);       // shots stop at buildings
const hit = zombies.rayHit(_o, _p, reach);
```

**Aim assists need a clear view too.** Auto and assisted aim on foot, and the car's turret, drop a target if a building is between you and its chest:

```js
// Is there a clear line from `from` to a zombie's chest? (auto/assisted aim
// and the car's turret mustn't lock on to zombies behind buildings)
function canSee(from, z) {
  _los.set(z.x - from.x, z.y + 1.2 - from.y, z.z - from.z);
  const dist = _los.length();
  _los.divideScalar(dist || 1);
  return chunks.rayBlock(from, _los, dist) >= dist - 0.3;
}
```

Grenades already bounced off walls (`chunks.blocked`) and the blast doesn't check walls: a grenade thrown round a corner still gets everyone round it.

## Saving your kit

The world is never saved; it's rebuilt from the seed. Your kit is:

```js
export function inventoryToSave(inv) {
  return { v: 1, cash: inv.cash, owned: [...inv.owned], ammo: { ...inv.ammo }, current: inv.current };
}
```

It goes into `localStorage` (`zrt-save`) when you leave a shop, every 15 seconds, and when the tab is hidden or closed (`pagehide`, `visibilitychange`). `inventoryFromSave()` checks everything on the way back in, so an old, damaged or hand-edited save can't break the game: an unknown version gives a fresh kit, unknown weapons and ammo are dropped, negative or non-numeric numbers become 0, and a "current" weapon you don't own falls back to one you do.

| | What happens to the save |
|---|---|
| Leave a shop, every 15 s, close the tab | Saved |
| Resurrect | Kept (you also get a pistol and 24 rounds if you sold yours) |
| Restart (game over) | Wiped: a fresh start |
| Forget (start screen) | Wiped |

The start screen shows the saved kit ("SAVED KIT £555 · Pistol, Laser rifle") with **Forget**.

TRAP: wiping the save and reloading fires `pagehide`, which would save the kit straight back. `wipeSave()` sets a `wiping` flag that `saveGame()` checks.

## Not done yet

- **No car upgrades** in the shop (turret ammo, armour).
- **Buildings are solid**: no going inside.

## Related

- [On foot](On-Foot) - the player, the aim settings, the shoulder camera
- [Buildings and facades](Buildings-And-Facades) - `shop()` and the facade rules
- [Zombies and effects](Zombies-And-Effects) - `rayHit`, `rayHitAll`, `blast`
