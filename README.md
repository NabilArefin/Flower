# Flower — Lily Point-Lines

A standalone, zero-dependency interactive WebGL scene that procedurally generates and animates a bouquet of lilies from hundreds of thousands of points and fine lines against a black canvas.

## Features

- **Procedural Botanical Geometry:** Renders three open crimson-and-pink lilies (with ruffled tepals, nectar guides, speckles, stamens, anthers, and pistil), a wilted lily, an unopened bud, leaves, curved stems, fine edge hairs, and delicate horizontal point-line threads.
- **Organic Shader Motion:** Custom GLSL vertex shader drives a gentle breathing sway, surface ripples, grain shimmer, and swaying petal hairs.
- **Deterministic Seed:** Uses a fixed PRNG seed (`20261110`) so the composition is repeatable across loads.
- **Zero Dependencies:** Single self-contained `index.html` file — no build step, bundler, or external libraries required.

## Controls

- **Move pointer / drag on touch:** Smoothly tilt and view the bouquet from different angles.
- **Spacebar:** Pause or resume the animation.
- **Resize window:** Automatically adapts to viewport dimensions and device pixel ratio.

## Running Locally

Open `index.html` directly in any modern browser with WebGL enabled, or serve the folder over HTTP:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

Because the project is a static `index.html` at the repository root, it deploys out of the box on **GitHub Pages**, **Vercel**, **Netlify**, or any static web host.
