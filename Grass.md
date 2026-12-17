# Grass

Ed (17 Dec) sent an `InstancedMesh` of 100,000 grass planes scattered over 500 m and asked: "can we draw grass like this or is our world so big that it will just completely break the compute". The world's size doesn't matter if the grass is only ever round you: a patch that follows you, the same blades re-used, in one draw call.

| | |
| --- | --- |
| ![Wireframe blades](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/grass-lines.png) | ![Solid blades](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/grass-solid.png) |
| Tried: glowing wireframe blades | Chosen (Ed): solid blades in the colours of the ground |
| ![At night](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/grass-night.png) | |
| At night it dims with everything else, stopping at the road | |

All of it is [`src/grass.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/grass.js).

```js
// Rules:
//  - the ground round you is cut into GRASS.cell-metre cells; the cells
//    within the radius each get their blades, from (seed, cell) - the same
//    grass every time you come back
//  - a cell has a fixed slot in one instanced buffer (its column and row,
//    wrapped round the grid), so moving only rewrites the cells that came
//    into range - never the lot
//  - blades grow on grass only: not on roads, pavements or in towns, not on
//    the snow, sand or desert, not in water or on a site's levelled ground,
//    not inside anything solid
//  - the height under a blade is blended from its cell's corners (4 height
//    lookups a cell, not one a blade); the terrain mesh is 5 m triangles, so
//    the two agree to a few centimetres on grassy ground
//  - solid blades in the colours of the ground (Ed chose them over glowing
//    wireframe ones, 17 Dec: wireframe was too bright against the ground)
//  - the shader puts each blade in place, turns and sizes it, and sways it
//    in the wind; the scene's fog applies as to everything else
//  - quality: none at Low, a smaller patch at Medium
```

```js
export const GRASS = {
  cell: 8,                                         // metres a side
  radius: { low: 0, medium: 45, high: 70 },        // how far round you it grows
  density: { medium: 4, high: 5.5 },               // blades a square metre (on full grass)
  max: 520,                                        // blades a cell can hold (its slot's size)
  height: 0.55,                                    // a blade's height before its random scale (m)
  wind: 0.09,                                      // how far the tips sway (m)
  bright: { day: 1, dusk: 0.75, night: 0.35 },
};
```

## Slots: moving rewrites only what's new

The ground round you is cut into 8 m cells. Each cell has a fixed slot in one instanced buffer - its column and row wrapped round a grid a little bigger than the patch - so when you move, a cell coming into range takes the slot of the one that just left on the far side, and only that slot is rewritten and uploaded:

```js
touch(slot) {
  this.aPos.addUpdateRange(slot * GRASS.max * 4, GRASS.max * 4);
  this.aAng.addUpdateRange(slot * GRASS.max, GRASS.max);
  this.dirty = true;
}
```

The whole buffer is several megabytes (`GRASS.max` blades a slot); uploading it every frame while driving would cost more than drawing it. A slot whose cell has gone out of range is emptied (`clear`), so nothing is left behind.

## Where it grows

```js
grassy(x, z, h) {
  const w = this.world;
  if (w.density(x, z) >= ZONE.SUBURB * 0.6) return 0;                 // towns are paved
  if (h > SNOW[0] - 8) return 0;                                       // the snow
  const c = w.coast(x, z);
  if (c < 170) return 0;                                               // the beach and the sea
  const b = w.biome(x, z);
  if (b.desert > 0.4) return 0;
  const X0 = Math.round(x / HIGHWAY) * HIGHWAY, Z0 = Math.round(z / HIGHWAY) * HIGHWAY;
  if (Math.abs(x - X0) < HIGHWAY_HALF + PAVEMENT || Math.abs(z - Z0) < HIGHWAY_HALF + PAVEMENT) return 0;   // highways
  if (w.wet(x, z, 3)) return 0;
  const s = w.siteAt(x, z);
  if (s && s.paved && w.siteOutside(s, x, z) < 8) return 0;            // a site's concrete
  return (1 - b.desert * 1.5) * (0.55 + 0.45 * smoothstep(-0.3, 0.5, w.nDetail(x * 0.03, z * 0.03)));   // patchy
}
```

Plus nothing inside anything solid (`chunks.blocked`, per blade). The height under a blade is blended from its cell's four corners: 4 height lookups a cell rather than one a blade.

## The shader

The blades are placed, turned, sized and swayed in the vertex shader (`onBeforeCompile` on a `MeshBasicMaterial`, so the scene's fog still applies). TRAP: `frustumCulled = false` - the geometry's own bounds are one blade at the origin, so three.js would cull the whole patch.

Related: [Ground shader](Ground-Shader) · [Performance rules](Performance-Rules) · [Mountains and skiing](Mountains-And-Skiing)
