# Amphitheatres: robots v zombies

Crowds pack amphitheatres to watch robots fight zombies:

- **Robot pits** fill a town block.
- **Each capital has a national arena** of Colosseum size, in the country's architecture.

`amphi.js` builds the places. `shows.js` stages the fights.

| | | |
|---|---|---|
| ![The Dunbridge Colosseum](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/arena-outside.png) | ![The show](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/arena-show.png) | ![A robot pit](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/robot-pit.png) |

## The places

```js
// Rules:
//  - a robot pit takes a whole town block (world.placeForBlock decides
//    which): a round bowl of six tiers, a sand floor 13 m across behind a
//    low wall, the way in from the street, a zombie gate opposite
//  - the national arena is Colosseum-sized (200 x 168 m, 46 m tall): an
//    elliptical outer wall in the country's architecture, a bowl of 22
//    tiers packed with a crowd, a sand floor 80 x 52 m, two zombie gates at
//    the ends and two robot hangars at the sides, a royal box, giant
//    screens, floodlights, flags round the rim
//  - the outer wall by style: round-arched arcades (neoclassical,
//    beaux-arts), pointed arcades (gothic), vertical piers with gold bands
//    (art deco), raking concrete buttresses (brutalist), white ribs under a
//    floating roof ring (modernist)
//  - you can walk or drive in through the four entrance tunnels at the ends
//    of the axes, onto the floor (the show doesn't mind you). Each is a short
//    vaulted tunnel standing out from the wall (TUNNEL), lit inside, open at
//    both ends, and the wall is cut away behind it to the vault's shape: from
//    outside you see through to the floor and the crowd beyond
//    TRAP: the wall faces over a gate are drawn in slices with the vault
//    cut out (cutFace). Draw them whole again and the tunnel is a black wall
//    you can drive through
//  - each records where its floor is (out.shows) for shows.js
```

**Robot pits** are a new kind of town place, decided per block like compounds and food depots. They take their own slice of the block's roll, so no compound or depot moved; there are 11 within 3 km of the start:

```js
// a robot pit: an amphitheatre where crowds watch robots fight zombies,
// in a town or city block (rarer than a compound; never the same block)
else if (d >= ZONE.TOWN && d < ZONE.DOWNTOWN && r >= 0.03 && r < 0.04) type = 'pit';
```

**The national arena** is the capital's second site, fitted by the same code as [the government district](Government-Districts) but in another corner of the city centre (one site per map cell):

```js
if (site) { c._capital = { s: st, site, arena: this.govSite(st, c, { type: 'amphi', L: 230, D: 200, avoid: site }) }; break; }
```

At home that's the Dunbridge Colosseum, just north-east of the centre beside the highway: you pass it driving in from the start. Every one of the 25 capitals round home has one, and the worst chunk build is 4.1 ms.


## Watching

**E at any arena or robot pit** (on foot, near it) takes a seat high in the stands looking down at the floor. A/D look round, E leaves. Or pick **Robots v zombies** on the start screen and start in your capital's arena. See [Getting around](Getting-Around#a-seat-at-the-robots).

## The crowd

Every spectator is one short line in a bright colour, every 0.9 m along a tier, with a few empty seats. The national arena seats about 10,000 this way. It's static geometry, so the crowd costs nothing per frame:

```js
// people on a tier: a short line each in a bright colour, every `gap` metres
function crowd(b, pts, y, rnd, gap = 0.9) {
  for (let i = 0; i < pts.length - 1; i++) {
    const [ax, az] = pts[i], [bx, bz] = pts[i + 1], L = Math.hypot(bx - ax, bz - az);
    for (let d = rnd() * gap; d < L; d += gap) {
      if (rnd() < 0.12) continue;                                   // an empty seat
      const t = d / L, x = lerp(ax, bx, t), z = lerp(az, bz, t), h = 0.75 + rnd() * 0.25;
      b.line([x, y, z], [x, y + h, z], CROWD[Math.floor(rnd() * CROWD.length)]);
    }
  }
}
```

## The outer wall, by style

The arena is 64 bays round an ellipse, four storeys high. Each style dresses a bay's storeys differently: an arch between half columns (round for Neoclassical and Beaux-Arts, pointed for Gothic), slim piers with a gold band, a raking concrete buttress, or white ribs. The two bays at each end of the axes are the way in: no collider and no seating over them, so you can walk or drive onto the floor.

### The entrance tunnels (16 Dec)

Ed: "how am I meant to get into the big amphitheatre", then "can you make them more like short tunnels coming out of the side and also make it so you can see inside". The gates were open, but the wall's black face was still drawn over them, so each looked like more wall with a gold outline. Now each is a short vault standing 12 m out from the wall, and the wall behind it is cut to the vault's shape:

| | |
| --- | --- |
| ![Through the tunnel](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/arena-tunnel.png) | ![From the side](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/arena-tunnel-side.png) |
| Straight through to the floor, the zombies and the far stands | Standing out from the wall: ribs, a lit crown |

```js
export const TUNNEL = { half: 6, wall: 7, rise: 3.5, out: 12, thick: 0.8 };
// how high the vault's opening is at `l` metres from the tunnel's middle (0: outside it)
const vaultH = (l) => Math.abs(l) >= TUNNEL.half ? 0 : TUNNEL.wall + TUNNEL.rise * Math.sqrt(1 - (l / TUNNEL.half) ** 2);
```

The wall faces over a gate are drawn in twelve slices, each starting at the vault's height there instead of the ground:

```js
  // a wall face from (ua, va) to (ub, vb), full height, with the vault cut out of its foot
  const cutFace = (b, ua, va, ub, vb) => {
    for (let i = 0; i < 12; i++) {
      const u0 = lerp(ua, ub, i / 12), v0 = lerp(va, vb, i / 12), u1 = lerp(ua, ub, (i + 1) / 12), v1 = lerp(va, vb, (i + 1) / 12);
      const h0 = vaultH(lateral(u0, v0)) || -0.5, h1 = vaultH(lateral(u1, v1)) || -0.5;
      b.quad(P(u0, h0, v0), P(u1, h1, v1), P(u1, H, v1), P(u0, H, v0));
    }
  };
```

The gates sit exactly on the ellipse's axes, so every tunnel runs along u or v and its side walls are plain boxes, with a collider each (`T.col`). The vault itself has no collider: nothing can reach its roof but a helicopter.

```js
if (style === 'neoclassical' || style === 'beaux' || style === 'gothic') {
  // an arcade: an arch per bay between half columns
  b.line(at(0, y0), at(0, y1 - 0.6), col);
  const top = y0 + sh * 0.62;
  b.line(at(0.2, y0 + 0.5), at(0.2, top), col); b.line(at(0.8, y0 + 0.5), at(0.8, top), col);
  let prev = at(0.2, top);
  for (let i = 1; i <= 6; i++) {
    const t = i / 6;
    const q = style === 'gothic' ? at(lerp(0.2, 0.8, t), top + (1 - Math.abs(2 * t - 1)) * sh * 0.25) : at(0.5 - Math.cos(t * Math.PI) * 0.3, top + Math.sin(t * Math.PI) * sh * 0.18);
    b.line(prev, q, col); prev = q;
  }
  if (st === storeys - 1) for (let t = 0.1; t < 1; t += 0.3) b.line(at(t, y1 - 2.5), at(t + 0.15, y1 - 2.5), col);   // attic windows
```

## The show

```js
// Rules:
//  - only arenas within 220 m of you put on a show (nobody's watching the
//    rest); a show starts when you come near and is forgotten when its chunk
//    unloads
//  - zombies shamble out of the gates in waves, each wave bigger than the
//    last (small pits: 2 to 5; national arenas: 6 to 16)
//  - the robots come out of their hangars and hunt the nearest zombie. Three
//    kinds: BLADE (quick, spinning blades, sparks), FLAME (slow, a cone of
//    fire that hits everything in front of it), HAMMER (heavy, a slam that
//    knocks down everything round it, a shockwave ring)
//  - zombies go for the nearest robot and claw at it; enough of them can
//    break one down (smoke, then it's dragged back to be rebuilt)
//  - wave cleared: the robots spin on the spot for the crowd, then the next
//    wave; every robot broken: the zombies win, the floor is cleared and the
//    show starts again from the first wave
//  - the crowd flashes cameras, more when something gets smashed
//  - nothing here can hurt you, and you can't hurt it: it's a show
```

The three robot kinds are a row of numbers each. A pit's lone robot is built with twice the health, because in testing it lost seven times in two minutes:

```js
const KINDS = {
  blade: { speed: 6.5, reach: 2.2, dmg: 34, cool: 0.45, hp: 120, col: rgb(0x00e5ff), size: 1 },
  flame: { speed: 3.8, reach: 6, dmg: 9, cool: 0.08, hp: 150, col: rgb(0xff8a00), size: 1.15 },
  hammer: { speed: 3.2, reach: 3.2, dmg: 120, cool: 1.6, hp: 220, col: rgb(0xffd23c), size: 1.4 },
};
```

Two minutes of simulated show: the national arena reached wave 5 with all three robots standing, and the pit reached wave 10, its robot worn down to 90. The shows draw about 70 (pit) and 215 (arena) lines a frame, only within 220 m of you.

## Known gaps

- The show ignores you: you can walk onto the floor and nothing reacts. Real zombies that wander in don't join the show.
- No betting.
- The crowd is still; only the camera flashes move.
- No sound.

## Related

- [Government districts](Government-Districts) - the capital, its styles and `govSite`
- [Compounds and missions](Compounds-And-Missions) - the other town places
- [Zombies and effects](Zombies-And-Effects) - the FX buffer
