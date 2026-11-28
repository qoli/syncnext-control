# Syncnext Local Agent API v1

This is the owning contract for the App API and the portable `syncnext-control` Skill. The API runs inside Syncnext's existing HTTP server, normally port `11330`. It uses the App's configured searchable sources and normal episode/player handlers. It needs no cloud service or AI key. Screenshot recognition and identifying a work with TMDB/web search belong to the calling Agent.

## Enable and connect

Open **設定 → 網絡 → 本地 Agent API → 允許本地 Agent**. It defaults off. The page uses the App's standard settings components to show the switch, HTTP address and session clear. When enabled, clients that can reach the displayed address can call `/api/v1` without an access token or `Authorization` header.

The App must stay running in the foreground. An API is not a tvOS background execution entitlement. `GET /status` reports `ready: false` during initialization; domain operations reject with `409 not_ready`. Disabling returns `503 api_disabled`. No request wakes the App or searches remotely when it is offline.

Copy the complete `Skills/syncnext-control` folder into the local Agent's skill directory. The bundled client requires Python 3.10+ with the standard library. Set:

```bash
export SYNCNEXT_URL='http://192.168.1.20:11330'
python3 scripts/syncnext.py status
```

`--url` overrides `SYNCNEXT_URL`. No other connection credential is required.

The **安裝 Agent Skill** settings row uses the App's standard QR Code view to open `http://DEVICE:11330/agent.html`. This bundled static page remains available while the API is disabled. It links to the independent public [Skill repository](https://github.com/qoli/syncnext-control) and provides a copyable installation prompt with the URL of the device serving the page. The Skill can be updated from that repository independently of App releases.

**顯示 Agent 操作通知** defaults on and is persisted locally. Accepted search, episode, quality-probe and playback operations show one start notification and one terminal notification (completed, partially completed, failed or cancelled), keyed by operation ID and lifecycle phase. Cancellation notification is emitted when the task actually terminates; repeated cancellation requests do not add notifications. Successful stop, seek and session-clear commands show one notification after completion. GET requests, including status, history, sources, playback and operation polling, stay quiet; rejected requests do not produce notifications. Turning the setting off suppresses these Agent notifications without changing API behavior. Notifications retain the existing three-second duration. Repeated shared-component messages do not refresh their lifetime or create additional HUDs/timers; expiry only affects that message instance. Static setup-page requests are not control API operations.

## Routes

All paths below are relative to `/api/v1`. Responses are JSON with `Cache-Control: no-store`. Mutation bodies are JSON objects; unknown fields are rejected. There is no GET mutation endpoint.

| Method and path | Body / response |
| --- | --- |
| `GET /status` | `apiVersion`, `ready`, `deviceName`, `capabilities`, `probeTimeout`, `handleLifetime` |
| `GET /sources` | `sources: [{id, name}]`; enabled searchable source snapshot |
| `GET /history?page=1` | `page`, `pageSize: 1000`, `totalCount`, `nextPage`, `records`; saved playback history, newest first |
| `GET /viewing-activities?page=1` | Same pagination envelope plus `archiveStartAt`; persistent per-launch viewing activities with archived TMDB JSON; V2 required |
| `POST /search` | `{keyword, sourceIds?}` → `202` search operation; omitted `sourceIds` searches enabled sources that allow global search |
| `GET /operations/{id}` | Current operation snapshot, including partial search results while running |
| `DELETE /operations/{id}` | Request cancellation; `cancelling` until work observes cancellation; never undoes playback already started |
| `POST /items/{id}/episodes` | `{lineId?}` → `202` episode operation |
| `POST /items/{id}/open` | `{}` → `200 {opened: true, itemId, title}` after presenting the App's playlist screen; does not start playback |
| `POST /episodes/{id}/probe` | `{timeoutSeconds?}` → `202` resolution and quality operation, without opening the player; default 30, maximum 600 seconds |
| `POST /playback` | `{episodeId}` → `202` play operation; real player readiness determines success |
| `GET /playback` | Real mounted player state, position, duration, media, seekability and detailed loaded-source specifications |
| `GET /playback/music-recognition` | `songs: [{id, title, artist, artworkURL}]`; retained confirmed songs for the current media, newest first |
| `POST /playback/stop` | `{}` → playback information after closing the mounted player; already idle succeeds |
| `POST /playback/seek` | `{positionSeconds}`; finite nonnegative seconds → updated playback information |
| `DELETE /session` | Cancel operations and invalidate item, line, episode and operation handles |

Channel settings can prohibit a source from global search. `GET /sources` still
lists that searchable source, and explicitly selecting its ID in `sourceIds`
allows the requested search. The prohibition applies when `sourceIds` is omitted.

Source IDs are hashes of the App's source identity, so subscription URLs containing credentials need not leave the App. Unknown requested source IDs fail explicitly with `source_not_found`; the App never broadens a restricted search. Source settings are read anew for each search. Source ordering is not a quality ranking.

`POST /search` requires a nonempty `keyword` and passes the supplied string unchanged
to the source search handlers. It bypasses the TV search UI's TMDB name selection,
simplified-Chinese conversion and season cleanup. The client also sends its keyword
unchanged. The calling Agent owns title identification and keyword construction;
see [Search keywords](../SKILL.md#search-keywords) for title, alias and selection rules.

## Playback history

`GET /history` defaults to page 1. `page` must be a single positive integer whose
offset fits the platform integer range; malformed, repeated or unsupported query
parameters return `400 invalid_page`. Page size is fixed at 1000, with no custom
page-size parameter. Empty history and pages past the last record return `200`,
an empty `records` array and `nextPage: null`.

```json
{
  "page": 1,
  "pageSize": 1000,
  "totalCount": 1001,
  "nextPage": 2,
  "records": [{
    "id": "OPAQUE_HISTORY_ID",
    "title": "Example",
    "episodeTitle": "第02集",
    "coverURL": "https://example.invalid/cover.jpg",
    "sourceType": "vod",
    "sourceName": "Example source",
    "positionSeconds": 600,
    "durationSeconds": 2400,
    "progress": 0.25,
    "playedAt": "2026-10-25T12:00:00Z"
  }]
}
```

The API reads the App's active database through `AppDatabaseAdapter`, including
episodes hidden from the home screen. It does not read the 12-item recent-play
UI cache or fetch CloudKit directly. The database query selects scalar fields
without loading screenshots or restoration payloads. Records are ordered by
timestamp descending, with a persistent-ID tie breaker (legacy object ID or V2
unique key). Each request reads
current data; pages are not a frozen export and concurrent history changes can
shift page boundaries. `totalCount` counts all persisted playback records at the
time of that request. History IDs are stable SHA-256 hashes of persisted record
identities, which can otherwise contain playback URLs. They are not item or
episode handles usable with `play`. Session clear does not delete history.

Nullable record fields stay `null` when absent. An invalid time scale or negative
position produces `positionSeconds: null`; nonpositive or nonfinite duration is
`null`. `progress` is position/duration clamped to 0–1, or `null` when either is
unknown. `playedAt` is the timestamp saved when playback starts, not an event log
of progress updates. Replaying can update an existing record: neither record
count nor saved position establishes view count or total time watched. Records
have no viewer identity, and `sourceType` denotes a technical kind such as
`vod`/`plugin`, not a subscription/provider identity. Preference conclusions belong
to the calling Agent and must remain distinguishable from these observations.

Only the listed record fields are exported. Resolved playback URLs, credentials,
source extension data, restoration payloads, screenshots and local paths are
excluded. `status.capabilities` advertises `history` on supporting App versions.

History records can be deleted. If a title is absent from the queried `history` or `activities` records, report that no matching record was found; do not classify the title as unwatched.

## Asynchronous operations

Search, episode loading, resolution/probe and playback return `202` immediately:

```json
{"id":"OPERATION_ID","kind":"search","state":"running","stage":"search","result":{},"errors":[]}
```

Poll `GET /operations/OPERATION_ID`. `state` is `running`, `cancelling`, `succeeded`, `partial`, `failed` or `cancelled`. `stage` distinguishes source loading, search, resolve, probe and playback readiness. Results remain in App memory until session clear or API disable; they are not added to the user database. Search results stream into `result.items` as sources finish. A search result has:

```json
{
  "keyword":"反黑先锋",
  "sourceCount":2,
  "items":[{"id":"ITEM_ID","sourceId":"SOURCE_ID","sourceName":"Example","title":"反黑先鋒","description":"1999","coverURL":""}],
  "sources":[{"sourceId":"SOURCE_ID","name":"Example","state":"completed","count":1,"elapsedMilliseconds":100}]
}
```

Source outcomes follow the search engine: `completed`, `failed`, `cancelled`. A successful empty search is `succeeded` with `items: []`. Some sources failing yields `partial` with preserved candidates and per-source errors. All sources failing yields `failed` with `all_sources_failed`, never a successful empty result. No enabled searchable source yields `no_searchable_sources`.

Plugin failures retain their typed codes, such as `explicit_empty`, `network_failed`
and `format_failed`, with the operation stage and diagnostic reason in `message`.
`explicit_empty` means the plugin explicitly reported a failure; it is distinct
from successfully returning an empty search list. VidPlay preserves a JSON error
response's `code` and `msg`/`message` alongside the HTTP status. For example, a T4
`502` response containing `upstream_http_error` / `Source returned HTTP 404` remains
visible in the source error message. URLs and authorization/cookie values in the
plugin diagnostic are redacted. Non-JSON HTTP error bodies are not echoed. An
all-source failure retains these source errors before the `all_sources_failed`
summary; clients should inspect the full `errors` array.

The Python client waits automatically for operations. `--no-wait` returns the initial snapshot; `operation ID` waits/queries it, and `cancel ID` requests cancellation. Ctrl-C requests cancellation of an operation created by that invocation. `--request-timeout` bounds each HTTP request (default 30 seconds); `--wait-timeout` optionally stops observation without cancelling the App operation. Neither setting retries a request. After a connection error on a mutation, inspect known operation/player state before issuing another mutation: the App may already have accepted it.

Client exit codes: `0` successful request/result (including an accepted cancellation request), `2` API/operation/configuration error, `3` partial search, `130` interrupted or observed cancelled operation. JSON is printed for API results and errors. Error responses use `{error: {code, message}}`; failed operations have `errors: [...]` instead.

## Episodes and source lines

To open a search result on the TV, call `POST /items/ITEM_ID/open` or `open-playlist ITEM_ID`. The App presents the same `OpenUniversalViewbyList` screen used when selecting a work manually, including its normal metadata, episodes, source controls and loading/error behavior. `opened: true` confirms presentation only; it does not guarantee that the source has finished loading episodes or that playback is available. The API does not select an episode or start a player. The screen remains open after session clear, just as session clear leaves mounted playback running.

`status.capabilities` includes `openPlaylist` when this route is supported. Unknown or invalidated item handles return `404 item_not_found`. A running media operation returns `409 operation_busy`; mounted playback returns `409 player_busy`, so stop it first. If no visible App view can present the screen, the request returns `409 ui_unavailable`. Unlike `episodes`, opening a playlist changes the TV UI and returns directly without an operation to poll.

The episode operation's `result` is:

```json
{
  "itemId":"ITEM_ID",
  "episodes":[{"id":"EPISODE_ID","mediaTitle":"Example","title":"第02集","episodeNumber":2,"line":"原畫","probeSupported":true}],
  "lines":[{"id":"LINE_ID","name":"原畫","selected":true}]
}
```

Line controls come from the existing source's episode panel actions. Some sources expose all lines in the episode list and return `lines: []`; use each episode's `line` in that case. For sources with panel actions, request episodes once to get line handles, then `episodes ITEM_ID --line-id LINE_ID` to select and refetch that line. It changes that source instance's selected line just as the App UI does. Returned episode handles retain their own handlers, so playback uses the chosen episode.

The API serializes episode loading, resolution/probe and playback because existing source handlers may share selected-line and parser state. A second such operation receives `409 operation_busy`; search operations can run independently. A player already mounted receives `409 player_busy` on a new play request. Close it with `POST /playback/stop` before starting another. Session clear/cancellation does not stop an already mounted player.

Before playback, the App prepares the selected handle's complete playlist snapshot
through the same playback-order and fingerprint-topology preparation used by the
episode screen. It selects the requested episode from that prepared list, preserving
the episode's resolver and source line. Preparation happens at play time so earlier
handles remain usable after inspecting other lines. Preparation failure fails the
play operation before mounting a player. No playlist screen or TMDB network lookup
is required. Intro/outro analysis retains its existing setting, duration and
reference-fingerprint requirements.

Plugin episode loading uses an owned JavaScript operation and preserves typed
failures, stage and reason, including VidPlay detail HTTP errors. Other providers
that return an empty list without a diagnostic produce `episodes_unavailable`;
the API cannot infer whether the work has no episodes or its detail request
failed. It does not invent an episode. Unknown/expired handles receive `404` with
`item_not_found`, `episode_not_found`, `line_not_found` or `operation_not_found`.

Item/episode/line handles are process-local and invalidate on background entry, restart, disable or session clear. A cancelled operation's previously published results may be incomplete. Request fresh results after cancellation before choosing an episode. There is no fixed result count or retention timer; clear a long Agent session explicitly.

## Quality probe and selection

The probe invokes the chosen episode's existing resolver, preserving its required HTTP headers, then calls Hybrid's AetherEngine FFmpeg probe on a background task, requesting its existing bounded Atmos, HDR10+, HDR Vivid and Dolby Vision enhancement-layer detail passes. These may read additional packets or decode an audio sample. HLS input uses the engine's existing reader; `format.name` identifies the container delivered by that reader, rather than the playlist format. It does not create a playback session, AVPlayer/AVPlayerItem, renderer or audio session. Cancellation is forwarded through the engine's probe cancellation token. MDD, normal HTTP VOD, T4 and website/embedded cat plugin episodes expose resolvers. MDD uses the same `mddPlay` / `tryMaxStream` URL selection and source headers as playback, without changing the player's global headers or selected episode. A missing MDD media URL fails with `resolution_failed`; login, entitlement and upstream availability still apply. Other episode providers return `probeSupported: false` and `422 probe_unsupported`. Resolution/container errors produce failed operations; missing stream metadata stays unknown. The App does not implement a second media parser.

Agents can negotiate the metadata inspection deadline by submitting `{"timeoutSeconds": 120}`. `GET /status` advertises `probeTimeout: {"defaultSeconds": 30, "maxSeconds": 600}`. Omission retains 30 seconds; a supplied value must be a finite positive JSON number at most 600 seconds (fractional seconds are allowed). Zero, negative, over-limit, boolean, string and null values return `400 invalid_timeout`; the App does not silently clamp them. The accepted `202` operation and all later snapshots echo the effective `timeoutSeconds`, including failed and cancelled operations. The client command is `probe EPISODE_ID --timeout-seconds 120`.

This monotonic deadline starts before the engine's first input operation and excludes episode URL resolution. The engine interrupts its I/O and finishes cleanup before the operation becomes `failed` with `errors[].code: "probe_timeout"` and no measured result. Explicit cancellation remains `cancelled`. The existing engine probe depth is retained; the App adds only the negotiated time limit. This deadline is separate from the client's per-request and observation timeouts; `--request-timeout` does not change it, and `--wait-timeout` can stop observing before the probe finishes without cancelling it.

The probe's `result` separates `declared` episode/line labels from `measured` data:

| Measured field | Meaning |
| --- | --- |
| `method`, `measuredAt` | `aether-ffmpeg`, timestamp of this inspection |
| `containerOpened` | FFmpeg opened the container and read stream information; not proof of decoded playback |
| `format` | Container `name`, total `bitrateBps` and `bitrateSource: "ffmpeg-container"`; unknown values are `null` |
| `metadata` | Container `title`, `artist`, `album` and `hasArtwork`; artwork bytes are not exported |
| `videoTracks` | The primary video's width/height, codec, frame rate, bit depth, pixel format, profile, color primaries, transfer, matrix/range, dynamic range, stream bitrate, dynamic-HDR flags and Dolby Vision details |
| `audioTracks` | Stream `id`, `name`, codec/profile, channels/layout, raw language, metadata bitrate, sample rate/format/depth, Atmos/DTS:X flags, TrueHD verdict and `disposition` |
| `subtitleTracks` | Stream `id`, `name`, codec, raw language and `disposition` |
| `detailDetection` | Requested detail passes and the meaning of an unconfirmed result |
| `durationSeconds` | Known positive duration, otherwise `null` |
| `probeElapsedSeconds` | Resolver-independent metadata inspection time, not startup latency |
| `throughputBytesPerSecond` | `null`; this version does not measure sustained throughput |
| `limitations` | Limits of metadata-only inspection |

Each `audioTracks[]` entry preserves Aether's `id` (FFmpeg stream index), `name`, `codec`, `channels`, `language` and `bitrateBps`, with `disposition: {isDefault, isForced, isHearingImpaired, isCommentary, isVisualImpaired}`. Subtitle tracks use the same disposition fields. Audio additionally exposes `profile`, `sampleRate`, `bitsPerSample`, `sampleFormat`, `channelLayout`, `isAtmos`, `isDTSX` and `trueHDAtmos`. Nonpositive sample rate/depth and unavailable strings remain `null`. `name` contains the container track title when available, otherwise the engine's display label. It can retain labels such as “粵語” or “台配” even when the language tag is missing or only says Chinese. Older App versions may omit added fields; missing fields remain unknown.

Language tags and names are source metadata, not verification of the spoken audio. `language` is passed through without inferring a code from the title: `null`, empty and `und` mean unknown, not that a requested language is absent. `chi`/`zho`/`zh` alone does not distinguish Cantonese, Mandarin or a Taiwanese dub. Names can provide source-declared labels, but missing or conflicting tags/names remain unknown or ambiguous. Codec, bitrate and channel count cannot identify a language. Probe IDs belong to the inspected source; playback resolves the episode again, so compare the current `playback.details` rather than assuming the same IDs or tracks. The current API does not select audio tracks.

Dynamic range comes from Aether's source metadata; an untagged SDR default remains unknown when transfer information is absent. `videoTracks[].carriesHDR10PlusMetadata` and `carriesHDRVividMetadata` are positive observations from the bounded scan. `dolbyVision` contains `present`, `profile`, `baseLayerCompatibilityID` and nullable `enhancementLayer` (`fel`/`mel`). A false detail flag or unresolved enhancement layer does not prove absence. Audio `isAtmos` is the engine's E-AC-3 JOC confirmation, while `trueHDAtmos` separately preserves its major-sync verdict (`atmos`, `noAtmos`, `unsettled`, or `null` when not inspected). `isDTSX` reflects the engine's source profile detection, not exhaustive decoded analysis.

Controlled probes retain the engine's existing restriction on recordless Dolby Vision audits: a source without a usable container DV record can remain unrecognized. Only the primary video stream is represented; this API does not scan every video stream or adaptive variant.

The additional Atmos inspection targets the engine's default audio track. Other audio tracks still carry their container metadata, so an unconfirmed secondary track cannot be classified as non-Atmos from this report.

`videoTracks[].bitrateBps` comes from the primary stream's declared `codecpar.bit_rate` or Matroska `BPS` metadata using the engine's existing playback bitrate reader; `bitrateSource` is `stream-metadata`. `audioTracks[].bitrateBps` has the corresponding stream-metadata meaning. `format.bitrateBps` is the demuxer's total container rate and may itself be estimated by FFmpeg. These are not measured packet rates, sustained download speed or actual playback bitrate. Nonpositive/unavailable rates become `null`; no container-to-video substitution or full-file scan is performed. The legacy `videoTracks[].estimatedBitrateBps` remains `null`. The API provides no fabricated quality score and does not promise exhaustive adaptive variant inspection or decoded compatibility on another device.

Probe results are approximate stream samples for candidate ranking, not a frame-by-frame assessment of the whole episode. In particular, an HLS sample can differ from the beginning or currently displayed stream. Confirm the actual player's output after selection. Do not extend Aether's probe with exhaustive segment/variant analysis merely to make the ranking precise. Report unmeasurable candidates honestly. Probing does not change playback or pass the resolved URL to the Agent. Starting playback resolves again so expiring media URLs are not reused from an earlier probe.

## Playback

The API populates the same shared media/episode state used by the App and calls the episode's normal play handler. `succeeded` means the player reported readiness, not just that a URL was found. Player/source errors fail the play operation; the API never switches sources automatically.

`POST /playback/stop` closes the mounted player through its normal dismissal and teardown, including progress saving and Hybrid resource cleanup. It returns `200` with playback information after dismissal, normally `idle`; calling it while idle also succeeds. It preserves search and episode handles and does not cancel source operations. If a play operation is still resolving and has not mounted a player, cancel that operation first. To switch content with the Skill client:

```bash
python3 scripts/syncnext.py stop
python3 scripts/syncnext.py play NEW_EPISODE_ID
python3 scripts/syncnext.py playback
```

`GET /playback` returns `state` (`idle`, `loading`, `playing`, `paused`, `waiting`, `failed`), `media` (available `title`, `episode`, `sourceType`, `coverURL`), `positionSeconds`, `durationSeconds`, `rate`, `canSeek`, and `seekableRanges: [{startSeconds, endSeconds}]`. Without a mounted player the state is `idle`, media/time/rate are `null`, `canSeek` is false and ranges are empty. Unknown duration stays `null`. Seek targets must lie in a reported seekable range; the response reports the actual landing time and preserves playing/paused state. A `waiting` response can mean decoding/buffering is still pending. In the source checkout, the engine's owning reference is `Docs/SPEC/playback_http_runtime.md`.

## Music recognition results for the current media

When `status.capabilities` includes `musicRecognition`, use
`GET /playback/music-recognition` or `python3 scripts/syncnext.py music`.

```json
{
  "songs": [{
    "id": "shazam:123",
    "title": "Example song",
    "artist": "Example artist",
    "artworkURL": null
  }]
}
```

This reads the same in-memory results as the player's Music tab. The existing
recognition policy publishes a song after three consecutive matches and retains
up to five distinct songs, most recently confirmed first. Repeated matches update
metadata and move the song to the front. IDs retain their `shazam:`, `isrc:` or
`apple:` prefix. Missing artwork is explicit `null`.

The first entry is the most recently confirmed song, not a guarantee that it is
still audible. No timestamps, media positions or cross-media archive are stored.
Pause, seek and disabling recognition preserve the retained results; leaving or
switching media, or releasing the complete playback session, clears them.
No mounted player or no retained results returns `200 {"songs": []}`.

The endpoint shares the API-enabled and initialization gates, remains quiet, and
uses `Cache-Control: no-store`. Reading it does not start recognition, change
playback or create another results store.

## Specifications of the current playback

When `status.capabilities` includes `playbackDetails`, `GET /playback` also returns `details`. The existing `playback` client prints it without another command. `POST /playback/seek` returns the same current-source details; stop/idle returns `details: null`. The ungated legacy `/api/playback` endpoint uses the same playback response model.

This reads the currently mounted Hybrid session and Aether's existing source metadata. It does not open another source, run another probe, or report the silent AVKit proxy carrier's specifications. Values update when the source or track selection changes. All unavailable properties are explicit `null`; empty track/chapter arrays mean no entries currently published by the engine.

| Path | Fields |
| --- | --- |
| `details.format` | Container `name`, `durationSeconds`, `isLive`, title/artist/album tags |
| `details.video` | Primary video codec, width/height, nominal frame rate, declared `bitrateBps`, pixel/display aspect ratio, source dynamic range and Dolby Vision profile |
| `details.video.format` | Codec profile, pixel format, bit depth, color primaries, transfer function, matrix and range in FFmpeg names |
| `details.audioTracks[]` | Stream ID, name, codec/profile, language, sample rate in Hz, channels/layout, bits per sample, sample format, bitrate, Atmos/DTS:X detections, disposition and current selection |
| `details.subtitleTracks[]` | ID, name, codec, language, disposition, external/native-rendering flags and current selection |
| `details.chapters[]` | ID, title, start/duration seconds and timeline (`playback` or `disc-title`) |
| `details.playback` | Actual Hybrid/video routes, audio delivery, active decoders, display dynamic range, Dolby Vision conversion, decoded video format, pixel-buffer FourCC and selected track IDs |
| `details.playback.telemetry` | Available instantaneous/mean media bitrate, audio bridge bitrate, network throughput, observed frame rate, dropped frames, buffer/cushion seconds, cache/reader-window bytes, AV sync gap and source bytes fetched |

`disposition` reports default, forced, hearing-impaired and commentary flags. Built-in IDs generally correspond to FFmpeg stream indices; external subtitles have synthetic IDs. Unknown selection is `null`. `atmosDetected: false` and `dtsXDetected: false` mean no positive detection, not proof of absence. This query does not run optional detail detection. Missing color tags stay unknown; they are not filled from the renderer's SDR/BT.709 defaults.

Keep source and output specifications distinct. The source can be Dolby Vision while the display/output is SDR. `decodedVideoFormat` is unknown on native AVPlayer, whose frames do not pass through Aether's software decoder. Native HLS can lack a container name and derives available stream properties from the actual AVPlayer item. Its bitrate telemetry can be declared variant bandwidth; do not describe it as measured bitrate. Media bitrate and network throughput describe different things on all paths.

This is detailed loaded-session metadata rather than a full-file ffprobe scan. Unexposed fields such as file size, arbitrary tags, packet/frame counts, additional video streams and mastering side data remain unavailable. Source URLs, request headers, embedded artwork bytes and subtitle extradata are not included. The owning wire model is `SyncnextHybrid/Sources/SyncnextHybrid/HybridMediaInformation.swift`; the App runtime contract is `Docs/SPEC/playback_http_runtime.md`.

## Reproducible Simulator acceptance

Build the Debug App for an arm64 tvOS Simulator with Xcode, then run from the repository:

```bash
python3 Scripts/run_local_agent_api_simulator.py --app /absolute/path/to/Debug-appletvsimulator/SyncNext.app
```

The runner requires installed `ffmpeg`/`ffprobe` and the tvOS 27.0 Simulator runtime. It creates and deletes its own temporary Apple TV Simulator, with isolated HTTP/WebSocket ports. It never targets `SyncNext Data`. The native case checks empty history and the legacy scalar-field projection with offsets and a deliberately invalid restoration payload, then persists 1001 synthetic history records, including hidden episodes, tied timestamps and unknown time fields. The runner verifies the 1000/1 page boundary, stable tie ordering, no duplicate/missing records, progress values, exclusion of private fields, pages past the end and invalid page queries through the real HTTP listener and CLI. The fixture records are removed on case exit. It also generates MP4, HLS and MKV media and local VOD/T4/VidPlay fixtures, then drives this exact Skill client through search, playlist opening, episode choice, metadata probing, authenticated T4 resolution, real playback, seek, stop and switching to another source/episode. A multi-audio/subtitle/chapter MKV is played and its returned source specifications are compared with `ffprobe -show_format -show_streams -show_chapters`; seek retains details, switching refreshes them and stopping clears them. VidPlay fixtures exercise the bundled JavaScript and native bridge: wrapped HTTP 404/403 reasons must reach search and episode errors, sensitive diagnostics must be redacted, and successful empty searches and episode lists must retain their outcomes. It also checks playlist presentation without starting playback, rejection while a player is mounted, idle stop, rejection of malformed requests, playback progress, partial/all-source errors, in-flight engine-probe cancellation, unknown IDs, token-free requests, disabled state and the bundled setup page. The native Debug case checks the mounted playlist screen, notification suppression/display and persistence, the App's source-diagnostic resolution label, selected episode, mounted AVPlayer clock progress and cleanup. Hybrid's AVKit carrier dimensions do not represent source resolution.

Evidence is retained under `.artifacts/local-agent-api/RUN_ID/` (JSON, fixture requests, App console). For visual acceptance, first create/boot a task-owned temporary device and attach its display with Xcode's device interaction session; pass `--temporary-simulator-udid UUID --await-ui-check`. The runner pauses at `ui-playlist-checkpoint.json` to inspect the playlist title and episode choices, then at `ui-stop-checkpoint.json` to inspect the closed player and finally at `ui-checkpoint.json` to inspect the new playback. Capture the current screenshot/hierarchy for each, writing the corresponding `ui-playlist-check.json`, `ui-stop-check.json` or `ui-check.json` containing `{"passed":true}` only after inspection, or `false` with the observed failure. End the interaction session before submitting the final check. The runner then completes native assertions and deletes the temporary device. Do not pass a shared or retained device: the temporary-UDID option transfers ownership for deletion.

The runner also verifies the advertised timeout policy, backward-compatible 30-second default, acceptance of 600 seconds, effective-timeout echoes, rejection of invalid values, a fractional-second deadline, success after a fixture takes over 30 seconds with a 60-second budget, and cancellation under a 600-second budget.

The runner also compares probe audio IDs, names, raw languages and disposition flags against `ffprobe` for MP4 and MKV fixtures. The audio-label fixture covers distinct “台配” and “粵語” names with the same `chi` tag, a “國語” name without a language tag, and a track without either tag. Missing languages stay `null`; the MP4's `und` is preserved. The tagged MKV's probe and playback details must agree on IDs, names, languages and their shared disposition fields without inferring language codes. Probe's added visual-impairment flag is checked against `ffprobe` independently of the older playback schema.

`python3 Tests/LocalAgent/test_client.py` separately verifies history page selection, URL-only connection without an authorization header, the playlist-open and stop request/response, the music GET request and ordered/empty results without polling, probe timeout submission and validation, partial-result exit codes, cancellation on interrupt, no resubmission after an HTTP error, and stopping observation without cancelling a playback operation. The source checkout's existing search/session and local-server tests cover their respective engines.

This acceptance proves the local App/Skill/engine flow with controlled sources. It does not prove availability of third-party subscriptions or physical Apple TV playback.

### Probe performance comparison

In the source checkout, `Scripts/benchmark_local_agent_probe.py prepare --folder PATH`
creates fixed MP4, multi-track/subtitle MKV and HLS media plus the engine's small
HDR10/HDR10+/HDR Vivid, E-AC-3, TrueHD and Atmos fixtures. It records file hashes and
`ffprobe` references. `serve --folder PATH --port PORT` serves them on the LAN.
Launch the Debug case `LocalAgentProbeBenchmark` on the intended test device with
`--probe-benchmark-fixture-url=http://HOST:PORT` and a unique acceptance run ID.
The case installs an isolated VOD source behind the real HTTP listener and reports
readiness to the fixture server. It never mounts a player.

`measure --folder PATH --url APP_URL --run-id UUID --label LABEL --output FILE`
records the first probe and ten warm repeats per file (configurable with
`--samples`), interleaving fixtures between repeats. It retains every operation, API
elapsed time, engine elapsed time, response size, median and nearest-rank p95.
Use identical files, device, build configuration and polling interval before and
after changes; the first probe is not a guaranteed cold-cache measurement.
`--expect-complete` additionally compares stream/track metadata and bitrates with
`ffprobe`, checks missing rates remain unknown, and asserts positive HDR/Atmos
fixtures. The host signals completion and the native case verifies that playback
was preserved. These LAN fixture timings do not establish live-provider latency.

Run `python3 Scripts/run_local_agent_api_simulator.py --app PATH/SyncNext.app --fingerprint-only`
for the `LocalAgentFingerprint` native case. It uses the same isolated temporary-Simulator
runner and a generated 600-second HLS source. Real HTTP search, T4 episode handles,
resolution and playback run without opening an episode screen. The case verifies
the complete prepared playlist, current episode identity, previous-episode topology,
persisted front/back fingerprints and intro/outro matches against the first episode.
It also replaces the topology between plays and verifies that a retained episode
handle rebuilds its own complete snapshot at launch. Results and App console logs
are retained in the run's `.artifacts/local-agent-api/RUN_ID/` folder.

The separate Debug case `LocalAgentMDDProbe` exercises the live MDD source through search, episode loading and probing of `公主嫁到(粤)` episode 1. Launch with `--syncnext-acceptance-case=LocalAgentMDDProbe --syncnext-acceptance-run-id=UUID` after normal initialization. It requires the live upstream and any applicable MDD account access; it does not replace the controlled-source runner. It verifies support on all 32 episodes, actual Aether container/video measurements, and unchanged player state, headers and selection. JSON evidence is written under `Library/Caches/local-agent-mdd-probe/UUID/`, and the previous Agent API enabled setting is restored.

## Viewing activities

`GET /viewing-activities?page=1` is a local, read-only archive query, advertised by
`viewingActivities`. It uses the same page/nextPage contract as history, sorted by
start time descending and UUID ascending. `409 unsupported_database` means V2 is
required. Unknown query parameters and invalid pages return `400 invalid_page`.

`totalCount` is the number of currently stored activities. `archiveStartAt` is the
earliest `startedAt` among all currently stored activities, formatted as an ISO 8601
timestamp, or `null` when none are stored. It is independent of the requested page,
including pages beyond the last record.

Each record carries all 23 fields documented in
`Docs/SPEC/playback_http_runtime.md`: its `activityID`, start/end/last-observation
times, content/source identity and name snapshots, TMDB coordinates and archived
`tmdbSnapshotJSON` object, metadata timestamp/language, immutable confirmed A,
latest B, actual resource duration, `activePlaybackSeconds`, and a
`rateDurationsJSON` object mapping observed rates to effective wall seconds.
Unknown values are explicit JSON nulls. The query never downloads metadata.

Resume checkpoint deletion and cache clearing leave activities and their JSON
intact. Activities begin with this feature; legacy checkpoints cannot reconstruct
past A/end times, watch duration, rates, or launch count. An activity may be a
continuation, so count does not establish replay count. Short playback does not
establish dislike or abandonment. No seek events or start/end reasons are stored.
