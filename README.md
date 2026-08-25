# Day / Night Sky — Cinematic Cycle

Immersive Three.js sky that transitions smoothly through dawn, noon, dusk, and starry night over ~3 minutes. Sun moves across the sky with godrays, bloom, and horizon glow.

**Press N** to time-lapse to next preset.

## Features — PUSHED build

**Day/Night Cycle**
- 180s full cycle, adjustable speed with [ ]
- Custom shader sky dome with 11 keyframe colors
- Sun orbit, moon opposite, ACES Filmic tonemapping
- Godrays cone at dawn/dusk, UnrealBloomPass for corona
- Fog, hemi, ambient lights tied to sun elevation
- Milky Way band + 6000 twinkling stars + shooting stars

**Ambient Life (always wrapping)**
- 20 hot-air balloons: stripes, night glow (point light), parallax, bobbing, infinite wrap
- 6 V-formation flocks (~48 birds): banking, flapping wings, formation hold
- 25 clouds: canvas-generated, billboarded, lit from below at sunset, drift with wind
- 800 dust motes in sunbeams

**Controls**
- `N` — time-lapse to Midnight → Dawn → Noon → Dusk
- Click timeline or preset dots to warp
- `[` `]` — slow / speed up cycle (0.1x–8x)
- `Space` — pause
- Drag — look around, Scroll — zoom

## Run
Just open `index.html` — no build needed. Uses Three.js 0.160 via importmap.

```bash
python3 -m http.server 8000
```

## Stack
- Three.js + OrbitControls + EffectComposer + UnrealBloomPass
- Pure shader sky, no external textures
- Single file, offline-friendly after first load

Built on Arena.ai Agent Mode.
