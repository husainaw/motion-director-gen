# 16 Production Prompts (`PROMPTS.md`)

Copy any prompt below, replace the `[brackets]`, and run it with the **`motion-director`** skill — or let the agent select the matching blueprint automatically during **Phase 0**.
- **Prompts 01–12:** Create new videos from scratch.
- **Prompts 13–16:** Audit, fix, and master existing renders (`work/draft.mp4`).

---

## 01 · First Logo Animation *(Animasi Logo Pertama)*
```text
Use the motion-director skill. Make a 10-second 16:9 logo animation for [BRAND NAME].
Background: [warm off-white #F7F7F5], ink: [#111318], single accent: [#FF4D2E].
Tone: calm, architectural, confident. No narration; optional subtle UI click + soft impact SFX.
Plan the shot list, render 1920x1080 at 30 fps, audit with sheet.py and hit_strip.py, and master audio to -14 LUFS.
```

## 02 · Beat-Synced Product Promo *(Promo Produk Sinkron Beat)*
```text
Use the motion-director skill. Make a 15-second 16:9 promo for [PRODUCT NAME: 1-sentence value prop] cut to [song.mp3], used from its first sample.
Map the real tempo with beat_grid.py first. Every major headline and visual cut must land on a bar downbeat, with the hero drop landing on its exact frame.
Verify with sheet.py, hit_strip.py, align_check.py (|drift| <= 15 ms), and master.py.
```

## 03 · Vertical Social Hook / Reel *(Reel Vertikal 9:16)*
```text
Use the motion-director skill. Create a 15-second 9:16 (1080x1920, 60 fps) vertical motion reel about [TOPIC].
Respect 9:16 social safe margins (12% top, 18% bottom). Hook viewers in the first 1.2 seconds with bold kinetic type and a sharp visual system.
Cut to [song.mp3], audit all hero hits with hit_strip.py, and deliver mastered MP4.
```

## 04 · Beat-Synced Lyric Video *(Video Lirik Sinkron Beat)*
```text
Use the motion-director skill. Make a 9:16 lyric video for [song.mp3] using these lyrics:
"[PASTE 4-8 LINES OF LYRICS]"
Every word must read cleanly on the exact frame it is sung, using a single editorial typographic system (max 2 fonts, 1 accent color).
Verify pacing with sheet.py and audio sync with align_check.py.
```

## 05 · Narrated Product Explainer *(Video Explainer Bernarasi)*
```text
Use the motion-director skill. Produce a 45-second 16:9 narrated explainer for [PRODUCT / CONCEPT].
Write a tight 100-word script (~2.3 words/sec), generate voice + word timings with eleven.py (or use [voice.wav]), and drive every visual reveal directly from word timings.
Keep voice +6 to +12 LU above the background music bed, verify with loudness.py, and master to -14 LUFS.
```

## 06 · Real 3D Showcase Shot *(Adegan 3D Nyata dengan Three.js)*
```text
Use the motion-director skill. Build a 15-second 16:9 Three.js 3D motion piece featuring [3D SUBJECT: e.g. minimalist glass prism / hardware device / geometric sculpture].
Follow 06-3d.md: deterministic seekTo(t) rendering, ACES Filmic tone mapping, 3-point studio lighting, and telephoto camera move (fov 34°) synced to [song.mp3].
Verify every bar transition with hit_strip.py.
```

## 07 · 3D Isometric Showcase / Explainer *(Animasi 3D Isometrik)*
```text
Use the motion-director skill. Create a 15-second 16:9 (or 9:16) 3D Isometric animation explaining [TOPIC / SYSTEM / PRODUCT DIORAMA].
Use Three.js OrthographicCamera at classic isometric angles (azimuth 45°, elevation ~35.264°) with deterministic seekTo(t), soft studio directional shadows, and matte clay / frosted glass PBR materials (or flat vector isometric SVG/Canvas if requested).
Keep a strict 3-tone color palette, animate modular blocks/flows on the beat grid, and verify legibility and hits with sheet.py and hit_strip.py.
```

## 08 · Kinetic Typography Manifesto *(Tipografi Kinetik Editorial)*
```text
Use the motion-director skill. Create a 20-second 16:9 kinetic typography film delivering this manifesto:
"[LINE 1] / [LINE 2] / [LINE 3] / [FINAL PUNCHLINE]"
Dark charcoal canvas (#0B0D10), crisp off-white type, single electric accent. Use mask reveals and rhythmic hard cuts — zero generic fades.
```

## 09 · SaaS / UI Feature Walkthrough *(Demo Fitur UI / SaaS)*
```text
Use the motion-director skill. Animate a 20-second 16:9 product showcase for [SAAS NAME] highlighting 3 core flows: [FLOW 1], [FLOW 2], [FLOW 3].
Build clean, high-contrast vector UI mockups (no tiny unreadable screenshots), zoom smoothly into active states, and keep on-screen labels under 5 words per beat.
```

## 10 · Data / Chart Story Animation *(Animasi Data & Grafik)*
```text
Use the motion-director skill. Turn this data insight into a 15-second 16:9 animated chart story:
[DATA POINTS: e.g. 2022: 12%, 2024: 41%, 2026: 84% — Headline: "Code-driven video"]
Build crisp SVG/Canvas axes with smooth expo.out reveals, highlight the hero milestone on the main downbeat, and confirm legibility via sheet.py.
```

## 11 · Seamless Brand Identity Loop *(Loop Identitas Brand)*
```text
Use the motion-director skill. Create an 8-second seamless loop (1:1 or 16:9) expressing the motion identity of [BRAND NAME].
Frame 0 and the final frame must match seamlessly with continuous velocity. Show 3 geometric transformations using one shared shape language and color system.
```

## 12 · Style Translation / Curated Illustration Styles *(Adaptasi Gaya & 4 Preset Ilustrasi)*
```text
Use the motion-director skill. Design an original 15-second 9:16 (or 16:9) video for [MY TOPIC] using visual style: [PICK ONE: crayon-storybook / cobalt-riso / kawaii-ink-doodle / papercraft-diorama / or custom reference].
Follow 10-illustration-styles.md strictly for palette, stroke weight, deterministic line-boil or cardstock drop shadows, typography, and motion pacing without copying any original assets.
Verify with sheet.py, hit_strip.py, and master audio to -14 LUFS.
```

## 13 · Fix Beat & Timing Drift *(Perbaiki Timing & Sinkronisasi Beat)*
```text
Use the motion-director skill. Audit [work/draft.mp4] against [song.mp3] using beat_grid.py, hit_strip.py, and align_check.py.
List every hit that lands off by more than ±1 frame and any audio drift > 15 ms, then fix the animation lead-in offsets and re-mux cleanly until all checks PASS.
```

## 14 · Fix Visual Clutter & Readability *(Rapikan Visual & Keterbacaan Teks)*
```text
Use the motion-director skill. Run sheet.py on [work/draft.mp4] and inspect every 0.25s tile against 01-taste.md and 07-fonts.md.
Identify overcrowded frames, weak contrast, small text, or slideshow transitions. Refactor the code to restore negative space and visual unity, then re-verify with sheet.py.
```

## 15 · Audio Mix & Broadcast Mastering Pass *(Mixing & Mastering Audio)*
```text
Use the motion-director skill. Inspect [work/draft.mp4] (and stems [voice.wav], [music.wav] if present) with loudness.py and align_check.py.
Fix voice-over-bed separation to +6..+12 LU if needed, then run master.py (-14 LUFS, TP <= -1 dBTP, -c:v copy) and verify the final deliverable passes all audio checks.
```

## 16 · Brutally Honest Director Review *(Review Jujur ala Creative Director)*
```text
Use the motion-director skill. Perform a brutally honest review of [work/draft.mp4] (reference audio: [song.mp3]).
Run sheet.py, hit_strip.py, loudness.py, and align_check.py. Open the generated images and give me:
1) Hard metrics table (BPM, drift_ms, LUFS, true peak),
2) The 5 biggest visual or pacing flaws with exact timestamps,
3) A prioritized fix list I can approve next.
```
