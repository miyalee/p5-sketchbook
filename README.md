# Interactive Media — p5.js Sketchbook

p5.js work made for **Interactive Media** at **UTS**, August–November 2026: a final project, and a series of weekly
sketches that each take a single interaction: click, tap, drag, voice, etc.

### [View the code — github.com/miyalee/p5-sketchbook](https://github.com/miyalee/p5-sketchbook)

---

## Final project

<a href="https://miyalee.github.io/p5-sketchbook/A2B_WaterPlanet/"><img src="A2B_WaterPlanet/media/version2.png" width="780"></a>

### [Water Planet](https://github.com/miyalee/p5-sketchbook/tree/main/A2B_WaterPlanet) · [▶ Run live](https://miyalee.github.io/p5-sketchbook/A2B_WaterPlanet/)

**23 Oct – 13 Nov 2026** · *drag · click · scroll · panel* · p5.js 2.x, WebGL, p5.strands

A 3D planet made entirely of water, with a glowing energy core inside, turning slowly in space. You shape its
ecosystem by arranging ice floes, tornadoes and schools of fish on it, and fine-tune everything from the waves to
the elements in a live settings panel. Inspired by the space exploration game *Outer Wilds*.

- **Water on the GPU** — a p5.strands shader layers flowing 3D noise for every point and every pixel, so the waves
  keep moving and the surface stays sharp however close you zoom.
- **A see-through planet** — face culling draws the planet in halves, with the core and the elements layered in
  between, so you can see right through it from the front.
- **Models built from triangles** — ice floes, spiral tornado strokes and fish bodies are all meshes built once and
  reused every frame.
- **Direct interaction in 3D** — the pointer becomes a ray through the camera, so any element can be picked, moved,
  resized or deleted from any angle.

---

## Weekly sketches

| | |
| --- | --- |
| <img src="A1A_WindowView/media/version1.png" width="380"> | **[A1A — Window View](https://github.com/miyalee/p5-sketchbook/tree/main/A1A_WindowView)** · [▶ Run live](https://miyalee.github.io/p5-sketchbook/A1A_WindowView/)<br>**6–21 Aug 2026** · *reload*<br><br>A pale sky seen through a window frame, drawn only from lines and ellipses. `noLoop()` freezes it after one pass, so the variation lives in the reload — every refresh scatters a new sky. |
| <img src="A1B_Diamond/media/version1.png" width="380"> | **[A1B — Diamond](https://github.com/miyalee/p5-sketchbook/tree/main/A1B_Diamond)** · [▶ Run live](https://miyalee.github.io/p5-sketchbook/A1B_Diamond/)<br>**22 Aug – 3 Sep 2026** · *click*<br><br>Nineteen rows of small diamonds resolve into one large diamond. Click and light ripples out through the tiles, each flashing as the wave reaches it — the whole stone catching the light the way a cut gem does when it turns. |
| <img src="A1C_Communication/media/version2.png" width="380"> | **[A1C — Communication](https://github.com/miyalee/p5-sketchbook/tree/main/A1C_Communication)** · [▶ Run live](https://miyalee.github.io/p5-sketchbook/A1C_Communication/)<br>**2–4 Sep 2026** · *tap left / tap right*<br><br>A phone with no keyboard. Tap the left half and someone speaks; tap the right half and you answer. Neither of you chooses the words — it is the easy back-and-forth of a chat that never needed to mean anything. |
| <img src="A1D_StrokeBlooming/media/version1.png" width="380"> | **[A1D — Stroke Blooming](https://github.com/miyalee/p5-sketchbook/tree/main/A1D_StrokeBlooming)** · [▶ Run live](https://miyalee.github.io/p5-sketchbook/A1D_StrokeBlooming/)<br>**6–11 Sep 2026** · *drag*<br><br>A drawing tool that won't let you keep a line. Flowers open along the path you trace, hold for three seconds, then fade — the Chinese idiom 妙笔生花, "a wondrous brush grows flowers", taken at its word. |
| <img src="A1E_CatsInTheDark/media/version2.png" width="380"> | **[A1E — Cats in the Dark](https://github.com/miyalee/p5-sketchbook/tree/main/A1E_CatsInTheDark)** · [▶ Run live](https://miyalee.github.io/p5-sketchbook/A1E_CatsInTheDark/)<br>**15–18 Sep 2026** · *microphone*<br><br>Twenty cats asleep in a dark room. Speak and their eyes open one by one, like little lasers coming on across the floor. Duration wakes them, not volume — the room responds to sustained presence, not to a shout. |
| <img src="A1F_Tornado/media/version1.png" width="380"> | **[A1F — Tornado](https://github.com/miyalee/p5-sketchbook/tree/main/A1F_Tornado)** · [▶ Run live](https://miyalee.github.io/p5-sketchbook/A1F_Tornado/)<br>**30 Sep – 3 Oct 2026** · *drag · panel*<br><br>A cartoon tornado in 3D, thirty stacked rings that spin, swell and sway, fading from earth brown at the tip to storm grey at the top. Drag to walk around it; a live panel reshapes the tornado, its colours and its spin while it runs. |
| <img src="A1G_PhotoPixelator/media/version1.png" width="380"> | **[A1G — Photo Pixelator](https://github.com/miyalee/p5-sketchbook/tree/main/A1G_PhotoPixelator)** · [▶ Run live](https://miyalee.github.io/p5-sketchbook/A1G_PhotoPixelator/)<br>**5–6 Oct 2026** · *slider · hover*<br><br>A portrait rebuilt from blocks of colour. Slide to make the blocks finer or coarser, and hover over the photo to read the exact colour of the block under the cursor. |

---

## Running them

To run locally, serve the repo from its root:

```bash
npx http-server -p 8000
```

Then open <http://localhost:8000> .

## Built with

[p5.js 2.x](https://p5js.org/)

## Layout

```
A1X_ProjectName/
├── index.html      entry point
├── sketch.js       the work
├── css/style.css
├── js/             vendored p5.js (+ addons where used)
├── assets/         sprites, where the piece needs them
├── media/          version1.png, version2.png, demo.mp4
└── README.md       concept, inspiration, how it works
```
