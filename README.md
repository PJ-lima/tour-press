# tour-press

Turns a 2D floor plan into a 360° virtual tour of a home that nobody has photographed, and may not be built yet.

[![Living room of the demo tour, with the floor plan map in the corner](assets/readme/tour.png)](https://pj-lima.github.io/tour-press/)

**[Open the demo tour](https://pj-lima.github.io/tour-press/)**: a two-bedroom flat of 78 m², modelled from a public floor plan. Click the arrows to walk between rooms, or use the map.

This is a demo project, with no client behind it.

## The problem

Homes sold off plan have no rooms to photograph. A buyer gets a drawing with measurements and has to imagine the rest. tour-press builds the flat in 3D from those measurements and publishes a tour that opens in any modern browser.

## How it works

```
floor plan ── measurements typed into geometry.py
geometry.py ── model_t2.py ──▶ scene.blend     3D flat, built by code in Blender
scene.blend ── render.py ──▶ renders/*.png     one 360° picture per room
renders/ ── build_tour.py ──▶ dist/            static web tour with a floor plan map
renders/ ── teaser.py ──▶ teaser.mp4           short film, 16:9 and 9:16
```

The measurements are read off the plan by a person. Everything after that is code. The output is a folder of static files, so any web host can serve it.

## Decisions worth a look

**The build refuses a door that leads into a wall.** Every arrow in the tour has a direction. Before writing any file, `build_tour.py` works out where each real opening is, seen from the camera, and stops if an arrow points outside it. It also stops if a room cannot be reached. The demo has 10 scenes and 23 arrows. Turning one of them towards a wall gives this:

```
sala → hall: yaw +100.0° cai FORA do vão [-146.9°, -131.2°] — aponta a parede. Centro do vão: -139.0°
```

(In English: the arrow at +100° falls outside the opening and points at the wall.) The check found three arrows that had never been set.

**One source for the measurements.** `geometry.py` is plain Python and does not import Blender. The 3D model, the arrow check and the map all read the same numbers, so they cannot drift apart.

**No camera inside the furniture.** With `--qa`, the model script rejects the scene if a camera ends up inside an object or too close to one.

**Pictures sized for phones.** Rooms are rendered at 6144 × 3072 and published as JPEG, at most 4096 pixels wide, because many phones cannot load a larger texture. That takes a room from about 35 MB to between 0.4 and 0.6 MB in the demo.

**The film uses the same pictures.** `teaser.py` moves a virtual camera over the finished 360° pictures with numpy and ffmpeg. There is no second render and no generated video.

## Run it

You need Blender 4.0.2, ffmpeg, and Python with numpy and Pillow. `pipeline/env.sh` holds the paths, so change them to match your machine.

```bash
source pipeline/env.sh

# 1. Download the free textures and models (once)
$PY assets/library/fetch.py

# 2. Build the 3D flat
$BLENDER -b --factory-startup -P projects/demo-t2/model_t2.py -- --stage all --save --qa

# 3. Render one 360° picture per room (slow, a graphics card helps a lot)
$BLENDER -b projects/demo-t2/scene.blend -P pipeline/render.py -- \
    --out projects/demo-t2/renders --samples 128 --res 6144

# 4. Build the tour and open it at http://localhost:8000
$PY pipeline/build_tour.py projects/demo-t2
python3 -m http.server -d projects/demo-t2/dist

# 5. Optional: the short film
$PY pipeline/teaser.py projects/demo-t2
```

For another home, copy `projects/demo-t2` and change `geometry.py`, the model script and `tour.json`.

## What is missing

- The plan is not read automatically. Someone types in the measurements.
- The model script is written for this flat, so a new home needs its own furniture and layout work.
- Code comments and error messages are in Portuguese.

## Built with

Python, Blender (Cycles), [Pannellum](https://pannellum.org/), numpy, Pillow and ffmpeg. Textures, lighting and furniture models are CC0, from [Poly Haven](https://polyhaven.com/).

Written by Paulo Lima with AI coding tools. The commit history shows where.
