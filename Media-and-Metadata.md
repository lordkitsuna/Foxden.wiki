# Media and Metadata

How to lay out your media for Foxden: the folders, file names, NFO files, artwork, subtitles and music tags it reads. In short, let Sonarr, Radarr and Lidarr organise your files with their Kodi metadata turned on, and Foxden reads what they write.

**Contents:** [How Foxden gets its metadata](#1-how-foxden-gets-its-metadata) · [Libraries](#2-libraries) · [Movies](#3-movies) · [TV shows](#4-tv-shows) · [NFO files](#5-nfo-files) · [Artwork](#6-artwork) · [Subtitles and extra audio](#7-subtitles-and-extra-audio-tracks) · [Extras and theme media](#8-extras-and-theme-media) · [Music](#9-music) · [Home videos and music videos](#10-home-videos-and-music-videos) · [Leaving files out](#11-leaving-files-out) · [What Foxden keeps itself](#12-what-foxden-keeps-itself) · [Checklist](#13-checklist)

## 1. How Foxden gets its metadata

Foxden expects a library that an \*arr manager keeps (Sonarr for shows, Radarr for movies, Lidarr for music) and reads what those programs write next to the media. It does not look anything up online.

### Where each kind of information comes from

| Information | Read from |
|---|---|
| Titles, plots, dates, ratings, people, ids | Kodi-style **NFO files** (XML) next to the video, such as `tvshow.nfo`, `movie.nfo`, or an NFO with the video's name |
| Posters, backdrops, logos and other art | **Image files** in the folder (`poster.jpg`, `fanart.jpg` …), then images named in the NFO, then pictures embedded in the file |
| Music: titles, artists, albums, numbers | The **tags** inside the audio files (ID3, Vorbis comments, MP4 atoms …) |
| Running time, streams, chapters | The **media file itself**, probed by Foxden |
| Anything else that is missing | The **folder and file names**, such as `Title (2019)` or `S01E02` |

### Three rules worth knowing first

- **An NFO always beats a file name.** Names are only a fallback for files without an NFO. Matching a title to the right movie or show is the \*arr manager's job; Foxden has no "Identify" and no online metadata providers.
- **Your media folders are read-only to Foxden.** It never writes, renames or deletes anything in them. Artwork you upload, subtitles you download and fields you edit are all kept in Foxden's own folders and database (section 12). To delete media, delete it in the \*arr manager; Foxden then drops the item.
- **One title, one main file.** A movie or episode can have other versions beside its main file (a 4K copy, a dub), named as Denkeeper names them (section 3, "Versions"). Multi-part files (`cd1`, `part2`) are not joined: each is its own item.

> **Setting up the \*arr side.** In Sonarr and Radarr, turn on the *Kodi (XBMC) / Emby* metadata writer (Settings → Metadata) with metadata and images. In Lidarr, make sure your files are tagged (album, album artist, track and disc numbers). Lidarr's Kodi metadata writer adds `artist.nfo`, `album.nfo` and artwork, which Foxden also reads.

### When changes show up

A library scan picks up new, changed and removed files. An NFO is read again when it has been modified since the item's last refresh, so if you edit one by hand, the next scan uses it. A field you have edited and locked in Foxden is never overwritten by the NFO or by tags.

## 2. Libraries

Each library points at one or more media folders and has a content type. The type decides how folders are read.

| Type | How its folders are read |
|---|---|
| **Movies** | Each video is a movie, best kept in a folder of its own (section 3). |
| **Shows** | Each top-level folder is a series, with season folders inside (section 4). |
| **Music** | Artist and album folders, with track details from tags (section 9). `.m3u`/`.m3u8` playlist files are read too. |
| **Music videos** | Like movies, but each video keeps its file name as its title (section 10). |
| **Videos** (home videos) | Every video, named after its file, inside browsable folders (section 10). |
| **Mixed movies and shows** | Any folder holding a `tvshow.nfo` or a season folder is a series; everything else is read as movies. Audio is not scanned as music here. |

Not supported: books, audiobooks as their own type, photos, and Live TV. An administrator can set a different content type for a single folder in the metadata editor; that setting is stored by Foxden, not in the folder.

## 3. Movies

Give every movie a folder of its own, named `Title (Year)`, as Radarr does.

```
Movies/
├── The Lighthouse Keeper (2019)/
│   ├── The Lighthouse Keeper (2019).mkv
│   ├── The Lighthouse Keeper (2019).nfo      or movie.nfo
│   ├── The Lighthouse Keeper (2019).en.srt
│   ├── The Lighthouse Keeper (2019).en.forced.srt
│   ├── poster.jpg
│   ├── fanart.jpg
│   ├── clearlogo.png
│   ├── trailer.mkv                           an extra, not a second movie
│   └── Featurettes/
│       └── Building the Set.mkv
└── Paper Moons (2021) {tmdb-48213}/
    └── Paper Moons (2021).mp4
```

### A movie's own folder

A folder is a movie's own folder when it holds **exactly one** movie video (its other versions aside) and no subfolders other than extras folders (section 8) and the folders Foxden skips anyway (section 11). In its own folder, a movie:

- takes its title and year from the **folder name** when there is no NFO;
- reads `movie.nfo` first, then `<video name>.nfo`;
- uses plain artwork names such as `poster.jpg` and `fanart.jpg`;
- gets the extras in its folder.

> **Watch out for a second video.** If a movie folder holds two videos, for example `Movie (2019) - trailer.mkv` next to the movie, or any other subfolder, the folder stops being the movie's own. Every video then becomes a separate movie named after its file, and `movie.nfo`, plain `poster.jpg` and the extras no longer apply. Name a trailer `trailer.mkv` or put it in a `Trailers/` folder.

### Videos that share a folder

Videos placed directly in the library folder, or several in one folder, are each a movie titled from the **file name**. Each one reads only `<video name>.nfo` and artwork named after it (`<video name>-poster.jpg`, `<video name>-fanart.jpg`). This works, but a folder per movie is easier to keep tidy.

### Versions

A movie or an episode can have other versions: a 2160p copy beside a 1080p one, a dub beside the original. Name a version's file as the main file with ` - ` and the version's name at the end, in the same folder. [Denkeeper](https://github.com/lordkitsuna/Denkeeper) names its extra versions this way:

```
Heat (1995)/
├── Heat (1995).mkv
├── Heat (1995) - 2160p.mkv
├── Heat (1995) - 2160p.en.srt
└── movie.nfo
Show (2020)/Season 01/
├── Show - S01E01 - Pilot.mkv
├── Show - S01E01 - Pilot.nfo
└── Show - S01E01 - Pilot - Dub.mkv
```

- The movie or episode is one item. Its NFO, artwork and extras are the main file's; a version needs none.
- Every client lists the versions as the item's media sources, main file first; the web client shows them above the player, and posters show how many there are.
- A version's subtitles are named after the version's file (`Heat (1995) - 2160p.en.srt`).
- A version whose main file is missing is shown as the movie or episode itself.
- A name ending in a year is not a version of a name without one: `Mission Impossible - Fallout (2018).mkv` beside `Mission Impossible.mkv` stays a movie of its own.
- Resume points and played state are shared by all versions.

### Names without an NFO

- `Title (YYYY)`: the year in parentheses at the end becomes the year. Radarr replaces characters such as `:` in file names, so a title from a name is only approximate; the NFO's title is exact.
- Provider id tags in the folder or file name are read and removed from the title: `{tmdb-12345}`, `{imdb-tt0123456}`, `[tmdbid-12345]`, `[imdbid-tt0123456]`.
- Videos whose name contains the word `sample` are left out.

### Collections

A movie NFO's `<set>` names its collection. When a library has *automatically add to collection* turned on, Foxden makes a collection once at least two movies share that name. Collections live in Foxden's database; nothing is written to disk.

### Video files

Recognised by extension (any case): mkv, mp4, m4v, avi, mov, webm, ts, m2ts, mts, m2t, wmv, mpg, mpeg, mpe, m2v, ogv, ogm, flv, f4v, 3gp, 3g2, divx, xvid, vob, wtv, dvr-ms, mxf, rm, rmvb, asf, qt, and other older formats. Disc structures (`VIDEO_TS`, `BDMV`, ISO menus) are not read as one movie: rip or remux them to a single file.

## 4. TV shows

One folder per series, season folders inside it, episodes inside those. This is Sonarr's default layout.

```
Shows/
└── Harbor Lights (2015) [tvdbid-301822]/
    ├── tvshow.nfo
    ├── poster.jpg   fanart.jpg   banner.jpg   clearlogo.png   landscape.jpg
    ├── season01-poster.jpg                  season art lives in the series folder
    ├── season-specials-poster.jpg
    ├── theme.mp3                            theme song
    ├── Season 01/
    │   ├── season.nfo                       optional
    │   ├── S01E01 Pilot.mkv
    │   ├── S01E01 Pilot.nfo
    │   ├── S01E01 Pilot-thumb.jpg
    │   ├── S01E01 Pilot.en.srt
    │   └── S01E02-E03 The Long Night.mkv    one file, two episodes
    └── Specials/
        └── S00E01 Behind the Harbor.mkv
```

### Series and season folders

- Every folder at the top of a Shows library is a series. Files lying at the top level are ignored.
- A season folder must sit **directly** in the series folder and be named `Season` plus a number: `Season 1`, `Season 01`, `Season_3` and `Season1` all work (any case). `Specials` is season 0. `S01` or `Series 1` are not season folders.
- Episodes may be at any depth below a season folder.

> **Episodes need a season folder.** Videos loose in the series folder, or in a subfolder that is not a season folder, are skipped. The server log then says to move them into a `Season NN` folder. Jellyfin made up seasons for such files; Foxden does not.

### Episode numbers

The episode NFO decides the season and episode numbers. Without an NFO, Foxden reads the file name:

| File name | Read as |
|---|---|
| `S01E05 Title.mkv` | season 1, episode 5, named "Title" |
| `Show - S01E05 - Title.mkv` | the same: the number may follow a space, `.`, `_`, `-`, `[` or `(` |
| `S01E05-E07 Title.mkv`, `S01E05E06`, `S01E05-06` | one file holding episodes 5 to 7 (or 5 to 6) |
| `Show 2024-03-18 Title.mkv` | a daily episode: an air date, no episode number |
| a name with no number | an episode named after the file; the season comes from its folder |

Without an NFO, an episode is titled from the text after its number, or from the whole file name when nothing follows.

### Series names and ids

Without a `tvshow.nfo`, the series is titled from its folder (`Title (Year)`). Id tags in the folder name are read: `{tvdb-301822}`, `{tmdb-1234}`, `{imdb-tt0123456}`, or the `[tvdbid-…]` forms.

### Season names

Seasons are named *Season 1*, *Season 2* …, and season 0 takes the library's specials name. Two NFOs can change that:

- a `season.nfo` inside the season folder can set the name (`<title>` or `<seasonname>`), a plot and its own artwork;
- a `<namedseason number="2">The Long Winter</namedseason>` line in the series' `tvshow.nfo` names season 2, when that season has no `season.nfo`.

## 5. NFO files

NFO files are XML in the format Kodi defined and Sonarr, Radarr and Lidarr write. Foxden reads them as written; you rarely need to touch one.

### Which file belongs to what

| Item | NFO file |
|---|---|
| Movie (own folder) | `movie.nfo`, else `<video name>.nfo` |
| Movie (shared folder) | `<video name>.nfo` |
| Series | `tvshow.nfo` in the series folder |
| Season | `season.nfo` in the season folder |
| Episode | `<video name>.nfo` next to the video |
| Music video, home video | `<video name>.nfo` |
| Artist, album | `artist.nfo`, `album.nfo` in its folder |

### Format rules

- **File names are lowercase and exact** for videos: `movie.nfo`, `tvshow.nfo`, `season.nfo`, and `.nfo` after the video's exact name. `Movie.NFO` is not found.
- **Write NFOs in UTF-8** (with or without a byte order mark; UTF-16 with a byte order mark works too). A file in another encoding is still read, as Jellyfin reads it, but characters stored differently there (accented letters in Latin-1, for instance) come out as `�`. NFOs over 4 MiB are not read.
- **Element names are lowercase**: `<title>`, not `<Title>`.
- Damaged XML is read as far as possible: a missing end tag or a cut-off file still gives the values before the damage.
- A movie or series NFO may end with a web address after the XML, or be **only** an address. IMDb (`tt1234567`), TMDB (`themoviedb.org/movie/…`, `/tv/…`) and TheTVDB addresses become ids.

### Elements read for every kind

| Element | Use |
|---|---|
| `title` | name (`name` and `localtitle` work too) |
| `originaltitle`, `sorttitle` | original title; the title to sort by |
| `plot` | overview (`biography` and `review` work too) |
| `tagline` | tagline |
| `year` | production year |
| `premiered`, `aired`, `releasedate` | release or air date (`YYYY-MM-DD`); also sets the year when there is none |
| `enddate` | end date (series) |
| `genre` | genres, one per element (a `/` also separates) |
| `tag`, `style` | tags |
| `studio` | studios, one per element |
| `country` | production countries |
| `actor` | `<name>`, `<role>`, `<order>`, `<thumb>` (an image address), `<type>` |
| `director`, `writer`, `credits` | directors and writers. Write one person per element: within one, commas separate names, so "Smith, John" becomes two people. |
| `rating`, `ratings`, `criticrating` | community and critic ratings (see below) |
| `mpaa`, `customrating` | parental rating (see below) |
| `uniqueid type="…"` | provider ids: `tmdb`, `imdb`, `tvdb`, `tvmaze`, `musicbrainz…` and others |
| `tmdbid`, `imdbid`, `tvdbid` … | the same ids in the older element form |
| `thumb`, `fanart` | artwork addresses (section 6) |
| `trailer` | a YouTube trailer, as Kodi's YouTube add-on writes it (`plugin://plugin.video.youtube/play/?video_id=…`); apps show it as the item's online trailer. Other addresses are ignored. |
| `dateadded` | the date the item counts as added |
| `language`, `countrycode` | the item's preferred metadata language and country |
| `lockdata` | `true` keeps later scans from changing the item |
| `lockedfields` | fields to keep, separated by `\|`, for example `Name\|Overview\|Genres` |

### Elements read for one kind

| Kind | Elements |
|---|---|
| Movie | `id` (an IMDb id, or with a `TMDB`/`IMDB`/`TVDB` attribute); `set` with a `<name>` child or plain text, and a `tmdbcolid` attribute: the collection |
| Series | `id`; `status` (Continuing, Ended; also Returning Series, Cancelled …); `airs_dayofweek`; `airs_time`; `displayorder`; `namedseason number="N"`: a name for season N |
| Season | `seasonnumber`; `seasonname` |
| Episode | `season`; `episode`; `episodenumberend`; where a special airs: `displayseason` or `airsbefore_season`, `displayepisode` or `airsbefore_episode`, `displayafterseason` or `airsafter_season` |
| Music video | `artist`; `album` |

**A file with several episodes** has an NFO with one `<episodedetails>` block per episode, one after another, as Sonarr writes it. Foxden joins their titles and plots with " / " and takes the highest episode number as the last one.

### Ratings

- `<rating>` is the community rating (out of 10; `7,5` and `7.5` both work). `<criticrating>` is the critic score.
- In `<ratings><rating name="…"><value>…`, a name containing "tomato" (but not "audience") is the critic score; any other source is the community rating, the last one listed winning.
- `<mpaa>` is the parental rating as written: `PG-13`, `TV-MA`, `Rated R`, `DE-16`, or a plain age such as `12`. `<customrating>` overrides it for parental controls. Episodes without a rating use their season's, then their series'.

### Not read

Play state (`watched`, `playcount`, `lastplayed`, `resume`), `fileinfo`/`streamdetails` (Foxden probes the file itself), `runtime` for videos (taken from the file), `outline`, `certification`, `userrating`, `top250`, `votes`, `episodeguide`, and `trailer` addresses other than YouTube ones.

## 6. Artwork

Put images in the item's folder under the names below. A file in the folder always beats an image named in an NFO or embedded in the media.

### Names for movies, series, seasons and folders

| Image | File names, first match wins |
|---|---|
| **Primary**<br>poster | `<name>.jpg`, then `<name>-poster.jpg`, then `poster`, `folder`, `cover`, `default`, plus `movie` for movies or `show` for series. Here `<name>` is the video's file name for a movie, or the folder's name for a series or season. |
| **Backdrops**<br>all are used | `<name>-fanart`, `fanart`, `fanart-1` … `fanart-20`, `background`, `background-1` …, `art`, `art-1` …, every image in an `extrafanart/` folder, `backdrop`, `backdrop1` … `backdrop20` |
| **Logo** | `logo`, else `clearlogo` |
| **Banner** | `banner` |
| **Thumb**<br>landscape | `landscape`, else `thumb` |
| **Clear art** | `clearart` |
| **Disc** | `disc`, `cdart`, `discart` (movies) |

- **Formats:** `.png`, `.jpg`, `.jpeg`, `.webp`, `.tbn`, `.gif`, `.svg`. When one name exists in several formats, they are preferred in that order. An `.svg` is sent as a plain download, never as an image (an SVG can hold scripts), so browsers do not show it: prefer one of the others. Names may be in any case; keep the extension lowercase.
- A numbered series (`fanart-1`, `fanart-2` …) may skip a number or two, but stops after three missing in a row.
- Empty (0-byte) image files are skipped.

### Seasons

Season images go in the **series** folder, as Sonarr writes them: `season01-poster.jpg` (at least two digits), `season-specials-poster.jpg` for season 0. Replace `-poster` with `-fanart`, `-banner` or `-landscape` for the other kinds. A `poster.jpg` inside the season folder works too.

### Episodes

`<video name>-thumb.jpg` or `<video name>.jpg`, next to the video or in a `metadata/` subfolder.

### Videos sharing a folder

Movies that share a folder, and home videos, use only images named after their video: `<video name>.jpg`, `<video name>-poster.jpg`, `<video name>-fanart.jpg` and so on.

### Artwork named in an NFO

```
<thumb aspect="poster">https://example.org/poster.jpg</thumb>
<thumb aspect="clearlogo">https://example.org/logo.png</thumb>
<fanart>
  <thumb>https://example.org/backdrop.jpg</thumb>
</fanart>
```

The `aspect` picks the kind: `poster` (or none) Primary, `banner`, `clearlogo` Logo, `landscape` Thumb, `clearart`, `discart`, `fanart` Backdrop. An NFO image is used only when the folder has no file of that kind. Web addresses are downloaded into Foxden's image cache the first time the image is shown; this is the only time Foxden fetches anything for metadata. **Only internet addresses are fetched:** an NFO pointing at a machine on your own network, or at the server itself, gets no image (anyone who can put a file in your library writes these addresses). A download that fails is tried again after ten minutes, and what is not an image is refused. A full local path works too, also as `file://localhost/…`; relative paths do not.

### When there is no artwork

- **Embedded pictures:** cover art in an MKV (an attachment named cover, poster or similar) or MP4 file fills a missing poster; attachments named backdrop or logo fill those.
- **A frame from the video:** a video with no poster at all gets a picture taken from about 10% of the way in.
- **Folders** without a poster show one of their items' posters.

## 7. Subtitles and extra audio tracks

Subtitle files sit next to their video and start with the video's exact name.

```
<video name>[.<title>][.<language>][.<flags>].<extension>

S01E01 Pilot.mkv
S01E01 Pilot.en.srt                 English
S01E01 Pilot.en.forced.srt          English, forced (signs and foreign dialogue)
S01E01 Pilot.en.sdh.srt             English, for the deaf and hard of hearing
S01E01 Pilot.Commentary.en.ass      with a title
S01E01 Pilot.de.default.srt         German, chosen by default
S01E01 Pilot.jpn.sup                Japanese, PGS pictures
```

- **Language:** a two-letter (`en`) or three-letter (`eng`) code, or a language name such as `English`.
- **Flags:** `default`; `forced` or `foreign`; `sdh`, `cc` or `hi` for hearing impaired. Parts are separated by dots, and anything that is not a language or a flag becomes the track's title.
- **Formats:** `.srt`, `.ass`, `.ssa`, `.vtt`, `.sub`, `.sup`, `.smi`, `.sami`, and `.mks` (Matroska subtitles, which may hold several tracks).
- **Location:** the video's own folder only. Subtitles in a `Subs/` subfolder are not found.
- **Character sets:** text subtitles in any common encoding are detected and converted; UTF-8 is safest.
- **Extra audio tracks** follow the same naming, for example `Movie (2019).en.commentary.mka` or an `.ac3` file. They appear as extra audio tracks of the video.

Subtitles inside the video (MKV, MP4) need no files. Foxden extracts them itself, in the background, and keeps the copies in its own folders.

## 8. Extras and theme media

Extras belong to the movie or series whose folder they are in: a movie's own folder, or the series folder (not season folders). Folder names may be in any case.

| Folder | Extra type |
|---|---|
| `Trailers/` | Trailer |
| `Featurettes/` | Featurette |
| `Behind The Scenes/` | Behind the scenes |
| `Deleted Scenes/` | Deleted scene |
| `Interviews/` | Interview |
| `Scenes/` | Scene |
| `Shorts/` | Short |
| `Clips/` | Clip |
| `Samples/` | Sample |
| `Extras/`, `Extra/`, `Other/` | Other extra |
| `Backdrops/` | Theme video |
| `Theme-music/` | Theme song |

Single files work too: `trailer.mkv` (any video extension) is a trailer, and `theme.mp3` (any audio extension) is the theme song. A name like `Movie (2019)-trailer.mkv` is **not** an extra (see the warning in section 3). Foxden never downloads trailers or theme songs.

## 9. Music

Folders decide which tracks make an album; the tags inside the files supply the details.

```
Music/
└── Northern Static/                       artist
    ├── artist.nfo
    ├── folder.jpg   fanart.jpg   logo.png
    ├── Low Tide (2018)/                  album
    │   ├── album.nfo
    │   ├── cover.jpg
    │   ├── 01 - Undertow.flac
    │   ├── 01 - Undertow.lrc                 synced lyrics
    │   └── 02 - Salt and Static.flac
    └── Field Recordings (2020)/
        ├── cover.jpg
        ├── CD1/   01 - Dawn.flac …
        └── CD2/   01 - Dusk.flac …
```

### Artists and albums

- **Album:** a folder that holds audio files, or holds only disc folders.
- **Disc folders** belong to their album: `CD1`, `CD 01`, `Disc 2`, `Disk 1`, `Vol 1`, `Volume 2`, `Part 1`, `Act 2`, `Digital Media 01` (any case, any separator; text may follow the number). Other subfolder names make each subfolder an album of its own.
- **Artist:** a folder holding album folders, an `artist.nfo`, or release-type folders (`Albums`, `Singles`, `EPs`, `Live`, `Compilations`, `Soundtracks`, `Remixes`, `Mixtapes`, `Bootlegs`, `Broadcasts`, `DJ-mixes`, `Spokenwords`, `Streets`, `Others`).
- An album folder named `Title (YYYY)` gives the album's name and year until the tags say otherwise.
- **The album's name comes from its tracks' album tag** when they have one, and its artists, genres and dates come from the tracks too. Lock those fields in Foxden, or set `<lockdata>` in `album.nfo`, to keep the NFO's values instead.
- When the tags don't tell the discs apart (every track "disc 1", or no disc tag), the disc number comes from the disc folder, and an album tag such as "Title (Disc 2)" loses that suffix. This repair can be turned off in the library's scan settings.
- Artists named in tags but without a folder still get an artist page. An artist folder and a tag artist are the same artist only when the names match **exactly**, including case: a folder named `AC-DC` and the tag `AC/DC` make two artists.

### Tags read

| Field | ID3v2 (MP3) | Vorbis (FLAC, Ogg, Opus) | MP4 (M4A) | Matroska (MKA) |
|---|---|---|---|---|
| Title | TIT2 | TITLE | ©nam | track.title |
| Artist | TPE1 | ARTIST | ©ART | track.artist |
| Album artist | TPE2 | ALBUMARTIST | aART | album.artist |
| Album | TALB | ALBUM | ©alb | album.title |
| Track no. | TRCK | TRACKNUMBER | trkn | track.part_number |
| Disc no. | TPOS | DISCNUMBER | disk | album.part_number |
| Date | TDRC (v2.4), TYER (v2.3) | DATE | ©day | album.date_recorded |
| Genre | TCON | GENRE | ©gen | track.genre |
| Composer | TCOM | COMPOSER | ©wrt | composer |
| Lyrics | USLT, SYLT | LYRICS | ©lyr | track.lyrics |

- **MusicBrainz ids** are kept: artist, album artist, album (release), release group, release track and recording (`MUSICBRAINZ_ALBUMID` or Picard's `MusicBrainz Album Id`, and so on).
- `REPLAYGAIN_TRACK_GAIN` is read. Album gain and R128 tags are not; Foxden can also measure loudness itself.
- **Track and disc totals are ignored** (`3/12` reads as 3), and so is the original release date. Without an album artist tag, the track's artists are the album's artists.
- **Several artists or genres:** use the format's own way of storing several values: repeated fields in Vorbis comments, null-separated values in ID3v2.4. Separators inside one value (`A; B`, `A / B`) are split only when the library's *custom tag delimiters* option is on.
- **Missing tags:** the title falls back to the file name, the album to the album folder, the album artist to the artist folder. Track numbers come only from tags.
- **Files Foxden reads tags from:** MP3, FLAC, Ogg Vorbis, Opus, M4A/MP4, MKA/WebM, WAV. Files in other formats (WMA, AIFF, APE, WavPack, Musepack, DSF) still appear, named after the file, but their tags and length are not read yet.

### Artist and album artwork

Primary: `folder`, `poster`, `cover`, `jacket`, `default`, `albumart` (or `<folder name>.jpg`). Backdrops, logo, banner and thumb use the names in section 6; an album's disc art is `cdart` or `disc`. An album without a folder image takes the embedded front cover of its first track. Artists use folder images only.

### artist.nfo and album.nfo

Read with the common elements of section 5: `title`/`name`, `biography` or `review`, `genre`, `style`, `year`, `formed`, `enddate`, `musicbrainzartistid`, `musicbrainzalbumid`, `musicbrainzreleasegroupid`, `thumb` and `fanart`. Track lists in an album NFO are not read; the files are the tracks.

### Lyrics

- A file next to the track with the track's name: `01 - Undertow.lrc`, `.elrc` or `.txt` (a language may come before the extension: `01 - Undertow.en.lrc`).
- LRC lines timed `[mm:ss.xx]` scroll with the song; enhanced LRC word times (`<mm:ss.xx>`) are kept. A file without timings shows as plain text.
- Without a file, lyrics embedded in the tags are used, synced ones first.
- Downloading missing lyrics from LRCLIB is available, but off until you turn it on for a library.

### Playlist files

`.m3u` and `.m3u8` files in a music library become playlists named after the file. Entries may be relative to the playlist's folder or absolute paths; lines starting with `#` are skipped. An entry counts only when it points at a file that is an item of one of your libraries. Foxden never changes these files.

## 10. Home videos and music videos

### Videos (home videos)

```
Videos/
├── 2023 Coast Trip/
│   ├── Day 1 - Harbor.mp4
│   ├── Day 1 - Harbor.nfo        optional
│   ├── Day 1 - Harbor-poster.jpg art is named after its video
│   └── Day 2 - Cliffs.mp4
└── Birthday.mkv
```

Every video is an item titled with its file name, and every folder that contains videos can be browsed. Per-video NFOs and artwork are named after the video. Files whose name contains `sample` are left out.

### Music videos

Laid out like movies, but each video keeps its file name as its title (no year or id tags are taken from it). `<video name>.nfo` can set the title, `<artist>` and `<album>`.

## 11. Leaving files out

### Skipped automatically

- Hidden files and folders (names starting with `.`).
- Samples: `sample.mkv`, `*.sample.mkv`, a `sample/` folder, and in movie and video libraries any video with the word "sample" in its name.
- Helper folders: `metadata`, `extrafanart`, `extrathumbs`, `subs`, `.actors`, `*.trickplay`; their images are still used where this guide says so.
- NAS and system folders: `@eaDir`, `#recycle`, `@Recycle`, `$RECYCLE.BIN`, `System Volume Information`, `lost+found`, `.snapshot(s)`, `.zfs` and similar.
- `thumbs.db`, `small.jpg`, `*.bts`, `*.sync`.

### .ignore files

- An **empty** `.ignore` file hides the folder it is in, with everything below it.
- With lines in it, it works like `.gitignore`: one pattern per line, `*` wildcards, `#` for comments, a trailing `/` for folders only, `!` to bring a match back. Patterns ignore case, and the last matching line wins.
- A pattern matches a file or folder name anywhere below. Avoid a `/` in the middle of a pattern: `Unsorted/Old/` is matched from the root of the disk, not from the `.ignore` file's folder.
- A `.ignore` applies to its folder and every folder below it.

```
# .ignore in a movie library
*.part
Unsorted/
!Keep This (2001)/
```

## 12. What Foxden keeps itself

None of these touch your media folders:

- **Edited fields** are saved in Foxden's database and locked, so a rescan keeps them.
- **Uploaded artwork** is stored in Foxden's data folder and wins over folder images. Deleting a folder image in Foxden only hides it.
- **Downloaded or uploaded subtitles and lyrics** go to Foxden's metadata folder. Deleting a subtitle file that sits next to the media only hides it.
- **Extracted subtitles**, **cover art pulled from tags**, **chapter images**, **trickplay thumbnails** and **measured loudness** live in Foxden's own folders and database.
- **Libraries, collections, playlists, users and watched state** are database rows; no NFO play state is read or written.

## 13. Checklist

### Movies

- One folder per movie, `Title (Year)`, holding one movie file (and any other versions, named `<movie file name> - <version>`).
- `movie.nfo` or `<video name>.nfo`, lowercase, UTF-8.
- `poster.jpg` and `fanart.jpg` (plus `clearlogo.png`, `banner.jpg`, `landscape.jpg` if you have them).
- Trailers as `trailer.mkv` or in `Trailers/`; bonus material in the extras folders of section 8.

### TV shows

- One folder per series with `tvshow.nfo`, artwork, and `seasonNN-poster.jpg` files.
- Every episode inside `Season NN` or `Specials`, directly below the series folder.
- `S01E01` in episode names, an NFO per episode, `-thumb.jpg` for stills.

### Music

- `Artist/Album (Year)/NN - Title.ext`, with `CD1`/`CD2` folders for multi-disc albums.
- Tags for title, artist, **album artist**, album, track and disc number on every file.
- Artist folder names that match the artist tag exactly.
- `cover.jpg` or `folder.jpg` per album, `folder.jpg` per artist.

### Subtitles

- Next to the video, starting with the video's exact name: `<video name>.en.srt`, `.en.forced.srt`, `.en.sdh.srt`.

### Common surprises

| What you see | Why, and the fix |
|---|---|
| Episodes are missing from a show | They are not in a season folder. Move them into `Season NN` or `Specials`. |
| A movie appears twice, or its poster and NFO are ignored | Its folder holds a second video or an extra subfolder. Rename the trailer to `trailer.mkv` or move it into `Trailers/`. |
| An NFO's values never show up | The file name is not lowercase or exact, or it is not UTF-8. |
| A movie or show has a title made from its file name | No NFO was found. Turn on the Kodi metadata writer in Sonarr or Radarr and refresh the series or movie there. |
| One artist shows up twice | The folder name and the artist tag differ (case, punctuation). Make them identical. |
| An album shows the wrong name | The album tag of the tracks overrides the folder and the NFO. Fix the tags, or lock the name in Foxden. |
| Two versions of a movie are two items | The second file's name is not the first's with ` - <version>` at the end, or it is in another folder (section 3, "Versions"). |
| Subtitles in a `Subs/` folder are missing | Only the video's own folder is searched. Move them next to the video. |

Foxden speaks Jellyfin 10.11's API and reads the Kodi NFO format that Sonarr, Radarr and Lidarr write. Where this guide and the server disagree, the server is right, and the guide is out of date: tell us.
