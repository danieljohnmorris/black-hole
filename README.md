# Black Hole

Raymarched black hole with a lensed accretion disk and multi-pass bloom, rendered in WebGPU with [vgpu](https://vgpu.sh/). Drag to orbit.

Source: adapted from the official `black-hole` example (revision `8ca322aa`) in [vercel-labs/vgpu](https://github.com/vercel-labs/vgpu), MIT licensed. The React example wrapper was replaced with a vanilla entry point and an esbuild bundle.

Live: https://black-hole.danieljohnmorris.com

## Build

```bash
npm install
npm run build   # bundles src/ into dist/ (index.js + index.html)
```

## Deploy

Multi-stage Dockerfile: node builds with esbuild, nginx serves `dist/`. Deployed on Dokploy as `black-hole.danieljohnmorris.com`.
