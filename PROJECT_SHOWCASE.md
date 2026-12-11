# Phone-Only Cinematic Color Grading Pipeline for Drone Footage

**A data-driven color grading and signature-video system I designed and directed entirely from my
phone, using an AI coding agent in the cloud, with no desktop editing software and no PC.**

Built November 2026 · Python, NumPy, FFmpeg, x265 (10-bit HEVC), OKLab color science, DJI D-Log M ·
Code: [github.com/russparry/clauderemotestuff](https://github.com/russparry/clauderemotestuff)

---

## The pitch

I shoot sunsets, mountains and forests with DJI drones in **D-Log M**, a flat "log" profile that keeps
the most information but looks gray and washed out straight off the camera. Normally that footage
goes through DaVinci Resolve or Premiere on a powerful computer.

I wanted the same professional result **without ever touching a PC**. So I built a cloud pipeline
that I run from my iPhone: I drop a clip in Google Drive, paste the link into a Claude Code session,
and get back a graded 4K video. When I ask for it, the video gets my **hand-drawn signature**
writing itself on, then a fade to black. I set the creative direction and the quality bar,
reviewed every round on my phone (often by circling problems on screenshots), and held every
decision to one rule:

> **"Always go by the numbers."** Every change is measured before and after: brightness, color,
> texture and compression quality. A change counts as done when the measurements back it, not
> when it looks fine at a glance.

---

## My role

- **Product owner and creative director.** I defined what "good" means: natural rather than
  processed, golden light that stays golden with its texture visible, darker and clean rather than
  bright and grainy, nothing faded or hazy, no sudden changes over time, no two-toned objects.
- **AI-assisted engineering lead.** I directed an AI coding agent (Anthropic's Claude Code, running
  in cloud containers) to design, build, test and document about 2,400 lines of Python tooling. I
  reviewed and merged the work through GitHub pull requests, all from my phone.
- **Quality assurance by measurement.** I pushed for objective metrics everywhere: PSNR, SSIM,
  texture retention against lossless references, pixel-by-pixel color checks, and black and white
  level audits. Those metrics caught real defects that weren't obvious by eye.
- **Workflow designer.** I made the process repeatable. Every lesson, mistake and preference is
  written into the project's instructions and grading guide, so a brand-new session grades the
  next video the same way.

---

## What the system does

| Job | What I get |
|---|---|
| **Color grade only** | The clip's own frame (4K landscape stays 4K landscape), its own sound, a custom look built from that clip's own colors. |
| **Signature video** | My white hand-drawn signature writes on, the scene fades to black, and the signature holds on black for 2 seconds. Vertical 4K (2160×3840), or the clip's own horizontal 4K frame. |

### The grading pipeline (in professional order)

```
DJI D-Log M clip (10-bit HEVC, Google Drive link)
  → 1. Camera conversion: DJI's official "D-Log M to Rec.709" LUT (downloaded from DJI, fingerprint-checked)
  → 2. Exposure and contrast: tone curve on perceptual lightness, highlight shoulder so sun glows keep their color
  → 3. Color: per-hue saturation bands, vibrance, hue rotations in the OKLab perceptual color space
  → 4. Masks: brightness-band and soft-matte adjustments (e.g. cooling backlit mountains, recovering a washed-out peak)
  → 5. Light sharpening last (no dehaze, film grain or bloom: clean is the goal)
  → 10-bit HEVC (Main 10) master, standard Rec.709 color, 4K60
  → Delivered to my phone in the chat (≤ 400 MB) + a < 100 MB copy on GitHub
```

All of steps 1–4 are baked into one 65-point 3D LUT per look and processed in 16-bit, so color
math never rounds off until the final 10-bit file.

---

## Projects delivered

### 1. Mountain drone shot: signature video (DJI, 26 s)
- Landscape footage placed whole inside a vertical 4K frame (letterbox), signature scaled to the
  picture and centered; signature at 21.77 s, fade at 23 s, end at 26 s.
- **11 rounds of refinement**, each driven by my screenshots: the camera re-exposing for a bright
  peak made the trees go black, so the shadows are lifted only inside a soft mask of dark areas,
  capped at a 1.4× gain to stay clean. A washed-out peak is graded separately for the few seconds
  it needs it. Trees are kept one even tone (no top-to-bottom split).

### 2. Dusk drone shot: two looks (45 s, 4K)
- **Natural:** last alpenglow on the ridge, pale blue sky, crisp dark-green forest with snow;
  alpenglow intensity matched to the gold I'd approved before (color strength 0.11–0.13).
- **"Make it pop: bluer blues, greener greens, warm colors unchanged":**
  - sky color roughly **doubled** (0.036–0.044 → 0.066–0.076);
  - pines **60–80% greener**;
  - the gold on the peaks verified **identical pixel for pixel**.
- Built two new tools on the way: a cool white balance that leaves chosen colors alone, and a
  polarizer-style sky deepening, needed because near-white sky can't show more blue on a screen.

### 3. Lake sunset: graded and signature versions (DJI Flip, 31 s, 4K)
- **Sun glow kept golden:**
  - the standard white point clipped the glow into a white blob, so I had it re-measured and rolled off;
  - the sun core's color went from 0.056 to 0.078, against 0.087 in the raw footage.
- **Mountains cooled to slate blue-violet:**
  - my request: "the most yellow part of the sunset is making the mountains look more brown and washed out";
  - the backlit mountains had turned maroon-brown (color 0.071), so they were cooled within a brightness band;
  - the gold, the brush and the lake reflection were checked as unchanged.
- **Horizontal 4K signature video** (my call: "whole shot but drop the black bars"), ending
  exactly at **31.0 s**: signature draws 26.77–27.50 s, fade 28–29 s, 2 s on black.
- **DJI's official conversion as the base:** it kept **96%** of the raw glow texture, versus 87%
  for the original conversion.

---

## Engineering problems solved (with the numbers)

| Problem I noticed or the metrics caught | Cause | Fix and result |
|---|---|---|
| First preview purple and too bright | A newer FFmpeg build (9.0.2) breaks 16-bit sharpening | Pinned FFmpeg 7.0.2; newer build only for untouched HDR |
| "Drastic change in how the browns look at 12 s" | A time-varying adjustment squeezed the midtones | Changes over time must be even, or confined to their area |
| "Tree colors split in half" | A mask faded in from the top of the frame | Masks depend on darkness only, never on position |
| "Grain very bad" | 2–2.5× shadow gain on dark log footage | Gain capped at 1.4×, denoise inside the mask, darker and clean |
| Phone copy soft for the first half second | One-pass encoder starts cautious | Two-pass encoding: first 0.5 s from **39.2 to 43.1 dB**, worst frame from **37.4 to 41.7 dB** |
| Sun glow turned into a white blob | White point clipped the top 2–3% of the picture | Custom white point plus highlight shoulder; gold color restored |
| "Doesn't look as sharp as the original" | 8-bit H.264 master at less than half the drone's data rate | 10-bit HEVC: texture match **0.74 → 0.88**, fine detail **83% → 91%** |
| First 10-bit render: blacks crushed (level 64 → 0, 22% of picture) | Signature layer's transparency tag made FFmpeg convert the whole picture to full range | Kept the signature layer 8-bit and untagged; caught by the automatic black-level check |
| Signature white at 1023, above video white (940) | A relabeling side effect, found by measuring raw 10-bit values | Fixed and verified: black 64, signature white 944–950 |
| Field turned blotchy (olive specks on blue-gray) | A color-selective tint split a field whose colors straddle the edge | Select by brightness band only; checked on full-resolution crops |

---

## Measured delivery quality

Every encoding option was tested against an **uncompressed (lossless) render** of the same frames
(about 2.7 Gb/s). Detail kept is fine texture in the most detailed 20% of the picture. Texture
match is its correlation with the uncompressed reference (1.0 = identical).

| Version | Size (31 s) | PSNR | SSIM | Detail kept | Texture match |
|---|---|---|---|---|---|
| Old master: 8-bit H.264 | 227 MB | 45.5 dB | 0.978 | 83% | 0.74 |
| 10-bit HEVC at the drone's own data rate | 484 MB | 48.9 dB | 0.989 | 89% | 0.88 |
| **Final: 10-bit HEVC, slow preset, sized for the chat** | **366 MB** | **49.6 dB** | **0.990** | **91%** | **0.88** |
| Phone copy for GitHub (two-pass 10-bit) | 85 MB | 47.4 dB | 0.984 | 83% | 0.81 |

Key insights:
- **Delivery limits shape quality.** The chat accepts at most 400 MB and GitHub 100 MB, so the
  final video is rendered **directly at the largest size that fits**. Shrinking a bigger master
  afterwards measurably lost detail (85% vs 91%).
- **The camera maker's conversion beat a hand-built one.** Under DJI's official D-Log M LUT,
  matched to FFmpeg's own interpolation to within 0.004 of an 8-bit step, the sunset glow kept
  96% of its raw texture, and cleaner color texture (0.91 vs 1.68, raw 0.82).

---

## Tech stack

- **Python 3 and NumPy:** custom tools for color grading, analysis, quality checks, Drive
  downloads, DJI LUT download, and phone-ready copies.
- **FFmpeg (pinned 7.0.2) and x265:** 16-bit filter graphs, 3D LUTs with tetrahedral
  interpolation, 10-bit HEVC Main 10, two-pass and capped-rate encoding, PSNR/SSIM scoring.
- **Color science:**
  - the OKLab and OKLCH perceptual color spaces;
  - gamut-aware saturation (colors pulled in along chroma, never clipped channel by channel);
  - DJI D-Log M → Rec.709 conversion;
  - standard-range (SDR) Rec.709 output.
- **Claude Code cloud sessions:**
  - an AI agent in an isolated container, with a custom environment (network allowlist for
    Google Drive and DJI's download servers, a setup script that installs the pinned tools);
  - project instructions (`CLAUDE.md`) that carry my preferences to every new session.
- **GitHub:** pull-request reviews and merges from my phone, plus a public `videos` branch for
  downloading results.
- **Google Drive:** the inbox for raw clips ("Anyone with the link" sharing).

### Codebase at a glance

| File | Lines | Purpose |
|---|---|---|
| `signature_overlay/make_signature_video.py` | 1,117 | Render engine: grade, signature, fade, framing, 10-bit encode, automatic QC |
| `signature_overlay/look_lut.py` | 690 | Look builder: OKLab grading math, masks, DJI LUT application |
| `signature_overlay/grade_tools.py` | 342 | Analyze footage, compare looks on stills, generate keys, check renders |
| `signature_overlay/fetch_drive.py` | 150 | Download clips from Google Drive share links |
| `signature_overlay/phone_copy.py` | 63 | Two-pass 10-bit copies sized for GitHub or the chat |
| `signature_overlay/get_dji_lut.py` | 46 | Fetch DJI's official conversion and verify its fingerprint |
| `CLAUDE.md`, `GRADING_GUIDE.md`, `SIGNATURE_OVERLAY_RECIPE.md` | ~590 | Workflow, preferences, every mistake and its fix |

33 commits; 3 pull requests (2 merged, 1 open).

---

## Skills this project demonstrates

- **Color grading and color science:** log-to-Rec.709 conversion, tone curves, highlight
  roll-off, per-hue color control, masked secondary corrections, 10-bit pipelines.
- **Creative direction:** precise visual feedback and a consistent aesthetic standard across
  several very different scenes (alpine forest, dusk, lake sunset).
- **Data-driven quality control:** objective metrics (PSNR, SSIM, texture retention, level
  audits) and lossless reference tests, so decisions rest on measurements.
- **Directing AI to build real software:** scoping requests, reviewing results, catching
  regressions, merging pull requests, and making the workflow repeatable through documentation.
- **Video delivery engineering:** codecs, bit depth, rate control, and designing around real
  constraints (400 MB chat limit, 100 MB GitHub limit, phone playback).
- **Mobile-first, cloud-native workflow:** the whole production chain, from capture and upload
  through grading, review and download, runs from an iPhone.

---

## Where everything is stored

### On my phone
I can't see the phone's storage from here, so these are the places each delivery route puts files:

| What | Where it ends up |
|---|---|
| Videos sent in the Claude chat (the full-quality versions, up to 366 MB) | Kept as attachments in this Claude Code session's conversation. Saved with share → **Save Video**: in the **Photos** app (Recents, and Media Types → Videos). |
| GitHub copies opened in Safari | Share → **Save Video** puts them in **Photos**. Safari's download button puts them in **Files → Downloads** (On My iPhone or iCloud Drive, depending on Safari's download setting). |
| Original raw drone clips | My **Google Drive**, the files I shared by link |

### Online
- **Code and documentation:** https://github.com/russparry/clauderemotestuff (public)
  - `main`: the merged tools (pull requests #1 and #2).
  - `signature-overlay-cloud`: the newest work, 10 commits not yet merged:
    - DJI's official conversion;
    - 10-bit output;
    - horizontal signature videos;
    - delivery at the chat's size limit;
    - the lake sunset looks.
  - `keep-frame-sunset` (pull request #3, open): a parallel version of the sunset features from
    another session, overlapping with `signature-overlay-cloud`.
  - `videos`: the phone copies.
- **Direct download links** (open in Safari, then share → Save Video):

| Video | Link |
|---|---|
| Lake sunset, signature (DJI conversion, 10-bit) | https://raw.githubusercontent.com/russparry/clauderemotestuff/videos/lake_sunset_signature.mp4 |
| Lake sunset, graded | https://raw.githubusercontent.com/russparry/clauderemotestuff/videos/lake_sunset_graded.mp4 |
| Dusk drone, natural | https://raw.githubusercontent.com/russparry/clauderemotestuff/videos/drone_dusk_graded.mp4 |
| Dusk drone, vivid and cool | https://raw.githubusercontent.com/russparry/clauderemotestuff/videos/drone_dusk_vivid_cool.mp4 |
| Mountain drone, signature (final) | https://raw.githubusercontent.com/russparry/clauderemotestuff/videos/drone_mountain_final.mp4 |
| Mountain drone, earlier version | https://raw.githubusercontent.com/russparry/clauderemotestuff/videos/drone_mountain_v3_trees_fixed.mp4 |

### Temporary (cloud machine only)
The raw clips, full-size masters and every earlier version (`signature_overlay/4k/versions/`, 12
files) live on the session's cloud machine. They disappear when the session ends. Any of them can
be re-rendered exactly from the look files saved in the repo.

---

## How a new video goes through it (from my phone)

1. Upload the clip to Google Drive and set sharing to "Anyone with the link".
2. Start a Claude Code session on the `clauderemotestuff` repo, in the `clauderemotestuff` environment.
3. Paste the link: "color grade this", or "put the signature on it, end at 31 s".
4. Review the stills and the before/after, and circle anything on a screenshot.
5. Save the final video from the chat, or open its Safari link from the `videos` branch.
