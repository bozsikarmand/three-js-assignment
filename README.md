**English** · [Magyar](README.hu.md)

# Bar project (three.js assignment)

Interactive 3D bar room built with [three.js](https://threejs.org) r96 as a computer graphics assignment (BSc Computer Science, 5th semester, 2018/19).

Live: <https://bar.armands.dev>

## Status

Coursework, completed in 2018/19. In 2026 it was moved to Cloudflare and given this README. The only change to the app since then is an English/Hungarian switch for the overlay texts (bottom right, remembered in `localStorage`; the default follows the browser language); the scene itself is unchanged.

## Features

The task was to model a bar with built-in three.js geometries and to show animation, interaction and lighting:

- **Scene:** floor, walls and ceiling; a full bar counter (bar top, drinks shelf, beer tap, glasses) and a pool table (green baize, balls, cues), plus other furniture (tables, bar stools, jukebox, fridge).
- **Animation:** a door opened and closed from the keyboard (tweened) and a ceiling fan that rotates on its own.
- **Interaction:** the scene can be orbited and zoomed with the mouse; the ceiling and two walls can be hidden; info panels with the author, the course and the key list are shown while F1 is held.
- **Lighting:** ambient light, a switchable point light, a spotlight, Lambert and Phong materials.
- **Extras:** textured objects (textures made in GIMP), a pool ball modelled and UV-unwrapped in Blender (OBJ + MTL), positional audio from the jukebox, an FPS counter.

## Assignment requirements

The grading checklist of the assignment, with the points for each part:

- **Static geometric models (3 points):** the bar room (floor, walls, ceiling), with the ceiling and two neighbouring walls removable; a full bar counter and a pool table, each built from at least four built-in three.js geometries; at least three other static objects.
- **Use of built-in three.js geometries (1 point).**
- **Animation (2 points):** at least two animated objects, one moved by the keyboard or mouse (the door) and one moving on its own on a timer (the fan).
- **Interaction (1 point):** the scene can be rotated; the author's name, programme and academic year at the top left; the list of usable keys at the top right; the texts toggled with F1.
- **Lighting (2 points):** ambient light, at least one switchable point light, at least one spotlight, materials that react to light (Lambert or Phong).
- **Bonus (at most 4 points):** textured objects, Blender texturing (1 point), tween animation (1 point), further advanced features (1–2 points): positional audio for the jukebox and FPS statistics.

## Run locally

The page loads models, textures and audio with XHR, which browsers block on `file://`, so serve the folder over HTTP. There is no build step and there are no dependencies: three.js and its loaders are vendored in `js-r96/`.

```sh
git clone https://github.com/bozsikarmand/three-js-assignment.git
cd three-js-assignment
python3 -m http.server 8000      # any free port works
# open http://localhost:8000/
```

Any static server works (for example `npx serve .`). There are no automated tests.

## Controls

| Input | Action |
|---|---|
| Mouse drag / wheel | orbit and zoom (TrackballControls) |
| F1 (hold) | show the info panels: author and course, key list |
| EN / HU (bottom right) | switch the language of the texts |
| 1 / 2 | hide / restore the ceiling and two walls |
| 3 / 4 | point light off / on |
| 5 / 6 | other lights off / on |
| `-` / `+` (also on the numpad; `-` and `=` on US/UK layouts) | pause / resume the jukebox music |
| C / V | open / close the door |

Browsers only start audio after a user gesture, so press `+` once if the music does not start.

## Files

| Path | Contents |
|---|---|
| `index.html` | the whole scene (inline script) |
| `js-r96/` | three.js r96, OBJ/MTL loaders, TrackballControls, tween.js, stats.js, dat.GUI |
| `assets/models/`, `assets/texture/`, `assets/sound/` | models, textures, music |
| `assets/sources/` | GIMP (`.xcf`) and Blender (`.blend`) source files |
| `wrangler.toml`, `_headers`, `.assetsignore` | Cloudflare static-assets deploy (bar.armands.dev) |

The texture sources open in a recent GIMP.

## Modelling the pool ball

I. Texture image in GIMP:

1. 512×512 px. A power of two, so neither three.js nor the browser has to resize it, and there is no warning.
2. Fill with a black background.
3. Set up grid lines.
4. On a transparent layer, a circular selection with the Ellipse tool, aligned to the grid.
5. Fill the selection with white.
6. Write the number in a sans-serif font at 62 px (antialiasing, hinting: medium, box: dynamic).

II. Blender:

1. Delete the default cube.
2. Add a UV Sphere, then give it a material and a texture.
3. Add a UV map.
4. In the texture settings, set the mapping to UV and select the UV map.
5. In UV Editing, select an edge loop along a latitude (Alt).
6. Split the sphere into bands (Ctrl+E → Mark Seam).
7. Select the elements and unwrap them.
8. Move the resulting discs into place.
9. Export as OBJ.

## Deployment

Cloudflare Workers static assets (`wrangler.toml`, worker `bar-armands-dev`, `directory = "."`), deployed with `npx wrangler deploy`. `_headers` sets `Cache-Control: no-cache`; `.assetsignore` keeps repository files out of the upload.

## Licence

No licence file. All rights reserved. The vendored libraries in `js-r96/` keep their own licences.

Music (`assets/sound/free.mp3`): Rolemusic, ["The Pirate And The Dancer"](https://freemusicarchive.org/music/Rolemusic/The_Pirate_And_The_Dancer/04_rolemusic_-_the_pirate_and_the_dancer/) (Free Music Archive), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The file is unchanged. The info panel of the scene shows the same credit.

## Author

Armand Viktor Bozsik
