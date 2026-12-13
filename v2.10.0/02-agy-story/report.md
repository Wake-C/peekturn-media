# Peekturn · 憩页 2.10.0 — Candidate Video #2 (`agy-story` · "A Day in English" Editorial Story Cut)

## 1. Deliverables & Verification Summary

All deliverables are saved under `/Users/wake/Documents/tmp/peek-promo-video/candidates/agy-story/`:

| File | Size | Dimensions / Format | SHA-256 |
| --- | ---: | --- | --- |
| `peekturn-2.10.0-promo-agy-story.mp4` | **5,407,739 B** (`5.16 MB`, target `<= 7.5 MB`) | `1280 × 1344`, H.264 High@L4.2 (`yuv420p`, `bt709`, 30.000 fps CFR, 1,368 frames, `45.600 s`, `+faststart`) + AAC-LC Stereo `48,000 Hz` (`96.9 kbps`) | `867c0ac74a342712a87e117aeb267c2a38babaa7b4f1d2df6b64d7d2c30225d5` |
| `cover.jpg` | **131,551 B** (`128.5 KB`, target `< 150 KB`) | `1040 × 1092`, Progressive JPEG | `cdaa8f1943b1ae938ea22ef72ea4ca6bc580489f26866325dbdf96d32b9aa050` |
| `contact-sheet.jpg` (also in `frames/contact-sheet.jpg`) | **415,164 B** (`405.4 KB`) | `1770 × 1513`, 4×3 12-scene overview contact sheet | `d7f1aa3bf3412ed4e819e686956be363e89dd747618c4b0af425ddfb58348879` |
| `frames/01-library-crystal.jpg` .. `frames/14-closing-slogan.jpg` | 14 extracted keyframes | `1280 × 1344` full-resolution scene verification JPEGs | Extracted directly from the final encoded MP4 |

### Technical & Stream Checks (`ffprobe`, `volumedetect`, `blackdetect`, `faststart`)
- **Video Stream (`ffprobe`)**: `codec_name=h264`, `profile=High`, `level=42`, `pix_fmt=yuv420p`, `color_space=bt709`, `width=1280`, `height=1344`, `r_frame_rate=30/1`, `avg_frame_rate=30/1`, `nb_frames=1368`, `duration=45.600000 s`, `bit_rate=842,718 bps` (total container bitrate `948,726 bps`).
- **Faststart Layout**: `moov` atom at byte offset `32` ahead of `mdat` atom at byte offset `51,422` (`faststart_ok = true` for immediate GitHub inline streaming).
- **Audio Stream (`ffprobe` + `volumedetect`)**: `codec_type=audio`, `codec_name=aac` (`LC`), `sample_rate=48000`, `channels=2` (`stereo`), `bit_rate=96,939 bps`, `duration=45.600000 s`.
  - `volumedetect`: `n_samples: 4,378,624`, **`mean_volume: -20.6 dB`** (within `-24 dB` to `-18 dB` target), **`max_volume: -4.6 dB`** (strictly `< -1 dB`, zero 0 dB / 1 dB / 2 dB / 3 dB samples, zero clipping).
- **Black Frame Check (`blackdetect=d=0.04:pix_th=0.05`)**: **0 black frames** detected across all 1,368 frames.
- **Native Phone Proportions**:
  - Portrait scenes preserve exact `1080 × 2400` (`9:20 = 0.4500`) proportions at **`558 × 1240 px`** inside the `1280 × 1344` editorial canvas (zero crop, zero aspect distortion).
  - Landscape fullscreen video preserves exact `2400 × 1080` (`20:9 = 2.2222`) proportions in a wide cinema layout at **`1160 × 522 px`** (zero aspect distortion).

---

## 2. Creative Narrative & Scene Timeline ("A Day in English" — 45.60 s)

Grounded in the product history and philosophy from `peekturn-commercialization-handoff.md` (Sections 1–5): built by an English learner for people who already know some English and want to finish real English books, web articles, and videos without full-page translation, flashcard streaks, or broken continuity (*"读懂一个词，走近一个更大的世界 · Enjoy reading without stopping"*).

| Timestamp | Chapter | Real-App Interaction Shown | Extracted Keyframe(s) |
| --- | --- | --- | --- |
| `0.00 s – 3.50 s` | **01 · Morning — Crystal Glass** | Redrawn Optical Prism Peeking-Cat adaptive icon badge; `Crystal Glass` Library with *The Prophet* (`6% read`), imported NASA article *Why Is the Sky Blue?* (`18% read`), and floating capsule bottom dock; tapping *The Prophet* to open Chapter 1. | `frames/01-library-crystal.jpg` (`0.90 s`) |
| `3.50 s – 7.50 s` | **02 · In the Page — Context Lookup** | Immersive Literata serif reading in *The Prophet*; long-pressing **`beheld`** (which stays highlighted in cobalt above the half-sheet) to open the frosted Liquid Glass lookup popup with headword, IPA, core meaning, current-sentence context card, **2 bilingual examples with speaker icons**, and single-row synonyms/antonyms; closing to continue reading in place. | `frames/02-epub-bilingual-lookup.jpg` (`6.30 s`), `cover.jpg` |
| `7.50 s – 11.70 s` | **03 · Pure Paper — Live Typography** | Pure distraction-free book page (zero persistent corner buttons); summoning the floating 26 dp Liquid Glass `ReaderMenuBar` (`Contents`, `Layout`, `Features`, `Listen`) and opening the live **Typography** preview sheet with 7 theme swatches and preset controls. | `frames/03-live-typography-preview.jpg` (`10.90 s`) |
| `11.70 s – 16.37 s` | **04 · Midday — Web to Bookshelf** | Tapping `+` (`Add book -> From a link`) on the Library shelf and reading NASA Space Place's *Why Is the Sky Blue?* inside Peekturn's Readium book layout with its inline sky-scattering diagram and serif typography. | `frames/04-web-article-reader.jpg` (`15.60 s`) |
| `16.37 s – 22.73 s` | **05 · Video Mode 1 / 4 — Portrait Stream** | 16:9 Video Library (`+ Add from YouTube` import dialog & color NASA thumbnails with duration badges, progress bars, and `Video downloaded` state) -> tapping into **`VideoScreen`** -> real 3D NASA lunar video playing on top + live merged English subtitle stream highlighting below -> **tapping `"exploration"`** -> auto-pauses video & opens frosted in-context lookup -> closing lookup to auto-resume video playback. | `frames/05-video-portrait-playing.jpg` (`18.87 s`), `frames/06-video-portrait-lookup.jpg` (`20.77 s`) |
| `22.73 s – 26.93 s` | **06 · Video Mode 2 / 4 — Landscape Fullscreen Cinema** | Wide `20:9` (`1160 × 522`) Landscape Fullscreen playback of NASA's Nobile Crater scene with Peekturn's signature **bottom-aligned 2-line caption** -> **tapping `"Lunar"`** inside the 2-line caption -> centered frosted Liquid Glass lookup overlay opens without shifting or rewrapping the 2-line caption below. | `frames/07-video-landscape-2line.jpg` (`23.83 s`), `frames/08-video-landscape-lookup.jpg` (`26.13 s`) |
| `26.93 s – 31.23 s` | **07 · Video Mode 3 / 4 — Read Captions Mode** | Opening the `Watch video v` Playback Mode pill -> switching directly into **`Read captions`** mode (reading the full merged NASA video transcript like an essay while audio continues) -> **tapping `"initiative"`** for in-context lookup. | `frames/09-video-read-captions.jpg` (`30.33 s`) |
| `31.23 s – 34.33 s` | **08 · Video Mode 4 / 4 — Audio-Only Listening** | Opening the Playback Mode menu -> switching into **`Audio only`** mode showing distraction-free audio listening (`00:14 / 01:02` transport) with synchronized live captions and tap-to-lookup ready. | `frames/10-video-audio-only.jpg` (`33.63 s`) |
| `34.33 s – 38.33 s` | **09 · Anywhere — Cross-App Floating OCR** | Reading an external astronomy essay in Android Chrome -> **dragging Peekturn's floating glass magnifying-glass lens from the screen edge onto `"horizon"` and releasing** -> real on-device Google ML Kit Latin OCR recognizes `"horizon"` + sentence and opens the inline frosted lookup card without switching apps. | `frames/11-cross-app-floating-ocr.jpg` (`37.43 s`) |
| `38.33 s – 41.83 s` | **10 · Evening — Seven Liquid Glass Themes** | Live theme progression in Settings (`Crystal Glass` -> `Satin Frost` -> `Focus Dark` -> `Midnight` OLED) as the outer editorial canvas transitions into deep midnight glass. | `frames/12-midnight-themes-closing.jpg` (`41.43 s`) |
| `41.83 s – 45.60 s` | **11 · Nightfall — Quiet Continuity (Closing)** | Frosted dark `AI profile` modal (`ModelConfigurationDialog`) -> cross-dissolving back to calm evening reading of *The Prophet* in `Focus Dark` with *"读懂一个词，走近一个更大的世界 · Enjoy reading without stopping."* | `frames/13-frosted-ai-profile-modal.jpg` (`42.43 s`), `frames/14-closing-slogan.jpg` (`44.63 s`) |

---

## 3. Original Royalty-Free Sound Design (`48 kHz` Stereo AAC)

Synthesized from scratch in Python (`numpy` + `scipy.signal`) in `/Users/wake/Documents/tmp/peek-promo-agy-story/synthesize_audio.py` (100% original, zero external samples):
- **Harmonic Bed & Felt Piano**: Contemplative four-bar chord cycle (`Fmaj9 -> Dm9 -> Bbmaj7 -> C6sus4`) combining a low-passed warm stereo detuned pad (`880 Hz` Butterworth cutoff with slow `0.11 Hz` breathing envelope) and soft felt-piano voicings (subtle string inharmonicity, soft `420 Hz` felt-hammer attack, `±5.5 ms` Haas stereo spread, and multi-tap room reflection), resolving on a warm `Fmaj9` chord at `42.0 s` with a clean cosine fade-out.
- **Synchronized Tactile Liquid Glass UI SFX**:
  - **Frosted Glass Micro-Taps**: `26 ms` damped `1380 Hz / 2720 Hz` specular clicks + `210 Hz` soft thumb impulse timed to card opens, word taps, mode menu taps, and button presses.
  - **Crystalline Lookup Chimes**: Two-note fifth intervals (`C5 -> G5` in daylight, `A4 -> E5` in dark mode) timed to every lookup popup and floating OCR card appearance.
  - **Airy Swooshes & Night Shimmers**: Soft band-passed (`340–1450 Hz`) stereo breath sweeps on sheet/orientation/mode transitions, plus descending three-step felt-glass harmonic shimmers synchronized to `Satin Frost -> Focus Dark -> Midnight` in Scene 10.

---

## 4. Build, Isolated Emulator Safety & Honest Demo Fixture Disclosure

- **App Build**: Built unmodified `v2.10.0` (`HEAD` `30917a452e6cff20618a7f5680e0fca850556ebd`, `versionCode 42`, `versionName 2.10.0-debug`) from `/Users/wake/orca/workspaces/peekturn/peek-promo-agy-story` using JDK 17 and isolated Gradle cache `/tmp/peek_gradle_agy_story`. Repo working tree remained 100% clean (`git status --short` empty).
- **Strict Emulator Isolation**: Cloned `VibeReading35.avd` to private `/tmp/peek_avd_agy_story/PeekAgyStory.avd` and booted exclusively on port `5558` (`emulator-5558`). Every `adb` invocation passed `-s emulator-5558`; `adb kill-server` was never run and sibling emulators (`5556`, `5560`) were never touched. At completion, `emulator-5558` was cleanly shut down (`adb -s emulator-5558 emu kill`) and `/tmp/peek_avd_agy_story/` was deleted.
- **Scratch & Tooling Directory**: `/Users/wake/Documents/tmp/peek-promo-agy-story/` (with dedicated `uv` virtual environment `.venv`).
- **Transparent Demo Media & Fixture Disclosure**:
  1. **EPUB Book**: Peekturn's built-in public-domain *The Prophet* by Kahlil Gibran, rendered natively by Readium 3.1.0.
  2. **Web Article**: Public-domain NASA Space Place text and sky-scattering illustration (*Why Is the Sky Blue?*, `spaceplace.nasa.gov/blue-sky/en/`), packaged as a clean EPUB 3 on the bookshelf and opened natively in Peekturn's `ReaderActivity`.
  3. **Video & Captions (All 4 Modes Native in `VideoScreen`)**: Because direct YouTube extraction is unreachable from the isolated emulator without a tunnel, we downloaded NASA's public-domain lunar rover video and official English SRT captions (*Tour of NASA Moon Rover South Pole Landing Site*, `ARC-20210920-AAV3366-VIPER-LandingSiteAnnouncement-YouTubeHD` from `images-assets.nasa.gov`, plus public-domain NASA ISS and Earth-from-Orbit shelf thumbnails) and seeded the 720p H.264 MP4 video stream, independent M4A audio stream, and `VideoCaptionParser`-validated WebVTT captions directly into Peekturn's real Media3 `SimpleCache` (`no_backup/video-downloads/media`), `DefaultDownloadIndex` (`PeekturnOffline`), and `VideoDownloadManifestStore` (`entry-1.json`). As a result, Portrait video playback, merged sentence highlighting, word-tap auto-pause & close-to-resume, Landscape Fullscreen 2-line bottom-aligned captions, **Read captions** mode, and **Audio only** mode all executed 100% natively inside Peekturn's unmodified `VideoScreen` and Media3 `ExoPlayer`.
  4. **Cross-App Floating OCR & AI Explanations**: `FloatingLookupService` ran live over Android Chrome displaying a local astronomy essay (`http://127.0.0.1:18992/ocr/morning-dispatch.html` via `adb reverse`), performing real on-device Google ML Kit Latin OCR on drag-release over `"horizon"`. Structured streaming explanations (`behold`, `exploration`, `Lunar`, `initiative`, `horizon`) were served by a local OpenAI-compatible SSE endpoint (`local_demo_server.py` on `127.0.0.1:18992/v1`) and parsed/rendered natively by Peekturn's `ExplanationClient`, `ExplanationParser`, and `LearningPopup`.
