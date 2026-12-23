# Command Line and Environment

Foxden reads only a few settings at start: where its folders are, how to reach the database, and where to listen. Each one can be given as a command-line flag or as an environment variable. Where both are set, the flag wins. Everything else is changed in the dashboard (see [Server Settings](Server-Settings)).

Under systemd, the usual place for these is the environment file the unit reads (`/etc/foxden/environment` with the Arch package). Keep the database password there, not in the unit file. Make the file readable only by root and the server's group (`chmod 640`).

`foxden --help` lists the flags, and `foxden --version` prints the version.

## Start-up flags

| Flag | Environment variable | Default | What it sets |
|---|---|---|---|
| `--database-url URL` | `DATABASE_URL` | **required** | The PostgreSQL connection. Examples below. |
| `-d`, `--datadir DIR` | `JELLYFIN_DATA_DIR` | `$XDG_DATA_HOME/foxden`, else `~/.local/share/foxden` | The data folder: metadata, images, extracted subtitles, the server's id. |
| `-c`, `--configdir DIR` | `JELLYFIN_CONFIG_DIR` | `<datadir>/config` | The settings files (`system.toml`, `network.toml`, …). |
| `-C`, `--cachedir DIR` | `JELLYFIN_CACHE_DIR` | `<datadir>/cache` | Caches. Transcodes go here too unless another transcode folder is set in the dashboard. |
| `-l`, `--logdir DIR` | `JELLYFIN_LOG_DIR` | `<datadir>/log` | Log files, one a day (`log.YYYY-MM-DD.log`). |
| `-w`, `--webdir DIR` | `JELLYFIN_WEB_DIR` | `crates/foxden-web/site` (the build folder in a source checkout) | The web client's folder. **Set this** for an installed server: `/usr/share/foxden/web` for the Arch package, or wherever you copied `web/`. |
| `--ffmpeg PATH` | `JELLYFIN_FFMPEG` | `EncoderAppPath` in `encoding.toml`, else `ffmpeg` on `$PATH` | jellyfin-ffmpeg. Only the first of these that is set is tried. `ffprobe` must sit next to it. |
| `--bind ADDR:PORT` | `FOXDEN_BIND` | every interface, on the port set in the dashboard (`InternalHttpPort`, default 8096) | The TCP address to listen on. `127.0.0.1:8096` keeps Foxden off the network, for a reverse proxy on the same machine. |
| `--unix-socket` | `JELLYFIN_kestrel__socket=true` | off | Also listen on a Unix socket, for a reverse proxy on the same machine. |
| `--unix-socket-path PATH` | `JELLYFIN_kestrel__socketPath` | `$XDG_RUNTIME_DIR/jellyfin.sock`, else `<configdir>/jellyfin.sock` | Where the socket goes. An old socket left at the path is replaced; any other file there stops the start. |
| `--unix-socket-permissions MODE` | `JELLYFIN_kestrel__socketPermissions` | the umask's | The socket's mode in octal, e.g. `660` so the proxy's group can connect. |
| `--published-server-url URL` | `JELLYFIN_PublishedServerUrl` | the machine's own address | The address Foxden gives apps as its own. Useful behind a proxy: `https://media.example.com`. |
| `--database-max-connections N` | `FOXDEN_DATABASE_MAX_CONNECTIONS` | `16` | The most connections Foxden opens to PostgreSQL. |
| `--database-acquire-timeout SECONDS` | `FOXDEN_DATABASE_ACQUIRE_TIMEOUT` | `5` | How long a request waits for a free database connection before it fails. |
| `--package-name NAME` | | | The name of the package Foxden was installed from, which apps see in the system information (`PackageName`). |

The `JELLYFIN_…` names are Jellyfin's own, so existing service files and container setups keep working. The `JELLYFIN_kestrel__…` and `JELLYFIN_PublishedServerUrl` names are matched without regard to case, as in Jellyfin.

### Database URL examples

```sh
# PostgreSQL on this machine, peer authentication over its socket (no password)
DATABASE_URL=postgres:///foxden?host=/run/postgresql&user=foxden

# Over a socket folder shared with a container, with a password
DATABASE_URL=postgres:///foxden?host=/run/foxden-postgres&user=foxden&password=PASSWORD

# Over TCP
DATABASE_URL=postgres://foxden:PASSWORD@127.0.0.1:5432/foxden
```

Use a password of only letters and digits (`openssl rand -hex 24`). Any other character must be percent-encoded in a URL, and `+`, `&`, `#` or `=` break the `?password=` form.

## Other environment variables

| Variable | What it does |
|---|---|
| `RUST_LOG` | How much is logged. The default is `info`. `debug` logs much more. You can set a level per area too: `info,foxden_api::playback=debug,foxden_media=debug` (playback decisions and transcoding), `foxden_library` (scans), `foxden_api` (requests), `foxden_gpu` (the GPU). |
| `FOXDEN_SANDBOX=off` | Turns off the Landlock sandboxes. Normally the server can write only to its own folders, and every ffmpeg it starts can read only what it needs. Use this only when a sandbox gets in the way on an unusual system (GPU drivers or fonts in odd places). The log says when the sandboxes are off. |
| `ANV_DEBUG=video-decode,video-encode` | Intel GPUs (Mesa ANV) only: makes Mesa offer Vulkan Video, which hardware transcoding needs. `IntelVulkanVideo = true` in `transcoding.toml` does the same, so you need only one of the two. AMD and NVIDIA need nothing. |
| `XDG_DATA_HOME`, `HOME` | Used for the default data folder when `--datadir` is not given. |
| `XDG_RUNTIME_DIR` | Used for the default Unix socket path. |
| `FONTCONFIG_FILE` | The standard fontconfig variable. Foxden reads the font aliases from it when it draws ASS subtitles itself. |
| `NOTIFY_SOCKET`, `WATCHDOG_USEC`, `JOURNAL_STREAM` | Set by systemd, not by you. With `Type=notify` Foxden reports when it is ready and keeps the watchdog fed. Under the journal it logs without timestamps or colours. |

## The `foxden import` command

`foxden import` copies a Jellyfin installation into a new Foxden database. Run it once, before Foxden's first start. A walkthrough is in [Installation](Installation#moving-from-jellyfin).

```
foxden import <JELLYFIN PROGRAM DATA> [options]
```

| Option | Environment variable | What it does |
|---|---|---|
| `<JELLYFIN PROGRAM DATA>` | | Jellyfin's program data folder (the one holding `data/jellyfin.db`): `/config` in its container, `/var/lib/jellyfin` for the distribution packages. |
| `--jellyfin-config-dir DIR` | | Jellyfin's configuration folder, when it is not `<program data>/config` (`/etc/jellyfin` for the packages). |
| `--map OLD=NEW` | | A media folder that moved since Jellyfin saw it. You can repeat it. |
| `--dry-run` | | Only report what the installation holds. Nothing is written. |
| `-d`, `--datadir DIR` | `JELLYFIN_DATA_DIR` | Foxden's data folder, as when starting it. |
| `-c`, `--configdir DIR` | `JELLYFIN_CONFIG_DIR` | Foxden's configuration folder, as when starting it. |
| `--database-url URL` | `DATABASE_URL` | Foxden's database. It must not have any users, libraries or items yet. |

## Restarting from the dashboard

Stopping or restarting first lets running scheduled tasks (a library scan, for instance) stop cleanly, then gives the rest of the background work up to 5 seconds.

**Restart** in the dashboard makes Foxden exit with status 75. Under systemd, `RestartForceExitStatus=75` in the unit starts it again as a fresh process. That matters because folders changed in the dashboard, such as the transcode folder, become writable only at a fresh start. The Arch package's unit already has this line.

## For developers

The test suite reads its own variables (`DATABASE_URL` for a test database server, `JELLYFIN_FFMPEG_DIR`, `FOXDEN_REQUIRE_GPU=1`, and others). They are described in [docs/dev-environment.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/dev-environment.md), and none of them affects a running server.
