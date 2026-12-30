# Motion Director Workflow (`WORKFLOW.md`)

Panduan visual dan alur terstruktur end-to-end untuk skill **`motion-director`**, mulai dari konfirmasi brief (Mode Create `#01–#12` dan Mode Audit/Fix `#13–#16`) hingga objective review dan mastering final.

---

## 1. Diagram Alur End-to-End

```mermaid
flowchart TD
    Start["User memanggil /motion-director"] --> Mode{"Phase 0: Mode apa?"}

    %% Mode B: Audit / Fix Existing
    Mode -->|"Video sudah ada (draft.mp4)"| AuditPick["Pilih Audit Pass #13–#16<br/>(Drift / Visual / Audio / Review)"]
    AuditPick --> P4

    %% Mode A: Create New
    Mode -->|"Buat video baru"| BriefCheck{"Brief sudah lengkap?<br/>(Style, Format, Durasi, Audio)"}
    BriefCheck -->|"Belum"| AskUser["Konfirmasi ke User<br/>Tawarkan 9 Style (#01–#12) & Format"]
    AskUser --> LockBrief["Kunci Brief & Pilih Engine<br/>(HyperFrames / Remotion / Three.js / Canvas)"]
    BriefCheck -->|"Sudah"| LockBrief

    %% Phase 1
    LockBrief --> P1["Phase 1 · Sound First & Beat Grid"]
    P1 --> P1A["Musik → beat_grid.py<br/>(work/beat_grid.json)"]
    P1 --> P1B["Narasi/SFX → eleven.py<br/>(work/voice.mp3 + words.json)"]
    P1A --> P2
    P1B --> P2

    %% Phase 2
    P2["Phase 2 · Shot List on Beat Grid<br/>Tulis work/shot_list.json<br/>(aturan 01-taste & 07-fonts)"] --> P3

    %% Phase 3
    P3["Phase 3 · Build Deterministik & Render<br/>seekTo(t) / frame-accurate<br/>Render work/draft.mp4 (H.264 CFR)"] --> P4

    %% Phase 4
    P4["Phase 4 · Objective Self-Review<br/>1. sheet.py (visual per 0.25s)<br/>2. hit_strip.py (frame ±3f di beat)<br/>3. loudness.py (LUFS & voice delta)<br/>4. align_check.py (drift ms)"] --> Gate{"Semua Check PASS?"}

    Gate -->|"FAIL"| Fix["Diagnosis 3 Poin<br/>(Timestamp, Akar Masalah, Fix Kode)"]
    Fix --> P3

    Gate -->|"PASS"| P5["Phase 5 · Master & Ship<br/>master.py → -14.0 LUFS, TP <= -1.0 dBTP<br/>(-c:v copy, tanpa re-encode video)"]
    P5 --> Verify["Verifikasi Akhir final.mp4<br/>(loudness.py + align_check.py)"]
    Verify --> Ship["Deliver final.mp4 + Ringkasan Metrik"]
```

---

## 2. Rincian Alur per Fase

| Fase | Tujuan Utama | Tools / Referensi | Output | Gate (Syarat Lanjut) |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 0**<br>*Brief & Confirmation* | Tentukan mode (**Create** `#01–#12` vs **Audit/Fix** `#13–#16`). Konfirmasi style (termasuk *3D Isometric*), rasio, fps, durasi, audio, warna/font, & engine. | [PROMPTS.md](./PROMPTS.md)<br>[08-engines.md](./guides/08-engines.md) | Brief terkunci (6 parameter) | Tidak ada parameter inti yang ambigu; engine sesuai kebutuhan. |
| **Phase 1**<br>*Sound First* | Kunci timing audio **sebelum** membuat animasi. Petakan BPM/beat lagu atau generate narasi + timestamp per kata. | `scripts/beat_grid.py`<br>`scripts/eleven.py`<br>[02-beat-sync.md](./guides/02-beat-sync.md) | `work/beat_grid.json`<br>`work/click_check.wav`<br>`work/voice.mp3` & `words.json` | Timestamp setiap bar, beat, drop, atau kata sudah pasti. |
| **Phase 2**<br>*Shot List* | Rancang daftar adegan tepat di grid beat/kata dengan disiplin 1 sistem visual (maks 3 warna, maks 2 font, 3–7 kata/layar). | [shot-list.schema.json](../resources/templates/shot-list.schema.json)<br>[01-taste.md](./guides/01-taste.md)<br>[07-fonts.md](./guides/07-fonts.md) | `work/shot_list.json` | Semua cut, reveal, dan `hit_s` terpetakan jelas; anti-slideshow. |
| **Phase 3**<br>*Build & Render* | Bangun animasi secara **deterministik** (`seekTo(t)` / `frame / fps`, tanpa `Date.now()`). Render video CFR MP4 + mux audio dari sample 0. | HyperFrames / GSAP / Remotion / Three.js / Canvas<br>[06-3d.md](./guides/06-3d.md)<br>[09-renderer-fixes.md](./guides/09-renderer-fixes.md) | `work/draft.mp4`<br>(`libx264`, `yuv420p`, CFR, `+faststart`) | Font/aset siap sebelum frame 0; render mulus tanpa glitch. |
| **Phase 4**<br>*Objective Review* | Audit visual, timing beat, kekerasan audio, dan drift sinkronisasi secara objektif — **wajib buka PNG hasilnya**. | `scripts/sheet.py`<br>`scripts/hit_strip.py`<br>`scripts/loudness.py`<br>`scripts/align_check.py`<br>[05-review.md](./guides/05-review.md) | `work/sheet.png`<br>`work/hits/*.png`<br>Laporan metrik JSON | **Semua 4 tes PASS.** Jika ada yang FAIL → balik ke Phase 3. |
| **Phase 5**<br>*Master & Ship* | Mastering audio ke standar sosial/broadcast tanpa mengompres ulang frame video, lalu cek ulang sekali lagi. | `scripts/master.py`<br>`scripts/loudness.py`<br>`scripts/align_check.py` | `final.mp4` + ringkasan metrik (BPM, resolusi, durasi, LUFS, TP, drift) | `-14.0 ± 1.0 LUFS`, `TP <= -1.0 dBTP`, `|drift| <= 15 ms`. |

---

## 3. Standar Pass / Fail di Phase 4 (Quality Gate)

| Alat Inspeksi | Yang Diperiksa | Kriteria **PASS** | Jika **FAIL** |
| :--- | :--- | :--- | :--- |
| **`sheet.py`** | Contact sheet tiap `0,25s` | Tidak ada frame kosong tak sengaja, teks kontras & terbaca, ruang kosong 35–50%, ritme visual jelas. | Rapikan layout, ukuran font, atau transisi. |
| **`hit_strip.py`** | Strip 7 frame (`-3f` s/d `+3f`) di beat kunci | Puncak animasi/cut mendarat tepat di **`0f`** (toleransi `±1f` untuk *soft ease*). | Geser *lead-in offset* animasi di kode, lalu render ulang. |
| **`loudness.py`** | Balance audio & loudness | Narasi **+6 s/d +12 LU** di atas musik; master akhir **`-14.0 ± 1.0 LUFS`**, True Peak **`<= -1.0 dBTP`**. | Atur ulang ducking/volume stem, lalu jalankan `master.py`. |
| **`align_check.py`** | Drift sinkronisasi lagu vs video | **`|drift_ms| <= 15 ms`** *(15–40 ms = WARN, > 40 ms = FAIL)*. | Re-mux pakai audio WAV 48 kHz atau koreksi `-itsoffset`. |

---

## 4. Peta Blueprint (`PROMPTS.md`)

- **Mode Create (`#01–#12`):** Logo Animation (`#01`), Beat-Synced Promo (`#02`), Vertical Reel 9:16 (`#03`), Lyric Video (`#04`), Narrated Explainer (`#05`), Real 3D Showcase (`#06`), **3D Isometric (`#07`)**, Kinetic Manifesto (`#08`), SaaS UI Walkthrough (`#09`), Data/Chart Story (`#10`), Seamless Brand Loop (`#11`), Style Translation (`#12`).
- **Mode Audit & Fix (`#13–#16`):** Fix Beat & Timing Drift (`#13`), Fix Visual Clutter & Readability (`#14`), Audio Mix & Mastering (`#15`), Brutally Honest Director Review (`#16`).
