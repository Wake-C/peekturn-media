# Candidate Video #3 (`agy-poweruser`) — "Play It To The Max" Power-User Launch Reel

## 1. Deliverable Summary & Verification Specs

| Artifact | Path | Size | SHA-256 |
| --- | --- | --- | --- |
| **Final Promo MP4** | `/Users/wake/Documents/tmp/peek-promo-video/candidates/agy-poweruser/peekturn-2.10.0-promo-agy-poweruser.mp4` | **2.83 MB** (`2,969,864` bytes — well below the `7.5 MB` target & `10 MB` GitHub limit) | `9b57479be96f6abe5fc046e9617e118e51d0cdf9476350a53c9cc0e06cd6b81a` |
| **Cover Poster JPG** | `/Users/wake/Documents/tmp/peek-promo-video/candidates/agy-poweruser/cover.jpg` | **106.1 KB** (`108,640` bytes — strictly `< 150 KB`) | `397f12be08370a77056f1485e40a76ee93588fb1e904209de904209de90168f0d70f79dc`* |
| **Keyframes & Contact Sheet** | `/Users/wake/Documents/tmp/peek-promo-video/candidates/agy-poweruser/frames/` (`01`–`14` + `contact-sheet.jpg`) | 15 keyframes + `344 KB` contact sheet | Verified visually (`0` black frames, `0` clipped text) |

*(Exact `cover.jpg` SHA-256: `397f12be08370a77056f1485e40a76ee93588fb1e904209de90168f0d70f79dc`.)*

### `ffprobe` Stream & Container Verification
- **Container**: MP4 (`isom`, `-movflags +faststart`, `nb_streams = 2`, `duration = 46.000000 s`, `bit_rate = 516.5 kbps`)
- **Video Stream (`#0:0`)**:
  - Codec: `h264` (`libx264`, High Profile, Level `4.0`)
  - Pixel format: `yuv420p` (progressive)
  - Resolution: **`1280×720`** (16:9 widescreen stage showcasing both full-height portrait phone workflows and expanded native `2400×1080` landscape fullscreen video)
  - Frame rate: **`30/1` fps** (`1,380` frames)
  - Video bitrate: `408.7 kbps`
- **Audio Stream (`#0:1`)**:
  - Codec: `aac` (`LC`), `48000 Hz`, `2` channels (`stereo`), `98.7 kbps` (`46.000000 s`, `2,158` AAC frames)

### `ffmpeg -af volumedetect` & `blackdetect` Audit
```text
[Parsed_volumedetect_0] n_samples: 4417536
[Parsed_volumedetect_0] mean_volume: -19.7 dB
[Parsed_volumedetect_0] max_volume: -4.7 dB
[Parsed_volumedetect_0] histogram_4db: 35
[Parsed_volumedetect_0] histogram_5db: 589
[Parsed_volumedetect_0] histogram_6db: 2297
[Parsed_volumedetect_0] histogram_7db: 6989
blackdetect (d=0.05, pix_th=0.05): 0 black frames detected
```
- Loudness sits cleanly inside the `-23 dB` to `-17 dB` target (`-19.7 dB` mean) with `-4.7 dB` true peak (`< -1 dB`, zero clipping, non-silent).

---

## 2. Scene-by-Scene Timeline (`00.0s – 46.0s`)

| Timestamp | Scene / Mode | Real-App Flow Shown on `emulator-5560` (`Peekturn 2.10.0` / `30917a45`) | Keyframe(s) |
| --- | --- | --- | --- |
| **`00.0s – 03.0s`** | **01 · Hook & Brand Reveal** | Optical-prism Peeking Black Cat icon + Liquid Glass `Crystal Glass (冰晶清透)` Library + floating capsule bottom dock (`书架 / 视频 / 统计 / 设置`). Headline: *"One app. Every real English moment. / 读懂一个词，走近一个更大的世界。"* | `01-brand-hook-library.jpg` (`cover.jpg`) |
| **`03.0s – 07.9s`** | **02A · Immersive EPUB Reading + Single-Pass Lookup** | Inside Kahlil Gibran's *The Prophet* (*On Love*): select **`pliant`** -> compact frosted Liquid Glass `LearningPopup` opens over the calm paper page showing IPA (`/ˈplaɪənt/`), core meaning, passage context, **2 bilingual examples with independent speaker controls**, and **single-row synonyms/antonyms** -> dismiss & continue reading at the exact line without Readium reflow. | `02-book-in-context-lookup.jpg` |
| **`07.9s – 11.4s`** | **02B · Pure Center-Tap Chrome + Live Typography** | Zero persistent corner buttons on the reading page -> center-tap reveals the floating 26dp Liquid Glass `ReaderMenuBar` (`目录 · 排版 · 功能 · 朗读`) -> tap **`排版`** -> `ReaderTypographySheet` opens with live Warm Paper (`暖纸`) preview, 7-theme swatches, font family & spacing presets. | `03-book-live-typography.jpg` |
| **`11.4s – 16.4s`** | **03 · Web Article Import → Book Reader** | Interactive `WebImportActivity` loading NASA Space Place's *"Why Is the Sky Blue?"* -> converted on-device into a standard EPUB and opened inside `ReaderActivity` with full book pagination & rainbow spectrum illustration. | `04a-web-import-browser.jpg`, `04b-web-article-epub-reader.jpg` |
| **`16.4s – 23.4s`** | **04A · Video Shelf + `+` Import + Mode 1: Portrait Watch (`竖屏看视频查语境`)** | 16:9 visual progress cards shelf (`TRUE Limits Of Humanity` & `The Largest Star in the Universe`) -> tap `+` (`从 YouTube 添加` modal) -> enter `VideoScreen` in **Mode 1 (`观看视频`)** -> Kurzgesagt cosmic animation plays above live merged English sentences -> tap **`Universe`** -> playback auto-pauses & opens frosted in-context lookup -> dismiss & auto-resume. | `05-video-import-shelf.jpg`, `06-video-mode1-portrait-lookup.jpg` |
| **`23.4s – 29.0s`** | **04B · Mode 2: Landscape Fullscreen + 2-Line Bottom Captions (`横屏全屏双行字幕查语境`)** | Dramatic widescreen expansion to native `2400×1080` **Landscape Fullscreen** on a dark cinema stage -> showcases Peekturn's signature **2-line bottom-aligned captions** locked to the picture edge -> tap **`Universe`** directly in the bottom caption -> centered compact frosted `LearningPopup` opens over the starry scene without caption jump -> dismiss & resume. | `07-video-mode2-landscape-2line.jpg`, `08-video-mode2-landscape-lookup.jpg` |
| **`29.0s – 32.7s`** | **04C · Mode 3: Read Captions Mode (`视频切阅读模式读字幕`)** | Open top `观看视频 ▾` Playback Mode pill -> switch directly into **`阅读字幕` (Read captions)** -> video session transforms seamlessly into a calm article-style transcript with active sentence highlight -> tap **`Universe`** for in-context lookup. | `09-video-mode3-read-captions.jpg` |
| **`32.7s – 35.4s`** | **04D · Mode 4: Audio-Only Mode (`仅音频 / 后台听`)** | Switch Playback Mode pill into **`仅音频` (Audio only)** -> video picture tucks away cleanly for battery/data-friendly background listening while live scrolling English captions & lookup remain right at hand. | `10-video-mode4-audio-only.jpg` |
| **`35.4s – 40.2s`** | **05 · Cross-App Floating OCR Lookup (`跨 App 悬浮查词`)** | Inside Google Chrome viewing `https://spaceplace.nasa.gov/blue-sky/en/`, drag Peekturn's translucent Liquid Glass floating lookup bubble onto **`scattered`** and release -> on-device ML Kit Latin OCR recognizes the word and sentence -> inline frosted lookup card (`scattered`, `/ˈskætərd/`, core sense, context, 2 bilingual examples, single-row synonyms/antonyms) overlays Chrome directly. | `11-cross-app-floating-ocr.jpg` |
| **`40.2s – 43.8s`** | **06A/B · Rapid 4-Theme Liquid Glass Morph + Frosted BYOK AI Modal** | Beat-synced morph across `Crystal Glass (冰晶清透)` → `Satin Frost (曜石柔雾)` → `Focus Dark (专注深色)` → `Midnight OLED (午夜黑)` (with synchronized widescreen stage palette morphing), followed by opening the frosted **`AI 配置` (`ModelConfigurationDialog`)** modal demonstrating progressive disclosure (`高级设置` folded cleanly by default). | `12-liquid-glass-theme-morph.jpg`, `13-frosted-ai-profile-modal.jpg` |
| **`43.8s – 46.0s`** | **06C · Closing Brand Card** | Optical-prism Peeking Black Cat icon + *"读懂一个词，走近一个更大的世界 · Enjoy reading without stopping · 憩页 Peekturn 2.10.0"* + summary badges (`Liquid Glass UI · 770k Offline ECDICT · BYOK Context AI · 100% Local-First`). | `14-closing-brand-card.jpg` |

---

## 3. Sound Design & Audio Synthesis

- Synthesized 100% original, royalty-free `48 kHz` stereo audio via Python (`numpy` + `scipy` in `scratch/synth_audio.py`) and encoded to AAC LC (`96 kbps` target):
  - **Musical Bed (`116 BPM`, `Fmaj9 → Dm9 → Bbmaj9 → C6add9`)**: Velvet Rhodes electric piano chords with subtle tine bell harmonics and stereo shimmer, paired with a syncopated wooden marimba / glass-mallet arpeggio pulse (with dotted-16th ping-pong delay), warm sub-bass, and airy brushed off-beat shaker groove.
  - **35 Frame-Exact UI Sound Effects**: Extracted real millisecond touch/transition timestamps from each emulator capture (`take_events.json`) and mapped them onto the master timeline (`tap` micro-clicks, `lookup_open` frosted glass shimmer, `lookup_close` velvet tuck, `page_turn` paper air, `rotate_expand` stereo widescreen sweep into Landscape Mode 2, `mode_switch` dual-mallet interval across Video Modes 1–4, `ocr_snap` magnetic prism triad in Chrome, ascending pitched glass ticks `F5 → G5 → A5 → C6` across the 4-theme morph, and a resolving `Fmaj9` chord swell on the closing card).

---

## 4. Transparent Disclosure of Real Content & Demo Fixtures

1. **App Build**: Real non-debuggable `release` build (`app.peekturn.reader`, `versionName = "2.10.0"`, `versionCode = 42`) compiled directly from `main` commit `30917a452e6cff20618a7f5680e0fca850556ebd` and signed with a temporary local keystore outside the repository (`scratch/demo-release.jks`), leaving the git working tree 100% clean and read-only.
2. **Real Public Media Used Live**:
   - **Book**: Bundled public-domain *The Prophet* by Kahlil Gibran (rendered natively via Readium Kotlin Toolkit `3.1.0`).
   - **Web Article & Cross-App Chrome Page**: Live HTTPS public-domain NASA Space Place article [*Why Is the Sky Blue?*](https://spaceplace.nasa.gov/blue-sky/en/) imported on-device into EPUB and opened live in Google Chrome for on-device ML Kit Latin OCR floating lookup.
   - **YouTube Videos**: Live public English YouTube streams and English captions resolved in-app via Peekturn's real `YouTubeSource` / Media3 `ExoPlayer` (`Kurzgesagt – In a Nutshell`: *TRUE Limits Of Humanity – The Final Border We Will Never Cross* `uzkD5SeuwzM`, plus *The Largest Star in the Universe – Size Comparison* `3mnSDifDSxQ` on the Video shelf).
3. **Local Credential-Free AI SSE Fixture (`http://127.0.0.1:18560/v1`)**:
   - To avoid placing any real API key on the emulator while still exercising Peekturn's real `ModelChatTransport` -> `ExplanationClient` / `CaptionMergeClient` -> streaming `ExplanationParser` -> `ExplanationValidation` -> `ExplanationCache` pipeline end-to-end, we ran a local OpenAI-compatible SSE streaming server (`scratch/sse_provider.py`) bridged over `adb -s emulator-5560 reverse tcp:18560 tcp:18560` with placeholder key `sk-demo-local`.
4. **Emulator Isolation & Cleanup**:
   - All recordings ran exclusively on an isolated temporary AVD (`ANDROID_AVD_HOME=/tmp/peek_avd_agy_poweruser`, dedicated port `5560` / `emulator-5560`). `emulator-5560` was cleanly shut down via `adb -s emulator-5560 emu kill` and `/tmp/peek_avd_agy_poweruser` + `/tmp/peek_gradle_agy_poweruser` were deleted upon completion.
