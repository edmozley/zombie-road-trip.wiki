# Code traps

Things a confident edit is most likely to break. Each has bitten, or nearly bitten, already.

## 1. Using the wrong height layer

There are four height functions (see [World generation](World-Generation)). The trap is picking the wrong one:

- **The terrain mesh uses `ground()`**, not `height()`. If it used `height()`, the ground would rise up to meet every bridge deck and the river would be filled in under it.
- **Anything you stand or drive on uses `height()`.** Using `ground()` for the car or a zombie puts them in the riverbed under a bridge.
- **Site planning uses `baseHeight()` and `river()`**, never `graded()`, `ground()` or `height()`. See the next trap.

## 2. Recursing through `siteForCell`

```js
this.sites.set(key, null);            // guard: planning must never recurse
s = this.planSite(i, j);
```

`graded()` levels industrial sites, so it calls `siteAt()`. If site planning called `graded()`, it would ask for the site it is in the middle of planning. The guard writes `null` first so that can't loop forever, but the site would then be planned against ground that ignores itself. **Don't remove the guard, and don't call `graded`, `ground` or `height` from `planSite` or `siteOk`.**

## 3. Interpolating across a surface sentinel

The [ground shader](Ground-Shader) reads special values from the per-vertex surface: `x = -1` is a lit window, `x = -2` is water. Values are interpolated across a triangle, so a triangle with one water vertex (-2) and one grass vertex (0) has a band of -1 in between, drawn as a glowing window. **Never put a water or lit vertex in the same face as ordinary ground.** Water gets its own quads at water level for exactly this reason.

## 4. `Math.random()` in world generation

Anything in the world must come from `rand2`, `hash32` or `mulberry32` seeded by position. One `Math.random()` in a chunk builder means a chunk looks different every time it is rebuilt: drive away, come back, and the town has changed. `Math.random()` is fine for zombies, tracers and other effects.

## 5. Seeding by chunk instead of by thing

Seed from the thing's own coordinates: a block from `(bx, bz)`, a site from `(i, j)`. If you seed a block from its chunk and loop through blocks in a different order, or a block ends up built by a different chunk, its random sequence changes. Blocks and sites are seeded by their own coordinates so they come out the same however they're reached.

## 6. A site item drawn by more than one chunk

Site items are **drawn** only by the chunk containing their anchor point, but their **colliders** go into every chunk they overlap (see [Industrial sites](Industrial-Sites)). If you draw something in every chunk it touches, it appears several times on top of itself. If you only put a big collider in its anchor chunk, you can drive through the parts in other chunks. Long lines go through `T.line`, which splits them so each piece belongs to one chunk.

## 7. Removing the collider stamp

`collidersNear` marks each collider it returns with a stamp so a collider copied into several chunks is returned once. Without it, the car is pushed out of the same wall two or three times in one frame and is flung away from it.

## 8. A kerb radius changed in one place only

Junction kerbs are drawn twice: as lines by `cornerKerb()` in `chunks.js` (`cornerRadius()`: 8, 5 or 3m) and as the pavement edge by the ground shader (the same 8, 5, 3 rule in GLSL). Change one and the kerb line and the paving no longer meet.

## 9. Mod values that don't divide the grids

The shader wraps world coordinates to keep floats precise: `mod(vWorld.xz, 4000.0)` for pavements, because 4000 is a multiple of both 50 (streets) and 800 (highways). Pick a wrap that isn't, and every 4km there's a visible seam where the pattern jumps.

## 10. Testing with a stale cache

With Apache's `headers_module` off, a browser can keep old JavaScript modules. A reused headless profile once showed a "teleport" bug that was really old code running. **Use a fresh profile for every headless run**, and Ctrl+F5 in a normal browser after pulling changes. See [Testing](Testing).

## 11. Heading grows to the left

`forward = (sin h, cos h)`, and the car's and player's local +x is their **left**. So turning right means *decreasing* the heading: mouse look does `heading -= movementX * sens`, and the right-hand vector is `(-cos h, sin h)`. The driver's door is on that side, because it's a UK right-hand-drive car. Get the sign wrong and the mouse turns the wrong way, or you climb out of the passenger door.

## 12. Text on a wall comes out mirrored

A wall's `along` direction (from `boxFaces`) runs to the **left** of someone standing in front of it. Lay letters out with `u` increasing and every sign reads backwards. `wallText` in `buildings.js` lays them out with `u` decreasing. See [Weapons and gun shops](Weapons-And-Gun-Shops).

## 13. Hooks set before the thing exists

`main.js` declares `let chunks = null, zombies = null;` and creates them further down. Anything that sets a property on them (`zombies.onKill = ...`) has to come after they're created, or the game throws before the first frame.

## 14. Saving during a wipe

Wiping the save and reloading the page fires `pagehide`, and the page-hide handler saves. Without the `wiping` flag, Forget and Restart would save your kit straight back the instant they deleted it.

## 15. "Close enough" to the ground while falling fast

`onGround` is also set when a vehicle is within 5 cm of the ground. A helicopter falling at 40 m/s once stopped 4 cm short in one frame, was counted as landed, and the crash was never felt. In `fly()` "within 5 cm" only counts when it isn't falling fast (`this.vy > -1`). Any new vertical motion should do the same.

## 16. Drawing from the block's rng adds randomness everywhere after it

`buildBlock` makes one sequential `rng` per block. Anything new that calls `rng()` shifts every number drawn after it, so the buildings, trees and pickups later in that block all change. That's why the car park bays and petrol pumps use `rand2(...)` on their own position instead: adding cars didn't move a single building. Keep new placement rules on their own hash.

## 17. A vehicle item in a site must skip the ordinary path

`buildSiteChunk` draws an item and pushes its colliders for every chunk it overlaps. Vehicle items `continue` before that, because their collider comes from `bakeVehicle` and must disappear when the vehicle is taken. Let one fall through and a stolen tank leaves an invisible wall behind.

## 18. The camera can be a long way behind

The cameras glide towards where they should be. That's fine frame to frame, but after a jump in position (bailing out 60 m up, taking a vehicle across the airfield) a glide is a long swoop through the scenery. Both cameras cut instead when they're far behind (15 m on foot, 60 m in a vehicle). In headless tests it's worse: with 3 frames the camera never arrives, so use `zrt.settle()`.

## 19. Sitting on a roof is not "inside" it

Helicopters land on roofs (`floorAt`). Their collision check used to skip a box only when `pos.y > c.top` - and a helicopter sitting *exactly* on the roof isn't above it, so every frame it was pushed out sideways off the edge. The check is `pos.y > c.top - 0.05` now. Anything else that stands on roofs needs the same allowance (the player's uses `c.top - 0.3`).

## 20. Compounds are solid to zombies, not to grenades

A compound's whole walled area is "blocked" - but only when zombies ask (`blocked(x, z, true)`). Make it blocked for everyone and a grenade thrown or a shell fired inside a compound bounces off thin air. Any new caller of `blocked` should decide which it is.

## 21. Not every kill is yours

`zombies.hit()` pays you and counts towards your score. The compound turrets pass `yours = false`; anything else that kills zombies on the world's behalf (not yours) must do the same, or parking next to a compound becomes a money farm.

## 22. A windowed smoothing has edges

The railway's deck height was first smoothed per point over a window. Twice it produced a sudden step: once from a "right under it" term that copied every step in the road, once from a high point entering the window's edge. Any profile that has to be smooth should be computed along the whole line at once (forward and backward passes, running sums) - see [Railways](Railways#the-height-of-the-track). The TRAP comment in `rail.js` marks it.

## 23. Colliders belong to the chunk they stand in

Collision lookups only search chunks within ~8 m. Register a collider from a chunk 14 m away and nothing ever finds it: that's how, for a while, every railway pillar, lift tower and platform was a ghost you could drive through (the railway had moved beside the road but was still built by the road's chunk). Long things (a 132 m platform, steps 92 m from a station's middle) must be registered piece by piece by the chunk each piece is in. Test solidity by bumping into things, not by reading the chunk's collider list. See [Railways](Railways#which-chunk-builds-it).

## 24. Stairs need two floor rules

A step is narrower than the 3 m `floorAt` minimum, so steps are marked `floor`. And with steep risers the step after next is inside your body's width and over 0.6 m up, so on a staircase (`stair`) floors up to 1 m above you aren't walls. Miss either and you stand at the bottom of the stairs forever.

## 25. Everything asks coast()

Every height lookup now asks how far it is from the sea, thousands of times a chunk. The first version doubled chunk build time by building string keys to find nine continents per call. Keep `coast()` cheap (nearby continents to hand, distance-only rejection, no noise deep inland), and measure calls per chunk before adding anything to it. See [The sea and the coast](The-Sea-And-Coast#coastx-z-metres-inland).

## 26. Heights moved up 18 m

The land sits `LAND_LIFT` above sea level now. Any absolute height (the tree line, where rock and snow start, anything placed at a fixed y) has to allow for it, or the trees stop growing on gentle hills.

## 27. A new site type must not move the old ones

Every cell's site comes from one roll. Add a type to the weighted pick and many cells roll differently, so airports and bases players know would move. Estates take only the slice of the roll that used to mean "no site" (`first > 0.45 && first <= 0.6`); the test compares every cell against the previous commit's `world.js`. See [Estates and farms](Estates-And-Farms#where-the-leftover-part-of-the-roll).

## 28. farmAt must agree with buildBlock

A field knows it's next to a farm by repeating `buildBlock`'s farm tests for its neighbours (`farmAt` in `chunks.js`). Add a condition to the farm branch and not to `farmAt`, and fields ring farms that aren't there. The neighbour can also be in the next highway cell, so ask for its own site.

## 29. Fit before the contest

When one chunk wins a hash contest among its neighbours, check the spot fits *before* it enters, not after. A winner that then fails (too steep, too near a road) leaves its whole neighbourhood empty: the first forts came out at 2 in a 28 km square. See [Forts and naval bases](Forts-And-Naval-Bases#fit-first-then-the-contest).

## 30. Things above the ground need their own height

`bakeVehicle` and `fx.addChunk` put vehicles and pickups at `world.height()`. On a carrier deck or a reclaimed platform that's the seabed. Give the record a `deck` (vehicle) or `y` (pickup).

## 31. Detail is add-only, and rebuilds keep it

The close-up detail layer never replaces base geometry; change the base and the detail must follow (it shares the bay grid). And `rebuildAt` must re-add a chunk's detail at once or it blinks out for a frame. See [Close-up detail](Close-Up-Detail).

## 32. A capital must have room

Choosing the city nearest a country's middle put every foreign capital on the mountain spine, where no district fits. Choose the nearest city that *fits* (`capitalOf`). And describe() checks a government district before the city zone, or the mall reads "city centre".

## 33. Known gaps (not bugs yet, but they will be)

From [docs/ROADMAP.md](https://github.com/edmozley/zombie-road-trip/blob/main/docs/ROADMAP.md):

- **Grenade blasts ignore walls**, by choice: a grenade round a corner still gets everyone round it.
- **Zombies only check their own chunk's colliders** (`ChunkManager.blocked`), so they can walk through a wreck or prop that pokes over a chunk edge.
- **Street lamps have no colliders**, so you drive through them.
- **Town streets dead-end at rivers**: only highways get bridges, by design for now.
- **In the cockpit view**, the dashboard HUD covers the bottom of the steering wheel.
- **Parked vehicle colliders are world-axis boxes**, so a vehicle parked at an angle is a little bigger to bump into than it looks.
- **Farm animals have no colliders** and can't be hurt; the estate pool is only a decal.

## A site's colliders are made outside its draw callback (16 Dec)

`T.at(u, v, draw, cols)` stores `draw` and runs it later, when the chunk is built. Anything the callback pushes into a list that was handed to `T.add` straight after arrives too late: the list was empty when it was added. The mansion's portico did exactly that, so its steps and columns had no colliders and you walked through them (and through the capitols' porticos, built by the same code). Make colliders before the drawing is stored, as `porticoCols` in `mansion.js` now does. See [Estates and farms](Estates-And-Farms#the-house-mansionjs).

## The saved vehicle must fit the starting road (16 Dec)

A visit starts on the highway in the vehicle you were last in. A boat, a fighter jet or a golf cart there made no sense, so `ROAD_START` in `main.js` turns those into the car. See [Vehicles and helicopters](Vehicles-And-Helicopters).

## Flights and fast jets (16 Dec)

- **A reversing sample takes its heading from the way it came** (`measure()` in `flights.js`), or the pushback's cusp spins the plane round for a frame. See [Flights](Flights).
- **The airport's free middle stand still makes its two `rnd()` calls**, or every helicopter after it changes.
- **Smoothing counts samples, not metres:** keep a path's samples evenly spaced (autoland's curve and final are one resampled line), and let the ground-clearance height win after smoothing, or it dips into hilltops.
- **The jet's chase camera smooths its offset, not its position:** at 400 m/s a lagging camera falls hundreds of metres behind.
- **The far view's hole follows the streaming centre, not the camera:** on an airliner at cruise nothing streams, and a camera-centred hole would open onto nothing.
- **The far view's fog stops short of its tiles** (`FAR.fog` 11.5 km, tiles 13 km), or their edge shows against the sky.
- **The far view draws only what's there** (16 Dec): no lattice of plain grid lines - from an airliner that was all you saw between towns and across the sea. Its slots are sized from measured use (bigger ones crashed a GPU process), its colours are four bytes (never three: Windows' GPUs convert those), and what stands up has its own, bigger hole so it can't poke up beside the real buildings.
- **A local `far` shadowed the far view in `applyQuality`** (it was the fog distance): it's `fogFar` now. Name locals so they can't hide a module-level object.
- See [Flights](Flights) and [Fast jets](Fast-Jets).
- **Hidden steps tip cars over** (16 Dec, Ed: "looks flat but seems to tip up my vehicle"): the car's tilt is `world.height` 1 m either side, so any jump in the ground shows as a car on its side, even where the road is drawn flat. Three were found by scanning a capital's streets for >0.5 m jumps over 2 m:
  - a flat site's platform eases out over 45 m, but `siteAt` only finds the site of the point's own 800 m cell: an arena or government district on a cell line ended in a 2-3 m step. `graded()` now looks in the neighbouring cells near an edge (safe: site planning only reads `baseHeight`).
  - a river dwindling into a town centre stopped dead (null) while its channel was still 3-4 m deep: `ground()` fades the channel out before `RIVER_MIN`.
  - `shore()` switched where the land takes over on `k > 0.5`: now a smooth blend.
- **Roads end at a mountain range like at the coast** (`world.roadEnds`): the chunk builder's highway loop, the ground shader's road band (w = 2), petrol stations, traffic and railway planning all ask it. Add something that lives on highways and it must ask too. See [Mountains and skiing](Mountains-And-Skiing).
- **How far you see is measured from the lowlands** (`LOWLAND`), not the ground under you: on a summit the ground is a couple of metres down, and the terrace would have been street level.
- **A ski lift's top station never goes behind the hotel** - the cable crossed the terrace's view; and the hotel is squared to the grid (colliders are boxes).
- **The far view sinks deeper in a range** (`FAR.rangeSink`): its 200 m samples miss the ridges, and the coarse surface poked through the real mountain.
- **Farms and the fields round them ask the same `farmland` rule** (chunks.js): fields are placed next to wherever a farm would be, and once surrounded farms the snow rule had already removed - fenced crops high on a mountain.
- **Anything drawn on the snow to guide you must be well ahead or on the HUD:** over the shoulder, the snow 5-14 m ahead is behind your own body on screen; the 5 m terrain grid also bulges over `world.height` on curved slopes (lift things 0.9 m).
- **A friendly dragon is no target:** lock-on asks `dragon.target`, never `dragon.alive`.
- **An arena gate's wall face is cut to the vault** (`cutFace`): draw it whole again and the tunnel is a black wall you can drive through. See [Amphitheatres](Amphitheatres).
- **Traffic gives way to whoever is nearest the middle of the junction** (16 Dec), never "to the right": four cars at a crossroads would each wait for the next forever. Any fixed tie-break order will do.
- **Overhead airliners are drawn nearer than they are,** scaled down to match, in their own buffers with fog off: at street level the fog and the camera's far plane are both under 1 km and would hide them.
- **Driveway cars use their own hash** (`rand2(..., 63/64)`), never the block's rng: drawing from it would move every later house. See [Traffic and the sky](Traffic-And-The-Sky).

