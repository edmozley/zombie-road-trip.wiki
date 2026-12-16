# The sea and the coast

The world is a set of continents in the sea - each one a country - with beaches, cliffs, seaside towns, harbours and viewpoints where the land meets the water.

![Cliffs above the sea](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/cliffs.png)

| | |
|---|---|
| ![A beach](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/beach.png) | ![Out at sea in a speedboat](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/open-sea.png) |
| A beach: sand rising gently out of the sea | Out on the open sea, the next country ~10 minutes away |
| ![A harbour](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/harbour.png) | ![A seafront](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/seafront.png) |
| A harbour: breakwaters, lighthouse, piers, crane (rebuilt on chunky braced legs, see [Forts and naval bases](Forts-And-Naval-Bases#the-cranes)) | A seafront: hotels behind the promenade |
| ![A viewpoint](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/viewpoint.png) | |
| A clifftop viewpoint | |

## The rules

```js
// ---- Land and sea ----------------------------------------------------------
// The world is a set of continents - countries - in the sea. Rules:
//  - Continents sit on a hexagonal grid (every other row shifted half a
//    step, so all six neighbours are the same distance away - on a square
//    grid the diagonal ones are 41% further), 59 km apart, each about 42 km
//    across with a lumpy outline (bays, headlands) and coastline detail at
//    1 km and 250 m scales; smaller islands rise out of the open sea.
//  - So there's typically about 17 km of sea to the next country: about 10
//    minutes flat out in a speedboat (28-30 m/s).
//  - Home is placed so its south coast is ~3 km south of the start (2
//    minutes' drive), and home drives on the left; abroad they drive on the
//    right, with their own names.
//  - Mountain ranges run down each continent's spine, well inland.
//  - The land is lifted LAND_LIFT so it sits above the sea; near the coast it
//    blends into a beach (bays, resort towns) or a cliff (high, rugged
//    ground), then shelves down into deep water.
```

## Continents: the maths of "ten minutes by boat"

A speedboat does about 28-30 m/s flat out, so ten minutes is ~17 km of sea. Continents are about 42 km across (an average outline radius of 21 km), so their centres need to be about 2 x 21 + 17 = 59 km apart.

**On a square grid that doesn't work:** the diagonal neighbours are 41% further away, so half the directions you could sail found nothing for an hour. And the first version moved *home* on its own to put the coast near the start, which pushed it almost into one neighbour (0.9 km of sea) and away from another. The fix was a **hexagonal grid** - every other row shifted half a step, so all six neighbours are the same distance away - and shifting the **whole grid** with home:

```js
// Where grid cell (I, J) is. The whole grid is shifted so that home's
// south coast passes 3 km south of the start (it's moved with the grid,
// not on its own, so it keeps even gaps to its neighbours).
gridPoint(I, J) {
  if (this._oz === undefined) {
    const ph = [0, 1, 2].map((k) => rand2(0, 0, this.seed, 202 + k) * 6.28);
    const R = COUNTRY.radius * (0.92 + rand2(0, 0, this.seed, 201) * 0.16);
    this._oz = 2500 - this.radiusAt({ R, ph }, Math.PI / 2);
  }
  return [(I + (J & 1 ? 0.5 : 0)) * COUNTRY.spacing, this._oz + J * ROW];
}
```

Measured by sailing straight out from the home coast in 16 directions: a median of **10.8 minutes** to another country, most directions 8-13 minutes, the shortest 5. (A couple of directions slip between two neighbours and take much longer - aim for a coast.) Driving south from the start, the sea is 3.5 km away.

## coast(x, z): metres inland

Everything about the sea comes from one number: roughly how far inland a point is (negative out at sea).

```js
coast(x, z) {
  this.gridPoint(0, 0);
  const J = Math.round((z - this._oz) / ROW), I = Math.round(x / COUNTRY.spacing - (J & 1 ? 0.5 : 0));
  // the continents round this cell, kept to hand (no string keys per call)
  if (I !== this._cI || J !== this._cJ) {
    this._cI = I; this._cJ = J; this._near = [];
    for (let a = I - 1; a <= I + 1; a++) for (let b = J - 1; b <= J + 1; b++) this._near.push(this.continent(a, b));
    const [gx, gz] = this.gridPoint(I, J);
    this._near.sort((p, q) => Math.hypot(p.cx - gx, p.cz - gz) - Math.hypot(q.cx - gx, q.cz - gz));
  }
  let best = -Infinity, who = null;
  for (const c of this._near) {
    const dx = x - c.cx, dz = z - c.cz, d = Math.hypot(dx, dz);
    if (c.R * 1.2 - d <= best) continue;
    const L = this.radiusAt(c, Math.atan2(dz, dx)) - d;
    if (L > best) { best = L; who = c; }
  }
  this._raw = best;
  this._who = who;
  if (best > 2200) return best;
  // coastline detail: kilometre bays and headlands, 250 m wiggles
  best += this.nCoast(x / 3000, z / 3000) * 900 + this.nCoast2(x / 700, z / 700) * 250;
  // islands out in the open sea (well clear of the mainland)
  if (best < -2500) {
    const isle = (this.nIsle(x / 2600, z / 2600) - 0.62) * 5000;
    if (isle > best) best = Math.min(isle, -best - 2500);
  }
  return best;
}
```

It's the highest of the nearby continents' "outline radius minus distance", with coastline noise for bays and headlands, and islands where the noise rises out of the open sea.

**It's called thousands of times a chunk** (every height asks it), which first doubled the chunk build time. Measured, the cost was building string keys to look up nine continents per call. So the continents round the current grid cell are kept to hand; continents that can't win are skipped on distance alone; and the coastline noise is skipped deep inland, where it can't change any answer that matters (everything coastal looks within 700 m; the noise moves the line by at most 1150 m). 0.9 us a call became 0.25 us.

## The shore: beaches and cliffs

The land is lifted `LAND_LIFT` (18 m) above the sea, and within 700 m of the coast it blends into a shore:

```js
// The coast: a beach or a cliff, then the sea floor shelving away.
//  beach: sand rising 3 cm a metre from the waterline to 3 m, then easing
//         up into the land over the next 600 m
//  cliff: a 20-30 m face (or the land itself, if that's higher) within
//         12 m of the water, straight down into 4 m+ of water
shore(x, z, c, land) {
  const k = this.cliffiness(x, z);
  const floor = -2 - Math.min(40, Math.max(0, -c) * 0.04);
  const beach = c < 0 ? Math.min(-0.3, floor * (1 - smoothstep(-40, 0, c)) - 0.3) : Math.min(3, c * 0.03);
  const top = Math.max(land, 20 + 10 * (this.nCliff(x / 900, z / 900) * 0.5 + 0.5));
  const cliff = c < 0 ? Math.min(-4, floor) : lerp(-4, top, smoothstep(0, 12, c));
  const sh = lerp(beach, cliff, k);
  // TRAP: where the land takes over (12 m in on a cliff coast, 100 m on a
  // beach) must change smoothly with k - a hard k > 0.5 switch put a 2-4 m
  // step along the 0.5 contour, up to 700 m inland, across town streets
  return c < 0 ? sh : lerp(sh, land, smoothstep(lerp(100, 12, smoothstep(0.4, 0.6, k)), 700, c));
}
```

Which one is `cliffiness`: cliffs where the land is high and rugged and on the exposed headlands, beaches in the bays and in front of towns (resorts grow where there's sand). Cliff faces are drawn as bare rock, beaches and the shallows as sand.

**Everything that already avoided rivers now avoids the sea too**, because `wet()` includes it: towns, blocks, trees, petrol stations, compounds, zombies spawning. Roads stop at the coast; rail lines never cross the sea; sites keep back from it; and deep water (over 1.6 m for a car, 1.3 m for you) stops you dead - a boat is the way across. Rivers fall to sea level over their last 1.5 km.

Two side-effects to know about: any absolute height threshold (the tree line, rock, snow) has to allow for the lift; and the ground shader paints a highway's black band wherever a highway *would* be, so ground within 25 m of the coast is marked (`w = 2`) to say "no road here" - otherwise the band ran down the cliff face where a highway ends.

## The sea in a chunk

Ground below sea level near or past the coast gets a water level of 0, so the sea is drawn by the same machinery as the rivers. A chunk that's entirely open sea is drawn as one water surface with a sparser grid (nothing under the waves needs drawing), and the minimap fills it in as a block.

## Countries

```js
// The continent (country) for grid cell (I, J), cached
continent(I, J) {
  const key = I + ',' + J;
  let c = this.continents.get(key);
  if (c) return c;
  const r = (salt) => rand2(I, J, this.seed, 200 + salt);
  const R = COUNTRY.radius * (0.92 + r(1) * 0.16);
  const ph = [r(2) * 6.28, r(3) * 6.28, r(4) * 6.28];
  const home = I === 0 && J === 0;
  const [gx, gz] = this.gridPoint(I, J);
  c = {
    I, J, R, ph, home,
    cx: gx + (home ? 0 : (r(5) - 0.5) * 2 * COUNTRY.jitter),
    cz: gz + (home ? 0 : (r(6) - 0.5) * 2 * COUNTRY.jitter),
    name: home ? COUNTRIES[0] : COUNTRIES[1 + Math.floor(r(7) * (COUNTRIES.length - 1))],
    drive: home ? 'left' : 'right',
    names: home ? null : ABROAD[Math.floor(r(8) * ABROAD.length)],
    ridge: r(9) * Math.PI,                 // the direction its mountain spine runs
  };
  this.continents.set(key, c);
  return c;
}
```

Each continent has a name and, abroad, its own style of town names (French-ish, German-ish, Italian-ish, Nordic-ish syllables), and **drives on the right**. With no traffic, the place you see it is the abandoned cars: they sit in the lane they were driving in, facing their traffic. A message welcomes you when you make landfall.

## The seaside

`src/seaside.js`:

```js
// The seaside: promenades with hotels and shops along town beaches, harbours,
// and clifftop viewpoints.
//
// Seafront rules (a town block one back from a beach - not a cliff):
//  - A paved promenade runs along it where the beach rises to ~50 m from
//    the water, with a railing on the sea side, lamps arching over the walk
//    and benches facing the sea.
//  - Parasols dot the dry sand below the promenade.
//  - Behind it, facing the sea: hotels (6-12 floors) in a town, seafront
//    shops and cafes at its edge.
//
// Harbour rules (one per town or city that reaches the sea):
//  - At the stretch of coast nearest the town centre, if there's open water
//    off it (not a narrow inlet). Laid out in a frame: u along the coast,
//    v out to sea.
//  - Two breakwater arms enclose a basin with a gap to sail in; a lighthouse
//    with a sweeping beam on the end of the long arm.
//  - Two piers with speedboats moored alongside (take one); a crane over the
//    water, the harbourmaster's office, a fuel pump, crates.
//  - The town blocks nearest the quay are the harbour car park.
//  - Long things are built in short pieces, each registered by the chunk it
//    stands in (colliders are only found within ~8 m).
//
// Viewpoint rules: on cliff tops in the countryside, about one every
// 1.5 km of cliff (a chunk on the cliff line wins a hash contest with its
// neighbours): a fence at the edge, a coin telescope, a bench, a board, a
// little car park behind.
```

- **Seafronts** are claimed in `buildBlock` before anything draws from the block's `rng`, so no inland block changes. The promenade line is found by walking inland until the beach is 50 m from the water.
- **Harbours** are pure per town (`harbourFor`): rays from the centre find the nearest coast; the gradient of `coast` there gives "out to sea"; there must be open water 160 m out. Everything is laid out in that frame and built in short pieces, each registered by the chunk it stands in (colliders are only searched within ~8 m - see [Code traps](Code-Traps)).
- **Seaside towns sprawl to the sea**: without that, a town 300+ m from the coast rarely reached it. Within 1.2 km of the coast a settlement grows by up to 350 m.
- **Viewpoints** use the same "win a hash contest with your neighbours" spacing as the boatyards ([Rivers and bridges](Rivers-And-Bridges#boatyards-and-speedboats)).

## How it was tested

Throwaway pages ([Testing](Testing)): the crossing times in 16 directions; the distance from the start to the sea; town names abroad; chunk build time on the coast (avg 1.6 ms, worst 4.5 ms at a harbour); how many harbours (8 on the home continent's south side), seafront blocks (27 along it) and viewpoints (51, at least 983 m apart) the rules produce; and a profile of calls per chunk that found the `coast()` cost.

## Related

- [World generation](World-Generation) - the heights, biomes and settlements the sea is laid over
- [Rivers and bridges](Rivers-And-Bridges) - rivers now meet the sea
- [Vehicles and helicopters](Vehicles-And-Helicopters) - the speedboat
