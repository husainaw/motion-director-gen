# Guide 07 · Typography & Fonts

Typography carries half the perceived quality of a motion graphics piece. Treat font loading and sizing as hard engineering constraints.

## 1. Zero-Fallback Font Loading
Headless renderers frequently capture frame 0 before Google Fonts finish downloading, silently falling back to Times New Roman or Arial. Prevent this permanently:
- **Self-host WOFF2 fonts** inside `assets/fonts/` and declare `@font-face` with `font-display: block`.
- Before capturing frame 0, always `await document.fonts.ready` and verify `document.fonts.check('700 48px "YourFont"')`.

## 2. Pairing Rules
- **Maximum 2 font families per video:**
  - **Display / Headline:** High-craft geometric/neo-grotesque sans (e.g., *Geist*, *Inter*, *Plus Jakarta Sans*, *Syne*, *Space Grotesk*) or editorial serif (*Instrument Serif*, *Playfair Display*).
  - **Mono / Metadata (optional):** Clean monospace (*Geist Mono*, *JetBrains Mono*) for timers, HUD counters, specs, or code accents.
- Tighten display letter-spacing (`letter-spacing: -0.03em` to `-0.05em`) and line-height (`0.95–1.08`) so large headlines feel sculptural rather than loose web paragraphs.

## 3. Minimum Sizes for Mobile Readability
Assume at least 70% of viewers watch on a phone screen:
- **`1920x1080` (16:9):** Hero display `96–180px`, subhead `40–56px`, micro-label `24–30px` (never smaller than `22px`).
- **`1080x1920` (9:16):** Hero display `88–140px`, subhead `42–56px`, micro-label `26–32px`.

## 4. Kinetic Type Animation Rules
- **Mask-reveal (`overflow: hidden` + `translateY(110%) → 0%`)** looks far cleaner than generic opacity fades.
- Animate **words or lines**, not individual characters, whenever a phrase exceeds 3 words (per-character stagger becomes noisy fast).
- Never warp aspect ratio (`scaleX`/`scaleY` unevenly) unless executing a deliberate rubber-hose/squash-and-stretch beat hit.
- Keep `text-rendering: geometricPrecision` and `-webkit-font-smoothing: antialiased` on dark backgrounds.
