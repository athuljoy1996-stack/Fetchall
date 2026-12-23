# Android Integration Spec (FetchAll app ↔ backend)

Do not implement until v0.5.4 on-device fixes land; this is the contract.

## Settings (new "Backend" section)
- Backend URL (e.g. `http://100.x.y.z:8000` Tailscale, or `https://…`)
- API key (password field, stored in EncryptedSharedPreferences)
- Toggle: **Use backend first** (default off until Athul enables)
- Toggle: **Fall back to on-device** (default on)
- "Test connection" button → `GET /health` + `GET /version`, shows extractor versions

## Route order
1. If backend enabled: `POST /resolve` (single) or `/bulk` (profile/playlist),
   20s client timeout, cancellable with the existing Cancel-fetch job.
2. On backend error `login_wall`/`age_restricted`: show restriction message +
   browser-capture/optional-login route (same as today). Do not retry on-device
   silently — same restriction applies; offer "Try on-device" as a button.
3. On backend unreachable/timeout/`upstream`/`unsupported` and fallback on:
   existing on-device chain (yt-dlp → gallery-dl → og → browser).
4. Results from either route land in the same Results window / Gallery model.

## Client models (OkHttp + kotlinx.serialization or Retrofit)
```kotlin
@Serializable data class ResolveRequest(val url: String, val limit: Int = 50)
@Serializable data class FormatDto(
    val format_id: String? = null, val url: String, val ext: String? = null,
    val width: Int? = null, val height: Int? = null, val filesize: Long? = null,
    val vcodec: String? = null, val acodec: String? = null, val note: String? = null)
@Serializable data class MediaItemDto(
    val id: String, val title: String? = null, val kind: String,
    val thumbnail: String? = null, val duration: Double? = null,
    val formats: List<FormatDto> = emptyList(), val source_url: String)
@Serializable data class ResolveResponse(
    val ok: Boolean, val route: String,
    val items: List<MediaItemDto> = emptyList(), val error: String? = null)
```
Header `X-API-Key: <key>` on every call. Map `kind`/`formats` onto existing
media/format models; quality chips from height/filesize as today.

## Download manager: unchanged
Backend returns direct CDN URLs; the existing queue downloads on-phone with
pause/resume, MediaStore publishing, speed/ETA. Signed URLs expire — if a
download 403s, re-resolve once via backend before failing the job.

## Diagnostics
Log backend route outcomes like other routes:
`backend: POST /resolve host=<host> status=<code> route=<yt-dlp|gallery-dl>
items=<n> error=<taxonomy> ms=<t>` — never log API key or signed URLs.
Watchdog step: `backend resolve <host>`.

## Privacy copy (Settings)
"Backend resolving sends the link you paste to your server. Media downloads
directly to your phone. Your platform passwords are never sent. Optional
browser login stays on this device."
