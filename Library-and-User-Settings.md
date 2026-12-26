# Library and User Settings

This page covers four areas:

- the settings of each library;
- what an administrator sets for each user;
- each user's own settings;
- the other dashboard pages and the scheduled tasks.

Server-wide settings (networking, transcoding, storage, branding) are on [Server Settings](Server-Settings).

Foxden keeps Jellyfin's settings so Jellyfin apps work unchanged. Some of them do nothing in Foxden, because the feature behind them is left out on purpose: online metadata, Live TV, books, photos, and writing into media folders. Those are listed separately at the end of each section. Settings marked **Foxden** don't exist in Jellyfin.

- [Libraries](#libraries)
- [Users (administrator)](#users-administrator)
- [Each user's own settings](#each-users-own-settings)
- [Other dashboard pages](#other-dashboard-pages)
- [Scheduled tasks](#scheduled-tasks)

## Libraries

**Dashboard → Libraries.** Add a library with **Add Media Library**: choose a content type, a name (or leave it empty to use the folder's name) and a folder. Foxden scans it straight away. Click a library's name to manage its folders and options.

- **Scan All Libraries** and **Scan** (per library) look for new, changed and removed files and read changed NFO files again.
- **Remove** takes the library and its items out of Foxden. **No files are deleted**: Foxden never writes into media folders.
- Lay out the folders as Sonarr, Radarr and Lidarr do; see [Media and Metadata](Media-and-Metadata).

### Content types

The type is fixed when the library is made. It decides how folders are read and which options are shown.

| Type | For |
|---|---|
| Movies | Movie folders as Radarr makes them |
| Shows | Series, seasons and episodes as Sonarr makes them |
| Music | Albums and artists, read from tags (Lidarr) |
| Music Videos | Music videos, titled from their file names |
| Videos | Plain videos ("home videos") |
| Mixed Movies and Shows | Folders with a `tvshow.nfo` or season folders become series; the rest are movies |

Books and photos are not offered. A books library made by another app, or imported from Jellyfin, stays empty. Collections and playlists are made by Foxden itself.

### Library options

New libraries start with the defaults below. Libraries imported from Jellyfin keep their options.

**Every library**

| Setting | Default | What it does |
|---|---|---|
| Enable real time monitoring | Off | Watches the folders, so new and changed files appear without waiting for the next scheduled scan (after the delay set in [Server Settings](Server-Settings), 60 seconds by default). Only the libraries whose folders changed are scanned. |
| Preferred download language | the server's | Only used to group series. Foxden downloads no metadata, so it changes no titles or plots. |

**Movies and Shows**

| Setting | Default | What it does |
|---|---|---|
| Automatically add to collection (Movies) | Off | When two or more movies name the same collection (NFO `<set>`), Foxden makes the collection and adds them. |
| Prefer embedded titles over filenames | Off | The title tag inside the video names the item when no NFO gives one. |
| Prefer embedded titles over filenames for extras | Off | The same, for trailers, featurettes and other extras. |
| Prefer embedded episode information over filenames (Shows) | Off | Season and episode numbers from the file's tags win over the file name. |
| Disable different types of embedded subtitles | Allow All | Which subtitle tracks inside the videos are offered: all, text only, image only, or none. Applies when items are scanned or refreshed again. |
| Special season display name (Shows) | Specials | The name of season 0. |
| Automatically merge series that are spread across multiple folders (Shows) | On | A series found in several folders of the library is shown once. |

**Music**

| Setting | Default | What it does |
|---|---|---|
| Prefer ARTISTS tag if available | Off | Reads the ARTISTS tag (several artists) instead of ARTIST. |
| Use custom tag delimiter | Off | Splits artist and genre tags at the characters below. |
| Custom Tag Delimiter | `/` `\|` `;` `\` | The characters to split at. |
| Delimiter Whitelist | empty | Names that contain a delimiter but must stay whole (an artist like "AC/DC"). |
| Lyric downloaders: LrcLib Lyrics | Off | Lets the *Download missing lyrics* task look up this library's tracks at [LRCLIB](https://lrclib.net). Off by default because it sends track names to an outside service. |

**Options that Foxden's web client has no switch for yet.** These options work, but only libraries imported from Jellyfin, or apps that send library options through the API, can turn them on:

| Option | Default | What it does |
|---|---|---|
| Trickplay image extraction (and during the library scan) | Off | Seek-preview images. They are kept in the server's trickplay folder (Dashboard → Storage), never beside the media. Sets found beside the media (made by Jellyfin) are copied in. |
| Chapter image extraction (and during the library scan) | Off | Chapter thumbnails. |
| Audio normalization (LUFS scan) | Off | Measures each track's loudness for even playback volume. |
| Automatic refresh interval | never | Refreshes items whose metadata is older than this many days. |
| Media segment providers | both on | Lets you switch off, for this library, either way of finding intros and credits: chapter names, or Foxden's comparison of a season's audio. |
| Screen grabber, per item type | on | Whether a frame from the video may be used as the poster when there is no artwork. |
| Enabled | On | A disabled library is left out of the library list. |

**No effect in Foxden:**

- the per-library *Country/Region* (parental ratings use the server's country, below);
- saving artwork, NFO files, subtitles or lyrics into the media folders;
- subtitle downloaders and their options;
- metadata and image fetchers other than the screen grabber;
- disabled local metadata readers and the media segment provider order;
- photos;
- internet providers.

### Server-wide library settings

**Dashboard → Libraries → Metadata**

| Setting | Default | What it does |
|---|---|---|
| Preferred Metadata Language | English | The fallback for libraries without their own language (series grouping). |
| Country/Region | United States | Which country's rating system parental ratings are read in. This decides what parental control compares. |

**Dashboard → Libraries → Display**

| Setting | Default | What it does |
|---|---|---|
| Display a folder view to show plain media folders | Off | Gives every user a *Folders* view that browses the media folders as they are. |
| Display specials within seasons they aired in | On | Places specials in the season they aired in (episode lists, Next Up). |
| Group movies into collections | Off | Movies in a collection appear as that one collection in movie lists. |
| Group shows into collections | Off | The same, for shows. |
| Enable external content in suggestions | On | Includes trailers in suggestions and similar items. |
| Number discs by their folders when the tags do not (**Foxden**) | On | Albums with `Disc 1`/`CD 1` folders whose tags don't tell the discs apart are numbered by folder. Well-tagged albums are not changed. |

## Users (administrator)

**Dashboard → Users.** **Add User** asks for a name, a password and the libraries the user may see. Each user has five tabs: Profile, Access, Parental Control, Password and Sign-in.

### Profile

| Setting | Default | What it does |
|---|---|---|
| Allow remote connections to this server | On | Off: the user can't sign in or use the server from outside the local network. |
| Allow this user to manage the server | Off | Makes the user an administrator. The last administrator can't lose this. |
| Allow this user to manage collections | Off | May create and edit collections. |
| Allow this user to edit subtitles | Off | May upload, edit and delete subtitles. The edits are stored by Foxden, not in the media folders. |
| SyncPlay access | Create and join groups | Who may start or join watch-together groups. |
| Allow media playback | On | Off: the user can't play anything. The apps hide their play buttons, and Foxden also refuses the user's streams and direct file requests (Jellyfin only hides the buttons). |
| Allow audio playback that requires transcoding | On | Off: Foxden won't convert audio for this user. |
| Allow video playback that requires transcoding | On | Off: Foxden won't re-encode video for this user. |
| Allow video playback that requires conversion without re-encoding | On | Off: no remuxing (changing only the container). |
| Internet streaming bitrate limit (Mbps) | empty | Caps the bitrate for this user outside the local network. Empty uses the server-wide limit. |
| Allow remote control of other users | Off | May see and control other users' sessions. |
| Allow remote control of shared devices | On | May control devices that have no signed-in user. |
| Allow media downloads | On | Off: downloads are refused. |
| Disable this user | Off | Refuses sign-in. The last enabled user can't be disabled. |
| Hide this user from login screens | On | Leaves the user off the sign-in page's list. Users who are not administrators see neither hidden nor disabled users in user lists. |
| Failed login tries before user is locked out | empty | After this many wrong passwords the user is disabled (0 means 3; -1 means never). **Foxden:** administrators are never locked out. |
| Maximum number of simultaneous user sessions | 0 (no limit) | Refuses further sign-ins while the user has this many sessions. Apart from this, Foxden keeps at most 32 sessions per user: a new one ends the least recently active session that has no open connection. |
| Allow media deletion from | none | Where the user may delete items. Only collections and playlists can be deleted, sandboxed or not; deleting a collection also needs "Allow collection management". Delete media through your \*arr manager. |

**Sign-in throttle (Foxden).** After failed sign-ins, Foxden makes the address wait: three free tries, then 1, 2, 4 seconds and so on, up to a minute. Each account also slows down after ten failures from anywhere, by up to 10 seconds, but never for devices on your local network or for an address that signed in to that account in the last 30 days (a password change ends that, except for the device that made it), so strangers guessing at an account cannot lock its owner out. User names longer than 1024 bytes are treated as wrong names. While an address waits, the sign-in and forgot-password pages say "Too many attempts from this device. Wait a few minutes and try again."

*Force transcoding of remote media sources* has no effect (there is no Live TV).

### Access

| Setting | Default | What it does |
|---|---|---|
| Library Access | all libraries | The user sees only the ticked libraries, everywhere: lists, search, home, playback. |
| Device Access | all devices | Sign-in from a device that isn't ticked is refused (administrators are exempt). |

### Parental Control

| Setting | Default | What it does |
|---|---|---|
| Maximum allowed parental rating | no limit | Hides items rated above it, in the server's country system. |
| Block items with no or unrecognized rating information | none | Hides unrated items of the ticked kinds (movies, shows, music, trailers, channels). |
| Allow items with tags | empty | When set, only items or series carrying one of these tags are shown. |
| Block items with tags | empty | Hides items or series carrying one of these tags. |
| Access Schedule | any time | Outside the scheduled days and hours, sign-in and requests are refused (administrators are exempt). |

### Password and Sign-in

- **Password** sets or clears the user's own password. It is hidden for users who sign in through a provider.
- **Sign-in (Foxden)** links the user to an LDAP directory or an OpenID Connect identity, or unlinks them. See [docs/sign-in.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/sign-in.md).

### Streams per user (Foxden)

**Dashboard → Stream limits.** How many videos or songs Foxden may transcode or remux for one user at a time. The default is 5, and 0 means no limit. Direct play doesn't count.

## Each user's own settings

**User menu → Settings.** Settings marked "account" follow the user to every browser and app. Those marked "browser" are kept in this browser only, as in jellyfin-web.

### Display

| Setting | Default | Kept | What it does |
|---|---|---|---|
| Hide spoilers (**Foxden**) | Off | account | Blurs the pictures of episodes you haven't started and folds away their descriptions. |
| Library page size | 100 | account | Items per library page; 0 shows everything on one page. |
| Theme songs / Theme videos | Off | account | Plays a title's theme song, or its theme video as the backdrop, on its page. |
| Display missing episodes within seasons | Off | account | Lists episodes that aren't in the library. |
| Square music covers (**Foxden**) | On | account | Shows albums, tracks and artists as square cards. |
| Max days in 'Next Up' | 365 | account | How long an unfinished series stays in Next Up. |
| Enable Rewatching in Next Up | Off | account | Next Up also offers series you have finished. |
| Use episode images in 'Next Up' and 'Continue Watching' | Off | account | Episode stills instead of series artwork. |
| Details Banner | On | account | The large backdrop on item pages. |
| Display language | Auto | browser | The web client's language. |
| Screensaver, Screensaver Time, Backdrop Screensaver Interval | None, 180 s, 5 s | browser | A screensaver when idle. |
| Disable server-provided custom CSS / Custom CSS | Off / empty | browser | Ignore the administrator's CSS, or add your own. |

### Home screen

| Setting | Default | Kept | What it does |
|---|---|---|---|
| Sections (tick and drag to order) | My Media, Continue Watching, Continue Listening, Next Up, Recently Added | account | Which rows the home page shows, in which order. |
| Show Continue Watching and Next Up as one row (**Foxden**) | Off | account | One row: what you are in the middle of first, then next episodes. |
| Hide watched content from 'Recently Added Media' | On | account | Leaves watched items out of the Recently Added rows. |
| Library order and where each library appears | all shown | account | Order of the libraries, and whether each appears on the home page and in its rows. |

### Playback

| Setting | Default | Kept | What it does |
|---|---|---|---|
| Preferred audio language | Any | account | Chooses the audio track by language. |
| Play default audio track regardless of language | On | account | The file's default track wins over the language. |
| Set audio / subtitle track based on previous item | On | account | Keeps your track choices for the next episode. |
| Play next episode automatically | **Off** | account | Starts the next episode by itself. Off for new users in Foxden (on in Jellyfin); the next episode is offered instead. |
| Show next video info during playback | On | account | The "Up next" card near the end. |
| Skip forward / back length | 30 s / 10 s | account | The skip buttons' and keys' steps. |
| Per-library audio language (**Foxden**) | as above | account | A library's own audio language, used before your general one, in every app. |
| Maximum Allowed Audio Channels | Auto | browser | Caps channels (mono, stereo, 5.1, 7.1). |
| Audio Normalization | Track gain | browser | Evens out loudness, by track or by album. |
| Home network / Internet quality | Auto | browser | The highest bitrate asked for. |
| Maximum Allowed Video Transcoding Resolution | Auto | browser | Caps the resolution of transcodes. |
| Preferred transcode video / audio codec | Auto | browser | The codec Foxden should transcode to. |

### Subtitles

| Setting | Default | Kept | What it does |
|---|---|---|---|
| Preferred subtitle language | Any | account | Chooses the subtitle track by language. |
| Subtitle mode | Default | account | When subtitles turn on by themselves: Default, Smart, Only forced, Always, None. |
| Per-library subtitle language and mode (**Foxden**) | as above | account | A library's own choice (for example "Always, Japanese" for anime), used before your general one, in every app. |
| Burn subtitles | Auto | browser | When Foxden draws subtitles into the video instead of the player. |
| Always burn in subtitle when transcoding | Off | browser | Burns in whenever the video is transcoded anyway. |
| Text size, font, weight, colours, drop shadow, position | Normal | browser | The look of text subtitles. ASS subtitles keep their own styling and are drawn by Foxden's renderer. |

### Equalizer (Foxden)

Parametric equalizer profiles for the music and video players, to correct headphones or speakers. Import AutoEQ's `ParametricEq.txt` or build bands yourself (peak, shelf, low and high pass, with a preamp). Profiles are kept on the server; each device chooses which one it uses.

### Sign-in (Foxden)

Link your account to an OpenID Connect provider the administrator has set up, to sign in with it as well as with your password.

### Quick Connect

Enter the code another app shows to sign that app in as you. This is how people who sign in only through OpenID Connect get into other apps. The administrator turns Quick Connect on in Dashboard → General.

### Subscriptions (Foxden)

Paste a [rustpiped](https://github.com/lordkitsuna/Foxden/blob/main/docs/decisions/0010-remote-channels-via-rustpiped.md) API key to get a private Subscriptions library of the YouTube and Twitch channels you follow there. The administrator sets the rustpiped address first (Dashboard → Subscriptions). This is still in progress.

## Other dashboard pages

| Page | What it is for |
|---|---|
| Dashboard | Server name and version; scan all libraries, restart, shut down; running tasks; active devices; recent activity and alerts; free space in the server's folders. |
| Scheduled Tasks | Every task with its last run. Start and stop tasks, and change when they run. See below. |
| Activity | The activity log: sign-ins, playback, changes. |
| Logs | The server's log files. Old logs are compressed into an archive rather than deleted. |
| Devices | Signed-in devices with their app, last user and last activity. Rename one, or sign it out. |
| API Keys | Keys for other programs (plugins, scripts): create and revoke. |
| Webhooks (**Foxden**) | Sends every server event, or chosen ones, as signed JSON to an address. See [docs/plugins.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/plugins.md). |
| Sign-in providers (**Foxden**) | LDAP directories and OpenID Connect providers, with groups for access and for administrators. See [docs/sign-in.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/sign-in.md). |
| Plugins | Plugins are separate programs that register themselves with an API key; nothing is installed from here. See each one's info, change its settings, turn it on or off, or remove it. |
| Backups | Make a backup (always the database; optionally metadata and subtitles) or restore one at the next start. Foxden's own format: Jellyfin backups can't be restored here (use `foxden import`). |
| Denkeeper (**Foxden**) | The address of a [Denkeeper](https://github.com/lordkitsuna/Denkeeper) instance and a limited API key made in Denkeeper (Settings → General). When the next episode skips a number, the player asks Denkeeper what the gap is: missing, not scanned yet or not wanted stops autoplay and says so; not aired yet plays on. Administrators get a "Search for it" button on the Up next card. Leave the address empty to turn it off. See [ADR 0081](https://github.com/lordkitsuna/Foxden/blob/main/docs/decisions/0081-denkeeper-connection.md). |
| Storage (**Foxden**) | Where trickplay (seek-preview) images are kept. Applies after a restart; existing images are moved. |
| Branding | Login disclaimer, custom CSS, splash screen. |

## Scheduled tasks

| Task | Runs | What it does |
|---|---|---|
| Scan Media Library | every 12 hours | Scans all libraries for new, changed and removed files. |
| Media Segment Scan | every 12 hours | Finds intros and credits by comparing the audio of a season's episodes. |
| Generate Trickplay Images | daily at 03:00 | Seek-preview images, for libraries with trickplay on. |
| Extract Chapter Images | daily at 02:00 | Chapter thumbnails, for libraries with chapter images on. |
| Audio Normalization | every 24 hours | Measures the loudness of tracks, for libraries with it on. |
| Download missing lyrics | every 24 hours | Fetches lyrics from LRCLIB, for libraries that tick it. |
| Clean Transcode Directory | at start and every 24 hours | Deletes leftover transcode files. |
| Clean Cache Directory | every 24 hours | Deletes cache files no longer needed. |
| Clean Log Directory | every 24 hours | Archives logs older than the retention period. |
| User data cleanup task | every 24 hours | Removes watched state and favourites of items gone for 90 days. |
| Clean Activity Log | on demand | Deletes activity entries older than the retention period (30 days by default). |
| Migrate Trickplay Image Location | on demand | Moves trickplay images after their storage setting changed. |
| Sync rustpiped subscriptions (**Foxden**) | every 15 minutes | Brings followed channels and new videos into users' Subscriptions libraries. |
| Check rustpiped live broadcasts (**Foxden**) | every 2 minutes | Adds live broadcasts and removes ended ones. |
