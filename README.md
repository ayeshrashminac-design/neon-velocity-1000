# NEON VELOCITY 1000

The 1,000 km/h endless racer — a browser-playable 3D hover-jet game.
Pilot a futuristic jet with three long exhaust trails down a smooth,
endless dirt track that cycles through three sectors forever:

1. **IRON BREEZE** — alien dusk desert, purple sky, twin moons, rock
   spires, crashed wreckage and stone gate arches.
2. **THE CORK** — a bright orange canyon with layered rock walls and
   arches over the track.
3. **BRAIDED RIVER** — green pine forest with a river running beside
   the track and waterfalls on the cliffs.

Minimal HUD: score/combo and pace delta top-left, sector name with a
thin progress line and distance top-centre, race time top-right, hull
bottom-left, and a huge speed readout with the boost meter bottom-right.
Polish pass: 3-2-1-GO countdown with beeps, sector-change banners,
near-miss popups with a whoosh, combo pop animation, low-hull warning
pulse, speed readout that heats up amber near 1,000 km/h, blinking
navigation lights and pulsing engine glow on the jet, longer/brighter
exhaust trails on boost, glowing track-edge bars and arch trim, and a
three-stop sky gradient with sun/moon glow per biome.

Everything is procedural — no external models or textures. All code is
original. The only dependency is [Three.js](https://threejs.org/)
(r160, pinned) loaded from the jsDelivr CDN via an import map, so the
game needs an internet connection on first load. To make it fully
offline/self-contained, download `three.module.js` and
`examples/jsm/utils/BufferGeometryUtils.js` into the repo and point the
import map in `index.html` at the local copies.

## How to play

- Speed builds on its own toward cruise (~650 km/h). **Boost** to push
  past 1,000 km/h; boosting drains the boost meter, which refills over
  time, from near misses, and from rare cyan **boost cells**.
- Thread past track rocks closely for **near-miss combo** bonuses
  (orange chevrons on the dirt warn you a rock is coming). There is
  always a clear safe line — obstacles are placed fairly.
- Hitting a rock damages your **hull** and kills your speed. Hull
  slowly repairs if you avoid further hits. At 0% hull the run ends.
- Your best distance and score are saved in `localStorage` on the
  device.

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer | `A`/`D` or `◀`/`▶` | Drag left/right, or hold the left/right half of the screen |
| Boost | `Shift` or `Space` | Hold the **BOOST** button |
| Brake | `S` or `▼` | Hold the **BRAKE** button |
| Pause | `P` or `Esc` | `❚❚` button |
| Mute | `M` | Speaker button |
| Start / restart | `Enter` | On-screen button |

Works in portrait and landscape, optimized for both: portrait pulls
the camera back with a wider FOV and thumb buttons clear of the HUD;
landscape uses a compact HUD with BOOST/BRAKE in the bottom corners so
the track centre stays clear. True multi-touch — steer with one finger
while holding BOOST with another. Safe-area insets (notch) respected,
and page scroll / pull-refresh / pinch-zoom are blocked during play. Sound (procedural WebAudio engine/boost/crash) only
starts after you tap Start, and can be muted any time.

## Play it on GitHub Pages

This repo is a static site — `index.html` at the root is the whole game.

Repo → **Settings → Pages** → *Build and deployment* → Source:
**Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
The game appears at `https://<username>.github.io/<repo>/` within a
minute or two. (GitHub Pages from a private repo needs a paid plan;
on the free plan, make the repo public first.)

## Run locally

Any static server works (ES modules need `http://`, not `file://`):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Debug URL parameters (handy for screenshots/testing):
`?autostart=1` skips the title screen, `?countdown=0` skips the
3-2-1-GO countdown, `?s=1300` starts 1,300 m in
(e.g. inside THE CORK; `?s=2500` for BRAIDED RIVER), `?boost=1`
holds boost, `?speed=980` starts at that speed, `?ff=4` fast-forwards
game time. They can be combined: `?autostart=1&s=2500&boost=1&speed=980`.

## Tech & performance notes

Built mobile-first, in a single `index.html`:

- **Adaptive quality tiers** from measured frame time: pixel ratio
  steps between 1.0 and 1.5 (starting at 1.25 on touch devices) and
  fog/draw distance trims under load, stepping back up with headroom.
  MSAA off on touch GPUs, `powerPreference: 'high-performance'`,
  auto-pause when the tab is hidden, and orientation changes resize
  cleanly without stretching.
- **No shadow maps** — fake blob shadow under the jet, hemisphere +
  directional lighting, flat-shaded low-poly props.
- **Fixed-step physics** (120 Hz substeps): inertial lateral steering
  with speed-sensitive authority and a soft track edge, acceleration /
  boost-surge / brake curves with aero drag, bounce-away rock impacts,
  hover-suspension spring, and a spring-damped chase camera — the same
  feel at 30, 60 or 120 fps.
- **Streamed, recycled world**: the track is an analytic smooth curve;
  14 terrain chunks in a ring are rebuilt ahead of you and reused
  behind you, so nothing accumulates and there are no seams or gaps.
- **Instancing everywhere**: rock spires, pine trees, shrubs, arches,
  wreckage, waterfalls, obstacles, warning markers and boost cells are
  each a single `InstancedMesh` (roughly 60 draw calls total).
- **Smooth colour-blended terrain** with low-frequency variation only —
  no noise textures, no speckle, no world particles. The only effects
  are the three exhaust-trail ribbons and subtle speed lines at boost.
- **No heavy postprocessing** — ACES tone mapping with per-biome
  exposure, fog, a gradient sky shader (horizon haze, smooth cloud
  strata, sun/moon glow), two parallax mountain-silhouette layers,
  strata-banded displaced-boulder obstacles, segmented stone arches with
  keystones/banners, tiered conifers, detailed wreckage, a multi-part
  lathed-fuselage jet with swept prism wings/intakes/nacelles, animated
  river/waterfall bands,
  layered exhaust trails with boost wingtip trails, and a soft
  radial-gradient blob shadow. All procedural, no textures/speckle.
- Deterministic per-chunk seeding, so the world is consistent as
  chunks recycle; obstacles are capped at two per 40 m chunk with a
  guaranteed gap, and boost cells are deliberately rare.
## Dimensions (metres)

One consistent scale system (`DIM` in `index.html`): track 17.2 m between
edge bars with a flat dirt bed to ±9.5 m; jet 4.7 m wingspan × 8.2 m long
(reduced from 5.4 m so obstacle gaps are comfortably passable), hovering
with its belly ~0.55 m over the dirt; obstacle boulders 1.7–2.9 m wide
and 1.9–2.7 m tall with collision matched to the visual mesh and the
jet's plan shape (nose/engines/wings); arch gates 17.4 m inner width with
8.7 m clearance. The jet centre is soft-limited to ±5.9 m so a wingtip
always stays inside the edge bars.

Obstacle placement guarantees a fair line: a smooth safe lane
(`safeLat(s)`, max slope 0.035 m/m) always exists, and every rock centre
is at least rock collision half-width + jet half-span + 0.9 m from it —
a clear corridor of wingspan + 1.8 m around the safe lane at every rock,
a largest visual gap of at least wingspan + 2.0 m at every rock
cross-section, and rocks at least 16 m apart longitudinally so no wall
or impossible S-turn can form at boost speed.

## Advanced graphics & VFX

Custom shaders for the sky (aurora bands over the dusk desert), exhaust
trails (soft-edged, flickering core), waterfall streaks and flowing
river sheen; baked vertex AO on terrain creases/track edges; higher-
fidelity procedural models (jet nozzle petals/intake centre-bodies/
canopy frame/wing fences, segmented arch voussoirs, tiered conifers,
mid-ground crystal/mesa/moss-rock props, gradient parallax ridges);
fake-bloom additive glow on edge bars, arch trim, boost cells, moons/
sun and engine nozzles, plus an engine point light and under-glow.

Pooled VFX (no per-frame allocation, large soft sprites only — no
speckle): dust wake behind the jet, boost shockwave rings from the
nozzles, near-miss wind streaks + ring, hit spark/smoke burst, boost-
cell collection burst with HUD flash, sector-transition colour wash,
arch-pass trim flare, and a GO ring pulse. Particle/ring counts and
glow strength scale with the adaptive quality tier (reduced on the
low tier), so phone frame rates stay protected.

Responsive on every device: fluid `clamp()`/`vmin` HUD scaling with
safe-area insets, breakpoints for small phones, tablets and near-square
foldables, and camera framing that blends continuously by aspect ratio.
Quality scaling is deliberately gentle — VFX counts trim first, then fog,
and only then pixel ratio in small steps with a high floor, with slow
hysteresis so quality does not visibly yo-yo on mobile. A plain
rounded-corner outline fullscreen button (top-right, near pause) toggles
fullscreen where supported, with an add-to-home-screen hint fallback on
iOS Safari.
