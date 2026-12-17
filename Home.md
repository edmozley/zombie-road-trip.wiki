# Zombie Road Trip - developer wiki

![Driving into Dunbridge at dusk](https://raw.githubusercontent.com/wiki/edmozley/zombie-road-trip/images/city-chase.png)

The game is simple: drive, shoot zombies, find petrol. The code that builds the world is not. This wiki is for anyone who wants to understand or change that code. Every page quotes the real source, and says why it is written the way it is.

## The three ideas everything rests on

1. **The world is a pure function of `(seed, x, z)`.** Nothing about the world is ever saved. Ask "how high is the ground here?", "is there a river?", "which town is this?" and the answer is worked out from noise and hashes on the spot, the same every time. Drive away and the chunk is thrown away; come back and it is rebuilt identically. See [World generation](World-Generation).
2. **Rules, not randomness.** Randomness only picks between options a rule allows. A power station gets cooling towers *because* a river runs behind it; a front door sits in the middle of the street side *because* the window bays are always an odd number. See [Buildings and facades](Buildings-And-Facades) and [Industrial sites](Industrial-Sites).
3. **Draw calls are the budget.** It has to hold about 60fps on an ordinary laptop with integrated graphics. So each 100m chunk is at most three draw calls, all the zombies together are one, and all the moving effects together are one. See [Performance rules](Performance-Rules).

## Pages

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | The files, how a frame runs, how data flows from `World` to the screen |
| [The sea and the coast](The-Sea-And-Coast) | Continents ~10 minutes apart by boat, coast(), beaches and cliffs, countries, seafronts, harbours, viewpoints |
| [Forts and naval bases](Forts-And-Naval-Bases) | Star forts along the coasts, naval bases with a walkable aircraft carrier and submarines; fit-first contests, reclaimed land |
| [World generation](World-Generation) | Noise, settlements, urban density, zones, biomes, and the four height layers |
| [Rivers and bridges](Rivers-And-Bridges) | Distance-to-river from a noise gradient, levees, the humped deck, three bridge types, boatyards and speedboats |
| [Chunks and streaming](Chunks-And-Streaming) | `GeoBuilder`, building a chunk, the time-budgeted `ChunkManager`, colliders |
| [The ground shader](Ground-Shader) | One material for every face: surface encoding, grass/sand/rock/snow, four paving styles, water, lit windows |
| [Buildings and facades](Buildings-And-Facades) | Height from density, six skyscraper styles, the window and door rules, snapping fronts to the road |
| [Close-up detail](Close-Up-Detail) | More geometry on buildings up close without popping: add-only detail from records, faded by distance, built ahead |
| [Government districts](Government-Districts) | Every capital's 750 m axis - seat of government, mall, ministries, monument - in six architectures; drawing once and placing anywhere |
| [Industrial sites](Industrial-Sites) | Where sites go, the local `(u, v)` frame, the layout toolkit, each site type |
| [Estates and farms](Estates-And-Farms) | Billionaire estates (a site type that moved nothing existing), the supercar and the bunker stash; farm fields and the animals that wander, graze and run from you |
| [Car, cameras and HUD](Car-And-Cameras) | Arcade physics, collision response, jumping off crests, the five cameras, auto-aim |
| [Railways](Railways) | High-speed lines on viaducts beside the highways: why not over them, the clear strip, the height profile (three attempts), stations, solid trains to a timetable |
| [Amphitheatres](Amphitheatres) | Robot pits and national arenas: robots v zombies shows for the crowds |
| [Fast jets and the far view](Fast-Jets) | Flying a fighter (throttle, roll, stall, touchdown), autoland, the coarse land seen from high up |
| [Grass](Grass) | Grass round you: a patch that follows you, one instanced draw, only new cells uploaded |
| [Mountains and skiing](Mountains-And-Skiing) | Mountain ranges down every continent, ski resorts above the foothill towns: the lift, the summit hotel and its terrace, runs, skiing and snowboarding |
| [Traffic and the sky](Traffic-And-The-Sky) | Traffic on the roads, delivery lorries to depots and harbours, give way without deadlock, airliners overhead, cars on the drive, the detailed hatchback/van/lorry |
| [People](People) | Survivors in the towns: pottering, armed, in distress (help them for a reward); the ghost town fix |
| [Getting around](Getting-Around) | The start screen's choices, the sat nav (100 km search, the big arrow, safe teleports), a seat at the robots, the zombie setting |
| [Golf](Golf) | Golf courses (9 holes, level greens on rolling land) and the game: clubs, the hold-and-click swing, hook and slice, the ball's physics, a forgiving set of rules |
| [Flights](Flights) | Departures boards, planning a trip gate to gate (speed passes, heights, bank), the airliner, its cameras, the cloud deck |
| [Racing and the derby](Racing-And-Derby) | Racetracks and derby stadiums: the circuit and its speed limits, AI rivals and wreckers, prizes |
| [Compounds and missions](Compounds-And-Missions) | Walled compounds zombies can't enter, their turrets, food depots, and the job board |
| [The dragon](The-Dragon) | What comes for you after a minute in the air: the hunt, the rope-like spine, fire, being shot down |
| [Vehicles and helicopters](Vehicles-And-Helicopters) | One vehicle re-dressed per spec, parked vehicles baked into chunks, where they're left, flying, the parachute, tank shells and armour |
| [On foot](On-Foot) | Getting out (E), walking, the pistol, the shoulder camera, the three aim settings, game over and resurrection |
| [Weapons and gun shops](Weapons-And-Gun-Shops) | Cash from kills, five weapons and their models, grenades, where gun shops go, the glossy shop page and its turntable |
| [Zombies and effects](Zombies-And-Effects) | Spawning by density, the AI, and drawing hundreds of zombies into one buffer |
| [Performance rules](Performance-Rules) | The hard limits and the tricks that keep inside them |
| [Testing](Testing) | Headless Chrome screenshots, tools pages for pure logic, finding spots to photograph |
| [Code traps](Code-Traps) | Things a confident edit is most likely to break |

## Also in the repository

- [docs/DESIGN.md](https://github.com/edmozley/zombie-road-trip/blob/main/docs/DESIGN.md) - the design rules in plain English
- [docs/ROADMAP.md](https://github.com/edmozley/zombie-road-trip/blob/main/docs/ROADMAP.md) - what's done, known issues, ideas
- [README](https://github.com/edmozley/zombie-road-trip#readme) - controls, URL options, how to run it

## The grids at a glance

| Unit | Size | Why that size |
|---|---|---|
| Terrain sample (`CELL`) | 5m | Fine enough for kerbs and riverbanks, cheap enough to build a chunk in a few milliseconds |
| Terrain grid lines | every 10m | The wireframe look without drowning the screen in lines |
| City block / street grid (`BLOCK`) | 50m | A believable town block |
| Chunk (`CHUNK`) | 100m | Two blocks square; the unit of streaming and drawing |
| Highway grid (`HIGHWAY`) | 800m | Settlements sit on the intersections, industrial sites inside the squares |

All of them line up: 800 is a multiple of 100 and 50, so a chunk never straddles a highway square and a block never straddles a chunk.
