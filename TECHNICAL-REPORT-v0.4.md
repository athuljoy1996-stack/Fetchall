# FetchAll v0.4.0 — Technical Report (Phase 1)

Date: 23 Dec 2026. Builds on v0.3.5 (versionCode 9) → v0.4.0
(versionCode 10). All v0.3.5 features preserved: full-screen Results
window, MediaStore publishing (Movies/Pictures/Music/Downloads/FetchAll),
queue speed/cancel/retry, optional browser sign-in (never required),
diagnostics View/Copy/Share, X/FB/profile routing, restriction messages.

## 1. gallery-dl bulk photos

### Feasibility (verified, not assumed)
youtubedl-android 0.18.1 exposes no public Python API, but its execution
model was read from the AAR bytecode (`YoutubeDL.executeImpl`/`init`):

- command: `[<nativeLibraryDir>/libpython.so, <zipapp>, args...]`
  (`libpython.so` is the embedded CPython 3.12 launcher; yt-dlp itself
  runs exactly this way from `res/raw/ytdlp`)
- env: `PYTHONHOME=<noBackupFilesDir>/youtubedl-android/packages/python/usr`,
  `LD_LIBRARY_PATH=<python|ffmpeg|aria2c>/usr/lib`,
  `SSL_CERT_FILE=<python>/usr/etc/tls/cert.pem`, `HOME=PYTHONHOME`,
  `TMPDIR=cacheDir`, `PATH+=nativeLibraryDir`
- embedded site-packages contain only Cryptodome + mutagen — **no
  `requests`**, gallery-dl's one hard dependency. So the bundled zipapp
  is self-contained: gallery_dl 1.32.23 + requests/urllib3/certifi/idna/
  charset_normalizer (pure Python; compiled charset_normalizer extensions
  stripped, pure fallback used), licenses included in the zipapp
  (gallery-dl is GPL-2.0; FetchAll is GPL Route A). 1.35 MB in
  `res/raw/gallerydl`, copied version-checked to private storage
  (`noBackupFilesDir/gallery-dl/`) on first use, executed with the same
  embedded Python + env. No new native code, no new permissions for this.
- Updating: bundled with the APK (no silent auto-update of executable
  code from the network); version shown in Settings/About and logged in
  diagnostics. yt-dlp keeps its existing in-app updater.

### Integration
- Fetch/Bulk on supported hosts (Instagram, X/Twitter, Facebook,
  Reddit, Pinterest, Tumblr, Flickr, DeviantArt, Pixiv, Unsplash,
  Pexels, Imgur, Wikimedia, Bluesky, TikTok, …) first runs
  `gallery-dl -j --config-ignore --no-input --range 1-<user combined
  limit> --sleep-request 0.5 --retries 2 --http-timeout 30
  -o extractor.*.videos=true [--cookies <file>] <url>`
  (cookies only when the user's existing session toggle is on; public
  content needs no login, login is never pushed).
- `-j` messages parsed (`[3,url,kwdict]` = file; directory/queue
  messages ignored): URL dedupe, unique sanitized file names,
  category (Images/Video/Audio/Other), thumbnails (extractor thumbnail,
  else the image itself), title/dimensions when provided.
- Shown in the Results window as a photo/video grid: counts
  (files/photos/videos/selected), select-all/none, per-item checkbox +
  Preview, image format/quality chips. Download enqueues selected items
  through the existing resumable queue + MediaStore publishing, capped
  by the user's image/video/combined limits with the standard
  "your setting, not a platform limit" message. Concurrency gate =
  rate pacing on download; `--sleep-request` paces enumeration.
- Fallback is exact v0.3.5 behaviour: single-video results, empty
  enumeration, login walls, sensitive/age-restricted posts and errors
  fall through to yt-dlp flat-list/fetch/scan/browser-capture routes,
  preserving restriction messages. No auth circumvention, no DRM bypass.

## 2. Pause/resume segmented downloads (persisted)

- Every job is persisted in SQLite (`fetchall.db` v2, new `jobs` table;
  history table unchanged): spec (type/url/title/format/quality/image
  options/task), state (`queued|downloading|paused|interrupted|failed`),
  staging `.part` path, total bytes, ETag, Last-Modified, per-chunk
  progress, bytes done, error. Progress persisted throttled (1 s) and on
  pause/failure.
- Direct HTTP: partial in `staging/.partial/<jobKey>.part`.
  Probe (`Range: bytes=0-0`) gets total/validators/range support.
  Decision logic (`ResumeLogic.decide`, unit-tested): resume only if
  range supported and ETag/Last-Modified/total unchanged; changed
  resource or ignored Range (200) → clean restart, never append.
  Single-stream resume: `Range: bytes=<done>-` + `If-Range: <etag>`
  (416 = already complete). Segmented (>8 MB, 4 chunks as before): each
  chunk writes sequentially, per-chunk byte count persisted; resume
  re-requests `bytes=<chunkStart+done>-<chunkEnd>` per unfinished chunk.
  Correct over fancy — no sparse-hole bookkeeping beyond that.
- yt-dlp: Pause stops the process (`destroyProcessById`), `.part` kept;
  Resume re-runs with `--continue` + same output template. UI/notification
  state honestly that some sites/protocols (e.g. HLS) may restart.
- Pause/Resume/Cancel in queue UI (Home/Downloads/Results mini-queue)
  and in the progress notification. Pause works queued or running;
  cancel deletes the partial; failed jobs keep progress (Retry resumes).
- Restart: on app launch `restoreJobs()` — jobs that were
  queued/downloading when the process died become `interrupted` and
  auto-resume; user-paused/failed jobs reappear in the queue with
  progress and Resume/Retry (never auto-resumed against the user's
  pause). A WorkManager one-time network-constrained check
  (`ResumeWorker`, persists across reboot via RECEIVE_BOOT_COMPLETED)
  re-runs restore; if Android blocks a background foreground-service
  start, jobs remain safely `interrupted` until next app launch.

## 3. Permissions (roadmap update)

Normal downloader set, each explained in an in-app rationale dialog
before requesting (first launch + Settings → Permissions), graceful
denial (MediaStore/SAF saving still works):

| Permission | Why |
|---|---|
| READ_MEDIA_IMAGES / VIDEO / AUDIO (API 33+) | list/preview saved FetchAll media, duplicate detection |
| POST_NOTIFICATIONS | progress + Pause/Resume/Cancel |
| INTERNET, ACCESS_NETWORK_STATE | downloads, resume-worker connectivity |
| FOREGROUND_SERVICE + _DATA_SYNC | download service |
| WAKE_LOCK, RECEIVE_BOOT_COMPLETED | WorkManager resume after restart/reboot |
| WRITE_EXTERNAL_STORAGE maxSdk 28 | only pre-API-29, where MediaStore RELATIVE_PATH publishing doesn't exist (minSdk 26) |
| READ_EXTERNAL_STORAGE maxSdk 32 | legacy listing; replaced by READ_MEDIA_* on API 33+ |

Never: location, camera, contacts, microphone, phone.

## 4. Design pass

Material 3 design system in `Theme.kt` (color/type/shape/spacing tokens,
dark + light + system, Settings → Appearance): refined navy/teal dark
theme, high-contrast light theme, consistent shapes (8–32 dp radii),
type scale in sp (font-scaling friendly). Results window animates in
(fade/slide), queue/gallery items animate, skeleton loading placeholders
while resolving, empty states (Downloads), ≥48 dp touch targets on
queue/gallery/permission actions, content descriptions on icon/checkbox
controls, thumbnails with video badges in the new gallery grid.
Login copy: X/Facebook/Instagram public content stated as no-login;
optional sign-in de-emphasized in Browser; Telegram login noted as
Phase 3 (only service that will require it).

## 5. Honest test status

- BUILD / APK / unit-test numbers: see final section below (filled from
  the actual build artifacts).
- gallery-dl zipapp verified on the build VM: `--version` → 1.32.23;
  live `-j` enumeration against Wikimedia Commons (single file +
  category with `--range 1-3`, exact app flags) returned the expected
  `[2]/[3]` messages and media URLs.
- VM proxy breaks x.com/facebook.com/instagram.com — **no live
  IG/X/FB/Reddit/Pinterest claims**. On-device enumeration, embedded
  Python execution of the zipapp, pause/resume against real CDNs, and
  reboot resume all need Athul's S23 test (steps in handoff).
- Resume logic is unit-tested (chunk plan/clamp/serialize, decision
  matrix); the HTTP transfer code itself is compile-verified only.

## 6. Build verification (actual)

- **APK:** `FetchAll-v0.4.0-arm64-debug.apk`, 71,481,531 bytes (71.5 MB),
  versionCode 10, versionName 0.4.0, minSdk 26, targetSdk 35, arm64-v8a.
- **SHA-256:** `afc745e12c61cd065e0b31ec3f9b57f23c90fbbbd13323607c4273185a719be4`
- Built offline (Gradle 8.9 / Temurin JDK 17 / SDK 35, `-Pabis=arm64-v8a`,
  local Maven). BUILD SUCCESSFUL.
- aapt badging verified (10 / 0.4.0 / sdk 26 / target 35); permissions
  exactly the table in §3 plus the auto-generated
  DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION. No location/camera/contacts/
  mic/phone.
- Extracted from the APK and executed on the VM: bundled yt-dlp
  **2026.12.12**, bundled gallery-dl **1.32.23** (`res/raw/gallerydl`,
  1,349,867 bytes). JS extraction assets present in `assets/js/`.
- **Unit tests: 35/35 pass** via JUnit console (Gradle test executor
  still unreliable in this VM): 13 new (gallery-dl `-j` parsing incl.
  real Wikimedia shape, IG carousel shape, dedupe/limit/sanitize/hosts;
  resume chunk plan/clamp/serialize, decision matrix, control flags)
  + 22 pre-existing. `testImplementation org.json:json:20240303` added
  (seeded into local Maven for offline builds).
- Not device-tested. Athul's S23 test is the real verification.

---

# FetchAll v0.4.1 — Technical Report (Phase 2)

Date: 23 Dec 2026. Builds on v0.4.0 (versionCode 10) → v0.4.1
(versionCode 11). All Phase 1 features preserved. Athul's rules kept:
only Telegram will require login (Phase 3); X/FB/IG public content
needs no login and none is pushed; normal downloader permissions with
in-app rationale; never location/camera/contacts/mic/phone.

## 7. Terabox dedicated share-link flow (`Terabox.kt`, `ToolsUi.kt`)

- Detection: terabox.com, 1024terabox.com, nephobox.com, teraboxapp.com,
  mirrobox.com, momerybox.com, freeterabox.com, 4funbox.com,
  teraboxlink.com, terasharelink.com, terabox.fun. Share id parsed from
  `/s/1…` (leading 1 dropped) and `?surl=…`; `?pwd=` extraction code
  passed through (it is part of the link the owner shared).
- Resolve (on-device, Terabox's own web endpoints, no FetchAll backend,
  no fake accounts, no login bypass): GET share page → extract embedded
  jsToken/dp-logid/uk/shareid/sign/timestamp → `GET /share/list`
  (app_id=250528, root=1, paged 100/page up to 1000; folders via
  `dir=`+shareid/uk) with `/api/shorturlinfo` fallback. Anonymous
  session cookies from the share page are kept in-memory for the
  resolve; the user's own Browser session cookies are used only if the
  existing session toggle is on.
- Results window lists folders (Open, Up navigation) and files
  (thumbnail/ext badge, category, size, Preview for thumbnails),
  select-all/none, user combined-files limit. Download resolves each
  file's dlink at download time (`/share/download`, then
  `/api/download`, fid_list/sign/timestamp) and enqueues it through the
  existing resumable queue + MediaStore publishing. Per-job
  Referer/Cookie/User-Agent headers are persisted (DB v3
  `headers_json` column, app-private, never logged) so pause/resume
  keeps working; dlinks are short-lived, so the UI says a long-paused
  failure means re-fetching the share.
- Honest errors: errno mapping (-6 login, 105/verification, -7 not
  found, -8 expired, …) plus login-page/captcha page detection. On
  login/verification the share opens in the Browser tab with an
  explanation (optional sign-in with the user's own account, then
  enable session cookies and retry) — never bypassed.
- VM cannot reach terabox.com: **no live Terabox results claimed.**
  Parsers/URL builders/errno mapping are unit-tested against fixture
  responses shaped like Terabox's web JSON (8 tests).

## 8. WhatsApp Status Saver (`WhatsAppStatus.kt`, Tools tab)

- SAF only: folder picker opens at
  `Android/media/com.whatsapp/WhatsApp/Media/.Statuses` (Business:
  `com.whatsapp.w4b/WhatsApp Business/Media/.Statuses`) via
  `EXTRA_INITIAL_URI`; read grant persisted
  (`takePersistableUriPermission`), removable in-app. No extra
  permissions beyond the grant.
- Grid (3-col) of viewed statuses newest-first: image/video thumbnails,
  ▶ badge, tap-to-preview (full-screen PreviewDialog), checkbox select,
  "✓ saved" badge. Save selected / Save all new → MediaStore
  Pictures/FetchAll (images) / Movies/FetchAll (videos) with the usual
  publish verification. Dedupe by saved-name+size, checked against both
  a persisted key store and existing MediaStore FetchAll files;
  already-saved are skipped and counted. Empty states explain: view
  statuses in WhatsApp first (only viewed ones are cached, 24 h expiry),
  grant steps, nothing else is accessed.

## 9. Tools screen (`Tools.kt`, `ToolsUi.kt`)

New 🛠 Tools tab (Home/Browser/Gallery/Downloads/Tools/Settings),
Material 3 cards + detail screens, empty states, progress + cancel,
≥48 dp targets, content descriptions, dark/light via design tokens.

- Engine: bundled FFmpeg from youtubedl-android. The AAR exposes no
  public execute API (verified from its sources: `FFmpeg` is init-only),
  so `libffmpeg.so` in the native library dir is invoked directly with
  `LD_LIBRARY_PATH` over the unpacked `packages/{python,ffmpeg,aria2c}`
  libs (same layout gallery-dl uses); `libmp3lame` confirmed present in
  the bundled FFmpeg zip. Progress parsed from `-progress pipe:2`;
  Cancel destroys the process. Fallback if FFmpeg fails:
  MediaExtractor+MediaMuxer stream copy of the AAC track to .m4a
  (reported honestly in the result message).
- Video-to-audio: pick video/audio (SAF), MP3/M4A, 128/192/320 kbps,
  no-audio-track detection, saves to Music/FetchAll.
- Ringtone trimmer: pick audio/video, waveform from FFmpeg PCM decode
  (8 kHz mono s16 → peaks; graceful message if unavailable), Material 3
  RangeSlider trim with selection-shaded waveform, ±5 s nudge, clip
  preview (MediaPlayer, stops at clip end), name field, M4A/MP3,
  saves to Ringtones/FetchAll with `IS_RINGTONE=1`. "Set as default
  ringtone" uses `RingtoneManager.setActualDefaultRingtoneUri` gated on
  `Settings.System.canWrite`; otherwise launches Android's
  `ACTION_MANAGE_WRITE_SETTINGS` screen and retries on return
  (`WRITE_SETTINGS` declared for this; Android still requires the
  user's grant there). Denial leaves the saved ringtone pickable in
  system Settings.
- Image compressor: multi-pick, quality slider (10–100%), max dimension
  (Original/2560/1920/1280/800, never upscales), JPG/WebP/PNG (PNG
  lossless note), EXIF rotation honoured, batch with per-file progress,
  cancel between files, before/after sizes + % saved, originals
  untouched, copies to Pictures/FetchAll.

## 10. Permissions delta

One addition: `WRITE_SETTINGS` (ringtone-set flow above; special
app-op, user grants on Android's own screen, only when tapped).
Everything else unchanged from §3; SAF grants replace storage access
for Status Saver and Tools file picking. Still never
location/camera/contacts/mic/phone. Rationale dialog updated to
explain the SAF/write-settings flows.

## 11. Honest test status (Phase 2)

- Compile-verified + unit-tested logic; **not device-tested.** Live
  Terabox, SAF folder grant on a real WhatsApp install, FFmpeg process
  execution on-device, waveform decode, ringtone set flow and MediaStore
  ringtone publishing all need Athul's S23 test.
- New unit tests (19): Terabox hosts/surl/pwd, page-token extraction,
  login/captcha detection, list/download fixture parsing, errno →
  honest-error mapping, endpoint URL building, categories; Tools time/
  trim-clamp/output-name/target-dims/waveform-peaks/FFmpeg-args/
  progress parsing; WhatsApp status filter/video/dedupe/labels/paths.

## 12. Build verification (actual, v0.4.1)

- **APK:** `FetchAll-v0.4.1-arm64-debug.apk`, 71,812,861 bytes
  (71.8 MB), versionCode 11, versionName 0.4.1, minSdk 26, targetSdk 35,
  arm64-v8a only.
- **SHA-256:** `09513e3892d3ad2354069a783cd9248cd899d18d662ed0a0ec8288d7df996980`
- Built offline (Gradle 8.9 --no-daemon / Temurin JDK 17 / SDK 35,
  `GRADLE_OPTS="-Xmx1024m"`, `-Pabis=arm64-v8a`, local Maven).
  BUILD SUCCESSFUL.
- aapt badging verified (11 / 0.4.1 / sdk 26 / target 35); permissions
  exactly §3 + `WRITE_SETTINGS` + auto-generated
  DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION. No location/camera/
  contacts/mic/phone.
- Extracted from the APK and executed on the VM: bundled yt-dlp
  **2026.12.12**, bundled gallery-dl **1.32.23**. `libffmpeg.so` +
  `libffmpeg.zip.so` present in `lib/arm64-v8a/`; JS assets present.
- **Unit tests: 54/54 pass** via JUnitCore (35 Phase 1 + 19 new;
  org.json test jar must precede android.jar on the classpath or the
  Android stub shadows it).
- Not device-tested. Athul's S23 test is the real verification.

---

# FetchAll v0.5.0 — Technical Report (Phase 3, final roadmap phase)

Date: 23 Dec 2026. Builds on v0.4.1 (versionCode 11) → v0.5.0
(versionCode 12). All prior features preserved. Athul's rules kept:
only Telegram involves login (optional Telegram Web in Browser for
private content; public Telegram needs none); X/FB/IG no login
required or pushed; normal permissions with rationale, never
location/camera/contacts/mic/phone.

## 13. Telegram (`Telegram.kt`, `Phase3Ui.kt`)

**TDLib feasibility — checked, not feasible offline, not faked.**
No TDLib/tdlib/telegram artifact exists in the offline local Maven
repository and the build has no network dependency access; TDLib also
requires a personal api_id/api_hash from my.telegram.org and ships a
large native library. A fake phone/code form would collect credentials
for nothing, so instead:

- Public channels via Telegram's own web preview `t.me/s/<channel>`:
  posts (text/date/views), photos (photo-wrap background), videos
  (`<video src>` + poster), documents, pagination to older posts
  (`?before=<smallest id>`, Load older appends), select-all/none,
  per-media checkbox + Preview, select-download through the resumable
  queue + MediaStore, user combined limit, dedupe warn/skip honoured.
- Single public posts via embed page `t.me/<channel>/<post>?embed=1`
  (fallback `t.me/s/<channel>/<post>`), same widget parser.
- Private (`t.me/c/…`) and invite (`t.me/+…`, `joinchat`) links and
  login-walled/empty previews: honest explanation + Telegram Web open
  in the Browser tab (optional sign-in, capture-armed) — never bypassed.
- Clearly labelled login placeholder card in every Telegram result
  explaining the TDLib blocker and the Telegram Web route.
- VM proxy cannot verify t.me live: **no live Telegram claim.**
  Link parsing + preview/embed HTML parsing are unit-tested against
  fixture HTML shaped like the real widget markup.

## 14. History search / dedupe / storage (`Phase3.kt`, `Phase3Ui.kt`)

- Downloads tab now has Files / History / Storage / Scheduled sections.
- History: SQLite `search()` (title/url/path/type/status LIKE) +
  `HistorySearch.filter` (site label, type chips, status chips,
  today/week/month), 2000-record window, multi-select delete
  (MediaStore row + file + history record).
- DB v4: `downloads.sha256` — successful downloads record a streaming
  SHA-256 at completion. Dedupe detection: same source URL, same
  SHA-256, or same name+size; duplicate groups marked ♻ with
  one-tap "select extra copies". Settings → Duplicates: Warn
  (default; confirm dialog in Telegram/multi-link flows), Skip
  (enforced centrally in `DownloadService.enqueueMedia/File` —
  resume/retry of persisted jobs bypasses it), Allow.
- Storage: FetchAll usage by category/folder (Videos/Movies,
  Images/Pictures, Audio/Music, Files/Downloads) with bars, staging
  + cache sizes, device free/total (StatFs), clear cache / clear
  staging (confirmed, warns paused jobs restart), largest-first file
  list with select-delete via MediaStore.

## 15. Multi-link + scheduled bulk jobs

- Home detects >1 link in the paste field (also a dedicated
  "Multi-link paste / schedule" button): dialog lists links with site
  labels (Telegram/Terabox/Instagram/Facebook/X/YouTube/TikTok/direct
  file/gallery-dl/host), dedupes within the paste, trims chat
  punctuation. Download now routes each link sequentially through
  `LinkRouter` — the same dedicated route as single fetch (Telegram
  public media, Terabox share files, direct file, gallery-dl for
  profiles, yt-dlp otherwise) — with per-link progress + summary.
- Schedule: Wi-Fi-only (WorkManager `UNMETERED`) and/or while-charging
  constraints + delay (ASAP/1 h/6 h/12 h), persisted job list
  (Downloads → Scheduled) with cancel + clear-finished. WorkManager
  enforces constraints across restart/reboot; the worker runs the
  same `LinkRouter` per link and records done/failed.

## 16. Release signing, icon, update check

- Keystore generated **outside the repo** at
  `~/workspace/downloader-app-signing/` (`fetchall-release.jks`,
  RSA 4096, alias `fetchall`, ~27 y validity; `keystore.properties`
  with randomly generated passwords; both chmod 600; README with
  backup warning). Repo `.gitignore` covers `*.jks`/`*.keystore`/
  `keystore.properties`. `app/build.gradle.kts` reads the sibling
  properties file (override `-PsigningProps=`); absent file = unsigned
  release, so contributors can still build. **Athul must back up that
  folder** — losing it means future updates can't install over the
  signed build. Note the signature change vs debug builds: uninstall
  the debug build before installing v0.5.0 release (gallery downloads
  stay; in-app history/settings reset).
- Release: R8 minify + resource shrink with keep rules for
  FetchAll/youtubedl-android/WorkManager/Media3/JS bridges
  (`app/proguard-rules.pro`); `lint.checkReleaseBuilds=false` because
  lint-gradle is absent from the offline cache (documented in the
  build file). Debug APK also produced.
- Icon: polished adaptive foreground (two-tone download arrow + tray,
  safe-zone), layered background, monochrome variant for themed icons.
- Update check: Settings → Updates; configurable version-JSON
  (`{version,versionCode,url,notes}`) or GitHub releases API URL;
  manual "Save & check now" + optional auto-check on launch
  (**default off**, no server dependency); notify-only with an
  "Open update" link — never silent install.

## 17. Design pass

Final Material 3 pass on the new surfaces + consistency with existing:
design tokens only, animated list items, skeleton/empty states
(Telegram/history/storage/scheduled), ≥48 dp targets, content
descriptions on icon/checkbox/switch controls, dark/light/system,
font-scaling sp text, section tabs in Downloads, status colour via
`onSurfaceVariant`, confirm dialogs for destructive actions
(clear staging, delete selected, duplicate re-download).

## 18. Honest test status (Phase 3)

- Compile-verified + unit-tested logic; **not device-tested.** Live
  Telegram preview, WorkManager constraint behaviour on the S23,
  MediaStore delete, R8-minified release runtime (especially
  youtubedl/FFmpeg native paths and WebView bridges), and the
  signature-change install all need Athul's S23 test.
- New unit tests (9): Telegram link shapes/preview+embed fixture
  parsing/wall detection; multi-link parse/site labels; dedupe
  URL/hash groups + SHA-256 known vector; history search filters;
  storage buckets; scheduled-job JSON round-trip; update version
  compare + version-JSON/GitHub parsing.

## 19. Build verification (actual, v0.5.0)

- **Release APK:** `FetchAll-v0.5.0-arm64-release.apk`, 59,291,691
  bytes (59.3 MB, minified/shrunk), versionCode 12, versionName 0.5.0,
  minSdk 26, targetSdk 35, arm64-v8a. Signed with the new release
  keystore (`apksigner verify` OK; cert DN CN=FetchAll, OU=FetchAll,
  O=Athul, L=Dubai, C=AE; SHA-256
  `a6c208e609ef9476d214f9abf422e46010908b789109a2e60fb952be589f6dbe`).
  **SHA-256:** `601a75eeb9514aa31fdc45edecabc67fac5e157ac5e7bf0215fc2b40e659e1d8`
- **Debug APK:** `FetchAll-v0.5.0-arm64-debug.apk`, 71,343,252 bytes.
  **SHA-256:** `5ed0e61fd92d00f1b6954d2b9f4e786a1914b27bddac8f206a192e26381a9a11`
- Built offline (Gradle 8.9 --no-daemon / Temurin JDK 17 / SDK 35,
  `GRADLE_OPTS="-Xmx1024m"`, `-Dmaven.repo.local=/home/hatch/.m2/repository`,
  `-Pabis=arm64-v8a`). BUILD SUCCESSFUL (debug + release).
- aapt badging verified (12 / 0.5.0 / sdk 26 / target 35); permissions
  unchanged from §3 + `WRITE_SETTINGS` + auto-generated
  DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION. No location/camera/
  contacts/mic/phone.
- Extracted from the signed release APK and executed on the VM:
  bundled yt-dlp **2026.12.12**, bundled gallery-dl **1.32.23**
  (resource-shrink renamed paths, contents intact); JS assets and
  arm64 native libs (python/ffmpeg) present.
- **Unit tests: 63/63 pass** via JUnitCore (54 prior + 9 new; Gradle
  test executor still unreliable in this VM, tests compiled by Gradle
  and run directly; org.json jar precedes android.jar).
- Not device-tested. Athul's S23 test is the real verification.

## 20. Remaining known limitations

- No in-app Telegram account login (TDLib unavailable offline; needs
  api_id/api_hash). Private Telegram = Telegram Web in Browser only.
  Public-preview media quality is whatever t.me/s exposes (photos are
  preview-resolution, videos may be compressed vs in-app originals).
- Release build is R8-minified: compile/contents verified, runtime
  not device-verified. Debug APK is the fallback if release misbehaves.
- Dedupe Warn dialog covers Telegram/multi-link entry points; Skip is
  enforced everywhere. Hash dedupe only covers downloads recorded
  from v0.5.0 onward (older history has no hash).
- Scheduled jobs route at run time; a link needing interactive
  selection (e.g. quality choice) uses defaults. No exact-alarm
  scheduling (WorkManager delay + constraints only, by design).
- Update check needs a URL Athul hosts/chooses; none is configured
  by default and nothing phones home.

## v0.5.1 (versionCode 13) — diagnostics share fix
- Share diagnostics sent EXTRA_TEXT + EXTRA_STREAM together; some
  receivers (Muse chat) took the text and dropped the log file.
  Share is now file-only (EXTRA_STREAM, text/plain, ClipData grant on
  intent + chooser, FileProvider cacheDir/shared copy). Diagnostics
  dialog gains explicit "Share file" / "As text" (text-only) options;
  View/Copy unchanged. Audit: no other ACTION_SEND shares in the app.
- Release (signed, same cert as v0.5.0) + debug arm64 APKs built
  offline; aapt version/permissions verified, apksigner verified,
  bundled yt-dlp 2026.12.12 + gallery-dl 1.32.23 extracted from the
  signed release and executed, 63/63 unit tests pass (JUnit console).

## v0.5.2 crash fix (2026-12-23)
Athul: v0.5.0/v0.5.1 signed release opened then closed immediately on S23, even after uninstall/reinstall. Debug builds (unminified) had run throughout development; release was the first R8-minified+resource-shrunk build. Fix: release minify/shrink disabled (signed, same certificate, ~65MB), broader keep rules added for any future minified build, CrashGuard uncaught-exception handler writing app-private crash log + safe-mode startup (isolated init steps, plain status instead of crash loop). versionCode 14 / 0.5.2. Not device-tested at build time.

## v0.5.3 freeze fix (X status + IG profile black screen)
Athul: v0.5.2 release opens (R8 fix confirmed) but froze/black-screened on
x.com/itsmepandi14/status/2135764358659543127 and instagram.com/makeupbydesu.
Root causes: (1) gallery-dl ran FIRST for both link types with a 240s
subprocess wait and no cancel; (2) main yt-dlp attempts had no socket
timeout; extractor-update join could block fetch indefinitely; sequential
routes could run many minutes with no overall cap or Cancel button;
(3) BrowserTab AndroidView update{} reloaded the WebView on every
recomposition whenever a redirect made wv.url != startUrl (reload loop =
black screen), and shouldInterceptRequest wrote Compose state from a
background thread; (4) Diag.log appended files synchronously under lock
on caller thread; onDiscovered read settings from disk per item on main.
Fixes: single-post X/IG links skip gallery-dl (classic syndication/yt-dlp
first); gallery-dl 45s cap + killable subprocess + 8MB output cap;
yt-dlp --socket-timeout 20/retries 1 on all fetch attempts; OkHttp/Jsoup/
share-resolver timeouts tightened; fetch = cancellable job + generation
guard + 150s overall timeout + Cancel fetch button; FetchWatchdog logs
current route/step + main-thread heartbeat freeze-suspects to diagnostics;
WebView loads only on startUrl change, white background, loading bar,
render-process-gone/error handling, proper dispose; async diagnostics
writer. cleanUrl already stripped X a=/s= and IG evlk= (now unit-tested
with Athul's exact links). Release minify stays OFF.

## v0.5.4 (versionCode 16) — fixes from Athul's real S23 diagnostics log
Log evidence (SM-S911B, Android 17): IG reels SUCCESS via yt-dlp;
X status SUCCESS via og + published to Pictures/FetchAll; IG profile
makeupbydesu gallery-dl 0 items then browser-resolve looped 12 rounds
on /accounts/login/; IG profile suluululuu sniffed=22; X syndication
403 both variants on-device; cancel/pause requested after done.
Fixes: (1) login-wall URL detection stops auto-resolve round 1 with
clear message + optional sign-in banner; stagnant-round cap (3 rounds
no new media). (2) gallery-dl always logs exit/stdout/stderr tail;
GalleryResult carries plain-language empty reason (IG anonymous =
needs own session; login/rate-limit/no-extractor classified), surfaced
in status + browser hint; never claims bulk on 0 items. (3) X
syndication: one attempt only, 403 logged + straight to og/yt-dlp.
(4) Queue: Done/Cancelled jobs terminal immediately, pause/cancel
no-op logged once, auto-remove 8s. (5) Sniffed media (incl. images)
now emitted to Gallery via onDiscovered, not just counted.
68/68 unit tests pass (JUnit console; Gradle executor NPEs in VM).
Release minify OFF, same signing cert as v0.5.3.

## v0.5.5 (versionCode 17) — spec gap-closure
Baseline + upstream evaluation: UPSTREAM-EVALUATION-v0.5.5.md.
New LinkSpec.kt classification: X post/profile, IG post/Reel/profile,
FB photo/album -> gallery-dl first; FB video/Reel -> yt-dlp; bare
homepage -> prompt naming platform; FB page link -> page-wide discovery
NOT enabled (enumeration not proven for multiple distinct posts),
prompt offers individual/multi-link import + browser capture.
Intake: Share caption+URL (existing, tested), paste, NEW UTF-8 .txt
import (one URL/line, caption lines tolerated) into multi-link dialog
with per-link results. Stable media IDs (extractor:postId:index, else
canonical URL) on gallery-dl items, carousel order preserved.
Auth: public first; NEW user-selected cookies.txt import in Settings,
app-private noBackupFilesDir, domain-scoped, clear-session; manifest
allowBackup=false + dataExtractionRules excluding all domains.
Retry-After parsing helper. Storage unchanged: MediaStore publish
Movies/Pictures/Music/Downloads FetchAll + Downloads tab (gallery
visibility preserved; spec "find in Downloads" met via Downloads tab
and Downloads/FetchAll for non-media — documented deviation).
77/77 unit tests pass via JUnit console (Gradle executor NPEs in VM).
Release minify OFF, same cert a6c208e6...f6dbe. Not device-tested;
live IG/X/FB unverifiable from VM proxy — fixture tests only for new
routes. gallery-dl GPL-2.0-only license flag documented.
