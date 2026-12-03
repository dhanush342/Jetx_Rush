# JetX Rush

A single-page 3D jet-moto racing game built with Three.js: a procedurally
generated canyon track (cliffs, a lake crossing, a big jump, chicanes,
hairpins), physics-based bikes with turbo boost and a magnet/grapple pole
mechanic, AI opponents, dynamic lighting/water/sky shaders, particle
effects, procedural sound, and a full title/countdown/HUD/results flow.

Runs as a static browser game on Vercel or any static host. Supports keyboard,
gamepad, and on-screen touch controls, with layouts and render scale that adapt
to phones, tablets, and laptops. Three.js is vendored locally, so the deployed
game does not need a runtime CDN or backend.

The start screen lets riders choose a name, bike paint color, and callout voice
language or turn callouts off. Preferences are saved in that browser. Voice
uses built-in speech synthesis when the browser supports it.

All of Three.js (core + the post-processing addons the game uses) is
vendored locally under `vendor/three/`, so the game runs fully offline —
no CDN and no internet connection required after you've unzipped it.

## Running it

Browsers block ES module imports (and the `<script type="importmap">`
this game uses) when a page is opened directly from disk (`file://`), so
you need to serve the folder over `http://` with any static file server.
Pick whichever you have available:

**Python (built in on most systems):**
```
python3 -m http.server 8000
```
then open `http://localhost:8000/` in your browser.

**Node.js:**
```
npx serve .
```
(or `npx http-server .`), then open the URL it prints.

**VS Code:** install the "Live Server" extension, right-click
`index.html`, and choose "Open with Live Server".

Use a recent Chrome, Firefox, Edge, or Safari — the game needs WebGL2.

## Controls

- **W / ↑** — Throttle
- **S / ↓** — Brake · powerslide · nose up in the air
- **A D / ← →** — Steer & lean
- **SHIFT** — Turbo (4 charges, slowly recharge)
- **SPACE (hold)** — Magnet: latch onto the glowing poles at tight
  corners to whip around them
- **R** — Reset to track
- **C** — Camera
- **M** — Mute
- **P** — Pause

A gamepad also works once connected.

## Files

```
index.html                    game (markup, styles, and game logic)
vendor/three/build/           three.module.js (r160)
vendor/three/examples/jsm/    postprocessing + shader addons used by the game
```
