# Plucking Mango — pro-c29correct — PRO-C29

A browser physics sketch built with p5.js and Matter.js. A draggable stone is attached to a launcher constraint. When its body hits a mango, collision detection switches that mango from static to dynamic so it can fall.

## Current checkout

The JavaScript expects a `sprites/` folder containing `boy.png`, `tree.png`, `stone.png` and `mango.png`. Those files are missing from this checkout. Restore the original assets at those paths before previewing the sketch.

## Run locally

With Git and Python 3 installed, serve the repository from its root.

```sh
git clone https://github.com/ramcharan46/mango-slingshot-revision.git
cd mango-slingshot-revision
python -m http.server 8000
```

Open <http://localhost:8000> in a desktop browser. Keep the local JavaScript and image files beside `index.html`.

## Controls

Drag the stone with the mouse, release to detach it from the launcher, and press **Space** to reattach it. Reload to reset the scene.

## Files

[sketch.js](sketch.js) builds the scene and checks collisions. [launcher.js](launcher.js) handles the Matter.js constraint. [stone.js](stone.js), [mango.js](mango.js), [tree.js](tree.js) and [ground.js](ground.js) define scene objects. [index.html](index.html) loads the bundled libraries and project scripts.
