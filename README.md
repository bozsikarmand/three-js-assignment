# Bar project (three.js assignment)

Interactive 3D bar room built with [three.js](https://threejs.org) r96 as a
computer graphics assignment (BSc Computer Science, 5th semester, 2018/19).
Live: <https://bar.armands.dev>

The task was to model a bar with built-in three.js geometries and to show
animation, interaction and lighting:

- **Scene:** floor, walls and ceiling; a full bar counter (bar top, drinks
  shelf, beer tap, glasses) and a pool table (green baize, balls, cues), plus
  other furniture (tables, bar stools, jukebox, fridge).
- **Animation:** a door opened and closed from the keyboard (tweened) and a
  ceiling fan that rotates on its own.
- **Lighting:** ambient light, a switchable point light, a spotlight, Lambert
  and Phong materials.
- **Extras:** textured objects (textures made in GIMP), a pool ball modelled
  and UV-unwrapped in Blender (OBJ + MTL), positional audio from the jukebox,
  an FPS counter.

The original Hungarian assignment notes, including the Blender modelling steps,
are in [OLVASSEL.txt](OLVASSEL.txt).

## Run locally

The page loads models, textures and audio with XHR, which browsers block on
`file://`, so serve the folder over HTTP. No build step and no dependencies:
three.js and its loaders are vendored in `js-r96/`.

```sh
git clone https://gitlab.com/bozsikarmand/three-js-assignment.git
cd three-js-assignment
python3 -m http.server 8000      # any free port works
# open http://localhost:8000/
```

Any static server works (for example `npx serve .`).

## Controls

| Input | Action |
|---|---|
| Mouse drag / wheel | orbit and zoom (TrackballControls) |
| F1 (hold) | show the info panels: author and course, key list |
| 1 / 2 | hide / restore the ceiling and two walls |
| 3 / 4 | point light off / on |
| 5 / 6 | other lights off / on |
| `-` / `+` (also on the numpad; `-` and `=` on US/UK layouts) | pause / resume the jukebox music |
| C / V | open / close the door |

Browsers only start audio after a user gesture, so press `+` once if the music
does not start.

## Files

| Path | Contents |
|---|---|
| `index.html` | the whole scene (inline script) |
| `js-r96/` | three.js r96, OBJ/MTL loaders, TrackballControls, tween.js, stats.js, dat.GUI |
| `assets/models/`, `assets/texture/`, `assets/sound/` | models, textures, music |
| `assets/sources/` | GIMP (`.xcf`) and Blender (`.blend`) source files |
| `wrangler.toml`, `_headers`, `.assetsignore` | Cloudflare static-assets deploy (bar.armands.dev) |

Music: Rolemusic, "The Pirate And The Dancer" (Free Music Archive).
