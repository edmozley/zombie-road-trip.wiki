# People

Ed (16 Dec): "Can we also have regular humans pottering around - male and female. Some should be armed and will kill zombies but some will have a distress icon so you can help them and get rewards."

| | |
| --- | --- |
| ![People in town](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/people.png) | ![Someone in distress](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/people-sos.png) |
| Survivors about town, one waving under a red "!" | In distress: zombies closing in, an armed survivor by the car |
| ![Up close](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/people-close.png) | |
| A man walking past, in his own clothes | |

All of it is in [`src/humans.js`](https://github.com/edmozley/zombie-road-trip/blob/main/src/humans.js).

## The rules

```js
// Rules:
//  - they live in towns: they turn up on town ground (not the countryside)
//    60-300 m from you, up to 22 at a time, and drift away past 420 m
//  - most POTTER: walk to somewhere nearby, stop, look about, walk on; a
//    zombie within 15 m and they run (4.6 m/s - quicker than any zombie)
//  - ARMED survivors (1 in 4, in olive, with a rifle) stand their ground and
//    shoot zombies within 40 m (about two hits in three); their kills aren't
//    yours (no cash)
//  - some are IN DISTRESS (1 in 7, at most two at a time): a red "!" bobbing
//    over their head and a red beam up into the sky, waving their arms, with
//    zombies hemming them in. Clear the zombies round them (within 12 m), walk
//    up and press E: they thank you and pay you (£150-400, sometimes ammo or
//    a first-aid kit) and go on their way - some pick up a gun and join the fight
//  - cars never hit them: anyone in the way of a moving vehicle jumps aside
//  - the nearest 6 are drawn in full (your own figure's body, in their own
//    clothes, skin, hair and shape); the rest as simple figures - level of
//    detail, like the zombies
```

```js
export const PEOPLE = {
  max: 22, keep: 420, spawn: [60, 300], detail: 6, near: 30, far: 34,
  armed: 0.25, distress: 0.14, maxDistress: 2, reward: [150, 400],
  walk: 1.3, run: 4.6, sense: 15, shoot: 40, clear: 12, help: 3,
};
```

## Who they are

The body is your own figure's ([On foot](On-Foot#the-figure)). `figure.js` now builds its parts from a palette and a shape (`buildParts(pal, o)`): a woman's narrower waist, wider hips and narrower shoulders, a skirt, hair (short, a bob, a ponytail, or none), and goggles, a belt and the backpack only for you. Fourteen sets are built when the game loads: six men and six women, each with its own top, trousers, skin and hair, and two armed survivors in olive.

```js
// 12 civilians (6 men, 6 women) and 2 armed (a man and a woman), each its own look
const SETS = [];
for (let k = 0; k < 12; k++) {
  const female = k >= 6;
  const hair = female ? pick(['bob', 'ponytail', 'ponytail', 'bob']) : pick(['short', 'short', 'none']);
  SETS.push({ female, armed: false, parts: buildParts(pal(pick(TOPS), pick(BOTTOMS), pick(SKIN), pick(HAIR)), { goggles: false, female, hair, skirt: female && k % 3 === 0, belt: false }) });
}
for (const female of [false, true]) {
  SETS.push({ female, armed: true, parts: buildParts(pal(0x9acd32, 0x6a7a3a, pick(SKIN), pick(HAIR)), { goggles: false, female, hair: female ? 'ponytail' : 'short', belt: true, pack: false }) });
}
```

**Level of detail**, like the zombies: the nearest six within 30 m (kept until 34 m) are drawn in full, the rest as simple figures in their own colours. The arms show what each person is doing: swinging as they walk, holding the rifle, or waving overhead.

## Helping someone

A person in distress brings 3-5 zombies with them, hemming them in. In NEARBY they're "Survivor needs help" (red), and the sat nav's Nearby category finds them too. Standing beside them, the prompt counts the zombies still round them (within 12 m). Once those are gone, E:

```js
  // you helped: the reward, and they go on their way (some to fight)
  help(h, inv) {
    const [lo, hi] = PEOPLE.reward, cash = Math.round((lo + Math.random() * (hi - lo)) / 10) * 10;
    inv.cash += cash;
    let extra = '';
    const r = Math.random();
    if (r < 0.3) { const t = { pistol: '9mm', shotgun: 'shells', mg: 'rounds', grenade: 'grenades', laser: 'cells' }[inv.current] || '9mm'; inv.ammo[t] = (inv.ammo[t] || 0) + 24; extra = ' and some ammo'; }
    h.kind = Math.random() < 0.35 ? 'armed' : 'walker';
    if (h.kind === 'armed') h.set = h.female ? 13 : 12;
    h.idle = 2;
    return `"${THANKS[Math.floor(Math.random() * THANKS.length)]}" +£${cash}${extra}`;
  }
```

**Tested:**
1. A person in distress turned up, and 3 zombies with them.
2. Standing beside them, the prompt read "clear the 3 zombies round them".
3. With the zombies cleared it read "E help them".
4. E gave "I'd run out of bullets and ideas. Thank you" +£290, and they walked off.

## The ghost town (a bug this round fixed)

Ed ejected from a jet into a town and found it empty. The zombies were there, but `zombies.draw()` culled them by distance from **your vehicle**, and the jet had glided on for two kilometres without you. They were invisible, and they could still bite. They're now drawn round **you**. In the test, after ejecting, 227 zombies within 400 m were drawn, with the jet 1,967 m away.

```js
    // TRAP: round YOU, not your vehicle: after ejecting from a jet that glided
    // on for miles, every zombie round you was invisible (a 'ghost town') - and could still bite
    this.draw(who, viewDist);
```

Related: [Zombies and effects](Zombies-And-Effects), [On foot](On-Foot), [Getting around](Getting-Around).
