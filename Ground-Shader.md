# The ground shader

`src/ground.js` makes one `ShaderMaterial` that draws **every face in the world**: grass, sand, rock, snow, tarmac, four styles of pavement, industrial concrete, water, lit windows and plain black buildings. There are no image textures at all. Every pattern is maths on the pixel's world position.

Using one material for everything is what keeps a chunk to one face draw call. The shader decides what each pixel is from per-vertex surface weights.

## The surface encoding

Each face vertex carries `surf = [sand, rock, snow, w]` and `surf2 = concrete`. The values are set by `GeoBuilder` from the `SURF` constants in `geo.js`:

```js
export const SURF = {
  NONE: [0, 0, 0, 0],
  GRASS: [0, 0, 0, 1],
  ROCK: [0, 1, 0, 1],
  LIT: [-1, 0, 0, 0],     // glowing window pane
  WATER: [-2, 0, 0, 0],   // animated river surface
  CONCRETE: [0, 0, 0, 0, 1],   // slabbed concrete (aprons, pads, crawlerway)
};
```

| Value | Meaning |
|---|---|
| `w > 0` | natural ground; grass is whatever weight is left after sand, rock and snow |
| `w < 0` | paved town ground; the shader draws pavements by formula on the 50m grid |
| `w = 0` | black (buildings, roads, the car) |
| `x = -1` | lit window |
| `x = -2` | water |
| `surf2 > 0` | industrial concrete blended on top |

The terrain builder sets `w = natural * 2 - 1`, so `w` slides smoothly from +1 in the countryside to -1 in town. That is what makes the edge of a town fade from grass to paved ground instead of switching at a hard line.

### The sentinel trap

Values are **interpolated** across a triangle. If one vertex is water (`x = -2`) and another is grass (`x = 0`), the pixels between get `x = -1`... which is a lit window. Water and lit faces must never share a triangle with ordinary ground. Water gets its own quads at water level; windows are their own small faces. See [Code traps](Code-Traps).

## The main branch

```glsl
void main() {
  vec3 col = vec3(0.0);
  // derivatives taken once, up front (not inside branches)
  float aa = length(fwidth(vWorld.xz)) * 0.6;
  // natural ground stops exactly at the highway's white edge line (6m) -
  // except where there's no road: w > 1 marks ground at the coast, where
  // the highway has ended (otherwise its black band runs down a cliff)
  float noRoad = smoothstep(1.2, 1.8, vSurf.w);
  float natural = min(max(vSurf.w, 0.0), 1.0) * mix(smoothstep(6.0, 6.4, highwayDist(vWorld.xz)), 1.0, noRoad);
  ...
  float paved = max(-vSurf.w, 0.0);
  if (vSurf.x < -1.5) {
    // river
  } else if (vSurf.x < -0.5) {
    // lit window: warm glow
    col = vec3(1.0, 0.55, 0.16) * 0.6;
  } else if (paved > 0.001 && texOn > 0.5) {
    col = pavement(w, length(vWorld - cameraPosition), aa) * paved;
  } else if (natural > 0.001 && texOn > 0.5) {
    // ... grass / sand / rock / snow
  }
  // industrial concrete (site aprons, launch pads) blended on top
  ...
}
```

Two details worth copying:

- **`fwidth()` is taken once, at the top.** Derivatives inside branches are undefined on some GPUs. `aa` is roughly the size of one pixel in metres and is used to anti-alias every joint line.
- **The highway edge is per pixel.** The terrain is sampled every 5m, far too coarse for a crisp road edge. So the shader computes the distance to the nearest highway centre line itself and cuts the natural ground off at exactly 6m:

```glsl
// distance to the nearest highway centre line (highways every 800m)
float highwayDist(vec2 w) {
  vec2 d = abs(w - 800.0 * floor(w / 800.0 + 0.5));
  return min(d.x, d.y);
}
```

## Natural ground

Three octaves of value noise at different scales (about 20m patches, 2m clumps, fine grain) shade grass, sand, rock and snow, and the weights blend them:

```glsl
float ws = vSurf.x, wr = vSurf.y, wn = vSurf.z;
float wg = max(0.0, 1.0 - ws - wr - wn);
col = (grass * wg + sand * ws + rock * wr + snow * wn) * natural;
```

Sand gets wind ripples: `sin(p.x * 0.8 + p.y * 0.3 + m1 * 4.0)`, a sine wave wobbled by the clump noise so the ripples wander.

**Detail fades with distance.** `fine` and `mid` fall from 1 to 0 over 18-60m and 70-260m. Far away only the big patches are left, which stops distant ground shimmering as the camera moves.

## Pavements, entirely by formula

No pavement geometry exists. The shader knows streets run along every 50m grid line, how wide they are, and where kerbs curve:

```glsl
vec3 pavement(vec2 w, float dist, float aa) {
  float dx = lineD(w.x, 50.0), dz = lineD(w.y, 50.0);
  float hx = lineD(w.x, 800.0) < 25.0 ? 6.0 : 4.0;
  float hz = lineD(w.y, 800.0) < 25.0 ? 6.0 : 4.0;
  if (dx < hx || dz < hz) return vec3(0.0);          // tarmac stays black
  float px = dx - hx, pz = dz - hz;
  // rounded kerb at junctions: same radius rule as the kerb lines
  float R = (hx > 5.0 && hz > 5.0) ? 8.0 : (hx > 5.0 || hz > 5.0) ? 5.0 : 3.0;
  if (px < R && pz < R && length(vec2(R - px, R - pz)) > R) return vec3(0.0);
  if (px >= 3.0 && pz >= 3.0) return vec3(0.0);       // inside a plot
  ...
```

- `lineD(v, s)` is the distance to the nearest multiple of `s`, so `dx` is "metres from the nearest street".
- Highways are 6m half-width and streets 4m. The pavement is the next 3m.
- **The kerb radius matches the kerb lines** drawn by `cornerKerb()` in `chunks.js` (`cornerRadius()`): 8m where two highways meet, 5m where a highway meets a street, 3m between streets. If you change one, change both.

Then the pattern. Each 50m stretch of each street rolls one of four styles:

```glsl
float style = floor(hash(vec2(street, floor(q.x / 50.0)) + 0.37) * 4.0);
```

| Style | How it's drawn |
|---|---|
| Square slabs | `grout()` lines every 1.5m, each slab a slightly different shade |
| Brick, running bond | 0.5×0.25m bricks, every other row shifted half a brick |
| Cobbles | A 0.5m grid with each cobble's centre jittered by a hash |
| Concrete | 3m slabs with expansion joints and noise |

`q` is "pattern space": `q.x` runs along the street and `q.y` is the distance from the kerb. Inside a junction corner, `q.y` is measured from the curved kerb instead, so the kerb stones follow the curve. On top go kerb stones (a lighter 0.3m strip, jointed every metre), grime, and the odd dark red stain.

### Keeping numbers small

```glsl
vec2 w = mod(vWorld.xz, 4000.0);    // 4000 = multiple of 50 and 800
```

32-bit floats at 50km from the origin can't resolve a 1.5cm grout line. Wrapping with `mod()` keeps the numbers small, and 4000 is chosen as a multiple of both the street and highway spacing, so the wrap is invisible.

## Water

```glsl
// river: two layers of drifting ripples, sparkles up close, and a
// sky-coloured sheen at grazing angles (a cheap fresnel)
float r1 = vnoise(p * 0.12 + vec2(time * 0.22, time * 0.09));
float r2 = vnoise(p * 0.55 - vec2(time * 0.35, time * 0.18));
col = vec3(0.004, 0.022, 0.06) * (0.7 + 0.6 * r1);
col += vec3(0.05, 0.12, 0.2) * smoothstep(0.72, 0.95, r2) * fine;
vec3 view = normalize(cameraPosition - vWorld);
float fres = pow(1.0 - clamp(view.y, 0.0, 1.0), 4.0);
col = mix(col, vec3(0.05, 0.11, 0.22), fres * 0.6);
```

Two noise layers drift in different directions at different speeds, which reads as moving water. The `time` uniform is shared by both face materials and set once per frame in `main.js`.

## Decals and polygon offset

```js
// decal: true -> no polygon offset, so runways/pads drawn 10cm above the
// ground always win against the (pushed-back) ground faces underneath.
export function createGroundMaterial({ decal = false, shareUniforms = null, fade = false } = {}) {
  const mat = new THREE.ShaderMaterial({
    ...
    polygonOffset: !decal, polygonOffsetFactor: 1, polygonOffsetUnits: 1,
```

Normal faces are pushed slightly back in the depth buffer, so the wireframe lines drawn exactly on them always show (no z-fighting). Decals skip the offset, so a runway 10cm above the ground always wins over the ground underneath, even far away where 10cm is less than the depth buffer can resolve.

## The G key

`texOn` turns every procedural texture off (the original flat black look); the G key flips it and the choice is remembered in `localStorage` (`zrt-ground`). It's a uniform, so the switch is free.

## Related

- [Chunks and streaming](Chunks-And-Streaming) - where surfaces are set
- [Code traps](Code-Traps) - the sentinel interpolation trap
- [Close-up detail](Close-Up-Detail) - the `fade` option (dithered faces) and the detail line material
