# Government districts

Every country has a capital, and every capital has a government district built for scale: a 750 m axis in the spirit of Capitol Hill, the Mall in London and the Champs-Élysées. Each country builds it in its own architecture.

| | |
|---|---|
| ![Gothic Revival: Dunbridge, at home](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-gothic.png) | ![Neoclassical](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-neoclassical.png) |
| ![Brutalist](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-brutalist.png) | ![Art Deco](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-deco.png) |
| ![Modernist](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-modernist.png) | ![Beaux-Arts](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-beaux.png) |

## The rules

```js
// ---- Capitals and government districts ------------------------------------
// Rules:
//  - every country's capital is a city: the one nearest the middle of the
//    country (at home, nearest the start) that has room for its government
//    district - level enough, dry, back from the sea
//  - its government district starts at the city centre and runs 750 m out
//    beside one of the highways that cross there, 280 m wide: the seat of
//    government at the city end, the mall, a monument at the far end
//  - to fit, it tries all eight ways out of the centre (four highways,
//    either side) in a seeded order
```

## Which city is the capital

The first version took the city nearest the middle of each country. Every foreign capital then failed to fit a district: the middle of a continent is its mountain spine, with 80 to 130 m of height difference across the district's footprint. So the capital is the nearest city that *has room*:

```js
capitalOf(c) {
  if (c._capital !== undefined) return c._capital;
  c._capital = null;                                  // guard: no recursion
  const [tx, tz] = c.home ? [0, 0] : [c.cx, c.cz];
  const ci = Math.round(tx / HIGHWAY), cj = Math.round(tz / HIGHWAY);
  // the country's cities, nearest the middle first (home: nearest the start)
  const cities = [];
  for (let i = ci - 30; i <= ci + 30; i++) for (let j = cj - 30; j <= cj + 30; j++) {
    const st = this.settlementAt(i, j);
    if (st && st.kind === 'city') cities.push([Math.hypot(st.x - tx, st.z - tz), st]);
  }
  cities.sort((p, q) => p[0] - q[0]);
  // Rule: the capital is the first of them with room for its government
  // district (inland cities among the hills often have none)
  for (const [, st] of cities) {
    if (this.countryAt(st.x, st.z) !== c) continue;
    const site = this.govSite(st, c);
    if (site) { c._capital = { s: st, site, arena: this.govSite(st, c, { type: 'amphi', L: 230, D: 200, avoid: site }) }; break; }
  }
  return c._capital;
}
```

This is the same lesson as [the forts](Forts-And-Naval-Bases#fit-first-then-the-contest): test that it fits before choosing it.

Gothic Revival is home's own style. Abroad, a country takes one of the other five (`GOV_STYLES`, from the country's own seed). In the first version Gothic could be drawn abroad too, and three of the six neighbours came out Gothic.

## A site inside a city

A district is a site (`type: 'gov'`) like an airport or an estate, so it gets everything sites already do:

- **Levelled ground:** `graded()` flattens it to `h0`.
- **Paved concrete surface,** with no terrain grid lines.
- **Town blocks inside it are cleared** by `buildBlock`'s site check.
- **Depots and compounds stay out** (`placeForBlock`).
- **It's named and listed** in NEARBY, with an outline on the minimap.

What's new is that it sits *inside* a city. `planSite` lets a capital's district take its cell before anything else:

```js
planSite(i, j) {
  // a capital's government district takes its cell before anything else
  const gov = this.govSiteFor(i, j);
  if (gov) return gov;
```

Town streets mustn't run through it, so `roadAlong` asks:

```js
// and no town street runs through a government district (it's one great space)
if (kind === 'st' && urban[k] && world.govAt(X(0, v), Z(0, v), 3)) urban[k] = false;
```

And `describe()` names the district before the city zone, so the place name reads "Dunbridge Houses of Parliament" rather than "Dunbridge - city centre".

## The layout

```js
// Government districts: every country's capital has one, built for scale.
//
// world.js decides where (govSite: from the capital's centre, 750 m out
// beside a highway, 280 m wide). This file lays it out, in the site frame
// (u across, 0..280; v along the axis, 0 at the city-centre end, 0..752):
//
//    v   0-40   the forecourt off the city streets
//    v  40-230  the seat of government on its grounds, facing down the mall,
//               with flags and two fountains in front
//    v 240-640  the mall: a central lawn with a long reflecting pool, gravel
//               walks under avenues of trees and gold lamps, flags, and three
//               great ministries down each side facing it
//    v 650-752  a monument in a circle at the far end, on the axis
//
// Rules:
//  - scale first: the seat of government is 190-240 m wide, ministries are
//    110 m long, the monument 50-120 m tall, the whole axis 750 m
//  - one architecture per country (its `style`), for every building in the
//    district: neoclassical (a domed capitol, porticos, an obelisk), gothic
//    (a Westminster-like parliament with a clock tower, a column), brutalist
//    (an inverted ziggurat on pilotis, slab ministries, a concrete needle),
//    beaux-arts (a palace with a glass dome, mansard ministries, a
//    triumphal arch you can drive through), art deco (a stepped tower
//    capitol, a needle) and modernist (twin towers, a dome and a bowl on a
//    plinth, glass slab ministries, a giant flag)
//  - buildings are drawn once in their own frame (front at z = 0 facing -z,
//    centred on x = 0) and placed: turned to face the mall, and scaled
```

## Drawing a building once, placing it anywhere

Each building is drawn in its own frame: front at z = 0 facing -z, centred on x = 0. A tiny builder then moves every point it's given into the district. Everything a `GeoBuilder` draws (boxes, prisms, cones, beams) ends up in `line()` and `tri()`, so overriding those two is enough:

```js
// A builder that moves every point it's given (into the district) and passes
// it on: everything a GeoBuilder draws goes through line() and tri()
class Xf extends GeoBuilder {
  constructor(inner, fn) { super(); this.inner = inner; this.fn = fn; }
  decals(on) { this.inner.decals(on); }
  line(a, c, col) { this.inner.line(this.fn(a), this.fn(c), col); }
  line2(a, c, ca, cb) { this.inner.line2(this.fn(a), this.fn(c), ca, cb); }
  tri(a, c, d, ma = this.mat, mb = ma, mc = ma) { this.inner.tri(this.fn(a), this.fn(c), this.fn(d), ma, mb, mc); }
}
```

```js
// Put a building drawn in a local frame into the district at (u, v), its
// front facing `face` (+v: up the mall, +u / -u: across it), scaled by k.
// Turns are quarter turns, so its colliders stay boxes on the world axes.
function place(T, Lt, { u, v, face = '-v', k = 1 }) {
```

Turns are quarter turns only, so colliders stay boxes on the world axes. The payoff: the Neoclassical capitol is simply [the billionaire's house](Estates-And-Farms#the-house-mansionjs), drawn by `mansion.js` with the district's options and placed at 2.0 to 2.6 times the size. Its dome, portico, wings, roof balustrades and pedimented windows all scale with it:

```js
if (style === 'neoclassical') {
  const o = V.seat;
  M.grandHouse(seat, 0, rnd, o);
  place(T, seat, { u: 140, v: 200 + 140 * o.k, face: '+v', k: o.k });
```

## Variety within a style

Each style's buildings are designed in code, but the first version gave each style exactly one design. Two Beaux-Arts countries had the same palace, and all six ministries on a mall were identical. Now every district makes its own choices from its capital's seed. That seed is a separate random stream from the lit windows, so changing one never shifts the other:

```js
// Each district makes its own choices, from its capital's seed (a separate
// stream from the lit windows, so changing one never shifts the other):
// the shape of the water, the trees, three or four ministries a side, the
// seat of government's options for its style, each ministry's own options,
// and which of its style's monuments stands at the far end
export function variantOf(s) {
  const r = mulberry32(hash32(Math.round(s.x0), Math.round(s.z0), 9091));
  const pick = (a) => a[Math.floor(r() * a.length)];
  const B = BUILD[s.style];
  const v = {
    pool: pick(['long', 'twin', 'canal']),
    trees: pick(['cone', 'round', 'clipped']),
    perSide: pick([3, 3, 4]),
    seat: B.vary(r, pick),
    monument: pick(MONUMENTS[s.style]),
  };
  v.ministries = Array.from({ length: v.perSide * 2 }, () => B.varyMinistry(r, pick));
  return v;
}
```

Each style says what it can vary. The Gothic parliament, for example:

```js
// which end the clock tower stands at, how long and tall, the great tower, the spire
vary: (r, pick) => ({ W: pick([170, 200, 230]), floors: pick([3, 3, 4]), rise: between(r, 9, 14), end: pick([-1, 1]), great: r() < 0.8, greatH: between(r, 80, 110), clockH: between(r, 50, 66), spire: r() < 0.7 }),
varyMinistry: (r, pick) => ({ floors: pick([3, 4, 4, 5]), gables: pick([2, 3, 4]), turrets: r() < 0.7 }),
```

| Style | The seat of government varies | Each ministry varies | Monuments |
|---|---|---|---|
| Gothic Revival | length, floors, roof pitch, which end the clock tower is, great tower or not and its height, clock tower height, central spire | floors, 2-4 front gables, corner turrets | column, Gothic canopy memorial |
| Neoclassical | size (2.0-2.6x), floors, 6/8/10 columns, dome, wings | floors, columned portico or pilasters, 6 or 8 columns, hipped or flat roof | obelisk, memorial temple, rotunda |
| Brutalist | 3-5 tiers, how far each steps out, drum / stepped pyramid / nothing on top, service towers | floors, height on stilts, fin spacing, stair cores | needle, steel parabolic arch, monolith |
| Beaux-Arts | length, glass dome / square cupola / towering mansard, end pavilions | floors, which floors have iron balconies, dormer spacing | triumphal arch, obelisk, column |
| Art Deco | width, tower height, 2-4 setbacks, gold dome / gold spire / stepped crown | floors, a stepped crown, pier spacing | needle, twin pylons |
| Modernist | plinth length, domes and bowls on the roof, twin towers / one / none, tower height | floors, height on stilts, sun-shade fins | giant flagpole, parabolic arch |

The mall varies too: one long pool, twin pools with a fountain between, or a narrow canal with a round basin; cone, round or clipped trees; three ministries a side (110 m each) or four (80 m).

To make the Neoclassical capitol vary, `grandHouse` takes options. The estate's house passes none, so it's unchanged:

```js
// o (for the capitols built from it, capitol.js): floors, the portico's
// column count, a dome or not, wings or not. The defaults are the estate's house.
export function grandHouse(T, mu, rnd, o = {}) {
  const { floors = 3, cols: nCols = 6, dome: hasDome = true, wings = true } = o;
```

| | |
|---|---|
| ![One style, different buildings](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-variety.png) | ![More monuments](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-monuments.png) |

In the 25 countries round home, all 25 districts build without errors. Chunks build in 2.5 to 6 ms; the worst is 10.1 ms, the first district built, which also pays for compiling and laying out.

## Standing up properly

The first Modernist ministries stood on pencil-thin stilts with nothing under them, their sun-shade fins were bare lines floating 0.9 m off the glass, and the bowl balanced on a thin stem. They read as "windows with no building behind". The rule now:

```js
// a glass slab on pilotis, sun-shade fins on the front on some.
// Rule: it must visibly stand on something - square columns you'd trust,
// a glazed lobby and a stair core at ground level carrying it, and a
// solid underside (an open box would show its insides from below)
```

The Brutalist ziggurat's overhanging tiers and raised slabs got undersides too, and the bowl sits on a broad drum.

![Modernist ministries on proper supports](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-modernist-fixed.png)

## The six architectures

Each style supplies `seat` and `ministry` (`BUILD[style]` in `capitol.js`) and a set of monuments (`MONUMENTS[style]`, drawn by `MON`). This table shows each style's signature design:

| Style | Seat of government | Ministries | Monument |
|---|---|---|---|
| Gothic Revival (home) | Long parliament with buttresses, pinnacles, pointed windows and crenellations; a great tower with corner turrets; a clock tower with four lit faces, belfry and spire; a lantern spire | Victorian Gothic: three front gables, corner turrets | Column with a statue, on a plinth guarded by four lions |
| Neoclassical | The mansion at 2.3x: dome on a drum, columned portico, pavilion wings | Columned portico and pediment, hipped roof, pedimented windows | 120 m obelisk in a ring of 24 flags |
| Brutalist | Inverted ziggurat on pilotis, drum for the chamber, two service towers, cantilevered canopy | Slab on columns, deep concrete fins and floor slabs, stair cores | Three-sided 95 m needle, eternal flame |
| Beaux-Arts | Palace with a glass dome ribbed in gold, mansard roofs with round dormers, end pavilions | Haussmann: rusticated, iron balconies on the 2nd and 5th floors, mansard, chimney pots | Triumphal arch 45 x 50 m, open: drive through it |
| Art Deco | Broad base, a tower in setbacks to 104 m, gold dome and figure | Vertical piers, gold bands, a stepped crown | Needle with corner fins and a gold spire |
| Modernist | Long plinth (steps up onto its roof), a dome and an upturned bowl, twin towers with a bridge | Glass slab on pilotis with sun-shade fins | 100 m flagpole with a giant flag |

For example, the Beaux-Arts arch: piers either side, a barrel vault through the middle (its soffit and spandrels are faces, so it's solid-looking but open), and colliders only on the piers:

```js
// a triumphal arch, 45 m wide and 50 tall - the road runs through it.
// Piers, the barrel vault through the middle, an attic, carved panels.
T.at(0, 0, (b) => {
  const w = 22.5, d = 11, sp = 7.3, spring = 21.7, at = 36, top = 50;
  for (const s of [-1, 1]) {
    box(b, s * sp, -0.3, -d, s * w, at, d, C.trim);
    for (const zz of [-d - 0.05, d + 0.05]) { b.ring([[s * (sp + 2), 12, zz], [s * (w - 2), 12, zz], [s * (w - 2), 28, zz], [s * (sp + 2), 28, zz]], C.dark); b.line([s * (sp + 2), 20, zz], [s * (w - 2), 20, zz], C.dark); }
    let prev = [s * w + s * 0.05, 9, -4];
    for (let i = 1; i <= 8; i++) { const a = Math.PI * (1 - i / 8), p = [s * w + s * 0.05, 9 + Math.sin(a) * 4, Math.cos(a) * 4]; b.line(prev, p, C.dark); prev = p; }
  }
  const arc = (z) => Array.from({ length: 13 }, (_, i) => { const a = Math.PI * i / 12; return [Math.cos(a) * sp, spring + Math.sin(a) * sp, z]; });
  const A = arc(-d), B = arc(d);
  for (let i = 0; i < 12; i++) {
    b.line(A[i], A[i + 1], C.trim); b.line(B[i], B[i + 1], C.trim);
    b.quad(A[i], A[i + 1], B[i + 1], B[i]);
    for (const [R, zz] of [[A, -d], [B, d]]) b.quad(R[i], R[i + 1], [R[i + 1][0], at, zz], [R[i][0], at, zz]);
  }
  for (let i = 0; i <= 12; i += 3) b.line(A[i], B[i], C.trim);
  box(b, -sp, at, -d, sp, at + 0.01, d, C.trim);
  box(b, -w - 0.6, at, -d - 0.6, w + 0.6, at + 2, d + 0.6, C.trim);
  box(b, -w, at + 2, -d, w, top - 1, d, C.trim);
  box(b, -w - 0.4, top - 1, -d - 0.4, w + 0.4, top, d + 0.4, C.trim);
  for (let x = -w + 1.5; x < w - 1; x += 3) for (const zz of [-d - 0.05, d + 0.05]) b.ring([[x, at + 4, zz], [x + 2, at + 4, zz], [x + 2, top - 3, zz], [x, top - 3, zz]], C.dark);
}, [T.col(-22.5, -11, -7.3, 11, 50), T.col(7.3, -11, 22.5, 11, 50)]);
```

![The arch, open to the sky](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/gov-arch.png)

## Tested

- Every country in a 5 x 5 grid round home has a capital with a district, and all six styles build without errors.
- The worst chunk is 5.6 ms (Beaux-Arts and Neoclassical); Gothic, Deco and Modernist are 2 to 3 ms.
- All 61 ordinary sites in a 22 km square are unchanged, checked against the previous commit's `world.js`.
- At home: "Dunbridge Houses of Parliament" is in NEARBY and is the place name on the mall. There are no errors at the start or in the district.

## Known gaps

- The buildings are solid, with no interiors.
- Abroad, the capital can be some way from the middle of the country (it's the nearest city with room).

## Related

- [Industrial sites](Industrial-Sites) - the site frame and toolkit a district reuses
- [Estates and farms](Estates-And-Farms) - `mansion.js`, which builds the Neoclassical capitol
- [The sea and the coast](The-Sea-And-Coast) - countries
- [Code traps](Code-Traps)
