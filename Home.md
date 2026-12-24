# Foxden

Foxden is a rewrite of the [Jellyfin](https://jellyfin.org) media server and its web client in Rust. It speaks Jellyfin 10.11's API, so the existing Jellyfin apps (Android, Android TV, iOS, Findroid, Swiftfin, Kodi, Infuse and the others) connect to it as they would to Jellyfin. Behind the API it has a design of its own:

- a Linux server for a library that an \*arr manager (Sonarr, Radarr, Lidarr) keeps;
- behind a reverse proxy;
- with PostgreSQL for its data.

> **Status: beta (0.5).** It runs real libraries day to day and its features are in place; expect some rough edges still, and keep your Jellyfin installation until you are happy. Importing one leaves it untouched.

## Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | What you need, getting Foxden, the database, ffmpeg, the systemd service, the reverse proxy, the setup wizard, moving from Jellyfin, GPU transcoding, updating |
| [Media and Metadata](Media-and-Metadata) | How to lay out movies, shows and music: folders, file names, NFO files, artwork, subtitles, extras, tags |
| [Command Line and Environment](Command-Line-and-Environment) | Every start-up flag and environment variable, and `foxden import` |
| [Server Settings](Server-Settings) | The dashboard's server-wide settings and the TOML files they are kept in |
| [Library and User Settings](Library-and-User-Settings) | Library options, user permissions, each user's own settings, and the other dashboard pages |

## Before you start: how Foxden differs from Jellyfin

- **An \*arr manager owns the media.** Foxden reads the NFO files and artwork that Sonarr, Radarr or Lidarr write (Kodi metadata) and the tags of music files. It has no online metadata providers and no "Identify".
- **Media folders are read-only.** Foxden keeps everything it makes in its own folders and enforces that on itself. Delete media in your \*arr manager, and Foxden drops the item.
- **A reverse proxy is required for the internet.** Foxden speaks plain HTTP only.
- **PostgreSQL 19** instead of SQLite.
- **Linux only** as a server.
- **Left out on purpose:**
  - Live TV and DVR;
  - books and photos;
  - several versions or multi-part files of one title;
  - Jellyfin's .NET plugins (Foxden's plugins are separate programs);
  - HTTPS inside the server.

## More

- The repository's [README](https://github.com/lordkitsuna/Foxden#readme) lists what Foxden adds: GPU transcoding without ffmpeg, built-in intro and credits detection, LDAP and OpenID Connect sign-in, guest links, and more.
- Design decisions: [docs/decisions](https://github.com/lordkitsuna/Foxden/tree/main/docs/decisions)
- Plugins: [docs/plugins.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/plugins.md)
- Sign-in with LDAP or OpenID Connect: [docs/sign-in.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/sign-in.md)
- Problems and requests: [issues](https://github.com/lordkitsuna/Foxden/issues)
