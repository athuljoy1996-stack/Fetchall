# FetchAll v0.3.0 — Technical Report

Date: 22 Dec 2026. Integrated upgrade of the existing FetchAll app
(not a standalone demo). The working Instagram Reels downloader flow
(yt-dlp fetch chain) is preserved unchanged.

## Build status (actual)

- **APK:** `FetchAll-v0.3.0-arm64-debug.apk`, 67 MB, versionCode 4,
  versionName 0.3.0, minSdk 26, targetSdk 35, arm64-v8a only.
- **SHA-256:** `08e5f681687df99983e98bb1902dee461844ac2f049fea689a90d00950c377fb`
- Built offline with Gradle 8.9 / JDK 17 / Android SDK 35
  (`-Duser.home=/home/hatch`, local Maven repo). BUILD SUCCESSFUL.
- Bundled yt-dlp extracted from the APK and run: **2026.12.12**.
- JS extraction modules verified present in APK `assets/js/`.
- Permissions (7 + 1 auto-generated): INTERNET, POST_NOTIFICATIONS,
  FOREGROUND_SERVICE, FOREGROUND_SERVICE_DATA_SYNC, ACCESS_NETWORK_STATE
  (Media3), WAKE_LOCK + RECEIVE_BOOT_COMPLETED (WorkManager),
  DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION. No ads, no analytics.
- **Not device-tested.** Compile/package-verified only; Athul's S23 test
  is the real verification (checklist in the handoff message).

## What was implemented

### Gallery fix
Every finished download is registered with MediaStore:
video → `Movies/FetchAll`, image → `Pictures/FetchAll`,
audio → `Music/FetchAll` (IS_PENDING insert + copy, original removed to
avoid duplicates); non-media files stay in `Downloads/FetchAll` and are
media-scanned. Downloads tab lists all four folders. Applies to yt-dlp
media (new-file detection), scanner files, and converted images.

### Sections 1–6: embedded extraction engine + gallery + bulk
- JS modules in `assets/js/`: `MediaScanner.js`, `MediaObserver.js`,
  `ImageExtractor.js`, `VideoDetector.js`, `ResourceClassifier.js`,
  `MediaDeduplicator.js`; Kotlin: `MediaBridge.kt` (bridge +
  `MediaSelectionManager` + `BulkDownloadManager` + `ZipArchiveManager`).
- Detection: img src/currentSrc/srcset (best variant), picture>source,
  lazy-load attributes, CSS background-image, accessible Shadow DOM,
  accessible same-origin iframes, rendered-resource timeline;
  video src/currentSrc/poster/source, audio; blob:/data: URLs skipped.
  Thumbnails/previews distinguished from full-res; signed query params
  preserved; URL is never assumed to be the original.
- Dynamic monitoring: MutationObserver + scroll rescan, dedupe,
  gallery auto-updates, manual **Rescan page** button, stops at the
  user's configured limit with an explicit "limit reached (your setting)"
  message.
- Public platform mode: integrated browser opens public
  Instagram/Facebook/X links with no mandatory login, API keys, accounts,
  paid services or plugins. Login walls are detected and reported;
  browsing continues normally. No auth-wall bypass, no private content,
  no DRM bypass, rate limits/access controls respected.
- Media Gallery tab: All/Images/Videos tabs, grid + list, thumbnails,
  multi-select, select-all-eligible/deselect-all, counter, dimensions,
  format, search, sort (found order/dimensions/type), per-item download
  status, full-screen preview (existing PreviewDialog).
- Bulk: download selected / all eligible within configured limits,
  task-grouped queue, concurrency control (semaphore), retry failed,
  cancel pending, progress, duplicate detection against SQLite history,
  integrity via size checks + SHA-256 in ZIP manifest.

### Section 7: ZIP and extraction
Per-task auto-ZIP (Settings toggle) via WorkManager `ZipWorker`, plus
manual "ZIP downloads…" in Downloads with Storage Access Framework
save-location picker (`ACTION_CREATE_DOCUMENT`). ZIP contains only
successfully downloaded media + `manifest.json`/`manifest.txt`
(filename, source URL, type, size, SHA-256, timestamp, failure list).
Archive verified by re-opening: entry count vs manifest + full CRC read.
Auto-extract toggle (zip-slip protected) into
`Downloads/FetchAll/extracted/<task>`, extracted media gallery-registered;
manual extract with folder picker.

### Section 8: user configuration
Settings tab: max images/task (100), max videos/task (50), max combined
files (150), max download size MB/file (2048), max concurrent downloads
(1), max scanned posts (200), auto-ZIP, auto-extract. Persisted in
SharedPreferences. UI explicitly distinguishes these user-configured
limits from platform restrictions. Enforced in discovery (JS cap +
Kotlin cap), flat-listing (`--playlist-end`), selection capping,
download size (content-length + streaming abort; yt-dlp
`--max-filesize`), and queue concurrency.

### Section 9: Android integration
WebView + AndroidX WebKit 1.12.1 (Safe Browsing enabled, file/content
access disabled), JS injection of the extraction modules,
MutationObserver, restricted `MediaBridge` (only native interface exposed
to page JS; validates size/JSON/type/URL scheme+host/kind, message cap),
MediaStore, SAF, WorkManager 2.10.0 for ZIP jobs (long downloads remain
in the foreground service for live yt-dlp progress — documented choice),
SQLite download history (`HistoryDb`, chosen over Room to avoid
annotation processing in the offline build), Coil thumbnails, Media3
video preview.

## Adapted open-source components and licenses

Reference projects inspected (GitHub API + READMEs, 22 Dec 2026) — all MIT,
which is GPL-3.0-compatible. **No Chrome extension was installed and no
code was copied**; algorithms/coverage were ported as original
FetchAll implementations, credited in each JS file header:

| Project | License | What was adapted (concept/algorithm) |
|---|---|---|
| zbw-zbw/image-harvest | MIT | Shadow DOM + CSS background detection, dedupe, live rescan |
| eight04/image-picka | MIT | srcset/lazy-attribute handling, filtering, gallery selection |
| tccpc/OmniFetch | MIT | Multi-format resource classification (docs/video/audio/archives) |
| linkzy/Bulk-Image-Downloader | MIT | Gallery grid, select-all, bulk ZIP concept |

Existing stack: yt-dlp (Unlicense, bundled 2026.12.12),
youtubedl-android + FFmpeg (GPL-3.0), jsoup (MIT), OkHttp (Apache-2.0),
Coil (Apache-2.0), Media3 (Apache-2.0), AndroidX WebKit/WorkManager/
Compose (Apache-2.0), Google model-viewer (Apache-2.0/BSD).
FetchAll itself: GPL-3.0.

## Tests (section 10)

Full honest results in `TEST-REPORT-v0.3.md` (yt-dlp 2026.12.12,
metadata-only, no cookies/login, no media downloaded):
**2/10 URLs resolve to downloadable media** — Instagram Reel
`DgjtnXbzaMd` (1 video, 13 formats) and X status `2135373593613930869`
(1 video, 720×1280). Instagram profile extractor is broken upstream;
Facebook share links resolve to profiles (3), a group login wall, a
login-walled post, and one post with no video; X profile bulk is
unsupported by yt-dlp. ZIP+manifest+verify+extract local test: PASS.
The in-browser discovery engine is precisely the fallback for
profile/page bulk where yt-dlp has no extractor, but it can only
capture media the public rendered page exposes — login-walled content
stays inaccessible by design.

## Known limitations

- Not device-tested; gallery/MediaStore, bridge discovery, ZIP/SAF and
  concurrency need S23 verification.
- Browser discovery depends on what the public page renders without
  login; Instagram/Facebook frequently login-wall anonymous sessions.
- Gallery-dl still not embedded (needs its own Python runner).
- Cancel pending clears the queue list; an in-flight yt-dlp process is
  not force-killed.
- ZIP-to-SAF verification reads the archive back via the content
  resolver; very large archives use temporary cache space.
- Debug signing only; no release build.

## v0.3.1 — Facebook share-link resolver (23 Dec 2026)

Athul reported `facebook.com/share/r/…`, `facebook.com/share/…` links
failing with "doesn't recognise this link" and an empty page scan.

**Root causes:** (1) share codes are opaque tokens — the real
reel/video URL only appears after following redirects, which Fetch
never did, and yt-dlp has no extractor for the share URL itself;
(2) `cleanUrl` stripped Facebook query strings, destroying
`watch?v=<id>` URLs; (3) the scanner only looked at DOM anchors/og
tags, while Facebook exposes media in embedded JSON
(`playable_url`, `browser_native_hd_url`, …).

**Fix (`ShareResolver.kt`, integrated into Fetch + Scan):**
- Detect share/short links (facebook.com/share[/r|p|g|v], fb.watch,
  instagram share/instagr.am, t.co, vm/vt.tiktok, youtu.be); resolve
  the redirect chain with OkHttp (manual redirects, in-memory cookies,
  mobile UA then desktop UA), logging each hop to diagnostics.
- Derive canonical URL from final URL / canonical link / og:url /
  embedded ids (`/reel/<id>`, `watch?v=<id>`, `/videos/<id>`,
  `story_fbid`/`fbid`) and retry the full yt-dlp chain on it.
- Embedded-JSON extraction from public page HTML:
  `playable_url_quality_hd`, `browser_native_hd_url`, `hd_src`,
  `playable_url`, `browser_native_sd_url`, `sd_src`, `video_url`,
  `contentUrl`, og:video, fbcdn mp4s — JSON-unescaped
  (`\/`, `\u0025`, `\u0026`, `\uXXXX`), presented as HD/SD formats
  with preview. Public content only; login walls are detected and
  reported, never bypassed.
- Browser fallback armed automatically: if resolver + yt-dlp + JSON
  all fail for a Facebook/share link, the link opens in the Browser
  tab with sniffing/capture armed and a "play the video, then tap
  Capture" message instead of a dead-end error. fbcdn sniffing
  dedupes range requests (bytestart/byteend stripped, signed params
  kept).
- Scanner resolves share links first and mines embedded JSON;
  login-wall pages produce a clear labelled error.
- Diagnostics log redirect chain, canonical URL, and route outcomes
  (no cookies/secrets).

**Build:** `FetchAll-v0.3.1-arm64-debug.apk`, 67 MB, versionCode 5,
versionName 0.3.1, minSdk 26, targetSdk 35, arm64 only,
SHA-256 `f973408e81079ad3122e0a086ff743c043cbf1fabcfaf94566fa8e095e858cab`.
Same 7 permissions (+1 auto-generated). Bundled yt-dlp extracted from
APK: 2026.12.12. JS modules present in `assets/js/`.

**Tests (honest):** live Facebook testing from the build VM is
unreliable (egress proxy MITM breaks facebook.com), so no live FB
results are claimed. Resolver logic is unit-tested with fixture
HTML/URLs (`ShareResolverTest`, 6 tests: share detection incl. the
three reported link shapes, canonical derivation from final URL /
canonical link / og:url / embedded id, embedded-JSON unescaping,
login-wall detection, fbcdn range dedupe) — all passing via JUnit
console (Gradle test executor NPEs in this VM; tests run manually
against compiled classes). Device verification on Athul's S23 is the
real test: paste each of the three share links → Fetch; expect
either resolved media with quality options/preview, embedded HD/SD
formats, or automatic Browser opening with capture armed — never the
old dead-end error. Share diagnostics if any link still fails.

## v0.3.2 — shortcut-bar / list overlay fix
Athul reported the quick-sites shortcut bar overlaying the download-items
list so items scrolled behind it and Download buttons couldn't be tapped.
Root cause: no Scaffold/insets; Home was a fixed Column where a 168dp
shortcut grid plus controls squeezed the results Box into the remaining
height, and Bulk/Scan/Downloads lazy lists had no weight/bottom
contentPadding (unbounded height in a Column, last items clipped behind
the queue/system bars). Fix: shortcuts are now a single 84dp horizontal
row that auto-collapses when results show (Show/Hide toggle); root column
applies system-bar window insets; every lazy list/grid (Media formats,
Bulk grid, Scan list, Gallery grid/list, Downloads, Settings, Queue)
has weight(1f) where appropriate + 32dp bottom contentPadding so the
last item scrolls fully clear and stays tappable; Browser WebView and
Preview dialog content use weight(1f) instead of fillMaxSize overflow.
versionCode 6 / 0.3.2, arm64, compile/package-verified only.

## v0.3.3 — X status + Facebook share deeper resolution

Athul reported X status and Facebook share links still failing in
v0.3.1/v0.3.2 (x.com/Sandy82005/status/2135326948310098332,
facebook.com/share/1EkgaW5Kae, facebook.com/share/19N8BP7ywJ, plus the
earlier share/r + share links).

**Root-cause hypotheses:** (1) X: yt-dlp's twitter extractor fails
anonymously for many posts (login wall / rate limit, photo posts in
particular), and Fetch flat-listed first, wasting/misrouting single-post
links; tracking params (a=, s=) were not stripped. (2) Facebook: the
OkHttp redirect route is answered with JS redirects / login-wall shells
on-device, so no canonical URL or embedded JSON was ever seen; the
rendered page in a real WebView follows through where plain HTTP does not.

**X resolver (`XResolver.kt`):** public, no-login, no API keys. Uses X's
own public embed endpoint `cdn.syndication.twimg.com/tweet-result` with
the embed-widget token `((id/1e15)*PI)` in JS-compatible base-36
(Dragon4-style exact-rational digit generation; token vectors verified
against Node for Athul's post ids). Parses mediaDetails/photos/video
variants (bitrate variants become quality options, dimensions parsed
from variant URLs, photos upgraded to `name=orig`), then og:image/
og:video/twitter:player:stream from the status page, then the existing
yt-dlp chain. Fetch routes X status links here first and skips
flat-listing for single-post links (X status, FB share/reel, IG reel/post).

**Facebook WebView resolver (`FbWebResolver.kt`):** Fetch escalation is
now OkHttp redirect resolve → yt-dlp on canonical → embedded JSON →
og scrape → **rendered-page WebView resolution** → Browser tab with
capture armed. The hidden WebView (real mobile UA, JS, cookies, media
sniffing of fbcdn streams, muted autoplay attempt, scroll nudge) waits
for navigation to settle, reads final URL + rendered HTML via
app-initiated `evaluateJavascript` (no JS interface exposed to the
page), mines embedded JSON + sniffed/video-src URLs, derives canonical
URL and retries yt-dlp on it if needed. Login walls are detected and
reported clearly; browsing/capture remains available. No auth bypass,
no DRM circumvention, no mandatory accounts/keys/paid services.

**Diagnostics:** route-by-route outcomes logged for X (syndication
status/bytes/media count, og status) and Facebook (redirect chain,
WebView final URL/canonical/login-wall/embedded/sniffed counts); no
cookies/secrets (token values redacted by the logger).

**Tests (honest):** VM egress proxy breaks x.com/facebook.com
(403/400/cert), so no live X/FB results are claimed. Fixture unit tests
(`XResolverTest`, 8 tests: status detection/canonicalisation, JS token
vectors, syndication video/photo parsing, error/text-only handling,
og parsing, FB WebView-result conversion, FB share shapes) plus the
existing `ShareResolverTest` (6 tests). Compile/package-verified only;
Athul's S23 is the real test for the three reported links.

**Build:** `FetchAll-v0.3.3-arm64-debug.apk`, 67 MB, versionCode 7,
versionName 0.3.3, minSdk 26, targetSdk 35, arm64 only,
SHA-256 `175e0bfcbe5965400add2cf32ffd6a44344944ce2bfd100ef070da4caeadece4`.
Same 7 permissions (+1 auto-generated). Bundled yt-dlp extracted from
APK: 2026.12.12. JS modules present in `assets/js/`. Unit tests:
14/14 passing via JUnit console (XResolverTest 8 + ShareResolverTest 6).
Compile/package-verified only, not device-tested.

## v0.3.4 (versionCode 8) — diagnostics sharing, X/FB/profile routes, tab UI

Root causes found in code:
- **Diagnostics not shareable:** log lived only in public
  `Downloads/FetchAll/` via raw File path; scoped-storage writes fail
  silently on Android 11+, so Share granted a nonexistent/empty file,
  and `FLAG_GRANT_READ_URI_PERMISSION` alone does not survive
  `createChooser` on several OEM share sheets. Fix: log in app-private
  `filesDir` + in-memory mirror, share copies to `cacheDir/shared/`
  via FileProvider with ClipData URI grant on both intent and chooser;
  in-app View (scrollable selectable), Copy to clipboard, Share.
  Header records app version, device, bundled + current yt-dlp.
- **X status:** syndication request lacked embed-widget `features=`
  params and Origin/Sec-Fetch headers. Added embed-shaped request
  (features + Origin/Referer/Sec-Fetch), bare fallback, Twitterbot/
  facebookexternalhit og routes, yt-dlp `--extractor-args
  twitter:api=syndication`, Browser capture-armed fallback.
- **Facebook share:** hidden (unattached) WebView may never load on
  Samsung/Android 14. Fetch now escalates to a **visible** Browser-tab
  resolution: page loads in front of the user, auto-scrolls, sniffs
  fbcdn/video.twimg streams, auto-captures into Gallery, status banner
  + prominent Capture. Added m.facebook.com / mbasic / plugins
  post+video embed variants for embedded JSON (public only).
- **Profile links** (e.g. x.com/Alhena_paathu): Fetch routes X/IG/FB
  profiles straight to Browser capture-armed auto-scroll discovery
  into Gallery with clear status — never "doesn't recognise".
- **UI:** ScrollableTabRow, single-line icon labels (no "Hom e"
  wrapping); status/route-summary/details bounded + scrollable so
  View/Copy/Share diagnostics buttons stay visible.

Tests: 18/18 unit tests pass via JUnit console (Gradle test executor
NPEs in this VM): Diagnostics route summary, syndication URL/token,
FB variants, profile detection, prior Share/X suites. VM proxy breaks
x.com/facebook.com — no live X/FB results claimed; device test needed.
APK: FetchAll-v0.3.4-arm64-debug.apk, 67 MB, arm64, bundled yt-dlp
2026.12.12 verified from APK, 7 permissions (+1 auto-generated).

## v0.3.5 (versionCode 9)
- Results window: Fetch/Bulk/Scan/Capture results open in a dedicated
  full-screen destination (back navigation, title/count top bar, mini queue
  indicator); Home keeps paste link + shortcuts + diagnostics + View-results.
- Storage audit fix: downloads stage in app-writable
  getExternalFilesDir/Downloads/FetchAll-staging (raw public-Downloads writes
  fail silently under scoped storage — root cause of "downloads stay inside
  the app"); every finished file published+verified via MediaStore
  (Movies/Pictures/Music/Downloads FetchAll), staging deleted only after
  size verification, publish retry, clear failure with Retry. Downloads tab
  merges MediaStore query so published files always list. ZIPs published too.
- Queue speed: default concurrency 1 -> 3 (dynamic gate replacing semaphore
  swap bug), yt-dlp --concurrent-fragments 4 + bounded retries/socket-timeout,
  direct downloads use 4 parallel Range chunks >8MB, progress throttled
  (>=1% or 500ms), per-item speed/ETA/queue position, working Cancel
  (yt-dlp process destroy + coroutine cancel), Retry/Dismiss, 180s
  no-progress watchdog, completed items leave queue after 15s.
- Restriction clarity: sensitive/app-only and age-restricted content get a
  plain message (verified links: FB shares are profiles, X post
  sensitive/app-only, X profile age-restricted).
- Optional user login IN v0.3.5: Browser tab "Log in (optional) — your
  account, in-browser only" for X/Facebook/Instagram; credentials entered
  only on platform pages, never seen/stored by app code; WebView cookies
  persist (CookieManager, third-party enabled, flushed); explicit toggle
  "Use my logged-in session for downloads" exports cookies (private file,
  values never logged) to yt-dlp fetch/flat-list/download routes;
  Log out / clear cookies button; login-wall message offers this route.
  This is the legitimate Parrot-equivalent: the user's own session.
- Tests: 22/22 unit tests pass via JUnit console (Gradle test executor
  still NPEs in VM). No live X/FB verification from VM (proxy).
