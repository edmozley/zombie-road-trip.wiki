# Close-up detail

Town and city buildings get much finer as you get near:

- **Towers:** mullions, floor lines and lit offices.
- **Office blocks:** finer glazing.
- **Flats:** balconies with balusters, plants and air-conditioning units.
- **Shops:** striped awnings, fire escapes and blade signs.
- **Houses:** sills, lintels, shutters, roof tiles, gutters and aerials.

The brief was "much more geometry up close, but no popping, even whizzing round a corner in a car".

| Detail off | Detail on |
|---|---|
| ![Detail off](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/detail-off.png) | ![Detail on](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/detail-on.png) |

![Fading in as you approach (distances approximate)](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/detail-fade.png)

## Why it doesn't pop

Popping comes from *swapping* a model for another. This never swaps:

```js
// The close-up detail layer for town and city buildings.
//
// Every building records what it is while its chunk is built (buildings.js:
// `record`) - its footprint, floors, colour, which wall faces the street.
// This file turns those records into extra geometry, but only for chunks
// near you (ChunkManager.updateDetail), and that geometry fades in with
// distance (ground.js: dithered faces, alpha lines). Rules:
//  - detail is only ever ADDED: the building you saw from afar is still
//    there, untouched, so nothing changes shape as you get close - things
//    just grow finer
//  - it's worked out from the same numbers as the building (the same window
//    bay grid, the same seed), so frames sit exactly round the windows and
//    you see the same balconies and fire escapes every time you come back
//  - it fades in between fadeFar and fadeNear (about 170 and 110 m on
//    medium), so even at speed it grows in over a couple of seconds
```

Three things make it work:

1. **Add-only.** The base chunk is untouched. Detail is a second mesh in the same chunk group.
2. **Fade by distance, not by time.** It depends only on how far the camera is, so turning the camera can't make anything appear.
3. **Built well ahead.** On Medium, detail is built for chunks within 240 m but only starts to show at 170 m. At 75 m/s that's about a second's warning, and building takes a few milliseconds.

## Recording: buildings describe themselves

Re-running a block's layout to find its windows would be slow and fragile. Instead each building leaves a small record while its chunk is built:

```js
// Close-up detail (detail.js): each building records what it is - footprint,
// floors, colour, where its windows go - and the detail layer is built from
// these records only for chunks near you. REC is the chunk's out.detail
// while that chunk is being built.
let REC = null;
const record = (o) => { if (REC) REC.push(o); };
// chunks.js points this at the chunk being built, and clears it afterwards
export function detailTarget(list) { REC = list; }
```

`buildChunk` points it at the chunk's list and clears it afterwards. The records are things like `{ t: 'office', x0, z0, x1, z1, base, floors, col, front, apt }`, or one per tower section with its footprint polygon.

## Building it: the same grid as the building

Frames have to sit exactly round the windows the base drew. So `detail.js` uses the same bay arithmetic as `buildings.js`:

```js
// the same odd/even bay grid the buildings use (so detail lines up with them)
function bays(len, bay, margin, odd = false) {
  let n = Math.floor((len - 2 * margin) / bay);
  if (odd && n % 2 === 0) n -= 1;
  if (n < 1) return null;
  return { n, w: (len - 2 * margin) / n, start: margin };
}
```

A tower section, for example: a mullion every ~1.6 m on each face of its footprint, a line at each floor, and a few lit offices:

```js
// A section of a skyscraper: a mullion every ~1.6 m, a line at every floor
// slab, and here and there a lit office
function sec(b, r, rnd) {
```

Randomness (which balconies have plants, which offices are lit) comes from a seed made from the building's position, so it's the same every time you come back.

## Fading

Detail **faces** use the ground material with a `fade` option: an ordered (Bayer) dither discards a growing share of pixels with distance. There's no transparency, so there's nothing to sort:

```js
// 4x4 ordered dither threshold, 0..1
float bayer2(vec2 a) { a = floor(a); return fract(a.x / 2.0 + a.y * a.y * 0.75); }
float bayer4(vec2 a) { return bayer2(0.5 * a) * 0.25 + bayer2(a); }
```

Detail **lines** use their own material, with alpha worked out *per pixel* from the distance. That way a 200 m tower mullion fades correctly along its length, rather than taking one fade value from its two ends:

```js
// The detail layer's lines: vertex colours like every other line, faded by
// distance per pixel (so a tall tower's mullion fades along its length),
// sharing the fade distances with the detail faces.
export function createDetailLineMaterial(shared) {
```

Both read the same `fadeNear` / `fadeFar` uniforms, set from the quality level.

## Streaming it

```js
// Detail distances per quality (metres from the camera): fully drawn
// inside `near`, gone beyond `far`, built for chunks within `build` of
// you - well before they start to fade in, so there's always time
setDetail(level) {
  const D = { off: null, low: null, medium: { near: 110, far: 170, build: 240 }, high: { near: 150, far: 230, build: 310 } }[level] ?? null;
  this.detail = D;
  if (D) { this.faceMat.uniforms.fadeNear.value = D.near; this.faceMat.uniforms.fadeFar.value = D.far; }
  else for (const ch of this.chunks.values()) this.dropDetail(ch);
}
```

```js
// Build detail for chunks coming near (nearest first, within a time
// budget - but always the nearest one if it's about to fade in), and
// free it for chunks left well behind
updateDetail(px, pz, budgetMs = 3) {
  if (!this.detail) return;
  const { build, far } = this.detail, want = [];
  for (const ch of this.chunks.values()) {
    if (!ch.detail || !ch.detail.length) continue;
    // distance to the nearest point of the chunk
    const x0 = ch.cx * CHUNK, z0 = ch.cz * CHUNK;
    const dx = Math.max(x0 - px, 0, px - x0 - CHUNK), dz = Math.max(z0 - pz, 0, pz - z0 - CHUNK), d = Math.hypot(dx, dz);
    if (d < build && !ch.detailObjs) want.push([d, ch]);
    else if (d > build + 80 && ch.detailObjs) this.dropDetail(ch);
  }
  want.sort((a, b) => a[0] - b[0]);
  const t0 = performance.now();
  for (const [d, ch] of want) {
    if (performance.now() - t0 > budgetMs && d > far - 20) break;
    this.addDetail(ch);
  }
}
```

`main.js` gives it whatever time loading left of about 7 ms, but anything about to fade in is always built. Detail for a chunk left more than 80 m behind the build distance is freed.

**TRAP:** taking a parked vehicle rebuilds its chunk (`rebuildAt`). The rebuild must re-add the detail at once, or it vanishes for a frame, which is a pop.

## Tested

- **Pop test** (`ChunkManager` frame by frame at 60 fps, driving north up the highway through Dunbridge, then a hard 90 degree turn east). In every frame, the test counted chunks inside the fade-in distance that had no detail yet:

| Quality | Speed | Frames | Chunks inside the fade-in distance without detail | Worst frame |
|---|---|---|---|---|
| Medium | 48 m/s | 2,942 | 0 | 10.3 ms |
| Medium | 75 m/s | 1,860 | 0 | 9.8 ms |
| High | 75 m/s | 1,860 | 0 | 7.6 ms |

  The worst frame is chunk loading plus detail in one frame; the budget split in `main.js` came after this.
- **Cost:** in 25 downtown chunks, detail adds 196,000 lines to the base's 101,000 (about 3x near you) and 35,000 triangles. The worst detail build for one chunk was 4.1 ms.
- `?detail=0` turns it off, for before/after comparisons.

## Related

- [Buildings and facades](Buildings-And-Facades) - the bay grid and the window rules the detail follows
- [Chunks and streaming](Chunks-And-Streaming) - the time-budgeted `ChunkManager`
- [The ground shader](Ground-Shader) - the shared face material
- [Performance rules](Performance-Rules)
