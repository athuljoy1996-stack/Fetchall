# FetchAll v0.3.0 — Off-Device Honest Test Report

- **Date:** 2026-12-23 00:38–00:42 Asia/Dubai (2026-12-22 20:38–20:42 UTC)
- **Scope:** Off-device only. No FetchAll APK was run (the workspace contains APKs up to v0.2.0; no v0.3.0 APK was present), and nothing was tested on the S23. This tests what the underlying engines can see, not the app UI, saving, or Android scoped-storage behaviour.
- **Tools:** yt-dlp **2026.12.12** (fresh venv at `/tmp/ytdlp-venv`, `pip install -U yt-dlp`), plain HTTP GET with mobile and desktop browser user-agents.
- **yt-dlp command (per URL):** `--skip-download --dump-single-json --flat-playlist --playlist-end 20 --socket-timeout 20 --retries 1 --extractor-retries 1`
- **Constraints honoured:** metadata only, no cookies, no login, no access-control bypass, sequential requests with pauses. **No media was downloaded**, so download success rate is `not attempted (metadata only)` for every URL.
- **Counts** below come only from actual yt-dlp/HTTP output. "Images detected" means original image items; video thumbnails are reported separately and not counted as images.

## Test-environment artifact (important, not a site result)

The first pass failed on all 10 URLs with
`SSL: CERTIFICATE_VERIFY_FAILED … self-signed certificate in certificate chain`.
That was this VM, not the sites: egress goes through a TLS-intercepting proxy whose CA is in the system bundle (`SSL_CERT_FILE`), but yt-dlp preferred its bundled `certifi` roots. Removing `certifi` from the venv made yt-dlp use the system/egress CA, and the full set was re-run. All results below are from the re-run. (On a normal phone/network this artifact would not occur.) One X status request also timed out once during this check and succeeded on the re-run.

## Summary table

| # | URL | Page loading (HTTP) | Login requirement | Images | Videos | Eligible downloads | Unsupported / blocker | Download success | ZIP |
|---|---|---|---|---:|---:|---:|---|---|---|
| 1 | instagram.com/gg_editz_45_/ | 200, shell only (title "Instagram", no og:image/video) | Login markers in shell; content not exposed anonymously | 0 | 0 | 0 | yt-dlp `instagram:user` extractor marked **broken**: "Unable to extract data" | not attempted (metadata only) | n/a |
| 2 | instagram.com/reel/DgjtnXbzaMd/ | 200, shell only | Not required for yt-dlp metadata | 0 (12 thumbnails) | 1 | 1 video | — | not attempted (metadata only) | n/a |
| 3 | facebook.com/share/1E2LheHLeM/ | 400 "Error" (both UAs) | Unknown — resolves to a profile | 0 | 0 | 0 | Resolves to `facebook.com/people/Sarika-P/61596022752323/` → yt-dlp **Unsupported URL** (profile page) | not attempted (metadata only) | n/a |
| 4 | facebook.com/share/19Q4NLRJqJ/ | 400 "Error" (both UAs) | Unknown — resolves to a profile | 0 | 0 | 0 | Resolves to `facebook.com/silpa.seedhu` → **Unsupported URL** (profile page) | not attempted (metadata only) | n/a |
| 5 | facebook.com/share/g/1EWxrQVny5/ | 400 "Error" (both UAs) | **Yes** — redirects to `/login/?next=…/groups/465837801743958/…` | 0 | 0 | 0 | Group page behind login → **Unsupported URL** | not attempted (metadata only) | n/a |
| 6 | facebook.com/share/p/1HfvtPf8Wr/ | 400 "Error" (both UAs) | Possibly — extractor suggests cookies if not publicly accessible | 0 | 0 | 0 | Facebook extractor reached post `1482209596773435`: **"No video found"** (image/text post or login-gated; cannot distinguish anonymously) | not attempted (metadata only) | n/a |
| 7 | facebook.com/share/p/1EU73Ep41o/ | 400 "Error" (both UAs) | **Yes** — redirects to `/login/?next=…story.php?story_fbid=1568884781918540…` | 0 | 0 | 0 | Story/post behind login → **Unsupported URL** | not attempted (metadata only) | n/a |
| 8 | facebook.com/share/1CVAXPQRhK/ | 400 "Error" (both UAs) | Unknown — resolves to a profile | 0 | 0 | 0 | Resolves to `facebook.com/people/…/100063910998927/` → **Unsupported URL** (profile page) | not attempted (metadata only) | n/a |
| 9 | x.com/Sandy82005/status/2135373593613930869 | 200, JS shell only (title "X", no og tags) | Not required for yt-dlp metadata | 0 (5 thumbnails) | 1 | 1 video | — | not attempted (metadata only) | n/a |
| 10 | x.com/Sandy82005 | 200, JS shell only | Shell loads; no anonymous media listing | 0 | 0 | 0 | yt-dlp **Unsupported URL** (X profile / bulk timeline not supported) | not attempted (metadata only) | n/a |

**Totals:** metadata resolved to downloadable media on **2/10** URLs (1 Instagram Reel, 1 X video), yielding **2 eligible videos, 0 original images**. The other 8 failed for three distinct reasons: login wall (2 confirmed: #5, #7; 1 possible: #6), unsupported page type — profiles/group/timeline (5: #3, #4, #5, #8, #10), and a broken extractor (1: #1). No URL failed because of a dead link: every Facebook share link did resolve to a real target inside yt-dlp, even though plain HTTP GET returned 400 "Error" — that 400 is Facebook's response to this non-browser client, not proof the links are dead.

## Per-URL detail

### 1. https://www.instagram.com/gg_editz_45_/
- HTTP (mobile + desktop UA): 200, ~487 KB shell, `<title>Instagram</title>`, 2 `<img>` (shell assets), 0 `<video>`, no og:image/og:video, login markers present.
- yt-dlp: exit 1 — `WARNING: The program functionality for this site has been marked as broken` then `ERROR: [instagram:user] gg_editz_45_: Unable to extract data`.
- Verdict: **profile bulk download is not available via yt-dlp** right now (extractor officially marked broken), independent of login. Images 0, videos 0, eligible 0.

### 2. https://www.instagram.com/reel/DgjtnXbzaMd/
- HTTP: 200 shell as above (login markers, no og tags) — page HTML alone exposes nothing.
- yt-dlp: exit 0, `_type: video`, id `DgjtnXbzaMd`, title "Video by alayshah_7", uploader "Alay Shah", **13 formats** (1× m4a audio, 3× plain mp4, DASH video-only mp4 up to **1080×1920**), **12 thumbnails** (up to 720×1280), duration not reported, no file sizes reported.
- Verdict: **1 eligible video**, multiple quality tiers available. Note the DASH formats are video-only + separate m4a, so the app must merge (ffmpeg) or prefer the plain mp4 formats. Images 0 originals.

### 3. https://www.facebook.com/share/1E2LheHLeM/
- HTTP: 400, 1,557-byte "Error" page (both UAs).
- yt-dlp: generic extractor followed the share redirect to `https://www.facebook.com/people/Sarika-P/61596022752323/…` → `ERROR: Unsupported URL`.
- Verdict: this is a **person/profile link**, not a post. Nothing for a downloader to fetch via yt-dlp. Images 0, videos 0, eligible 0.

### 4. https://www.facebook.com/share/19Q4NLRJqJ/
- HTTP: 400 "Error". yt-dlp resolved to `https://www.facebook.com/silpa.seedhu?…` → `Unsupported URL` (profile page).
- Verdict: profile link; 0/0/0.

### 5. https://www.facebook.com/share/g/1EWxrQVny5/
- HTTP: 400 "Error". yt-dlp resolved to `https://www.facebook.com/login/?next=https%3A%2F%2Fwww.facebook.com%2Fgroups%2F465837801743958%2F…` → `Unsupported URL`.
- Verdict: **group link behind a login wall**. Without the user's own logged-in session this cannot be listed or downloaded, and yt-dlp has no group extractor. 0/0/0.

### 6. https://www.facebook.com/share/p/1HfvtPf8Wr/
- HTTP: 400 "Error".
- yt-dlp: the real `facebook` extractor engaged (with a warning that browser impersonation target `chrome-99` is unavailable in this venv) and reported: `ERROR: [facebook] 1482209596773435: No video found. Check if this post is accessible in your browser without being logged-in. If it is not, then use --cookies…`
- Verdict: the post exists and was reached, but **no video** was found anonymously. It may be an image/text post (yt-dlp would not return images anyway) or login-gated; this test cannot distinguish. Images detected 0 (not "0 exist"), videos 0, eligible 0. This is the one Facebook URL where an in-app browser/scanner route could plausibly find images — unproven off-device.

### 7. https://www.facebook.com/share/p/1EU73Ep41o/
- HTTP: 400 "Error". yt-dlp resolved to `/login/?next=…story.php?story_fbid=1568884781918540&id=100063910998927…` → `Unsupported URL`.
- Verdict: **post/story behind login wall** anonymously. 0/0/0.

### 8. https://www.facebook.com/share/1CVAXPQRhK/
- HTTP: 400 "Error". yt-dlp resolved to `https://www.facebook.com/people/%E0%B4%A6%E0%B5%87%E0%B4%B5%E0%B4%A4%E0%B4%AE%E0%B4%BE%E0%B5%BC/100063910998927/…` → `Unsupported URL` (profile page; same account id `100063910998927` as #7's story author).
- Verdict: profile link; 0/0/0.

### 9. https://x.com/Sandy82005/status/2135373593613930869
- HTTP: 200, 15,137-byte JS shell, title "X", no og tags, 0 img/video tags.
- yt-dlp: exit 0, `_type: video`, title "Sandy Batista - #Indianbeauty #Bikiniqueen #Sexyass 🔥", uploader "Sandy Batista", duration **32.333 s**, **9 mp4 formats** (http variants 320×568 ≈2.55 MB, 480×852 ≈3.84 MB, **720×1280 ≈8.79 MB**, plus HLS equivalents and audio-only HLS), **5 thumbnails**.
- Verdict: **1 eligible video** with clean progressive-mp4 quality tiers. Images 0 originals.

### 10. https://x.com/Sandy82005
- HTTP: 200 JS shell. yt-dlp: generic fallback → `ERROR: Unsupported URL: https://x.com/Sandy82005`.
- Verdict: **X profile/timeline bulk is unsupported by yt-dlp**. 0/0/0. (Individual status links from the profile, like #9, do work.)

## ZIP + manifest + verify (local)

Tested locally with Python `zipfile` (this validates the format/design, not FetchAll's Android zip code):

- Created 3 sample files (`sample1.txt` 1,150 B, `sample2.bin` 10,240 B, `nested/note.md` 13 B) and a `manifest.json` with per-file `filename`, `source_url`, `type`, `size`, `sha256`, `timestamp`.
- Wrote `fetchall-test.zip` (1,226 B, sha256 `5a2360bf938bbb09895832e71dbb87d265c4393ccaaa956bc6c921c388dd5885`) containing 4 entries (3 files + `manifest.json`).
- Re-opened: entry count 4 as expected; `testzip()` CRC check returned `None` (**CRC OK**); `python3 -m zipfile -t` also passed ("Done testing").
- Verified every manifest entry against the archived bytes: size and sha256 matched for all 3 files; extracted to a temp dir and re-hashed — all matched.
- **Result: PASS** (create → manifest → CRC/entry-count verify → extract → hash compare).

## Honest conclusions for v0.3.0

1. **Single-post video links work** where a real extractor exists: Instagram Reel (#2) and X status (#9) both resolved anonymously with quality tiers. These are the only 2/10 that would produce a download today via yt-dlp.
2. **Profile/group/timeline bulk does not work via yt-dlp** on any of the three platforms tested: Instagram user extractor is marked broken (#1), Facebook profiles/group are unsupported (#3, #4, #5, #8), X profile is unsupported (#10). Any v0.3.0 bulk claim for these needs a different route (e.g. in-app browser sniffing / gallery-dl-style extraction / the user's own logged-in session) and on-device proof — it cannot be claimed from yt-dlp.
3. **Facebook share links mostly aren't posts**: of 6 share links, 3 were profiles, 1 a group, 1 a login-walled story, and only 1 (#6) reached a post — which had no video anonymously. The app should resolve share links first and tell the user what type of page it actually is, instead of a generic failure.
4. **Login walls are real and must be reported as such** (#5, #7 confirmed; #6 possible). No cookies/login were used here; results with the user's own session may differ, but that is untested.
5. **Plain HTTP scraping sees almost nothing** on Instagram/X (JS/login shells, no og media tags) and gets 400s from Facebook — a jsoup-style scanner alone would find 0 media on all 10 URLs. Extractor-first, scanner-as-fallback is the right order.
6. **Download success rate: not attempted (metadata only)** for all URLs, per task constraints. Format availability (above) is not proof that downloading, merging DASH audio+video (#2), or saving to Android storage works — that needs the on-device run.
7. **ZIP+manifest design verified locally (PASS)**, but FetchAll's own Android implementation still needs an on-device create/verify test.
