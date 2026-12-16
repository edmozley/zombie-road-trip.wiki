# Performance rules

**The hard constraint:** the game must run at about 60fps on an ordinary i7 laptop with integrated Intel graphics, because other people will play it. Every feature has to fit inside the rules below. If a new idea breaks one, it needs a different design, not an exception.

## The rules

| Rule | Where it's enforced | Why |
|---|---|---|
| **One merged geometry per chunk:** at most 3 draw calls (faces, decals, lines) | `GeoBuilder`, `ChunkManager.load` | Integrated GPUs choke on draw calls long before they run out of triangles. A city with a mesh per building would be thousands of calls |
| **Never add a per-object mesh** for something in the world | Code review | Same reason. A new prop goes into the chunk's `GeoBuilder` |
| **One dynamic buffer for everything that moves** | `zombies.js`, `fx.js` | 400 zombies = 1 call. Tracers, pickups, rotors, radar, steam and the beacon = 1 call |
| **Chunk build under about 8ms** (currently 5-6ms) | The `[zrt]` log at spawn | Streaming spends a 5ms budget per frame. A chunk that takes 20ms causes a visible hitch every time one is built |
| **The world is deterministic** | `rand2`, `hash32`, `mulberry32` | Chunks can be thrown away freely and rebuilt identically, so memory stays flat however far you drive |

With quality on medium (radius 5) about 95 chunks are loaded (a circle of radius 5.5 chunks), so a typical frame is up to roughly 95 × 3 + 2 draw calls, plus the sky and the car. You can check it live: `zrt.renderer.info.render.calls` in the console.

## The tricks that keep inside them

**Fog hides the streaming edge.** The fog ends just inside the loaded radius, so chunks being built at the edge are never seen popping in.

**Black faces instead of hidden-line removal.** Every solid thing has black faces, and the depth buffer does the hiding. That's free on the GPU, where working out which lines are hidden on the CPU would not be.

**Procedural textures cost no memory.** The [ground shader](Ground-Shader) has no image files, so there's no texture memory or download, and the patterns tile seamlessly across chunks.

**Detail fades with distance.** Fine shader detail fades out over tens of metres, which also stops shimmering.

**Solid things that move share one face buffer.** Trains need faces so you can't see through them; they all go into one dynamic face buffer in `fx.js`, next to the line buffer - one more draw call however many trains are in view.

**Parked vehicles are scenery until you take one.** A military base parks about 50 vehicles; as meshes that would be 100 draw calls. They're baked into the chunk's merged geometry instead, and taking one rebuilds just that chunk without it (about 2 ms, once). The vehicles you leave behind share one small mesh, rebuilt only when that list changes. See [Vehicles and helicopters](Vehicles-And-Helicopters#parked-vehicles-cost-nothing).

**Lines are cheaper than windows.** Tall buildings use ribbon glazing (two lines per floor plus mullions) rather than a grid of separate window rectangles (four lines each). See [Buildings and facades](Buildings-And-Facades).

**Cache per settlement and site, not per point.** `settlementAt` and `siteForCell` cache in a `Map`, including `null`. Per-point functions like `height()` are not cached: they're called from too many places with too many different points for a cache to pay off.

**Quick rejects first.** `riverRaw` throws out almost every point in the world after one noise call (`|n| > 0.07`), before working out a gradient that needs two more.

**Expensive work, less often.** Far zombies look up their height one frame in four, staggered so the cost is even across frames.

**No garbage in the hot path.** `collidersNear` fills a reused array, the zombie and effects buffers are allocated once, and scratch `Vector3`s in `main.js` (`_fwd`, `_eye`, `_look`) are module-level. Garbage collection pauses are the classic cause of a stutter every few seconds.

**`dt` is capped** at 50ms, so a slow frame can't make the car tunnel through a wall.

## Known pressure points

From [docs/ROADMAP.md](https://github.com/edmozley/zombie-road-trip/blob/main/docs/ROADMAP.md):

- **Windows add a lot of lines** in dense cities. If FPS drops downtown, add a distance limit for windows.
- **Startup hitch:** the first NEARBY scan plans sites for about 225 cells, a one-off cost of tens of milliseconds.

## Measuring

Only real hardware tells you about FPS. Headless Chrome renders with SwiftShader (software), so its frame rate means nothing. What headless *can* tell you is the chunk build time, from the console at spawn:

```
[zrt] 177 chunks ready in 300ms (1.7ms per chunk)
```

That number is comparable between runs on the same machine. If a change pushes the per-chunk time up noticeably, find out why before shipping it. See [Testing](Testing).

## Related

- [Architecture](Architecture)
- [Chunks and streaming](Chunks-And-Streaming)
