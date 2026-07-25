# VELOCE — Engineered for Velocity

A single-file, cinematic shoe-brand landing site built with a real Three.js glTF model, GSAP ScrollTrigger, and Lenis smooth scroll. No build step, no framework — open `index.html` and it runs.

Live: [add your GitHub Pages link here]

## Features

- **Real 3D model** — loads the Khronos/Shopify `MaterialsVariantsShoe.glb` sample asset via `GLTFLoader`, straight from `raw.githubusercontent.com`. No placeholder geometry.
- **Colorway configurator** — Midnight / Beach / Street are genuine `KHR_materials_variants` material swaps on the mesh, not texture overlays or CSS filters.
- **Scroll-driven rotation** — the shoe completes exactly one 360° turn from the top of the page to the bottom, tied to scroll position.
- **Scrollytelling** — a pinned 3-step technology section (Geometry → Layup → Finish) driven by GSAP ScrollTrigger + Lenis.
- **Interactive stage** — in the configurator, the model becomes drag-to-rotate with inertia damping and mouse parallax.
- **Real product photography** — sourced from Pexels per colorway, no AI-generated or placeholder imagery.
- **Origin-UI-inspired dark system** — near-black surfaces, volt-green accent, Space Grotesk / Inter / JetBrains Mono type stack.

## Stack

| Purpose | Library | Source |
|---|---|---|
| 3D rendering | Three.js r0.165.0 | unpkg (ESM importmap) |
| Model loading | `GLTFLoader` | three/addons |
| Scroll animation | GSAP 3.12.5 + ScrollTrigger | cdnjs |
| Smooth scroll | Lenis 1.3.25 | jsdelivr (ESM) |
| Fonts | Space Grotesk, Inter, JetBrains Mono | Google Fonts |

## Project structure

```
shoe-brand/
├── index.html   # the entire site — markup, styles, and scripts
└── README.md
```

## Notes / attribution

- 3D model: *MaterialsVariantsShoe*, © Shopify, Inc., from the Khronos glTF Sample Assets repository — the same asset three.js's own official example uses to demonstrate `KHR_materials_variants`.
- Product photography: individual photographers via Pexels (free to use, no attribution required under the Pexels License).
- VELOCE is a concept/demo brand, not a real company.

## Known limitations

- No fallback UI if the model fails to load beyond a preloader message — worth adding a static image fallback for production use.
- Rotation and scroll-travel values are hand-tuned, not pulled from any real spec — adjust the multipliers inside the `animate()` function in `index.html` to taste.
- Not tested across a full browser matrix yet — built and syntax-checked, but give Safari and mobile a pass before treating it as production-ready.

## Open directly

(https://prashukjain078-coder.github.io/veloce-shoe-brand/)
