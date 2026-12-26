# Server Settings

Server-wide settings are changed in the dashboard (`/web/`, signed in as an administrator) and kept as TOML files in the configuration folder (`<datadir>/config` by default, or `--configdir`). Some are kept only in the files and have no dashboard field. For library options, user permissions and each user's own settings, see [Library and User Settings](Library-and-User-Settings). For start-up flags and environment variables, see [Command Line and Environment](Command-Line-and-Environment).

- [How the files work](#how-the-files-work)
- [Dashboard fields that do nothing in Foxden](#dashboard-fields-that-do-nothing-in-foxden)
- [system.toml: general, metadata, playback, trickplay, logs](#systemtoml)
- [network.toml: networking](#networktoml)
- [encoding.toml: transcoding](#encodingtoml)
- [transcoding.toml: Foxden's transcoding options](#transcodingtoml-foxden)
- [storage.toml: where trickplay images go](#storagetoml-foxden)
- [branding.toml](#brandingtoml)
- [extensions.toml: switching Foxden's additions off](#extensionstoml-foxden)
- [Smaller Foxden files](#smaller-foxden-files)

## How the files work

- Keys use Jellyfin's names (`ServerName`, `KnownProxies`, …). A file may hold only the keys you change; missing keys take their defaults. A missing file is created with every default.
- Lists are TOML arrays (`KnownProxies = ["10.0.0.2"]`). Nested settings are tables: `[TrickplayOptions]`, `[[PathSubstitutions]]` with `From` and `To`.
- A file that is not valid TOML stops the server at start, with a message naming the file.
- **Edit `system.toml`, `network.toml`, `branding.toml`, `transcoding.toml`, `storage.toml` and `extensions.toml` only while the server is stopped.** They are read once at start. An edit made while Foxden runs is ignored, and the next save from the dashboard overwrites it. `encoding.toml` and the smaller Foxden files are read each time they are needed.
- `foxden import` converts Jellyfin's XML settings into these files. It resets folder paths and the ffmpeg path to Foxden's defaults.

Most settings apply as soon as they are saved. The ones that need a restart are marked **restart**. Under systemd, Dashboard → Restart starts a fresh process (see [Command Line and Environment](Command-Line-and-Environment#restarting-from-the-dashboard)).

## Dashboard fields that do nothing in Foxden

These fields are on the dashboard because Jellyfin apps expect them. Changing them has no effect:

| Page | Field | Why |
|---|---|---|
| General | Cache path | The cache folder is the one Foxden was started with (`--cachedir`). |
| General | Metadata path | Metadata always goes to `<datadir>/metadata`. |
| Networking | Enable HTTPS, Require HTTPS, Local HTTPS port number, Custom SSL certificate path, Certificate password | Foxden speaks plain HTTP only. HTTPS belongs to the reverse proxy ([Installation](Installation#5-put-a-reverse-proxy-in-front)). Enabling HTTPS only logs a warning at start. |
| Networking | Public HTTP port number, Public HTTPS port number | Not used. |
| Transcoding | Enable Tone mapping | HDR is always tone-mapped to SDR when transcoded. The tone mapping algorithm and parameters do apply. |
| Transcoding | Hardware acceleration and everything under it (VAAPI, QSV, NVENC, decoding codecs, …) | Foxden finds and uses a Vulkan Video GPU by itself. |

Two fields don't do quite what their names suggest:

- **Bind to local network address** only limits which of the machine's addresses are given to apps. It does not limit where Foxden listens. Use `--bind` for that.
- **Log a warning message if the server was slow to answer** logs at debug level, so the lines appear only with `RUST_LOG=debug`.

## system.toml

### General (Dashboard → General)

| Key | Dashboard | Default | What it does |
|---|---|---|---|
| `ServerName` | Server name | the machine's name | The name apps and the dashboard show. |
| `UICulture` | Preferred display language | `en-US` | The language of text the server writes itself: activity log entries, task names, "Chapter N" chapter names, stream titles. The web client's own language is each user's choice. |
| `QuickConnectAvailable` | Enable Quick Connect on this server | `true` | Lets apps sign in with a code entered by a signed-in user. |
| `LibraryScanFanoutConcurrency` | Parallel library scan tasks limit | `0` (one per CPU thread) | How many files a scan works on at once. Lower it if scans slow down playback on a weak machine. |
| `ParallelImageEncodingLimit` | Parallel image encoding limit | `0` (one per CPU) | How many images are resized at once. **Restart.** |

### Metadata and display (Dashboard → Libraries → Metadata / Display)

| Key | Dashboard | Default | What it does |
|---|---|---|---|
| `PreferredMetadataLanguage` | Metadata → Language | `en` | The fallback language for libraries that set none. |
| `MetadataCountryCode` | Metadata → Country/Region | `US` | Which country's rating system parental ratings are read in. |
| `EnableFolderView` | Display a folder view to show plain media folders | `false` | Adds a *Folders* view of the media folders as they are. |
| `DisplaySpecialsWithinSeasons` | Display specials within seasons they aired in | `true` | Places specials among a season's episodes. |
| `EnableGroupingMoviesIntoCollections` | Group movies into collections | `false` | Movie lists show a collection in place of its movies. |
| `EnableGroupingShowsIntoCollections` | Group shows into collections | `false` | The same, for shows. |
| `EnableExternalContentInSuggestions` | Enable external content in suggestions | `true` | Trailers are mixed into suggestions and "more like this". |
| `SortRemoveWords` | file only | `["the", "a", "an"]` | Leading words left out when sorting by name. |
| `SortRemoveCharacters` | file only | `, & - { } '` | Characters left out when sorting. |
| `SortReplaceCharacters` | file only | `. + %` | Characters read as a space when sorting. |
| `DummyChapterDuration` | file only | `0` (off) | Seconds between made-up chapters for videos without chapters. |
| `ChapterImageResolution` | file only | `MatchSource` | The largest size of chapter thumbnails (`P144` … `P2160`). |

### Resume and streaming (Dashboard → Playback → Resume / Streaming)

| Key | Dashboard | Default | What it does |
|---|---|---|---|
| `MinResumePct` | Minimum resume percentage | `5` | Stopping before this point counts as not started. |
| `MaxResumePct` | Maximum resume percentage | `90` | Stopping after this point counts as watched. |
| `MinResumeDurationSeconds` | Minimum resume duration | `300` | Shorter videos never get a resume point. |
| `MinAudiobookResume`, `MaxAudiobookResume` | Audiobook resume minutes | `5`, `5` | The same, for audiobooks, in minutes. |
| `RemoteClientBitrateLimit` | Internet streaming bitrate limit (Mbps) | `0` (none) | A bitrate cap for apps outside your network, unless the user has a limit of their own. The file holds bits per second. |

### Trickplay (Dashboard → Playback → Trickplay)

Trickplay images are the thumbnails shown while seeking. Foxden makes them from keyframes, on the GPU when there is one. Whether a library gets them is a library option. Where they are kept is set in `storage.toml`.

| Key (`[TrickplayOptions]`) | Dashboard | Default | What it does |
|---|---|---|---|
| `WidthResolutions` | Width Resolutions | `[320]` | Thumbnail widths; one set is made for each. |
| `Interval` | Image Interval | `10000` | Milliseconds between thumbnails (at least 1000). |
| `TileWidth`, `TileHeight` | Tile Width / Tile Height | `10`, `10` | Thumbnails per row and rows per sheet. |
| `JpegQuality` | JPEG Quality | `90` | JPEG quality, 1 to 100. |

`Qscale`, `ProcessThreads`, `ProcessPriority`, `ScanBehavior`, `EnableHwAcceleration`, `EnableHwEncoding` and `EnableKeyFrameOnlyExtraction` have no effect. Background work always runs at low priority, and the GPU is used whenever there is one.

### Logs, sessions and security (mostly file only)

| Key | Dashboard | Default | What it does |
|---|---|---|---|
| `EnableSlowResponseWarning`, `SlowResponseThresholdMs` | Logs page | `true`, `500` | Logs requests slower than this, at debug level. |
| `LogFileRetentionDays` | file only | `3` | Days log files are kept. Older logs go into a compressed archive (see `LogArchive` below). |
| `ActivityLogRetentionDays` | file only | `30` | Days activity entries are kept by the *Clean Activity Log* task. |
| `AllowClientLogUpload` | file only | `true` | Whether apps may upload their log files. |
| `InactiveSessionThreshold` | file only | `0` (off) | Minutes a paused session may stay paused before it is stopped. |
| `LibraryMonitorDelay` | file only | `60` | Seconds of quiet after a file change before real-time monitoring rescans. |
| `LibraryUpdateDuration` | file only | `30` | Seconds of quiet before apps are told the library changed. |
| `EnableLegacyAuthorization` | file only | `true` | Accepts older ways of sending credentials (`X-Emby-Token`, `api_key=` in the address, …). Turning it off can break older apps. |
| `CorsHosts` | file only | `["*"]` | Which web origins browsers may call Foxden from. |
| `PathSubstitutions` | file only | none | Rewrites file paths in what apps see (`From` → `To`), for apps that open files over a network share. |
| `CastReceiverApplications` | file only | none | Chromecast receiver apps offered to apps. |
| `EnableCaseSensitiveItemIds`, `EnableNormalizedItemByNameIds` | file only | `true` | How item ids are made from paths. **Leave them alone:** changing them changes every id, which breaks watched state and links. |

**Wrong passwords** slow down further tries (Jellyfin has no such limit, only the per-user lockout). From one address: after 3 failures, waits of 1, 2, 4 … seconds, up to 60. At one account, from any address: after 10 failures, up to 10 seconds, so its owner can still get in. Failures are forgotten 15 minutes after the last one. Nothing here is configurable.

Not to edit by hand: `IsStartupWizardCompleted` and the `PreviousVersion` keys. They have no effect: `CacheSize`, `EnableMetrics`, `ImageExtractionTimeoutMs`, `ImageSavingConvention`, `SaveMetadataHidden`, `LibraryMetadataRefreshConcurrency`, `PluginRepositories` (Foxden's plugins register themselves), and the Live TV keys.

## network.toml

**Dashboard → Networking.** Foxden speaks plain HTTP. For HTTPS, see [Installation](Installation#5-put-a-reverse-proxy-in-front).

| Key | Dashboard | Default | What it does |
|---|---|---|---|
| `InternalHttpPort` | Local HTTP port number | `8096` | The port Foxden listens on, on every interface, unless `--bind` is given. **Restart.** |
| `BaseUrl` | Base URL | empty | A path prefix to serve under, e.g. `/foxden`. It matches whole path segments: with `/foxden`, `/foxdenx/…` is not served. |
| `KnownProxies` | Known proxies | empty | Reverse proxies whose `X-Forwarded-*` headers are trusted. **Needed for a proxy on another machine or in a Docker network.** A proxy on the same machine (Unix socket or loopback) is trusted without it. |
| `LocalNetworkSubnets` | LAN networks | empty (loopback and private address ranges) | What counts as your local network, for remote access rules and the internet bitrate limit. Entries starting with `!` are excluded. |
| `LocalNetworkAddresses` | Bind to local network address | empty | Which of the machine's addresses are given to apps. Does **not** change where Foxden listens. |
| `EnableRemoteAccess` | Allow remote connections to this server | `true` | Off: requests from outside the local network are refused. |
| `RemoteIPFilter`, `IsRemoteIPFilterBlacklist` | Remote IP address filter, and its mode | empty, allow-list | Allow only the listed addresses from outside, or block them. |
| `EnableIPv4`, `EnableIPv6` | Enable IPv4 / IPv6 | `true`, `false` | Which address families count in network checks and the addresses given to apps. Listening is not affected. |
| `AutoDiscovery` | Enable Auto Discovery | `true` | Answers apps looking for servers on the local network (UDP port 7359). **Restart.** |
| `PublishedServerUriBySubnet` | Published Server URIs | empty | The address to give apps, per subnet: `192.168.1.0/24=http://192.168.1.10:8096`, or `all=https://media.example.com`. |
| `EnablePublishedServerUriByRequest` | file only | `false` | Gives each app the address its request came in by. Handy behind a reverse proxy. |
| `IgnoreVirtualInterfaces`, `VirtualInterfaceNames` | file only | `true`, `["veth"]` | Leaves virtual interfaces (containers) out of the addresses given to apps. |

## encoding.toml

**Dashboard → Playback → Transcoding.** Read for each job, so changes apply to the next playback.

Foxden transcodes on the GPU through Vulkan Video when it finds a usable GPU, and otherwise in jellyfin-ffmpeg. Keys marked *(ffmpeg)* affect only jobs that run in ffmpeg. The GPU encodes by bitrate.

| Key | Dashboard | Default | What it does |
|---|---|---|---|
| `AllowHevcEncoding` | Allow encoding in HEVC format | `false` | May transcode to HEVC for apps that play it. |
| `AllowAv1Encoding` | Allow encoding in AV1 format | `false` | May transcode to AV1 for apps that play it. |
| `EnableThrottling`, `ThrottleDelaySeconds` | Throttle Transcodes / Throttle after | `false`, `180` | Pauses a transcode that is this many seconds ahead of playback. |
| `EnableSegmentDeletion`, `SegmentKeepSeconds` | Delete segments / Time to keep segments | `false`, `720` | Deletes played segments older than this many seconds. |
| `DownMixStereoAlgorithm` | Stereo Downmix Algorithm | `Dave750` | How surround audio is mixed to stereo: `None`, `Dave750`, `NightmodeDialogue`, `Rfc7845`, `Ac4`. Jellyfin's default is `None`. |
| `DownMixAudioBoost` | Audio boost when downmixing | `2` | Volume boost when mixing to stereo. |
| `EnableAudioVbr` | Enable VBR audio encoding | `false` | Variable bitrate for encoded audio. |
| `TonemappingAlgorithm` | Tone mapping algorithm | `bt2390` | How HDR is turned into SDR (GPU and ffmpeg). |
| `TonemappingRange`, `TonemappingDesat`, `TonemappingPeak`, `TonemappingParam` | Tone mapping range, desat, peak, param | `auto`, `0`, `100`, `0` | Fine-tuning of tone mapping *(ffmpeg)*. |
| `EncoderPreset` | Encoding preset | `auto` | A fixed x264/x265 preset *(ffmpeg)*. With `auto`, Foxden picks one for the machine (see `AdaptiveEncoderPreset` below). |
| `H264Crf`, `H265Crf` | H.264 / H.265 encoding CRF | `23`, `28` | Quality of software encodes *(ffmpeg)*. Lower is better and larger. |
| `EncodingThreadCount` | Transcoding thread count | `-1` (auto) | ffmpeg's thread count *(ffmpeg)*. |
| `DeinterlaceMethod`, `DeinterlaceDoubleRate` | Deinterlacing method / Double the frame rate | `yadif`, `false` | Deinterlacing *(ffmpeg)*. |
| `MaxMuxingQueueSize` | Max muxing queue size | `2048` | *(ffmpeg)* |
| `FallbackFontPath`, `EnableFallbackFont` | Fallback font folder path / Enable fallback fonts | empty, `false` | Fonts offered to apps for drawing subtitles. |
| `TranscodingTempPath` | file only | `<cachedir>/transcodes` | The transcode folder. **Restart**: the sandbox makes it writable only at a fresh start. Every file in it is deleted at each start, so it must be a folder of its own: Foxden refuses one that overlaps a library folder or holds its own data, config, cache or log folders: it never empties such a folder and transcodes into `<cachedir>/transcodes` instead until the setting names a folder of its own. |
| `EncoderAppPath` | file only | empty | The ffmpeg to use when `--ffmpeg` / `JELLYFIN_FFMPEG` is not given. Read at start only. |

`EnableTonemapping` (always on), `EnableSubtitleExtraction` (embedded text subtitles are always extracted after scans), and all of Jellyfin's hardware acceleration keys (`HardwareAccelerationType`, `VaapiDevice`, `QsvDevice`, `HardwareDecodingCodecs`, the `EnableDecodingColorDepth…`, `…Nvdec…`, `…Vpp…` and `…LowPower…` keys) have no effect.

## transcoding.toml (Foxden)

**File only, with no dashboard page. Restart after any change.**

| Key | Default | What it does |
|---|---|---|
| `IntelVulkanVideo` | `false` | **Intel GPUs:** turns on Mesa ANV's Vulkan Video (it sets `ANV_DEBUG=video-decode,video-encode` at start), which GPU transcoding needs on Intel. The start-up log suggests it when an Intel GPU shows no video support. AMD and NVIDIA don't need it. |
| `FallbackPolicy` | `"Ffmpeg"` | What happens to jobs Foxden can't do itself (on the GPU or natively): `"Ffmpeg"` runs them in jellyfin-ffmpeg; `"Fail"` refuses them, even with ffmpeg installed. |
| `AdaptiveEncoderPreset` | `true` | Software x264/x265 encodes use the slowest (best) preset this machine has kept fast enough under similar load, learned per resolution and codec. A fixed `EncoderPreset` in `encoding.toml` wins. Turning this off also turns off the next three. |
| `AdaptivePresetMargin` | `2.0` | How many times faster than real time a preset must run (at least 1.2). |
| `AdaptivePresetDuringPlayback` | `true` | Lets a playback's encode step to a faster or slower preset as it goes. |
| `AdaptivePresetHoldSeconds` | `60` | Seconds a preset runs before a slower one is tried. |
| `SegmentParallelWorkers` | `0` (auto) | How many ffmpeg processes encode one playback side by side, each on its own chunk. `0` is automatic, `1` turns it off, and a higher number is a fixed count. |
| `SegmentParallelCoresPerWorker` | `8` | CPU cores per automatic worker. Lower it (towards 1) for faster encodes on a server with one or two viewers; keep it high on a busy one. |
| `SegmentParallelMaxWorkers` | `4` | The most automatic workers for one playback. |
| `SegmentParallelChunkSeconds` | `60` | Seconds of video in each worker's chunk. |

Example:

```toml
# transcoding.toml
IntelVulkanVideo = true
SegmentParallelCoresPerWorker = 4
```

## storage.toml (Foxden)

**Dashboard → Playback → Storage.**

| Key | Default | What it does |
|---|---|---|
| `TrickplayPath` | `<datadir>/data/trickplay` | Where trickplay images are kept. It must be an absolute path outside every library folder. **Restart:** at the next start the folder is made writable and existing images are moved there in the background, without being made again. |

## branding.toml

**Dashboard → Branding.**

| Key | Dashboard | Default | What it does |
|---|---|---|---|
| `LoginDisclaimer` | Login disclaimer | none | Text shown under the sign-in form (Markdown). |
| `CustomCss` | Custom CSS code | none | CSS added to every page of the web client, and offered to Jellyfin apps. |
| `SplashscreenEnabled` | Enable the splash screen image | `false` | Shows a splash screen in apps that support one (TV apps). Upload an image, or use the one Foxden draws from your library's posters. |

## extensions.toml (Foxden)

Switches for Foxden's additions to Jellyfin. Every one is on by default. Turning one off makes Foxden behave like Jellyfin in that area. **File only, with no dashboard page. Restart after any change.**

| Key | What it does when on |
|---|---|
| `CompatibleAudioTrack` | When the default audio track would need transcoding, picks another track of the same language that plays directly. |
| `VideoCopy` | When only the audio needs transcoding, keeps the video as it is. |
| `PeakBitrate` | Checks bitrate limits against the peak bitrate measured at scan time, not only the average. |
| `SafeRetry` | A device that fails to play something remembers that, and gets the safer choice for similar media from then on. |
| `DecisionRecords` | Keeps a record of why each playback was transcoded, for the dashboard. |
| `DeviceOverrides` | Lets administrators set playback overrides per device. |
| `StereoDownmix` | Lets users have audio mixed to stereo on the server, per device. |
| `HiddenResumeItems` | Lets users remove a series or video from Continue Watching and Next Up until they play it again. |
| `LibraryTrackDefaults` | Users' audio and subtitle language defaults per library. |
| `Equalizer` | Users' parametric equalizer profiles. |
| `PlayedByEndCredits` | A video stopped during its end credits counts as watched. |
| `ChapterSegments` | Finds intros, credits, recaps and previews from chapter names. |
| `AudioSegments` | Finds intros and credits by comparing the audio of a season's episodes (the *Media Segment Scan* task). |
| `UnmatchedReport` | A report of movies and series without provider ids, for the dashboard. |
| `LogArchive` | Old logs are compressed into `archive.log.zst` in the log folder instead of being deleted, and stay readable in the dashboard. |
| `LogArchiveMaxMegabytes` | The archive's size limit in MiB; the oldest logs go first. Default `0`, no limit. |

Example:

```toml
# extensions.toml: behave like Jellyfin for skipping and the resume rows
AudioSegments = false
HiddenResumeItems = false
```

## Smaller Foxden files

These are read each time they are needed, so dashboard changes apply right away.

| File | Key | Dashboard | Default | What it does |
|---|---|---|---|---|
| `streaming.toml` | `MaxStreamsPerUser` | Playback → Stream limits → Streams per user | `5` | How many transcodes or remuxes one user may run at once. Direct play doesn't count; `0` means no limit. |
| `library.toml` | `DiscFolders` | Libraries → Display → Albums | `true` | Numbers album discs by their `Disc 1`/`CD 1` folders when the tags don't tell the discs apart. |
| `syncplay.toml` | `WaitForEveryone` | none | `false` | On: a SyncPlay group pauses while a member buffers or joins (Jellyfin's way). Off: the group plays on, and that member catches up alone. |
| `rustpiped.toml` | `Address` | Subscriptions | empty | The rustpiped instance users link their accounts to for YouTube and Twitch subscriptions. |
| `denkeeper.toml` | `Address`, `ApiKey` | Denkeeper | empty | The Denkeeper instance the player asks about missing episodes, and its limited API key. The dashboard never shows the key again: leave it empty there to keep it. The file holds the key in plain text, so keep it readable by the server's user only. |

Jellyfin's `metadata.toml`, `xbmcmetadata.toml`, `subtitles.toml`, `livetv.toml` and `database.toml` are kept for Jellyfin apps. Foxden doesn't use them.
