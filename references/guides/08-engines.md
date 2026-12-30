# Guide 08 · Engine Selection Matrix

Pick the simplest deterministic engine that fits the brief. Do not spin up a massive React build for a 10-second SVG logo sting, and do not fight raw CSS for a 60-second data-driven SaaS explainer.

## Decision Matrix

| Video Type | Recommended Primary Engine | Why |
| :--- | :--- | :--- |
| **Logo stings, kinetic type, editorial promos, beat-synced reels** | **HyperFrames + HTML/SVG + GSAP** | Zero React boilerplate, razor-sharp vector/CSS control, instant GSAP timeline scrubbing (`tl.time(t)`), offline-safe deterministic capture. |
| **SaaS UI walkthroughs, parameterized / batch data videos, multi-scene explainers** | **Remotion (React + TypeScript)** | Component reuse, typed props, built-in `<Sequence>`, `spring()`, `interpolate()`, and studio preview. |
| **Real 3D camera moves, product hardware, spatial geometry, shaders** | **Three.js + GSAP** (standalone or inside HyperFrames/Remotion) | True PBR lighting, reflections, custom GLSL shaders, smooth 3D camera paths driven by `seekTo(t)`. |
| **3D Isometric dioramas, architecture, system/workflow explainers** | **Three.js (`OrthographicCamera`) + GSAP** *(true 3D)* or **SVG/Canvas 2D + GSAP** *(flat vector isometric)* | Crisp parallel projection without perspective distortion; Three.js adds real shadows and PBR clay/glass materials, while SVG/Canvas delivers ultra-sharp flat vector diagrams. |
| **Cel/ink illustrations, particle physics, procedural generative art, charts** | **HTML5 Canvas 2D + GSAP** | Ultra-fast frame-by-frame drawing for hundreds of moving paths without DOM layout overhead. |
| **Lightweight headless / Termux / no-browser environments** | **Python (Pillow/SVG/Cairo) + FFmpeg** | Runs without Chromium/GPU; ideal for clean geometric/typographic cards, audio visualizers, and quick utility renders. |

## Mandatory Determinism Contract (Every Engine)
Regardless of engine, your composition must satisfy three rules:
1. **Pure function of time:** Frame `f` at `fps` produces the exact same visual output on any machine (`t = f / fps`).
2. **Explicit readiness hook:** Fonts, images, videos, and 3D assets finish loading before frame 0 captures.
3. **Standard delivery codec:** Render final video as **H.264 (`libx264`), `yuv420p`, CFR (`30` or `60` fps), `-movflags +faststart`** so it plays identically on X, Instagram, YouTube, QuickTime, Android, and Windows.
