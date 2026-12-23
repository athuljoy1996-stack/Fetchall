# FetchAll

Open-source universal downloader & scraper for Android. Paste or share any
link and FetchAll captures what's downloadable — then *you* choose.

- **Media:** 1,300+ sites via [yt-dlp](https://github.com/yt-dlp/yt-dlp),
  embedded on-device with
  [youtubedl-android](https://github.com/yausername/youtubedl-android)
  (bundled Python + FFmpeg). Honest format picker: resolution, codecs, size.
- **Bulk:** playlist / channel / collection links list every entry with
  thumbnails; tick what you want, download the queue.
- **Universal page scanner:** any web page is scanned for downloadable
  files — PDF & docs, CAD (DWG/DXF/STEP/…), 3D models (STL/OBJ/3MF/glTF/…),
  archives, images, audio, APKs — grouped and selectable. This also
  surfaces PDFs whose real URL sits in the page source behind a
  marketing popup.
- Media lands in `Movies/Pictures/Music/FetchAll` (visible in Gallery); other files in `Downloads/FetchAll`, with a foreground-service queue
  and progress notifications.
- **Bulk photos:** profiles, posts, boards and galleries on Instagram, X,
  Facebook, Reddit, Pinterest and more are enumerated with
  [gallery-dl](https://github.com/mikf/gallery-dl) (bundled, runs on the
  same embedded Python as yt-dlp) into a selectable photo/video grid.
  Public content works **without login**, including public Telegram
  channels/posts; only private Telegram needs optional Telegram Web
  sign-in in the Browser.
- **Resumable queue:** pause/resume any download; progress is persisted
  in SQLite and survives app restarts and reboots (HTTP Range resume,
  per-chunk state for segmented downloads, yt-dlp `--continue`).
- **Private by design:** all resolving happens on your phone. No account,
  no ads, no analytics. Normal downloader permissions only (media,
  notifications, foreground service), each explained in-app; denial is
  graceful. Links never leave the device.

FetchAll does not bypass paywalls, DRM or CAPTCHAs, and never submits
forms for you. Download only content you have the rights to.

## Changelog
- v0.5.0 (Phase 3, final roadmap phase): Telegram public channels/posts
  via t.me/s preview + single-post embed (photos/videos/documents,
  pagination, select-download, no login); private/invite links route to
  optional Telegram Web sign-in in the Browser — the only login in
  FetchAll. In-app TDLib login is a clearly labelled placeholder (no
  TDLib in the offline build; needs personal api_id/api_hash) — not a
  fake login form. Multi-link paste (one per line, mixed sites) with
  per-link routing + Wi-Fi-only/charging scheduled bulk jobs
  (WorkManager). Searchable download history (title/URL/site/type/
  status/date) with dedupe detection (URL/SHA-256/name+size; Warn/Skip/
  Allow in Settings) and a storage screen (usage by category, device
  free, clear cache/staging, delete selected). Signed, minified
  release build (keystore outside the repo — see
  ../downloader-app-signing/README.md; back it up). Adaptive icon
  polish + monochrome. Optional update check (version JSON or GitHub
  releases URL, notify only, default off). Final Material 3 design pass.
- v0.4.1 (Phase 2): Terabox dedicated share-link flow (public shares
  listed on-device, folder navigation, select-download via the
  resumable queue, honest login/verification errors); Tools tab with
  WhatsApp Status Saver (SAF .Statuses grant, grid + preview, dedupe),
  video-to-audio MP3/M4A (bundled FFmpeg, MediaExtractor fallback),
  ringtone trimmer (waveform, preview, optional set-as-ringtone via
  Android's write-settings grant) and batch image compressor
  (quality/size/format, before/after). Material 3 polish continues.
- v0.4.0 (Phase 1): gallery-dl bulk photos (bundled zipapp on the
  embedded Python, Results grid, user limits, optional session cookies);
  pause/resume segmented downloads persisted across restart (SQLite job
  store, Range + per-chunk resume, WorkManager resume check, notification
  Pause/Resume); normal downloader permissions with in-app rationale;
  Material 3 design system (dark/light/system), skeleton loading, empty
  states, accessibility pass. Login never required for
  X/Facebook/Instagram public content.
- v0.3.0: Gallery fix (downloads registered with MediaStore ->
  Movies/Pictures/Music/FetchAll, visible in Gallery/Recents).
  Embedded media-extraction engine (assets/js modules adapted from
  MIT-licensed image-harvest, image-picka, OmniFetch,
  Bulk-Image-Downloader concepts; original code, no extensions):
  automatic image/video discovery in the browser (srcset, lazy attrs,
  CSS backgrounds, Shadow DOM, iframes), MutationObserver + scroll
  monitoring, Rescan button, login-wall detection (reported, never
  bypassed). Dedicated Media Gallery (All/Images/Videos, grid/list,
  search, sort, multi-select, preview, bulk download within limits,
  retry failed, duplicate detection). ZIP + manifest (SHA-256) +
  verification + auto-extract, SAF save-location picker, WorkManager
  ZIP jobs. Settings: user-configured limits (images/videos/combined/
  size/concurrency/scanned posts) clearly distinct from platform
  restrictions. SQLite download history. See TECHNICAL-REPORT-v0.3.md
  and TEST-REPORT-v0.3.md.
- v0.2.0: Parrot-style home with quick-site shortcuts and an in-app
  browser (browse a site, tap Capture — media requests are sniffed and
  the page is scanned). Robust fetch chain: yt-dlp dump-json → getInfo
  → desktop-UA retry → OpenGraph/embed scrape, every attempt logged to
  `Downloads/FetchAll/fetchall-diagnostics.txt` with a Share diagnostics
  button; Details shows the real error. Scanner ranks actual video
  files first and labels thumbnails (a reel no longer presents its
  .webp thumbnail as the result). Previews before download and in
  Downloads: zoomable images, streaming video/audio (Media3, DASH/HLS),
  PDF pages, 3D models (glTF/GLB via Google model-viewer, STL/OBJ via
  built-in WebGL viewer). Quality options: video Original/1080/720/480/
  360/Audio MP3/M4A with size estimates; images Original/JPG/JPEG/PNG/
  WebP × High/Medium/Low (resize + recompress on download). App icon.
  Gallery-dl is NOT embedded yet: youtubedl-android only runs the
  yt-dlp binary, so gallery-dl needs its own embedded-Python runner —
  bulk profiles/collections currently go through yt-dlp flat-listing
  (works for many Instagram/TikTok/playlist links) plus page capture.
- v0.1.1: bundles yt-dlp 2026.12.12 (overrides the library's stale copy
  and replaces it on upgrade, offline); extractor auto-updates on first
  launch and weekly, plus a manual "Update extractor" button; friendly
  plain-language errors with details behind an expander; if media fetch
  fails, the page is automatically scanned for files; one automatic
  retry after an extractor update.

## Roadmap
Phases 1-3 complete as of v0.5.0 (gallery-dl, pause/resume, Terabox,
Tools, Telegram public preview, multi-link/scheduling, history/storage,
signed release). Possible future work: real TDLib Telegram login
(needs api_id/api_hash + native lib), Play Store listing.

## Build
Requires JDK 17 + Android SDK 35.
`./gradlew assembleDebug` → `app/build/outputs/apk/debug/`
`./gradlew assembleRelease` → signed+minified if
`../downloader-app-signing/keystore.properties` exists (see that
folder's README; never commit a keystore), unsigned otherwise.

## Licence
GPL-3.0 (see LICENSE), as required by youtubedl-android. Credits:
yt-dlp (Unlicense), youtubedl-android & FFmpeg (GPL), gallery-dl (GPL-2.0,
planned), jsoup (MIT), OkHttp (Apache-2.0), Coil (Apache-2.0),
Media3/ExoPlayer (Apache-2.0), Google model-viewer (BSD-3-Clause).
