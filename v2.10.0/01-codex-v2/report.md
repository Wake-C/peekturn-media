# Peekturn 2.10.0 · Codex v2

[Play the candidate](peekturn-2.10.0-promo-codex-v2.mp4) · [Cover](cover.jpg) · [24-frame contact sheet](contact-sheet.jpg) · [Full-resolution frames](frames/) · [Checksums](SHA256SUMS)

Location on this Mac is `/Users/wake/Documents/tmp/peek-promo-video/candidates/codex-v2/`.

**The story follows a reader, one word at a time.** “Sorrow” briefly interrupts *The Prophet*. The reader returns to the same passage, then follows a question from a NASA article into its companion film. “Scattered” appears in both. The closing shot returns to the page with “Enjoy reading without stopping.” The Chinese line is “读懂一个词，走近一个更大的世界。”

## File and sound checks

| Output | Verified result |
|---|---|
| MP4 | 6,576,938 bytes, 49.800 seconds, 1,056,536 bps overall |
| Picture | 1280 × 1344, 30 fps, 1,494 frames, libx264 High 4.2 CRF 22, BT.709 yuv420p, 949,705 bps |
| Fast start | moov at byte 36, before mdat at 55,947 |
| Music and effects | AAC-LC, 48 kHz stereo, 96 kbps target, 97,800 bps measured. Both streams run 49.800 seconds. |
| Level | Mean −21.7 dB, maximum −9.4 dB, true peak −9.4 dB, integrated −20.4 LUFS, zero clipped samples |
| Cover | 1080 × 1134 progressive JPEG, 144,642 bytes |
| Contact sheet | 1490 × 2618 JPEG, 747,518 bytes |

The score is original. Python and NumPy synthesize a warm stereo pad, soft keyboard notes, short glass taps, filtered air sounds and a three-note closing chime. Effects follow the recorded selection, sheet and theme changes. The mix uses no existing music, sampled sound effects, NASA narration or emulator audio. The app’s audio-only playback is visible while the promo score continues.

[ffprobe](work/ffprobe.json) · [volumedetect](work/volume.log) · [loudness](work/loudness.log) · [full decode](work/decode.log) · [score synthesis](work/sound.py)

## What to watch

| Time | Recorded interaction |
|---|---|
| 0–10 s | Open *The Prophet* from the shelf. Long-press “sorrow”, see the two translated examples and synonym/antonym row, close the card, reveal the controls and change the type size. |
| 10–15 s | Share NASA’s article into Peekturn, see the import browser extract it, read the saved EPUB and look up “scattered”. |
| 15–24 s | Open the downloaded 16:9 card in the real player, follow the advancing sentence, tap “atmosphere” and close the result. Android reported [PAUSED at 73,648 ms](work/hold.log) and [PLAYING at 73,664 ms](work/resume.log) with the picture advancing again. |
| 24–29 s | Rotate into fullscreen. Two lines of bottom-aligned English captions appear over moving footage. Tap “scattered” for a landscape explanation. |
| 29–34 s | Open the mode menu, switch to Read captions and look up “sunlight” in the transcript. |
| 34–38 s | Switch to Audio only, follow the highlighted sentence and tap “atmosphere”. Android also [reported PLAYING after Home](work/background.log) in a separate check. The promo keeps the caption screen visible. |
| 38–41 s | Drag the floating control to “horizon” in Android HTML Viewer. The app’s actual on-device OCR and offline dictionary supply the result. |
| 41–49.8 s | Expand Appearance and switch Crystal Glass → Satin Frost → Focus Dark → Midnight. Show the empty AI profile sheet and return to the opening passage. |

I checked every extracted frame individually, including the [portrait lookup](frames/10-portrait-lookup.png), [landscape subtitles](frames/12-landscape-captions.png), [landscape lookup](frames/13-landscape-lookup.png), [transcript](frames/15-read-captions.png), [audio player](frames/17-audio-only.png), [OCR](frames/19-floating-ocr.png) and [Midnight](frames/22-midnight.png). All 1,494 frames decoded. Black detection found no black interval. The horizontal player keeps the original 16:9 picture within a wider Android screen. The native scrolling lists and sheets show some partial rows at their viewport edges. The bottom caption lines and lookup text remain visible.

## Capture and sample data

- I read sections 1–5 of the Magellan handoff, fetched origin, checked out the exact release commit detached at `30917a452e6cff20618a7f5680e0fca850556ebd` and ran [assembleDebug](work/build.log). The installed app reported `2.10.0-debug` (42). All new footage came from the real app on Android 15 using the dedicated private copy of margin-probe at `emulator-5556`.
- Public content came from [Kahlil Gibran’s The Prophet](https://www.gutenberg.org/ebooks/58585), NASA Space Place’s [Why Is the Sky Blue?](https://spaceplace.nasa.gov/blue-sky/en/) and [NASA’s downloadable video](https://spaceplace.nasa.gov/review/blue-sky/why-is-the-sky-blue_1920x1080.mp4). The cross-app demonstration uses a local HTML excerpt of that article.
- I seeded a 146-second 960 × 540 transcode and a separate AAC audio stream into Peekturn’s Media3 offline store. I transcribed English captions locally, edited sentence boundaries and wording for the sample, and populated the caption document and grouping cache. This demonstrates actual playback, caption merging from cached groups, seeking, pause/resume and mode changes. It does not verify a live YouTube import or live caption generation.
- The explanations in the book, web reader and player use prepared bilingual sample responses from a local streaming endpoint. The installed app renders them through its normal lookup workflow. No paid provider or personal credentials were used. The OCR result uses the built-in dictionary.
- The edit shortens waits, combines takes and holds readable screens. Tap rings, the phone frame, consistent cutout, status-bar cleanup, bilingual captions and the score were added in editing. The app UI and moving video come from the emulator.
- Only emulator-5556 was controlled. The local endpoint and emulator were stopped and the private AVD removed. The temporary Python environment is `/Users/wake/Documents/tmp/peek-promo-video/.venv/`. Recordings and supporting evidence are under [work](work/). The earlier README changes compare byte-for-byte with the pre-task diff. No upload, commit, push or source edit was made.

The remaining decision is the owner’s comparison with the other two candidates.
