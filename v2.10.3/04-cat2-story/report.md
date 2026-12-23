# Peekturn · 憩页 2.10.3 — Cat 2 Promo Video (`04-cat2-story` · "A Day in English" Editorial Story Cut)

## 1. Deliverables & Verification Summary

- **Video**: `peekturn-cat2-promo-story.mp4`
  - **Size**: `4,927,276 B` (`4.70 MB`, target `< 6 MB`)
  - **SHA-256**: `8292951996a69878adbcce182ef3f9877ac1da70ff50bfb8bd0f4b689ed60df7`
  - **Format**: `1280 × 1344`, H.264 High@L4.2 (`yuv420p`, `bt709`, `30.000 fps` CFR, `1,328` frames, `44.267 s`, `890,471 bps` container bitrate)
  - **Faststart**: Verified (`moov` atom at byte `32` ahead of `mdat` atom at byte `49,942`)
  - **Audio**: `48,000 Hz` stereo AAC-LC (`96 kbps`), `mean_volume: -20.4 dB`, `max_volume: -3.8 dB`, zero clipping
  - **Black frames (`blackdetect=d=0.04:pix_th=0.05`)**: `0`
- **Cover Poster**: `cover.jpg` (`1040 × 1092`, progressive JPEG, `146,132 B` / `142.7 KB`, target `< 180 KB`)
- **Storyboard Contact Sheet**: `contact-sheet.jpg` (`4 × 3` 12-scene grid, progressive JPEG, `406,186 B` / `396.7 KB`, target `< 450 KB`)
- **Keyframes**: `keyframes/` (`00-intro-cat2-hero.jpg`, `01-library-crystal.jpg` .. `12-nightfall-cat2-closing.jpg`, `13-frosted-ai-profile-modal.jpg`)

## 2. Visual QA & Brand Updates

- **Official Cat 2 Icon Everywhere**: Uses `assets/images/icon.png` (pale cream `#F6ECD1` layered-paper peeking tuxedo cat behind an open book) on the intro hero card, top-left brand badge on every chapter frame, and closing CTA emblem. Zero traces of the old grey-blue prism icon or bright `#FBD149` yellow cat.
- **Latest `v2.10.3` (`cddce69`) Real App Captures** on isolated `emulator-5562` (Android 35, `1080 × 2400` / `2400 × 1080`, crisp `9:41` / `10:15` status bar, zero warning snackbars):
  - **01 · Crystal Glass Library**: Phosphor Icons, *The Prophet*, and NASA *Why Is the Sky Blue?*
  - **02 · EPUB 1:1 Compact Lookup**: *The Prophet* + single-pass frosted `LearningPopup` (`beheld`, inline `[解释 | 词典]` + `×`, zero bleed-through, zero scroll, dropped source/adjust row).
  - **03 · Live Typography Preview**: Center-tap floating `ReaderMenuBar` -> Typography sheet with live preview, 7 themes, Literata, and Size `L`.
  - **04 · NASA Web Article in Reader**: *Why Is the Sky Blue?* with sky-scattering illustration inside Readium 3.1.
  - **05–06 · Portrait Video (`[Watch | Read]`)**: New 2-icon top bar (no `"Audio only"` dropdown), live merged captions, and tap-to-pause lookup (`exploration`) with bottom-right replay button.
  - **07–08 · Landscape Fullscreen Cinema (`2400 × 1080`)**: Real 3D NASA Nobile Crater behind the YouTube-style bottom-anchored timeline bar and lifted 2-line captions, plus centered frosted `Lunar` lookup overlay.
  - **09 · Read Captions Mode**: 2-mode pill switched to `Read` prose transcript with `initiative` lookup.
  - **10 · Cross-App Floating OCR**: Real on-device Google ML Kit OCR drag-release directly onto `horizon` in Android Chrome.
  - **11–12 · Midnight OLED & Closing**: 7-theme progression (`Crystal Glass` -> `Satin Frost` -> `Focus Dark` -> `Midnight OLED`), dark AI profile modal, and Focus Dark reading of *The Prophet* with Cat 2 closing card.

## 3. Build, Isolation & Demo Assets

- Built from clean branch `feat/cat2-promo-video` at `origin/main` `cddce69` (`v2.10.3`, `versionCode 45`).
- Recorded on a private APFS clone of `margin-probe.avd` under `/tmp/peek_avd_cat2_promo/` booted exclusively on `-port 5562` (`emulator-5562`); sibling emulators (`5554`, `5556`) were never touched.
- Demo media: public-domain *The Prophet* (Kahlil Gibran), public-domain NASA Space Place *Why Is the Sky Blue?*, and public-domain NASA lunar rover video *Tour of NASA Moon Rover South Pole Landing Site* seeded into Peekturn's Media3 `SimpleCache` / `DefaultDownloadIndex` / `VideoDownloadManifestStore`; original synthesized 48 kHz felt-piano + tactile Liquid Glass SFX audio track.
