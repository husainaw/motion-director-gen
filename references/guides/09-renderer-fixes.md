# Guide 09 · Renderer Fixes & Troubleshooting

Known failure modes when rendering web code to MP4, and their exact fixes.

## 1. Subpixel Text Jitter During Slow Zooms
- **Symptom:** Headlines vibrate 1 px left/right during slow scale or pan animations.
- **Fix:** Apply `transform: translateZ(0); will-change: transform;` and avoid snapping text positions with `Math.round()` during continuous scales. In GSAP, keep `force3D: true` and avoid CSS `filter: blur()` on text containers when scaling.

## 2. Audio Drift (`align_check.py` > 15 ms)
- **Symptom:** Music cuts feel slightly late or early in the final MP4 even though timestamps in code match `beat_grid.json`.
- **Root Causes & Fixes:**
  1. **MP3/AAC priming delay (~21–47ms):** Always convert source audio to **48 kHz WAV** before editing/muxing.
  2. **Variable Frame Rate (VFR) capture:** Never screen-record in real time. Capture frame-by-frame and encode with `-r 30` (or `-r 60`) and `-fps_mode cfr`.
  3. **Wrong `-ss` placement:** When trimming audio in FFmpeg, put `-ss` *after* `-i` (or decode to WAV first) for sample-accurate trimming.

## 3. Black Video in QuickTime / Safari / Mobile
- **Symptom:** Video plays in VLC but shows black or fails to upload to X/Instagram.
- **Root Cause:** FFmpeg defaulted to `yuv444p` pixel format from RGB PNG frames.
- **Fix:** Always pass `-pix_fmt yuv420p -profile:v high -level 4.1 -movflags +faststart`.

## 4. Font Fallback on Frame 0
- **Symptom:** Frame `0.00s` renders Arial/Times, then snaps to the real font at `0.50s`.
- **Fix:** Self-host `.woff2` files and wait for `await document.fonts.ready` before starting capture. Never depend on remote CDN fonts during headless rendering.

## 5. WebGL / Three.js Blank Canvas in Headless Capture
- **Symptom:** HTML elements render, but the `<canvas>` is transparent/blank.
- **Fix:** Initialize `new THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true })` and launch Chromium with SwiftShader/ANGLE flags (`--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`) when running without a hardware GPU.

## 6. Banding in Dark Gradients
- **Symptom:** Ugly concentric rings in dark background vignettes after H.264 compression.
- **Fix:** Add subtle 1.5–2.5% animated or static film grain/dither overlay, and encode with `-crf 16` to `-crf 18` instead of default `-crf 23`.
