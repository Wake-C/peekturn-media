# Peekturn 2.10.0 · Liquid Glass

**Ready for the coordinator’s Ego Browser upload.** No new public URL was created. All paths below are relative to `/Users/wake/Documents/tmp/peek-promo-video/` unless specified.

## Deliverables

| File | Bytes | Dimensions | Encoding and duration |
|---|---:|---|---|
| [peekturn-2.10.0-promo.mp4](peekturn-2.10.0-promo.mp4) | 3,432,179 | 1280 × 1344 | H.264 High 4.2, libx264 CRF 23.75 slow, BT.709 yuv420p, 30 fps, 1,044 frames, 34.800 s, 786,004 bps video, 789,006 bps total. Silent. |
| [peekturn-2.10.0-promo-cover.jpg](peekturn-2.10.0-promo-cover.jpg) | 116,056 | 1080 × 1134 | Progressive JPEG, ffprobe mjpeg/yuvj420p, still image |
| [peekturn-2.10.0-promo-preview.webp](peekturn-2.10.0-promo-preview.webp) | 2,191,284 | 760 × 798 | Animated lossy WebP, variable frame holds, 144 frames, 34.800 s, 503,743 bps average |

[ffprobe](probe.json) · [SHA-256](SHA256SUMS) · [Final frames](verify.jpg) · [Additional scenes](more.jpg). Fast start verified with moov at byte 36 before mdat at 13,057. Pillow decoded every WebP frame and webpmux confirmed the duration. The JPG is the static alternative for reduced motion.

## Recording and verification

Built with ANDROID_HOME set to ~/Library/Android/sdk and ./gradlew assembleDebug in the assigned worktree. HEAD 1ee05ff129f8a5f493577066126dc04476fd7e4b differed from tag v2.10.0 (30917a452e6cff20618a7f5680e0fca850556ebd) only in the two version fields. I used the tagged Gradle file for the build and restored the original file. Installed and checked app.peekturn.reader.debug 2.10.0-debug, code 42, on a temporary copy of margin-probe, Android 15 API 35, emulator-5556. Both sessions on my temporary AVD were shut down and the private AVD copy was removed. No interaction with the sibling’s device, no company credentials.

The edit combines emulator recordings and stills, the tagged adaptive icon artwork, and bilingual titles. It returns to the original passage with “Enjoy reading without stopping.” The phone image retains the full 1080 × 2400 proportions at 558 × 1240. I reviewed both rounds of reference screenshots, the old 720 × 1600, 24 fps masters and tools/render-readme-demo.py.

Six ffmpeg frames from the final compressed file were visually checked.

| Time | File | Check |
|---|---|---|
| 1.2 s | [Library](frames/01-library.png) | Cat, The Prophet, imported NASA article, full capsule dock |
| 5.3 s | [Reader](frames/02-reader.png) | Page text and floating controls after center tap |
| 8.3 s | [Layout](frames/03-layout.png) | Live typography preview, size L, native scrolling sheet |
| 12.0 s | [Lookup](frames/04-lookup.png) | Pronunciation controls, bilingual examples and readable final synonym/antonym row |
| 20.9 s | [Video](frames/05-video.png) | NASA thumbnails, durations and resume bars |
| 27.5 s | [Focus Dark](frames/06-focus-dark.png) | Legible palette and active selection |

No added crop, aspect distortion, clipped labels or black frames. The app's lookup row sits close to the lower edge. The source sheet scrolls under the fixed Apply footer. Full decode and blackdetect passed, minimum mean luma 134.012 across 1,044 frames. Also inspected article, drag gesture, offline result, statistics, Satin Frost, Midnight (the UI name for OLED), empty AI profile and closing page.

**Scope of the footage.** The Prophet and NASA Space Place's [Why Is the Sky Blue?](https://spaceplace.nasa.gov/blue-sky/en/) were opened in Peekturn. For the cross-app scene I used a local excerpt of the article in Android HTML Viewer and dragged the real floating OCR control to “horizon”. The edit cuts to the selected offline dictionary result. The “sorrow” explanation came from a scripted local streaming response, using a dummy placeholder. The real app rendered the result. The library uses example video entries with public NASA thumbnails and illustrative progress and time statistics. These are disclosed in both READMEs. The clip shows video cards and pronunciation controls, without YouTube playback, audible pronunciation or a live paid AI call.

## GitHub hosting

**Use the native attachment.** Upload only the MP4 through the coordinator’s signed-in Ego Browser on the public Wake-C/peekturn repository. Copy the resulting stable https://github.com/user-attachments/assets/<uuid> URL. Replace the entire PEEKTURN_2_10_0_PROMO_URL comment in each README with that URL alone, separated by blank lines. Check the rendered preview and playback while signed out. Do not copy a signed redirect target. No issue or comment needs to be published for this step.

Tests below used existing public samples. Timings are single observations on this Mac. Mainland China and other regional performance are unverified. The new media has no published URL or live preview yet.

| Test | Results | Use |
|---|---|---|
| [Native README](https://github.com/microsoft/VibeVoice) and [its bare attachment](https://github.com/user-attachments/assets/acde5602-dc17-4314-9e3b-c630bc84aefa) | The repository page expands the bare URL to a video player. Its private-user-images.githubusercontent.com media endpoint gave HEAD 200 in 0.712 s, video/mp4, Accept-Ranges bytes, via Varnish, x-cache HIT at LAX. GET 0–1023 gave 206 in 0.702 s, HIT at BUR. | Native inline playback. [Evidence](net/player.txt) |
| [Another public attachment](https://github.com/user-attachments/assets/031a93df-73e9-40b7-ac3e-e45ddb8395ca) | HEAD followed a 302 to a signed Amazon S3 URL and got 403. Actual GET returned 200 video/mp4 with Accept-Ranges bytes in 2.793 s. Range GET returned 206 in 1.894 s. | Verify playback and GET even if HEAD fails. [HEAD and range](net/native.txt) · [GET](net/native-get.txt) |
| [jsDelivr MP4](https://cdn.jsdelivr.net/gh/Wake-C/peekturn@v2.9.0/assets/video/peekturn-intro.mp4) and [JPG](https://cdn.jsdelivr.net/gh/Wake-C/peekturn@v2.9.0/assets/video/peekturn-intro-cover.jpg) | HEAD 200 video/mp4 in 3.054 s and 200 image/jpeg in 1.871 s. Immutable cache, FRA/BUR edges, initial MISS, byte ranges 206 for both. Full MP4 GET 200, 3,138,278 bytes in 3.153 s, byte-identical to the old master. | Links or a clickable poster. jsDelivr GitHub URLs require files in the Git tree. They do not proxy release assets. |
| [GitHub Release sample](https://github.com/Wake-C/peekturn/releases/download/v2.9.0/peekturn-2.9.0-41-release.apk) | HEAD 302 → 200, 1.583 s, Varnish IAD/BUR, Accept-Ranges bytes, GET 206, Content-Disposition attachment, Android APK MIME type. | Download fallback outside Git. This tested a real APK asset, so no claim about a new MP4's MIME type. |
| [GitHub Raw MP4](https://raw.githubusercontent.com/Wake-C/peekturn/v2.9.0/assets/video/peekturn-intro.mp4) | HEAD 200 in 0.872 s, application/octet-stream, Varnish LAX, GET 206. | Poor playback choice. |

[Headers and timings](net/tests.txt) · [Full download](net/js-full.txt) · [GitHub media policy](net/csp.txt). GitHub's Markdown API alone did retain an external video tag in a test fragment, but GitHub's actual repository page media-src excludes jsDelivr. External video tags are unreliable. The native inline result was verified on a real README. For a fallback, use a public image attachment for the cover linked to the stable MP4 URL. Use the JPG for reduced motion if adding the optional animated preview.

## Local changes

Worktree `/Users/wake/orca/workspaces/peekturn/peek-promo-video`, branch `Wake-C/peek-promo-video`. Only README.md and README.en.md changed. Both introduce the 35-second tour, replace the old Classic White block with a single isolated upload placeholder and credit the content and sample data. git diff --check, local links and placeholder checks passed. No commit, push, merge or upload. The eight old media files total 16,633,654 bytes. Leave them in place until the native player is verified. Then retire them together with or update tools/render-readme-demo.py, which still uses the old masters. Ordinary removal will not shrink Git history.
