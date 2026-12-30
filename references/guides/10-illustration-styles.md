# Guide 10 · Curated Illustration & Craft Visual Styles

Use these 4 pre-analyzed visual systems whenever the user wants a **hand-crafted, editorial, or illustrated programmatic motion video** (in SVG + GSAP, HTML5 Canvas 2D, Remotion, or Three.js) instead of corporate flat UI or dark tech aesthetics.

Every style below is engineered to remain **100% deterministic** from `seekTo(t)` — never use `Math.random()` per frame; always drive line-boil or scribble seeds from `Math.floor(t * boilFps)`.

---

## 1. `crayon-storybook` — Whimsical Crayon & Marker Storybook
*Naive indie picture-book aesthetic: wobbly black felt-tip outlines + dry crayon scribble fills on clean off-white paper.*

- **Palette:**
  - Canvas / Foreground Paper: `#F5F5F2` (generous bottom 25% negative space — ideal subtitle zone)
  - Solid Flat Sky (Top ~45%): `#79B8FA`
  - Primary Ink (Outlines): `#141414`
  - Landscape Fills: `#A3C43A` (meadow), `#4E8C38` (hills/trees), `#4D9EF6` (river), `#F0BEA2` (cliffs/path)
  - Focal Accents: `#F28C18` (tangerine orange), `#FACC15` (buttercup yellow)
- **Recommended Engine:** `canvas-2d` or `hyperframes-gsap` (SVG + Canvas hybrid).
- **Programmatic Craft Rules:**
  - **100% Flat 2D** — zero drop shadows, zero gradients, zero 3D shading.
  - **Dry Crayon Scribble Fill:** Fill polygons with slightly angled parallel brush strokes (`lineCap = 'round'`, deterministic slight alpha/offset variation) so raw `#F5F5F2` paper grain peeks through and color slightly overlaps/misses the black ink lines (*loose hand-coloring*).
  - **Wobbly Marker Outlines:** `2.5–3.5px` organic black strokes with tiny tick marks (`| | '`) for grass/hill texture and playful anthropomorphism (e.g. tiny smiling faces `:)` on distant hills/props).
  - **Motion Grammar:** Calm storybook easing (`sine.inOut`, `power2.out`), S-curve path reveals (`stroke-dashoffset`), subtle foliage sway, stepped **8 fps line boil**.
- **Typography Pairing:** Friendly rounded humanist or hand-lettered sans (`Fredoka`, `Quicksand`, or `Patrick Hand`), ink `#141414` placed in the clean off-white bottom foreground or solid blue sky.

---

## 2. `cobalt-riso` — Cobalt Blue & Riso Editorial
*Modern Tokyo magazine / risograph zine aesthetic: bold cobalt-blue monoline outlines + 3–4 flat spot colors on warm ivory paper.*

- **Palette:**
  - Canvas / Matte Ivory Paper: `#FAF7F0` (also serves as uncolored fill for skin & white garments!)
  - Primary Ink (ALL Outlines & Structural Objects): `#0642D9` (**Cobalt / Klein Blue — NO black outlines**)
  - Hero Spot Accent: `#FA6E0A` (vivid tangerine orange)
  - Micro Spot Accent: `#F26CA7` (coral/bubblegum pink — <= 5% frame area, e.g. shoelaces/badges)
  - Neutral Dark (Hair / Glasses only): `#362B27`
- **Recommended Engine:** `hyperframes-gsap` (SVG + GSAP) or `remotion`.
- **Programmatic Craft Rules:**
  - **Zero gradients, zero soft shading, zero cast shadows.** Every fill is a pure flat risograph spot-color layer.
  - **Bold Confident Monoline Strokes:** `stroke="#0642D9"`, uniform medium-bold weight (`4–6px` at 1080p), `stroke-linecap="round"`, `stroke-linejoin="round"`.
  - **Isolated Vignette Composition:** Center 1 clean focal character/object inside 45–55% uncluttered `#FAF7F0` negative space.
  - **Optional Hit-Frame Riso Trick:** On beat hits, briefly offset the `#FA6E0A` fill layer by `2–3px` relative to the `#0642D9` outline (classic risograph print misregistration snap) before settling.
  - **Motion Grammar:** Chill lo-fi editorial rhythm (`power3.out`), crisp `stroke-dashoffset` line builds, subtle beat-locked bounce/bob, clean match cuts.
- **Typography Pairing:** Clean Japanese-editorial grotesk or geometric sans (`Plus Jakarta Sans`, `Space Grotesk`, or `DM Sans`) set in `#0642D9` Cobalt Blue with generous tracking.

---

## 3. `kawaii-ink-doodle` — Kawaii Monochrome Ink Doodle
*Wholesome Korean-Japanese black-on-white gel-pen diary sketch: pure crisp ink lineart, soft semi-chibi charm, floating emotion doodles.*

- **Palette:**
  - Canvas / Sketchbook Page: `#FFFFFF` (pure crisp white)
  - Primary Ink: `#141414` (matte gel-pen / fine-liner black)
  - Optional Micro-Accent: `#F472B6` (used sparingly — <= 3% of frame — only for tiny hearts/blush if requested; default is 100% pure monochrome)
- **Recommended Engine:** `hyperframes-gsap` (SVG + GSAP) or `canvas-2d`.
- **Programmatic Craft Rules:**
  - **Pure Line-Art Economy:** Zero color fills, zero gray screentones, zero heavy black shadows. Use only tiny diagonal pen-hatch strokes under chins and 3 tiny cheek blush ticks (`///`).
  - **Character & Line DNA:** Slightly thicker outer silhouette strokes with delicate wispy hair lines, solid oval black bean-eyes (`● ●`), tiny curved smile (`◡`), cozy oversized sleeves, and floating hand-drawn hearts (`♡`) / 3-line sparkle bursts (`\ | /`).
  - **Diary Baseline Framing:** Anchor subjects above a clean horizontal hand-drawn pen rule at ~75–78% vertical height, reserving the crisp white bottom strip for readable subtitles/captions.
  - **Motion Grammar:** Living flipbook diary feel (`power2.out`), pen-writing `stroke-dashoffset` reveals, cute synchronized bean-eye blinks (`scaleY: 1 → 0.1 → 1` over `0.14s`), floating hearts bobbing gently with stepped **6–8 fps pen boil**.
- **Typography Pairing:** Clean friendly handwritten/diary font (`Gaegu`, `Nanum Pen Script`, `Caveat`) or crisp minimal sans (`Inter` / `Nunito`) in `#141414`.

---

## 4. `papercraft-diorama` — Pastel 3D Papercraft Diorama
*Handcrafted multi-plane layered cardstock pop-up shadowbox with tactile paper grain, physical drop shadows, white die-cut hero outline, and macro lens blur.*

- **Palette:**
  - Sky Backdrop: `#D7F0EC` (powdery pale mint)
  - Hero Cardstock: `#5BA4E6` / `#8EC5F5` (layered pastel blue), `#B997E8` (lavender ribbon), `#F4729B` (blush heart accents)
  - Diorama Scenery Pastels: `#9CC57D` (sage/pistachio foliage), `#F6E2B3` (butter cream cottages/paths), `#F5A6A6` (coral roofs/flowers), `#8D5B3E` (warm cocoa trunks)
  - Deep Accents (Eyes only): `#2C1E1A` (warm dark espresso — avoid harsh `#000000`)
- **Recommended Engine:** `hyperframes-gsap` (layered SVG + CSS 3D `perspective` & `filter: drop-shadow / blur`) or `threejs` (matte paper planes with real soft directional shadows).
- **Programmatic Craft Rules:**
  - **White Die-Cut Hero Border:** Wrap the hero character/object in a crisp thick white outer silhouette border (`8–12px` solid `#FFFFFF` outer stroke/backing) so it pops cleanly off the layered pastel diorama.
  - **Layered Z-Planes + Soft Physical Shadows:** Separate Foreground (`blur(3px)`), Hero Midground (`sharp`), Mid-Background (`blur(1px)`), and Far Background (`blur(3.5px)`). Cast consistent soft upper-left studio shadows (`drop-shadow(6px 10px 12px rgba(45, 35, 30, 0.18))`) between every layer.
  - **Matte Cardstock Fiber Texture:** Apply a subtle deterministic fine-grain paper overlay (`opacity: 0.06–0.09`, `mix-blend-mode: multiply`) per cardstock shape — never glossy specular highlights.
  - **Motion Grammar:** Pop-up book hinge entrances (`rotateX` / `back.out(1.2)`), smooth multi-plane parallax camera glide (`translateX`/`translateZ` at different Z-speeds), tiny stepped **12 fps stop-motion** sway on clouds/flowers/confetti.
- **Typography Pairing:** Soft rounded storybook display (`Fredoka`, `Nunito`, or `Baloo 2`) in warm cocoa `#4A3728` or white cut-paper badge style with subtle cardstock drop shadow.

---

## Deterministic Hand-Drawn Line-Boil Recipe (SVG Filter)

Never animate `feTurbulence` with random values. Step the `seed` deterministically from `timeSeconds` inside `seekTo(t)` so re-renders are bit-for-bit reproducible:

```html
<svg width="0" height="0" style="position:absolute">
  <defs>
    <filter id="hand-boil">
      <feTurbulence id="boil-turb" type="fractalNoise" baseFrequency="0.025" numOctaves="2" seed="1" result="noise" />
      <feDisplacementMap in="SourceGraphic" in2="noise" scale="2.2" xChannelSelector="R" yChannelSelector="G" />
    </filter>
  </defs>
</svg>
<script>
  function updateBoil(t, boilFps = 8, cycleSteps = 4) {
    const step = Math.floor(t * boilFps) % cycleSteps;
    document.getElementById('boil-turb').setAttribute('seed', String(step + 1));
  }
</script>
```
- Use `scale="2.2"`–`3.0` (`boilFps = 8`) for `crayon-storybook`.
- Use `scale="1.2"`–`1.6` (`boilFps = 6`) for `kawaii-ink-doodle`.
- Use `scale="0.6"`–`0.9` or disable boil (rely on clean monoline + crisp riso offset) for `cobalt-riso`.
- Skip boil for `papercraft-diorama`; use physical cardstock `drop-shadow` + Z-plane parallax instead.
