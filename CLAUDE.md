# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

A minimal single-file HTML5 Canvas animation: a cloaked shadow figure with glowing orange eyes, animated smoke particles, and atmospheric effects. No build system, no dependencies, no frameworks.

## Repository Structure

```
Goofing_off_in_Claude2/
└── index.html   # Entire project — HTML, CSS, and JS in one file
```

## How to Run

Open `index.html` directly in a browser. No server, install, or build step needed.

```bash
# Quick local server if needed for dev tools:
python3 -m http.server 8000
# then open http://localhost:8000
```

## Code Architecture (`index.html`)

The script is a canvas render loop driven by `requestAnimationFrame`. Everything lives in one `<script>` block.

### Key globals

| Variable | Purpose |
|---|---|
| `canvas`, `ctx` | The `<canvas>` element and its 2D context |
| `W`, `H` | Fixed canvas dimensions: 480 × 854 px |
| `t` | Frame counter, incremented each tick — drives all animations |
| `particles` | Array of 120 smoke particle objects |

### Render pipeline (called each frame in order)

1. `drawBG()` — dark purple-to-black linear gradient background
2. `updateParticles()` — move, fade, and recycle smoke particles
3. `drawParticles()` — draw each particle as a radial gradient circle
4. `drawGroundFog()` — ground-level fog overlay
5. `drawFigure()` — the cloaked figure (cape, torso, head, neck, glowing eyes)
6. `drawVignette()` — darkening radial gradient over the full canvas

### Figure drawing (`drawFigure`)

- All positioning is relative to `cx` (horizontal center with subtle sway) and fixed `headY` / `bodyTop` / `bodyBot` Y anchors.
- Animation uses `sway(amp, freq, phase)` — a `Math.sin` wrapper on `t`.
- Draw order within the figure: cape wings → torso → chest glint → head → hair → eyes → neck.

### Particle system

Each particle object: `{ x, y, r, vx, vy, alpha, hue }`. Particles drift upward, grow in radius, and fade out. When `alpha ≤ 0` or the particle exits the top, `newParticle(false)` respawns it from the bottom.

### Eye glow (`drawEye`)

Four concentric radial gradients per eye (outer glow layers, mid glow, bright core). Intensity pulses via `sway` keyed on the eye's `x` position to desync left and right eyes slightly.

## Conventions

- **No external dependencies** — keep everything in `index.html`.
- **No build step** — the file must open directly in a browser.
- **Fixed canvas size**: 480 × 854 (portrait phone ratio). Do not change unless intentional.
- **Animation state via `t`** — use `t` as the time variable for any new animations; do not introduce separate timers or `Date.now()` calls unless necessary.
- **`sway(amp, freq, phase)`** is the standard helper for sinusoidal animation — use it for any new oscillating motion.
- **Color palette**: very dark purples/blues for backgrounds (`#0a0810`, `#1a1626`), near-black for the figure (`#05040a`, `#06050c`), orange/amber for eye glow (`rgba(255,140,0,…)`, `rgba(255,200,60,…)`).
- **`ctx.save()` / `ctx.restore()`** wraps `drawFigure` — maintain this pattern for any new drawing functions that change canvas state.

## Git Workflow

- Default branch: `master`
- Feature branches follow the pattern: `claude/<description>-<id>` (e.g. `claude/add-claude-documentation-G3OTf`)
- Commit messages are short imperative sentences (e.g. `Add shadow figure animation from image`).
- Push with: `git push -u origin <branch-name>`

## Extending the Project

When adding new visual elements:
1. Add a new `drawX()` function following the existing pattern.
2. Insert it at the appropriate point in the `loop()` render order.
3. Use `t` and `sway()` for time-based animation.
4. Keep all code in `index.html` — no new files unless the user explicitly requests it.
