# Testing

There is no Node and no test framework. Testing is done with headless Chrome, in two ways: screenshots of the game for visuals and errors, and small throwaway HTML pages for pure logic.

## URL options for testing

| Option | What it does |
|---|---|
| `x`, `z`, `heading` | Start position and direction. `heading=0` faces +z; π/2 faces +x |
| `cam=0-4` | Camera: chase, far, close, drone, cockpit |
| `sky=dusk\|day\|night` | Sky mode |
| `q=low\|medium\|high` | Quality preset |
| `seed` | World seed (default 1337) |
| `demo=N` | Auto-start and drive forward for N seconds, firing |
| `horde=N` | Drop N zombies on the road just ahead |
| `nav=N` | Preselect the Nth place in NEARBY |
| `foot=1` | Start on foot |
| `aim=mouse\|assist\|auto` | The aim setting on foot |

## Screenshots

Use a **fresh browser profile every time**. With Apache's `headers_module` off, a reused profile can serve stale cached modules, and that once produced a fake "teleport" bug that was really old code.

```powershell
$chrome="C:\Program Files\Google\Chrome\Application\chrome.exe"; $out="C:\temp\zrt"
Remove-Item -Recurse -Force "$out\chrome-fresh" -ErrorAction SilentlyContinue
Start-Process -FilePath $chrome -ArgumentList @("--headless=new","--use-angle=swiftshader","--enable-unsafe-swiftshader","--window-size=1280,720","--virtual-time-budget=5000","--enable-logging=stderr","--v=0","--user-data-dir=$out\chrome-fresh","--screenshot=$out\shot.png","http://localhost/zombie-road-trip/?demo=0.01&q=medium&x=3&z=-300&cam=1") -RedirectStandardError "$out\err.txt" -Wait
Select-String -Path "$out\err.txt" -Pattern "\[zrt\]|Uncaught|Error"
```

- `--use-angle=swiftshader --enable-unsafe-swiftshader` gives WebGL without a GPU.
- `--virtual-time-budget` lets the page run its timers and animation frames before the shot.
- The stderr log carries the console, so `[zrt]` (chunk build timing) and any `Uncaught` errors show up there.

### Hiding the start banner

The "Find petrol. Find ammo. Don't stop." banner fades over 3 seconds of game time, but headless only renders a few frames, so it's still showing in the shot. For clean screenshots (like the ones in this wiki), wrap the game in a same-origin iframe and hide it with CSS. Save this as `tools/shot.html` and screenshot `tools/shot.html?...` with the same query string:

```html
<!doctype html><html><head><style>html,body{margin:0;height:100%;overflow:hidden;background:#000}iframe{border:0;width:100%;height:100%}</style></head>
<body><iframe id="f"></iframe><script>
// Screenshot wrapper: loads the game with the given query and hides the start banner.
const f = document.getElementById('f');
f.addEventListener('load', () => { const s = f.contentDocument.createElement('style'); s.textContent = '#msg{display:none!important}'; f.contentDocument.head.appendChild(s); });
f.src = '../index.html' + location.search;
</script></body></html>
```

### Setting up a scene: `tools/run.html`

Headless Chrome under SwiftShader manages **two or three frames** of the full game before the screenshot - however long the virtual time budget. So anything that needs the game to run for a while (the camera catching up after a teleport, a shell flying to its target) won't happen on its own. The answer is a stage page that loads the game in a same-origin iframe, then calls into `window.zrt` to put things exactly where they need to be:

- `zrt.settle()` runs the camera update with a huge time step, so it lands where it's going at once;
- `zrt.vehicleFire()` fires the vehicle's gun once, now;
- `?dragon=N` brings the dragon after N seconds in the air, and `zrt.dragon` can be placed by hand;
- `zrt.toggleVehicle()`, `zrt.vehicleNearby()`, `zrt.fleet`, `zrt.TAKEN` drive and inspect getting in and out;
- pausing (a `KeyP` keydown on the iframe's window) stops the game moving the camera, for still shots you aim yourself;
- shells and grenades can be stepped by calling `zrt.grenades.update(1/60, ...)` in a loop.

The vehicle pictures in this wiki came from scenes like that: a line-up of every vehicle added to `zrt.fleet`, a helicopter raised 40 m with its rotor set spinning, a parachute jump with the canopy forced open. A small `<pre>` overlay printing positions each frame is worth having: it's how the "parachute is off the top of the screen" shot turned out to be "the camera is still 14 m below the player after 3 frames".

### What headless can and can't tell you

| Good for | Not good for |
|---|---|
| JavaScript errors | Frame rate (SwiftShader is software rendering) |
| How a place looks | Anything that needs many frames: long drives, AI behaviour over time |
| Chunk build time per chunk (`[zrt]`) | How it feels to drive |

After a big visual change, the only real performance test is someone's FPS counter (top left) on ordinary hardware.

## Testing pure logic: a tools page

Because `world.js` is pure, you can import it into a throwaway page and ask it questions. Put the page in `tools/` (it's in `.gitignore`), give it an import map, write the results into the DOM, and read them with `--dump-dom`:

```html
<!doctype html><html><body><pre id="out">working</pre>
<script type="importmap">{"imports":{"three":"../vendor/three.module.js"}}</script>
<script type="module">
import { World } from '../src/world.js';
const w = new World(1337), out = {};
for (let i = -4; i <= 4; i++) for (let j = -4; j <= 4; j++) {
  const s = w.siteForCell(i, j);
  if (s) out[s.type] = out[s.type] || { name: s.name, cx: s.cx, cz: s.cz };
}
document.getElementById('out').textContent = JSON.stringify(out, null, 1);
</script></body></html>
```

```
chrome --headless=new --virtual-time-budget=20000 --dump-dom http://localhost/zombie-road-trip/tools/find.html
```

### Finding a spot to photograph

The same approach finds places worth looking at: the first site of each type, highway river crossings, a desert stretch. To photograph a site, spawn the car on its access road outside the gate, facing in. In the site's own frame that's `siteToWorld(s, s.gateU, -70)`, and the heading that faces inward is:

```js
const HEAD = { n: 0, s: Math.PI, w: Math.PI / 2, e: -Math.PI / 2 };
```

Don't spawn inside a building: the collision code will push the car out, but the shot will be of a wall. The drone camera (`cam=3`) sits too close to show a whole site; the far camera (`cam=1`) from outside the gate works better.

Delete `tools/` when you're done.

### A logic page with fake objects

`rayHit`, `nearestToRay` and the player's movement don't need a real world. A logic page can build fake ones: a `world` whose `height()` returns 0, a `chunks` whose `collidersNear()` returns one wall, and zombies as plain `{x, z, y, state}` objects on a `Zombies` made with `Object.create(Zombies.prototype)` (no scene needed). The checks on the [On foot](On-Foot) page were run that way.

### Firing in a test

Headless Chrome runs too few frames for a held trigger to fire much. `zrt.fireOnce()` fires one shot of the current weapon immediately, so a wrapper page can set the inventory, fire each weapon into a `?horde=40`, and write the ammo, kills and cash into its own page. The shop was tested the same way, by opening it with `zrt.openShop()` and clicking its real buttons.

### Timers outrun frames (and dump-dom draws none)

Two lessons from testing shots against walls in the real game:

- **With `--screenshot`, timers race ahead of drawing.** SwiftShader is slow, so "wait 2.5 seconds" in a test page can pass with only a frame or two drawn. The camera hadn't even turned round yet. Waiting for frames (`requestAnimationFrame` in the game's window) is better, but the headless browser can still stall.
- **With `--dump-dom`, the game draws no frames at all.** Anything that depends on the game loop (the camera following you) never happens.

What works: **don't depend on frames.** Set up the state yourself (place the player, point `zrt.camera` where the shoulder camera would be, aimed at the target the way a player would aim), call `zrt.fireOnce()`, and read the result at once. And always include a **control**: the wall test fired the same shot once through a building (0 kills) and once in the open (4 kills). The first version "passed" the wall test while the camera was pointing the wrong way entirely, and only the failing control showed it.

### When the test needs real time: post the result to PHP

Under `--virtual-time-budget`, `performance.now()` doesn't move during your script, so every timing reads 0 ms. Without it, `--dump-dom` writes the page out before a long test has finished. The fix (16 Dec): run Chrome headless with no dump, and have the test page **post its result** to a two-line PHP file in `tools/`:

```php
<?php file_put_contents(__DIR__ . '/result.txt', file_get_contents('php://input'));
```

`tools/run.sh page.html` deletes `result.txt`, starts Chrome in the background with a fresh profile, waits until the file appears, kills Chrome and prints it. The stage page has a `report=1` mode that does the same after the game has run 20 frames (with `tp=x,z` to stand somewhere and `pressE=1` to press E), which is how the bunker stash and taking a supercar were tested. A logic page can also import an older copy of the source (`git archive HEAD src | tar -x -C tools/ --transform 's,^src,old,'`) to prove a change moved nothing.

## Testing from the console

In a normal browser, `window.zrt` exposes `world`, `chunks`, `car`, `zombies`, `scene`, `camera` and `renderer`:

```js
zrt.world.describe(zrt.car.pos.x, zrt.car.pos.z)   // where am I?
zrt.renderer.info.render.calls                       // draw calls this frame
zrt.chunks.chunks.size                               // chunks loaded
```

## Related

- [Performance rules](Performance-Rules)
- [Code traps](Code-Traps)

## Flights and jets (16 Dec)

- `zrt.fly(i)` starts flight `i` from the nearest airport; `zrt.flights.flight.t = 200` jumps ahead (forward only); `zrt.flightCam(m)`.
- A jet in the air: `zrt.car.setSpec('jet'); zrt.car.place(x, 0, z, heading); zrt.car.onGround = false; zrt.car.pos.y = 3000; zrt.car.v = 300;` then `zrt.toggleAutoland()`, and `zrt.autoland().t = ...` to jump along the landing.
- Logic tests import `flights.js` and `car.js` straight into a page: a `Car` runs headless with a stub `chunks` (`floorAt` and `collidersNear`), which is how the jet's take-off, turn, stall and touchdown were checked.
- Headless Chrome draws only a few frames a second and caps `dt` at 0.05, so anything held in real time (a key press) runs several times slower. Check physics in a logic page, and positions and pictures on the stage.

