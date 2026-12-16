# Zombies and effects

Up to 400 zombies, every one animated, all drawn with **one draw call**. Tracers, pickups, turbine rotors, radar dishes, steam and the navigation beacon are drawn with **one more**. This page shows how.

![A horde of zombies in town](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/horde.png)

## One dynamic buffer for every zombie

```js
// Zombie horde. All zombies are written into ONE dynamic line buffer each
// frame, so 300+ zombies cost a single draw call.
const SEGS = 30;                       // line segments per zombie

setMax(max, scene = this.scene) {
  ...
  const verts = max * SEGS * 2;
  this.pos = new Float32Array(verts * 3);
  this.col = new Float32Array(verts * 3);
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.BufferAttribute(this.pos, 3).setUsage(THREE.DynamicDrawUsage));
  g.setAttribute('color', new THREE.BufferAttribute(this.col, 3).setUsage(THREE.DynamicDrawUsage));
  this.mesh = new THREE.LineSegments(g, new THREE.LineBasicMaterial({ vertexColors: true }));
  this.mesh.frustumCulled = false;
  scene.add(this.mesh);
}
```

The buffer is sized once for the maximum (`max × 30 segments × 2 vertices`) and never reallocated. Each frame, `draw()` writes every visible zombie's line segments into it.

- **`frustumCulled = false`** because the geometry's bounding sphere would be stale: it changes every frame, and Three.js would otherwise cull the whole horde when the old sphere went off screen.
- **`DynamicDrawUsage`** tells the GPU driver this buffer is rewritten every frame.

### Writing a zombie: local, then world

Each zombie is a torso and head (boxes), reaching arms and swinging two-part legs, written in its own local frame and transformed on the CPU:

```js
// local -> world: pitch about local x (pivot at feet), then yaw, then translate
const emit = (x, y, zz, c) => {
  const y1 = y * cp - zz * sp, z1 = y * sp + zz * cp;
  P[v * 3] = z.x + x * cy + z1 * sy;
  P[v * 3 + 1] = z.y + y1;
  P[v * 3 + 2] = z.z - x * sy + z1 * cy;
  Cc[v * 3] = c[0]; Cc[v * 3 + 1] = c[1]; Cc[v * 3 + 2] = c[2];
  v++;
};
```

Pitch is used for dying: a dead zombie topples backwards round its feet. `cos` and `sin` of yaw and pitch are computed once per zombie, not once per vertex.

The walk cycle is just sines of a `phase` that advances with speed: legs swing ±0.4 rad (±0.6 for runners), arms bob, the body sways and bobs. Runners lean further forward.

### Uploading only what was used

```js
// clear the remainder (cheap: just shrink the draw range)
const g = this.mesh.geometry;
g.setDrawRange(0, v);
for (const a of [g.attributes.position, g.attributes.color]) {
  a.clearUpdateRanges();
  a.addUpdateRange(0, Math.max(3, v * 3));   // only upload what's used
  a.needsUpdate = true;
}
```

Two savings. The draw range means stale vertices past `v` are never drawn, so they don't need clearing. The update range means only the used part of the buffer is sent to the GPU each frame, not all 400 zombies' worth.



## Up close: level of detail

Ed (16 Dec): "Can we add more geometry to the zombies or will it kill compute as there are so many. Are there tricks you can use?" The trick is **level of detail**. Hundreds of zombies at about 30 lines each is all you can see from a distance anyway. Only the nearest ones need more, and only they get it.

| | |
| --- | --- |
| ![From your shoulder](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/zombies-back.png) | ![Up close](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/zombies-front.png) |
| The detailed ones near you, the line horde behind | Reaching for you: hi-vis, a torn shirt, a suit |

```js
// The zombies near you, in detail - without paying for the whole horde.
//
// The trick is level of detail. There are hundreds of zombies, each written
// into one line buffer every frame (zombies.js), about 30 lines apiece - far
// away that's all you can see anyway. Only the NEAREST (up to 20, within 32 m;
// let go again past 36 m, so none flickers between the two) get a real body:
// built once, here, as templates of points, solid triangles and seam
// outlines, and each frame only placed on that zombie's bones - like your own
// figure (figure.js). About 400 triangles and 170 lines each, so 20 of them
// cost well under a millisecond and no draw calls of their own (FX buffer).
//
// Rules for how they read:
//  - hunched: the body pitched forward, the head forward and tilted to one
//    side (each zombie its own tilt), the jaw hanging open, eyes that glow
//  - what they're doing shows: chasing, both arms reach for you; wandering,
//    the arms hang and swing
//  - five outfits, picked per zombie: a torn shirt (ribs showing through the
//    rip, one sleeve gone), an office suit and tie, a hospital gown, a hi-vis
//    labourer, a tracksuit - the body stays red, so they still read as zombies
//  - clawed hands; shoes, or bare feet under a gown
```

**Who gets detail:** `pick()` in `zombies.js` runs after the zombies move each frame. The detailed ones are skipped in the line buffer and drawn by `drawNear()` from inside the FX callback, with the same fade when they die and the same white flash when hit:

```js
  pick(px, pz) {
    const near = [];
    for (const z of this.list) {
      const d = Math.hypot(z.x - px, z.z - pz);
      if (d < (z.lod ? ZDETAIL.far : ZDETAIL.near)) near.push([d, z]);
      z.lod = false;
    }
    near.sort((a, b) => a[0] - b[0]);
    for (let i = 0; i < near.length && i < ZDETAIL.max; i++) near[i][1].lod = true;
  }
```

**The body** reuses the player figure's template builder (`Part` and `boneFrame` from `figure.js`). Each outfit's parts are built once when the game loads. Each frame a zombie's parts are placed on its bones: the same walk, sway and fall as the line version, so switching between the two doesn't jump. On top of that:

- **The torso** pitches forward: 0.2 rad, more for runners.
- **The head** pitches further, and rolls by the zombie's own `tilt`.
- **The arms** reach for you when the zombie is chasing, and hang and swing when it isn't.

**Measured:** 13 zombies near you came to 2,380 lines and 6,450 triangles, and took 0.29 ms a frame to pose and write, on the test machine, which renders in software. At the cap of 20 that's about 0.45 ms, however big the horde. The FX buffer limits went up to 80,000 line vertices and 72,000 face vertices; only the part in use is uploaded each frame.

## Running away (the setting)

Z, or ZOMBIES on the start screen: they hunt you (the default), or they run from you so you can explore in peace. A zombie that would chase you `flee`s instead, a little faster than it would chase, and nothing bites. See [Getting around](Getting-Around#the-zombie-setting).

## Spawning follows the world

```js
spawn(px, pz, viewDist) {
  for (let tries = 0; tries < 6; tries++) {
    const a = Math.random() * Math.PI * 2;
    const r = 70 + Math.random() * (viewDist * 0.85 - 70);
    const x = px + Math.cos(a) * r, z = pz + Math.sin(a) * r;
    const d = this.world.density(x, z);
    // far more zombies in towns than in the wilds, and a garrison of them
    // haunting the industrial sites
    const site = this.world.siteAt(x, z);
    const atSite = site && site.type !== 'wind' && this.world.siteOutside(site, x, z) === 0;
    if (Math.random() > 0.15 + d * 1.6 + (atSite ? 0.5 : 0)) continue;
    if (this.chunks.blocked(x, z, true) || this.world.wet(x, z, 2)) continue;
    this.add(x, z, Math.random() * 6.28);
    return;
  }
}
```

- Zombies appear between 70m (never pop in right beside you) and the fog.
- The chance scales with urban density: 15% in open country, near-certain downtown. Sites inside their fences add 50%.
- Never inside a building or in the river.
- Zombies further than the fog plus 60m are removed, and new ones spawn to keep the population at the quality preset's maximum, at most six per frame.

12% of zombies are **runners**: 3-3.8 m/s instead of 0.9-1.6 m/s, but only 1 hit point instead of 2.

**Rule: every zombie is slower than you walk** (4.2 m/s; 7.6 sprinting). Ed: if one comes up behind you and starts eating you, you should be able to run a few steps, put some distance between you, then turn and shoot. Runners used to be 5-7 m/s, as fast as your sprint, so one on your back couldn't be shaken off:

```js
      // Rule: every zombie is slower than you walk (4.2 m/s) - one on your back
      // can be shaken off: a few strides (twice as fast sprinting) and you can
      // turn round and shoot. Runners are the quick ones, still under a walk
      speed: runner ? 3 + Math.random() * 0.8 : 0.9 + Math.random() * 0.7,
```

## Weapons against them

`rayHit` (one zombie, the nearest on the ray), `rayHitAll` (every zombie on the ray, for the laser) and `blast` (everything within a radius, for grenades) are the three ways weapons find their victims. `hit()` calls `onKill` whenever one dies, which is how kills pay cash. See [Weapons and gun shops](Weapons-And-Gun-Shops).

## Who they chase

When you're on foot, `update()` gets the player as a fifth argument, and zombies chase and bite you instead of the car, harder and closer. See [On foot](On-Foot).

## The AI: two states (three with the setting)

```js
if (dist < sense) z.state = this.flee ? 'flee' : 'chase';
else if ((z.state === 'chase' || z.state === 'flee') && dist > sense * 1.5) z.state = 'wander';
```

With the zombie setting on "run away" (`this.flee`), the state that would have been `chase` is `flee`: they head straight away from you.

`sense` is 70m, or 160m for four seconds after you fire. The 1.5× gap before giving up is hysteresis, so a zombie at the edge doesn't flicker between states. Chasing zombies head straight for you; wanderers drift in a random direction at a third of their speed, changing it every 2-6 seconds.

Movement slides along walls:

```js
if (!this.chunks.blocked(tx, tz, true)) { z.x = tx; z.z = tz; }
else if (!this.chunks.blocked(tx, z.z, true)) z.x = tx;
else if (!this.chunks.blocked(z.x, tz, true)) z.z = tz;
else z.yaw += 1.5;
```

Try the full step, then only the x part, then only the z part, and if all three are blocked, turn.

### Height lookups are the expensive part

```js
// height lookups are the expensive bit: far zombies update less often
if (dist < 120 || ((i + (time * 60 | 0)) & 3) === 0) z.y = this.world.height(z.x, z.z);
```

`world.height()` runs several noise calls. Zombies within 120m update every frame; further ones update one frame in four, staggered by their index so the work is spread evenly.

## Getting hit

Hitting a zombie above 5m/s kills it outright and launches it with the car's velocity plus a random spin; the car loses 4% of its speed and a little armour. Below that speed, zombies within reach claw at the car: each one costs 6 armour per second. So stopping in a crowd is the dangerous thing.

## fx.js: everything else that moves

```js
// Dynamic stuff that changes every frame: pickups, bullet tracers, the
// auto-aim target marker, "spinners" (wind turbine rotors, radar dishes,
// cooling-tower steam) and the navigation beacon. Everything is rewritten
// into ONE dynamic line buffer each frame, so it all costs one draw call.
// Pickups and spinners arrive/leave with chunk streaming (addChunk/removeChunk).
```

The same pattern as zombies: one buffer of `MAXV = 20000` vertices, rewritten each frame. Chunks hand their pickups and spinners over through `ChunkManager.onLoad` and take them back in `onUnload`.

**Spinners** are why a chunk's geometry can stay static. A wind turbine tower is part of the chunk's merged geometry, but its rotor is a spinner: a small record the site layout hands to the chunk, which `fx.js` then draws:

```js
spinner: { kind: 'rotor', x: x - 2.8, y: 0, z, r: 32, speed: 0.9 + Math.abs(x % 7) * 0.05 },
```

The speed is varied from the turbine's position, so the rotors in a farm don't turn in lockstep. Radar dishes (`kind: 'radar'`) and cooling-tower steam (`kind: 'steam'`) work the same way. Giving the turning rotor its own mesh per turbine would break the three-draw-call rule.

**Collected pickups respawn after two minutes** (`RESPAWN_MS = 120000`), remembered by id. The ids come from block coordinates, so a pickup keeps its id when its chunk is unloaded and rebuilt.

## Where zombies can't go

Zombies move with `chunks.blocked(x, z, true)`: buildings, and also the whole walled area of a survivors' compound, gate included. Compound turrets shoot them with `hit(..., yours = false)`, so those kills don't pay you. See [Compounds and missions](Compounds-And-Missions).

## Related

- [Performance rules](Performance-Rules) - why one buffer
- [Code traps](Code-Traps) - zombies only check their own chunk's colliders
