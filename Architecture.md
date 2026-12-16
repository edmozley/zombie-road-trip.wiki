# Architecture

Plain ES modules and Three.js r160 (kept in `vendor/`). There is no build step, no npm and no bundler: `index.html` has an import map that points `three` at the vendored file, and the browser loads `src/main.js` directly.

```html
<script type="importmap">
  { "imports": { "three": "./vendor/three.module.js" } }
</script>
```

## The files

| File | Lines | What it does |
|---|---|---|
| `main.js` | ~850 | Game loop, input, quality presets, the cameras (five in a vehicle, the shoulder camera on foot), vehicle guns and the weapons on foot with the three aim settings, getting in and out and taking vehicles, parachute jumps, gun shop doors, cash, saving your kit and vehicle, game over, refuelling, URL test options |
| `world.js` | ~450 | **World rules, pure maths, no rendering.** Noise terrain, biomes, settlements and urban density, rivers, industrial site planning, and the height layers |
| `chunks.js` | ~970 | Builds one 100m chunk: terrain mesh and grid, water, roads, junctions, bridges, blocks and lots (including which block gets a gun shop), car parks and the vehicles in them, countryside props. Also `ChunkManager` (streaming, `rebuildAt`, colliders including `extra`, and `rayBlock` for shots) |
| `buildings.js` | ~600 | Town architecture: six skyscraper styles, offices and flats, shops and gun shops (neon signs), houses, facades, rooftops, street furniture |
| `sites.js` | ~940 | Industrial site layouts: airport, spaceport, military, power, solar, wind (their helicopters, tanks and lorries are real vehicles: `T.vehicle`) |
| `geo.js` | ~200 | `GeoBuilder` (faces, decals, lines, surface weights) and 2D footprint helpers |
| `ground.js` | ~210 | One `ShaderMaterial` for every face in the world |
| `car.js` | ~490 | The vehicle you're in: `setSpec`, arcade driving per vehicle, tracks, helicopter flight, collisions, armour, the car's cockpit interior. See [Car, cameras and HUD](Car-And-Cameras) |
| `vehicles.js` | ~455 | Every vehicle: handling (`SPECS`), `GUNS`, wireframe models, parking them in chunks (`bakeVehicle`, `TAKEN`), the `Fleet` you left behind. See [Vehicles and helicopters](Vehicles-And-Helicopters) |
| `player.js` | ~290 | On foot: walking, jumping, falls, the parachute, collisions, the inventory and the figure. See [On foot](On-Foot) |
| `weapons.js` | ~310 | The five weapons, their models, prices and ammo; thrown grenades, tank shells and explosions. See [Weapons and gun shops](Weapons-And-Gun-Shops) |
| `shop.js` | ~270 | The gun shop page and its own turntable renderer |
| `compounds.js` | ~270 | Walled compounds and food depots built into chunks, and the compounds' turrets. See [Compounds and missions](Compounds-And-Missions) |
| `missions.js` | ~230 | The job board and jobs: food runs, passengers, rescues |
| `seaside.js` | ~330 | Seafronts, harbours and viewpoints. See [The sea and the coast](The-Sea-And-Coast) |
| `boatyards.js` | ~170 | Boatyards on the rivers: where, and what's in one. See [Rivers and bridges](Rivers-And-Bridges#boatyards-and-speedboats) |
| `rail.js` | ~330 | Railways: the network, the track's height profile, viaduct and stations, trains to a timetable. See [Railways](Railways) |
| `dragon.js` | ~330 | The dragon: when it comes, the hunt, fire, being shot down, its wireframe. See [The dragon](The-Dragon) |
| `zombies.js` | ~310 | Spawning, AI, batched rendering, and how shots find them (`rayHit`, `rayHitAll`, `blast`) |
| `amphi.js` | ~250 | Robot pits and national arenas. See [Amphitheatres](Amphitheatres) |
| `shows.js` | ~250 | The robots v zombies shows |
| `arena.js` | ~260 | Racetrack and derby stadium layouts. See [Racing and the derby](Racing-And-Derby) |
| `events.js` | ~290 | The races and derbies: AI, progress, prizes |
| `capitol.js` | ~880 | Government districts and their six architectures. See [Government districts](Government-Districts) |
| `detail.js` | ~290 | Close-up detail on town and city buildings. See [Close-up detail](Close-Up-Detail) |
| `navy.js` | ~800 | Coastal forts and naval bases. See [Forts and naval bases](Forts-And-Naval-Bases) |
| `mansion.js` | ~480 | The estate's house: wall-frame facades, roofs, the dome, the portico, and the lamps, statues and balustrades round it. See [Estates and farms](Estates-And-Farms#the-house-mansionjs) |
| `animals.js` | ~200 | Farm animals: pens listed by chunks, herds kept alive near you, drawn into the FX buffer. See [Estates and farms](Estates-And-Farms#animals-animalsjs) |
| `fx.js` | ~240 | Pickups, tracers and laser beams, target marker, spinners, the navigation beacon |
| `hud.js` | ~360 | DOM HUD (including cash, the weapon in your hands, altitude when flying), minimap (with parked vehicles) and the NEARBY panel (gun shops, your parked vehicle) |
| `sky.js` | ~150 | Sky dome and wrapping clouds |
| `noise.js` | ~80 | Seeded hash, PRNG and simplex noise |

## The layering

```
noise.js            hashes, PRNG, simplex noise          (pure)
   |
world.js            "what is at (x, z)?"                  (pure, cached per settlement/site)
   |
chunks.js  ------>  buildings.js, sites.js                "draw what is in this 100m square"
   |                     |
geo.js  <----------------+                                 accumulate triangles + lines
   |
ChunkManager        Three.js meshes, scene graph, colliders
   |
main.js             car, zombies, fx, hud, cameras read the world and the colliders
```

The important line is between `world.js` and everything below it. **`world.js` never touches Three.js.** It answers questions about a point: `height(x, z)`, `density(x, z)`, `river(x, z)`, `siteAt(x, z)`, `describe(x, z)`. Because it is pure, the car, the zombies, the chunk builder and the minimap can all ask it the same question and always agree.

## How a frame runs

From `frame()` in `main.js`, in order:

```js
function frame() {
  requestAnimationFrame(frame);
  const dt = Math.min(clock.getDelta(), 0.05);
  if (!paused && !gameOver && !shop.open && !missions.open) {
    time += dt;
    readInput();
    car.update(dt, onFoot ? parked : input);
    if (riding) ride(dt);
    else if (flights.flight) fly(dt);
    else if (golf.on) playGolf(dt);
    else if (onFoot) player.update(dt, footInput);
    // petrol station: stop under the canopy to refuel + patch up
    ...
    for (const p of fx.collect(car)) { ... }
    if (started && !riding && !flights.flight && !golf.on) shoot(dt);
    // up in the air, the zombies are left behind (they'd only spawn and vanish under you)
    const highJet = (!onFoot && car.spec.jet && car.altitude > 300) || !!seat;      // (in the stands, nothing bites)
    if ((!flights.flight || flights.flight.pose.agl < 300) && !highJet) {
      zombies.update(dt, car, viewDist(), time, onFoot ? player : null);
      if (started) humans.update(dt, { x: who.pos.x, z: who.pos.z, vehicle: car, driving: !onFoot, zombies });
    }
    fx.update(dt, time, who, target, viewDist(), (f) => {
      player.draw(f); zombies.drawNear(f); humans.draw(f, time); grenades.draw(f); dragon.draw(f); turrets.draw(f); events.draw(f, time);
      if (flights.flight) flights.flight.draw(f, time);
      ...   // and the trains near you
    });
    updateCamera(dt);
  }
  const focus = onFoot ? player : car;
  // on a flight the world loads round the plane only while it's low enough
  // to see the ground (up above the cloud deck there's nothing to load)
  const at = flights.flight ? flights.flight.streamAt() : focus.pos;
  const tLoad = performance.now();
  const pending = at ? chunks.update(at.x, at.z, 5) : 0;
  ...
  sky.setDeck(flights.flight ? flights.flight.plan.deckY : null);
  ...   // the fog drawn back with height, and the far view (see Fast jets)
  far.update(camera.position.x, camera.position.z, holeX, holeZ, range > near * 1.15);
  sky.update(dt, camera);
  chunks.faceMat.uniforms.time.value = time;   // animates the rivers
  renderer.render(scene, camera);
  hud.update(dt, { ... });
}
```

Things to notice:

- **`dt` is capped at 0.05s.** A hitch (a tab switch, a slow chunk) can't launch the car through a wall in one giant step.
- **Chunk streaming runs even while paused**, with a 5ms budget, so the world keeps filling in. See [Chunks and streaming](Chunks-And-Streaming).
- **Everything follows the "focus":** the car when you're driving, the player when you're on foot. On a [flight](Flights) the player rides in the plane, and the world only streams round it while it's low enough to see the ground. Streaming, the HUD, pickups and the effects buffer all centre on it. The player and the car share the names they're read by (`pos`, `heading`, `speed`, `health`), so most code doesn't care which it has.
- **Rivers animate through one uniform.** `time` is shared by the face and decal materials, so one assignment moves every river on screen.

## Quality presets

```js
const QUALITY = {
  low: { radius: 3, zombies: 120, pixelRatio: 1 },
  medium: { radius: 5, zombies: 250, pixelRatio: 1 },
  high: { radius: 7, zombies: 400, pixelRatio: 1.5 },
};
```

`radius` is in chunks, so the view distance is `radius × 100m`. `applyQuality()` sets the fog from it (`near = far × 0.3`), and the camera's far plane goes 300m past the fog so tall towers poke out of it.

## Debugging from the console

`main.js` ends with:

```js
window.zrt = { humans, animals, events, shows, flights, far, autoland: () => autoland, toggleAutoland, golf, CLUBS, satnav, teleportTo, begin, seat: () => seat, takeSeat, setZombieMode,
  // testing: fly from the airport nearest you to its destination i (on the house)
  fly: (i = 0) => { ... },
  flightCam: (m) => { flightCam = m; },
  saveGame, fireOnce, world, chunks, car, zombies, scene, camera, renderer, player, showGameOver, resurrect, shop, openShop: (s) => { nearShop = s; openShop(); },
  fleet, toggleVehicle, vehicleNearby, input, grenades, TAKEN, dragon, missions, turrets, compoundAt, openBoard, setFoot: (v) => { ... },
  ...
  settle: () => { ... },
  ...
  vehicleFire: () => { ... } };
```

`settle()` and `vehicleFire()` exist for tests (see [Testing](Testing)). So in the browser console you can ask the world anything, for example `zrt.world.describe(zrt.car.pos.x, zrt.car.pos.z)` or `zrt.world.siteAt(1200, -200)`, or check `zrt.renderer.info.render.calls` for the draw-call count.

## Related

- [World generation](World-Generation) - what `world.js` computes
- [Performance rules](Performance-Rules) - why the layering looks like this
