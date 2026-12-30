# Guide 04 · Voice, Narration & Word Timings

When a video has narration, **the voice is the director of pacing and the leader of the mix**.

## 1. Script Pacing Targets
- **Normal explainer pace:** `2.2–2.5 words/second` (~135–150 WPM).
  - 15-second video → **30–35 words max**.
  - 30-second video → **65–75 words max**.
  - 60-second video → **130–150 words max**.
- Write short, concrete sentences (6–12 words each) with natural pauses between ideas so visuals have room to breathe.

## 2. Generate Voice + Word Timings First
Use `eleven.py` to generate narration along with exact per-word timestamps:
```bash
python3 scripts/eleven.py voice \
  --text "Describe the video. Every frame is written in code." \
  --out work/voice.mp3 \
  --timings-out work/words.json
```
Drive kinetic typography and visual reveals directly from `words.json` (`start_s`, `end_s`) so key words land on screen the exact frame they are spoken (or 1–2 frames early for crisp anticipation).

## 3. Voice Leads the Mix (Loudness Targets)
- Measure voice stem vs music bed separately with `loudness.py`:
  ```bash
  python3 scripts/loudness.py work/draft.mp4 --voice work/voice.wav --bed work/music.wav --json
  ```
- **Target separation:** Voice integrated loudness should sit **+6 LU to +12 LU above the music bed** during spoken segments.
- **Ducking:** Apply smooth sidechain ducking (attack `20–40ms`, release `250–400ms`, reduction `-8 dB` to `-12 dB`) or carve `1.5–4 kHz` gently (`-3 dB` EQ dip) in the music bed so speech stays effortless to understand on phone speakers.

## 4. Caption & Kinetic Type Sync
- Never dump full paragraphs on screen while a narrator speaks. Display only **2–5 punchy anchor words** per phrase, synced to the spoken beat.
- For lyric videos, show the active line centered with high contrast and highlight each word on its exact `start_s` frame.

## 5. Alternative TTS Backends (When `ELEVENLABS_API_KEY` Is Absent)

### A. Gemini 3.8 TTS (`gemini-3.8-flash-tts` / `gemini-3.8-flash-lite-tts`)
- **Single-request batching (mandatory):** Send **1 complete narration script = 1 API request** using `speech_metadata` style instructions (e.g., calm, intimate storytelling) to preserve continuous prosody and stay within Free Tier limits (10 req/day).
- **Local silence splitting:** After receiving the full WAV, detect silences locally (Python/NumPy/FFmpeg) to align pauses or segments to your beat grid — do not make per-sentence TTS requests.
- **Timeout & fallback:** Always enforce a `30–45s` HTTP timeout (in seconds), unbuffered stdout (`python -u`), and fall back to `gemini-3.8-flash-lite-tts` (or report immediately) if `HTTP 429` occurs.

### B. Free Local/Neural Fallback (`edge-tts` + Studio Vocal Chain)
- Pass `boundary="WordBoundary"` to `edge_tts.Communicate(...)` to extract per-word timestamps.
- Apply a broadcast vocal chain via FFmpeg before mixing: `highpass=f=85`, subtle proximity warmth EQ (`155–210 Hz`, `+2.5 dB`), de-mud (`430 Hz`, `-2 dB`), de-esser (`6.8 kHz`, `-3 dB`), soft compressor (`ratio=2.3`), and very light room reflection so synthetic dryness blends naturally with the music bed.
