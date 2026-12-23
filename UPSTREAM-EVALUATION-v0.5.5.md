# Upstream evaluation (v0.5.5, 2026-12-23)

GitHub reachable via search/fetch for most projects. Exceptions:
Teylersf/x-video-downloader license/README not verified; Mass Downloader
for IG extensions + reelpluck.com are proprietary (store/site listings
only). No extension code copied.

| Project | License | Entry / discovery | Dedupe / quality | Browser-only | Reuse in GPL-3.0 app |
|---|---|---|---|---|---|
| gallery-dl (mikf) | GPL-2.0-only | CLI URL, per-site extractors, pagination | SQLite download-archive IDs, skip-existing, original quality | None | ⚠️ GPL-2.0-only cannot combine into GPL-3.0-only work. No code copying; bundled as separate Python zipapp process — needs legal review (aggregation vs derivative). Ideas reused: archive-ID dedupe, simulate/preview |
| yt-dlp | Unlicense (binaries bundle GPLv3+/ISC/MIT) | URL/batch, format list | download-archive, format selector, FFmpeg merge | None | ✅ Best fit, already via youtubedl-android |
| FFmpeg | LGPL-2.1+ / GPL-2+ by build; nonfree non-redistributable | Media processor | Remux vs transcode, DASH merge, ffprobe | None | ✅ Record build flavor; never ship nonfree |
| Seal (JunkFood02) | GPL-3.0 (no Seal branding) | Kotlin/Compose yt-dlp GUI, paste/share | Formats, aria2c, templates | None | ✅ Closest reference; patterns only |
| Twitter-X-Media-Batch-Downloader | GPL-3.0 (desktop Rust) | Account batch, needs user X auth token | Original quality, filters | Variants browser | ⚠️ UX patterns only; do NOT adopt auth-token model |
| x-video-downloader (Teylersf) | Not verified | Chrome MV3, in-page button, auto-scroll | Highest MP4 claimed | Content scripts, DOM | ❌ No reuse; concept = WebView capture, reimplemented |
| Stashly | MIT | Chrome MV3 FB album/profile, authenticated session, GraphQL ids | Skip duplicates, resume, format conversion, gentle delay | File System Access, CSP handling | ✅ MIT; port design (resume, dedupe memory, gentle rate), not CSP/session tricks |
| facebook-post-downloader (lijunle) | MIT | Chrome ext, per-post + detected list | Highest quality, smart naming | Content script, downloads perm | ✅ MIT; detected-items review table pattern. Store removal Nov 2026 = distribution risk signal |
| Mass Downloader for IG (ijcem…) | Proprietary + IAP | Chrome MV3 IG pages | Skip dup, carousel, Drive | cookies, webRequest, downloads | ❌ No reuse; UX reference only |
| Mass downloader for Instagram (jpnb…) | Proprietary | Chrome MV3 IG | Date/filter, split ZIP, throttling | declarativeNetRequest | ❌ No reuse; archive-splitting concept |
| Instaloader | MIT | Python CLI profile/hashtag/shortcode | fast-update, latest-stamps watermark, sidecars | None | ✅ MIT; shortcode ID + watermark concepts |
| reelpluck.com | Proprietary service | Paste IG URL, server extraction | Single item, HD claimed | Server-side | ❌ Anti-pattern (server custody); public-only messaging lesson |

Sources: codeberg.org/mikf/gallery-dl, github.com/yt-dlp/yt-dlp,
ffmpeg.org license, github.com/JunkFood02/Seal,
github.com/afkarxyz/Twitter-X-Media-Batch-Downloader,
github.com/shahriar-ahmed-seam/Stashly,
github.com/lijunle/facebook-post-downloader,
chromewebstore listings ijcemfcomjlamigapfebkgdgehbmjpjj /
jpnbcindffcnijceeglnjchedjmpjoop, github.com/Instaloader/Instaloader,
reelpluck.com/faq.

## Baseline (v0.5.4 -> v0.5.5)
Kotlin + Jetpack Compose, applicationId com.athul.fetchall, minSdk 26,
targetSdk 35, compileSdk 35, arm64 primary. Signing: release keystore
outside repo (~/workspace/downloader-app-signing/), minify OFF since
v0.5.2 R8 crash. Storage: staging app-private, publish via MediaStore
(video Movies/FetchAll, image Pictures/FetchAll, audio Music/FetchAll,
other Downloads/FetchAll) + Downloads tab listing; complete only after
size-verified publish. Share: ACTION_SEND text/plain + VIEW http(s),
caption+URL extraction. Engines: yt-dlp 2026.12.12 + gallery-dl 1.32.23
zipapps via youtubedl-android 0.18.1 embedded Python/FFmpeg.
