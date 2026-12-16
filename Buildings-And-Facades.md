# Buildings and facades

Towns are built lot by lot inside `buildBlock()` in `chunks.js`, and the buildings themselves are drawn by `buildings.js`. Every decision follows a rule a town planner would recognise. Randomness only picks between the options a rule allows.

![Dunbridge town centre: shops, flats and towers](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/city-chase.png)

## From a block to lots

Each 50m block is split into lots, and denser blocks are split less, so downtown gets big plots for towers:

```js
if (d < ZONE.CITY) { nx = 2; nz = 2; }
else if (d < ZONE.DOWNTOWN && rng() < 0.5) { if (rng() < 0.5) nx = 2; else nz = 2; }
```

Some lots stay empty (a park or a car park), less often the denser it is: `pEmpty = lerp(0.28, 0.04, ld)`. Car parks sometimes hold a pickup. And:

```js
// rule: nothing gets built on a plot the river runs through
if (world.wet((ax + bxx) / 2, (az + bzz) / 2, 6) || world.wet(ax, az, 2) || ...) continue;
```

## Height follows density

```js
// d^3 makes height explode only near a city core: d=1 gives 35-105 floors,
// d=0.5 gives 4-13, d=0.3 gives 1-3. The building type then follows from
// floors: >=25 skyscraper, >=6 office/apartments, >=2 shops, else houses.
export function floorsFor(d, r) {
  return clamp(Math.round(70 * d * d * d * (0.5 + r)), 1, 90);
}
```

The cube is what gives a real skyline: towers only appear near the centre, and it falls away quickly to low-rise. The per-plot random `r` gives a ×0.5 to ×1.5 spread, so neighbouring towers differ.

```js
if (floors >= 25) skyscraper(...);
else if (floors >= 6) office(...);
else if (ld >= ZONE.TOWN && floors >= 2) shop(...);
else house(...);
```

## The front door faces the road

Each lot picks which side is its front. It must be on the block's edge and have a road, and streets are preferred over highways:

```js
// Front door rule: face a side of the plot that's on the block edge
// AND has a road; prefer streets over highways.
const edges = [];
if (iz === 0) edges.push(['n', cn]);
if (iz === nz - 1) edges.push(['s', cs]);
if (ix === 0) edges.push(['w', cw]);
if (ix === nx - 1) edges.push(['e', ce]);
const roads = edges.filter(([, c]) => c > 2);
const streets = roads.filter(([, c]) => c < 9);
const choice = streets.length ? streets : roads.length ? roads : edges;
```

The `c` values are the clearances from `sideClearance()` (see [Chunks and streaming](Chunks-And-Streaming)): 2 means no road, a highway is over 9, a street is in between. The filter reads them as "is there a road" and "is it a street".

Then the building is slid inside its lot so the front wall sits a fixed distance from the road:

```js
// Rule: every building's front faces the road. Slide the footprint inside
// its plot so the front wall sits `setback` metres from the road-side edge.
export function snapFront(x0, z0, x1, z1, ax, az, bx, bz, front, setback) {
  let dx = 0, dz = 0;
  if (front === 'n') dz = (az + setback) - z0;
  else if (front === 's') dz = (bz - setback) - z1;
  else if (front === 'w') dx = (ax + setback) - x0;
  else dx = (bx - setback) - x1;
  return [x0 + dx, z0 + dz, x1 + dx, z1 + dz];
}
```

Without this, a building shrunk to 70% of its plot would float randomly within it, and the street frontage would look ragged.

## Six skyscraper silhouettes

```js
const STYLES = ['setback', 'setback', 'podium', 'podium', 'round', 'chamfer', 'deco', 'twin'];
```

Listing a style twice makes it twice as likely, a cheap weighted pick.

| Style | Shape |
|---|---|
| `setback` | 2-3 tiers, each inset from the one below (the classic New York zoning shape) |
| `podium` | A wide 3-5 floor base with a slim tower on it, square or chamfered |
| `round` | A 12-sided cylinder with an open crown ring |
| `chamfer` | Corners cut off, with a narrower upper section |
| `deco` | Art Deco: body, three gold stepped tiers, a pyramid and a spire with a red light |
| `twin` | Two towers joined by a sky bridge. Only on plots over 24m long; otherwise it falls back to `setback` |

Every shape is built from `section()` (a `prism` plus horizontal floor bands) and the footprint helpers in `geo.js`. Tops get `roofDetails()`: a helipad, a water tank on stilts, antennas with red lights, a billboard, or a plant room.

## Windows and doors: the rules

The comment block in `buildings.js` is the specification:

```
// The rules that keep it sane:
//  1. Windows sit on a grid: one per bay per floor, identical on a building.
//  2. They keep clear of corners and floor lines; a wall narrower than one
//     bay gets no windows at all.
//  3. The ground floor is special: doors (houses, flats, offices) or big
//     display windows (shops).
//  4. The front door faces the street and sits centred under its porch or
//     canopy.
//  5. Building type sets the window style: houses/shops get paned windows,
//     low flats plain windows, offices + tall flats ribbon glazing,
//     skyscrapers curtain-wall glass.
//  6. A few windows (~5%) are lit. It's the apocalypse: most are dark.
```

### Bays: why front walls always have an odd number

```js
// Split a wall into equal bays of roughly `bay` metres (rule 2).
// odd=true (front walls): always an odd number of bays, so there is a
// middle bay and the front door sits dead centre (rule 4).
function bays(len, bay, margin, odd = false) {
  let n = Math.floor((len - 2 * margin) / bay);
  if (odd && n % 2 === 0) n -= 1;
  if (n < 1) return null;
  return { n, w: (len - 2 * margin) / n, start: margin };
}
```

This one function holds three rules: the bays are equal (rule 1), the margins keep windows off the corners, a wall too narrow for one bay returns `null` and gets no windows (rule 2), and the odd count gives a centre bay for the door (rule 4). The bay width is then *stretched* (`w = usable / n`) so the windows fill the wall exactly, rather than leaving a gap at one end.

### Punched windows and ribbon glazing

```js
// Rule 1: a grid of identical windows
function punched(b, f, base, from, floors, fh, o, rng) {
  const g = bays(f.len, o.bay, o.margin ?? 0.8, o.odd);
  if (!g) return null;
  ...
      windowRect(b, f, uc - ww / 2, uc + ww / 2, y0, y1, o.col, o.panes, rng() < (o.lit ?? 0.05));
```

```js
// Rule 5: continuous ribbon glazing (offices, tall flats) - cheap on lines
function ribbon(b, f, base, from, floors, fh, bay, col) { ... }
```

Ribbon glazing is two long horizontal lines per floor plus the bay mullions. A grid of separate window rectangles is four lines each. On a 30-floor office that difference is thousands of lines, which is why tall buildings use ribbons (see [Performance rules](Performance-Rules)).

A lit window is a small face with `SURF.LIT`, which the [ground shader](Ground-Shader) draws as a warm glow.

### Walls as (origin, along, normal)

`boxFaces(x0, z0, x1, z1)` describes each of a box's four walls as an origin, an `along` direction and an outward normal. `fp(f, u, y, out)` turns "u metres along the wall, at height y, `out` metres in front of it" into a world point. Every facade function works in that wall-local frame, so a window rule is written once and works on all four sides.

## Gun shops

A gun shop is an ordinary `shop()` with a `gun` argument: the same building, but a red neon **GUNS** sign drawn with a little stroke font (`wallText`), a glowing door, and the door registered in the chunk's `out.shops` so you can walk in. One town-centre block in about seven gets one. See [Weapons and gun shops](Weapons-And-Gun-Shops), including the trap that makes wall text come out mirrored.

## Related

- [World generation](World-Generation) - where density comes from
- [Industrial sites](Industrial-Sites) - the same "rules first" approach for sites
