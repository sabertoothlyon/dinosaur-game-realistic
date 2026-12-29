# Dinosaur Game — Realistic

The same runner as [dinosaur-game-v2](https://github.com/sabertoothlyon/dinosaur-game-v2)
(same 8 dinosaurs, same jump/duck/score loop, one ~29 KB HTML file), with a
realistic-augmentation pass over the low-poly construction. Everything is
still procedural — no model or texture assets.

**Play:** https://sabertoothlyon.github.io/dinosaur-game-realistic/

![Screenshot](screenshot.jpg)

## What the realism pass actually does

1. **Anatomical forms** — subdivided, smooth-shaded geometry instead of
   faceted icosahedra; extra muscle-flow masses (chest, hip, jaw, thigh,
   shoulder); deterministic noise displacement along normals to break up
   silhouettes, with a left/right asymmetry term.
2. **Procedural skin** — a canvas-generated Voronoi scale texture set
   (color, normal, and roughness maps derived from the same cell field,
   tileable) applied to the animals; micro grain and rougher scale seams.
   The Velociraptor gets alpha-card feathers (canvas-painted barbs) on its
   arms, back, and tail fan.
3. **Light & life** — a subsurface-scattering approximation injected into
   the standard material shader (fresnel rim + wrap backlight, sun placed
   back-left to feed it); layered eyes (amber iris, pupil, clear cornea
   dome with clearcoat); spring-lagged secondary motion on tails, dewlaps,
   feather cards, plates, sail, and frill; ACES tone mapping, soft
   shadows, and distance fog.

Honest scope: this is still a stylized procedural animal at runner-game
scale — the techniques above are real and visible (smooth sculpted forms,
scale texture, feather cards, rim light), but it is not photoreal, and the
environment deliberately stays simple.

## How to play

- Pick a dinosaur (buttons or ←/→), then **Run**
- **Space / ↑** jump rocks, logs and thorn bushes
- **↓** duck under low branches (in the air it slams you down)
- Speed and score climb the longer you survive; best score is saved locally

## Tech notes

- Single `index.html`; game code comes first in the file, then Three.js
  0.160 loads from the unpkg CDN with jsDelivr as a fallback if unpkg is
  unreachable (so an internet connection is required to play).
