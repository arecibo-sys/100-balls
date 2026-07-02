# 🎱 100 Balls

Advanced physics simulation of 100 bouncing balls with elastic collisions, squash deformation, motion trails, and impact glow — in a beige + black palette.

**Live:** https://arecibo-sys.github.io/100-balls/

## Features

- **Real elastic collisions** — mass-weighted ball-to-ball collision resolution with positional correction
- **Squash & stretch** — balls deform on impact based on collision angle and speed, then recover
- **Motion trails** — fast balls leave fading trails for a sense of speed
- **Impact glow** — balls emit a colored glow flash on hard collisions
- **4 physics modes:**
  - **Gravity** — standard downward gravity with wall bouncing
  - **Zero-G** — no gravity, pure elastic bouncing in space
  - **Orbit** — gravity pulls toward screen center (orbital motion)
  - **Vortex** — tangential force creates a swirling vortex
- **Interactive controls:**
  - Move cursor — balls are attracted toward the mouse
  - Click — sends a burst wave that pushes balls outward
  - Drag — grab and throw the nearest ball
- **Live sliders:**
  - Ball count (20–300)
  - Bounciness / restitution (0.50–1.00)
  - Gravity strength (0.00–1.00)
- **Real-time stats** — ball count, collisions/sec, average speed, FPS
- **Radial gradient shading** — each ball has 3D-like depth with highlight
- **Physics substeps** — 2 substeps per frame for collision stability at high speeds
- **Responsive** — works on desktop and mobile (touch supported)
- **Auto-hiding controls** — UI fades out for a clean fullscreen experience

## Tech

- Pure HTML5 Canvas 2D, zero dependencies
- O(n²) collision detection (fine for ≤300 balls)
- 2 physics substeps per frame for stability
- RequestAnimationFrame with delta timing
- Mass-weighted elastic collision response

## Design

Beige + black dark theme with gold accents. Modern, minimal UI with auto-hiding controls and smooth transitions.