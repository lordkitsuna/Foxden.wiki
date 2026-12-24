# Installation

Foxden is a single program (`foxden`) and a folder holding the web client (`web/`). It keeps its data in PostgreSQL and runs on Linux.

> **Alpha software.** Back up anything you care about, and keep your Jellyfin installation until you are happy with Foxden. The import leaves Jellyfin's files untouched.

- [What you need](#what-you-need)
- [1. Get Foxden](#1-get-foxden)
- [2. Create the database](#2-create-the-database)
- [3. Install jellyfin-ffmpeg](#3-install-jellyfin-ffmpeg)
- [4. Run it as a service](#4-run-it-as-a-service)
- [5. Put a reverse proxy in front](#5-put-a-reverse-proxy-in-front)
- [6. First start and the setup wizard](#6-first-start-and-the-setup-wizard)
- [Moving from Jellyfin](#moving-from-jellyfin)
- [Hardware transcoding](#hardware-transcoding)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)

## What you need

| | |
|---|---|
| **System** | Linux on x86-64. Kernel 5.13 or newer for the sandbox (older kernels work without it). |
| **Database** | PostgreSQL **19**, on the same machine or in a container. |
| **ffmpeg** | [jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg/releases) 7.x. Foxden decodes and encodes a lot itself and uses ffmpeg for the rest. |
| **GPU (optional)** | For hardware transcoding: a Vulkan driver with Vulkan Video (Mesa RADV for AMD, Mesa ANV for Intel, or NVIDIA's driver) and the Vulkan loader. See [Hardware transcoding](#hardware-transcoding). |
| **Reverse proxy** | nginx, Caddy, Traefik or similar, for access from outside your home network. Foxden speaks plain HTTP only and must never face the internet directly. |
| **Media** | Organised by Sonarr, Radarr or Lidarr with Kodi (NFO) metadata turned on, or laid out the same way by hand. See [Media and Metadata](Media-and-Metadata). |

## 1. Get Foxden

There are three ways.

### Arch Linux package

Each [release](https://github.com/lordkitsuna/Foxden/releases) has an Arch package (`foxden-<version>-x86_64.pkg.tar.zst`):

```sh
sudo pacman -U foxden-0.4.0alpha.r0.gd27eca75-1-x86_64.pkg.tar.zst
```

It installs:

- the server as `/usr/bin/foxden`;
- the web client in `/usr/share/foxden/web`;
- a `foxden` system user, which is in the `render` and `video` groups for the GPU;
- the systemd service `foxden.service`;
- the settings file `/etc/foxden/environment`.

The data goes in `/var/lib/foxden`, the cache in `/var/cache/foxden` and the logs in `/var/log/foxden`. Install `jellyfin-ffmpeg` from the AUR as well. Then skip to [step 2](#2-create-the-database).

To build the package yourself from a checkout: `cd packaging/arch && makepkg`, then `pacman -U` the result.

### Release tarball (other distributions)

Each release also has `foxden-<version>-x86_64-linux.tar.gz`, with the server, the web client, the README and the licence. It is built on Arch Linux, so it needs a glibc and libraries as recent as Arch's: libplacebo, shaderc, glslang, SPIRV-Tools, lcms2, libdovi and the Vulkan loader. On an older distribution (Debian stable, for instance), build from source instead.

```sh
sha256sum -c foxden-0.4.0-alpha-x86_64-linux.tar.gz.sha256
tar xf foxden-0.4.0-alpha-x86_64-linux.tar.gz
sudo install -m 755 foxden-0.4.0-alpha/foxden /usr/local/bin/foxden
sudo mkdir -p /usr/local/share/foxden
sudo cp -r foxden-0.4.0-alpha/web /usr/local/share/foxden/web
```

### Building from source

You need:

- Rust 1.100 or newer, with the `wasm32-unknown-unknown` target;
- the development files of libplacebo (7.349 or newer), shaderc and the Vulkan headers.

```sh
git clone https://github.com/lordkitsuna/Foxden.git
cd Foxden
rustup target add wasm32-unknown-unknown
cargo build --release -p foxden-server   # the server: target/release/foxden
cargo xtask web-build                     # the web client: crates/foxden-web/site
```

The release build uses link-time optimisation and takes several minutes. Install `target/release/foxden` and copy `crates/foxden-web/site` as in the tarball steps above.

## 2. Create the database

Foxden needs an **empty PostgreSQL 19 database** and a role that owns it. The role needs no other rights (not superuser, not `CREATEDB`). Foxden creates its tables itself at every start, including after updates.

**PostgreSQL on the same machine.** Many distributions still ship version 18. The PostgreSQL project's own repositories have 19 for Debian, Ubuntu, Fedora and RHEL: <https://www.postgresql.org/download/>.

```sh
sudo -u postgres createuser foxden
sudo -u postgres createdb --owner=foxden foxden
```

When Foxden runs as the system user `foxden`, it can connect over the local socket without a password (peer authentication):

```
DATABASE_URL=postgres:///foxden?host=/run/postgresql&user=foxden
```

**PostgreSQL in a container.** Use the official `postgres:19` image. Since version 18, the volume is mounted at `/var/lib/postgresql`, not `/var/lib/postgresql/data`. Create the role and database inside it:

```sh
openssl rand -hex 24      # a password for Foxden: letters and digits only
docker compose exec postgres psql -X -U postgres \
    -c "CREATE ROLE foxden LOGIN PASSWORD 'the-password'" \
    -c "CREATE DATABASE foxden OWNER foxden"
```

Connect over TCP (`postgres://foxden:the-password@127.0.0.1:5432/foxden`) or over a socket folder shared with the host. Never publish port 5432 to the network.

The full guide has a ready `compose.yaml`, the socket setup, tuning, backups, restores and upgrades: [docs/postgresql.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/postgresql.md).

## 3. Install jellyfin-ffmpeg

Install jellyfin-ffmpeg 7.x from [its releases](https://github.com/jellyfin/jellyfin-ffmpeg/releases), your distribution, Jellyfin's repository or the AUR (`jellyfin-ffmpeg`). Then tell Foxden where it is. It checks these in order and uses only the first that is set:

1. `--ffmpeg /path/to/ffmpeg`, or the `JELLYFIN_FFMPEG` environment variable;
2. `EncoderAppPath` in `encoding.toml` (edit the file; it is read only at start);
3. `ffmpeg` on `$PATH`.

It must be version 4.4 or newer, and `ffprobe` must sit next to it. Without ffmpeg, Foxden still starts and plays what needs no transcoding, and its log and dashboard warn about it.

## 4. Run it as a service

Foxden is meant to run under systemd as its own user. The Arch package already has the unit. For other installs, this is a good start:

```ini
# /etc/systemd/system/foxden.service
[Unit]
Description=Foxden media server
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
Type=notify
WatchdogSec=30s
User=foxden
Group=foxden
# The GPU's device nodes, for hardware transcoding.
SupplementaryGroups=render video
# /var/lib/foxden, /var/cache/foxden, /var/log/foxden and /run/foxden,
# created and owned by the foxden user.
StateDirectory=foxden
CacheDirectory=foxden
LogsDirectory=foxden
RuntimeDirectory=foxden
RuntimeDirectoryMode=0750
UMask=0027
# DATABASE_URL and other settings; keep secrets out of the unit itself.
EnvironmentFile=/etc/foxden/environment
ExecStart=/usr/local/bin/foxden \
    --datadir /var/lib/foxden --cachedir /var/cache/foxden \
    --logdir /var/log/foxden --webdir /usr/local/share/foxden/web
Restart=on-failure
RestartSec=5s
# "Restart" in the dashboard: the server exits with 75 and systemd starts it again.
RestartForceExitStatus=75

# Hardening. Foxden writes only to its own folders and also locks itself
# to them. Media is only ever read.
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=read-only
PrivateTmp=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
RestrictSUIDSGID=yes
RestrictNamespaces=yes
RestrictRealtime=yes
LockPersonality=yes
SystemCallArchitectures=native
SystemCallFilter=@system-service
CapabilityBoundingSet=
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK

[Install]
WantedBy=multi-user.target
```

```sh
sudo useradd --system --home-dir /var/lib/foxden --groups render,video foxden
sudo mkdir -p /etc/foxden
sudo install -m 640 -g foxden /dev/null /etc/foxden/environment
```

Put at least the database in `/etc/foxden/environment` (a list of all variables is on [Command Line and Environment](Command-Line-and-Environment)):

```sh
DATABASE_URL=postgres:///foxden?host=/run/postgresql&user=foxden
JELLYFIN_FFMPEG=/usr/lib/jellyfin-ffmpeg/ffmpeg
# 8096 is Jellyfin's port too: stop Jellyfin first, or pick another port.
FOXDEN_BIND=0.0.0.0:8096
```

**Give the `foxden` user read access to your media.** The usual way is to add it to the group your *arr apps write with: `sudo usermod -aG <media group> foxden`. Foxden never writes into media folders. Deleting media is left to Sonarr, Radarr or Lidarr.

Do not add `PrivateDevices=` (it hides the GPU) or `MemoryDenyWriteExecute=` (GPU drivers need it off).

Foxden creates its own folders with mode 0750 and backups with 0700 (their files 0600): only the `foxden` user, and its group for the folders, can read them.

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now foxden
journalctl -u foxden -f
```

The service counts as started once Foxden takes requests. If PostgreSQL is not up yet, Foxden exits and systemd retries every 5 seconds.

## 5. Put a reverse proxy in front

Inside your home network you can use `http://<server>:8096` directly. For anything beyond it, a reverse proxy has to handle HTTPS. With nginx on the same machine, the best setup uses a Unix socket. Add to `ExecStart`:

```
--unix-socket --unix-socket-path /run/foxden/foxden.sock --unix-socket-permissions 660 --bind 127.0.0.1:8096
```

Then add nginx's user to the `foxden` group, so it can open the socket. A minimal site:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream foxden {
    server unix:/run/foxden/foxden.sock;
    keepalive 32;
}

server {
    listen 443 ssl;
    http2 on;
    server_name media.example.com;
    ssl_certificate     /etc/letsencrypt/live/media.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/media.example.com/privkey.pem;

    client_max_body_size 30m;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host:$server_port;
    proxy_buffering off;
    proxy_request_buffering off;
    proxy_read_timeout 300s;
    proxy_send_timeout 300s;

    location / {
        proxy_pass http://foxden;
    }
    location /socket {
        proxy_pass http://foxden;
        proxy_read_timeout 1h;
        proxy_send_timeout 1h;
    }
}
```

Foxden waits at most 60 seconds for a request's headers and for each piece of a request body, closes connections (HTTP/1 and HTTP/2) that stay idle that long, and serves at most 1024 connections at once (more wait in the queue). One public address (or IPv6 /64) may hold at most 64 of them; addresses on the local network and the Unix socket have no such limit, so a proxy on the same machine or network carries any number of clients. A proxy on a public address counts as one client: put it on the local network or the socket. A proxy that keeps connections to Foxden open, as above, needs nothing for this.

If the proxy runs **on another machine or in a Docker network**, it has to reach Foxden over TCP. Bind Foxden where the proxy can reach it, and list the proxy's address under **Known proxies** (Dashboard → Networking; `KnownProxies` in `network.toml`). Otherwise every client appears to come from the proxy. A proxy on the same machine, over the socket or over loopback, is trusted without this.

The full guide covers HTTP/3, compression, system settings and the reasons behind each line: [docs/reverse-proxy.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/reverse-proxy.md).

## 6. First start and the setup wizard

Open `http://<server>:8096/web/`, or your proxy's address, and follow the wizard:

1. the server's name and display language;
2. the administrator account;
3. your libraries: one per kind of media (Movies, Shows, Music, …), each on the folders your *arr app writes to;
4. the metadata language and country;
5. whether to allow remote access.

The first scan starts right away. It reads the NFO files and artwork the *arr apps wrote. It does not contact any online metadata service. The existing Jellyfin apps (Android, Android TV, iOS, Findroid, Swiftfin, Kodi, Infuse and others) can then connect to the same address, as they would to Jellyfin.

## Moving from Jellyfin

`foxden import` copies a Jellyfin 10.11 installation into a new Foxden database. It copies:

- the server settings and the server's id, so apps recognise it;
- libraries and their options;
- users with their passwords, permissions and preferences;
- API keys and devices: signed-in apps stay signed in;
- items with your metadata edits, and their images;
- watched state, resume points, favourites, ratings, playlists and collections.

Plugins are not imported.

Run it **before Foxden's first start**:

1. Stop Jellyfin and back up its data folder.
2. Create an empty database (step 2 above). The import refuses a database that already has users, libraries or items.
3. Do a dry run. It only reports what it would import:

   ```sh
   foxden import /var/lib/jellyfin --jellyfin-config-dir /etc/jellyfin --dry-run
   ```

   The path is Jellyfin's program data folder: `/config` in its container, or `/var/lib/jellyfin` for the distribution packages, whose configuration is in `/etc/jellyfin`.
4. Import, giving the same data folder and database Foxden will run with:

   ```sh
   sudo -u foxden foxden import /var/lib/jellyfin --jellyfin-config-dir /etc/jellyfin \
       --datadir /var/lib/foxden --database-url 'postgres:///foxden?host=/run/postgresql&user=foxden'
   ```

   If your media now lives at a different path than Jellyfin saw (a container's `/media`, say), add `--map /media=/srv/media` for each moved folder. An item's id comes from its path. Items at a new path keep their watched state and playlists, but apps that remembered them (a resume link, a download) have to find them again.
5. Start Foxden.

The import writes the database in one transaction. If anything fails, nothing is kept and you can simply run it again. Details: [docs/importing.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/importing.md).

## Hardware transcoding

There is nothing to turn on. At start, Foxden looks for a GPU with Vulkan Video and uses it when present. Its log lists what the GPU can decode and encode. Jellyfin's choices (VAAPI, QSV, NVENC) are not used.

- **AMD** (Mesa RADV) and **NVIDIA** (proprietary driver): work as they are.
- **Intel** (Mesa ANV): Mesa offers Vulkan Video only behind a debug switch. Turn on **IntelVulkanVideo** (`IntelVulkanVideo = true` in `transcoding.toml`) and restart. Alternatively, set `ANV_DEBUG=video-decode,video-encode` in the environment file. ANV encodes only on the Arc A-series and older.
- The service user needs the `render` and `video` groups, and the unit must not have `PrivateDevices=`.
- While only one app is playing a GPU transcode, Foxden makes the next segment on a second encoder as the app fetches the current one: segments come about twice as fast, at twice the GPU memory and two encode sessions. As soon as a second GPU playback starts, each uses one encoder. If the GPU refuses the second encoder (some drivers cap encode sessions), the playback goes on with one. If it cannot open a playback at all, Foxden tries once more half a second later and then hands the playback to ffmpeg (unless the fallback policy is Fail); a playback the GPU already started stays on the GPU. Playbacks that burn in picture subtitles (PGS, VobSub) always use one. A playback alone on the GPU also encodes the segments it makes ahead in H.264 and AV1 at a slower, slightly better encoder quality setting (about one VMAF point at the same bit rate); segments an app is waiting for (the start, after a seek) and playbacks that share the GPU use the default.

What each codec does on each path is listed in [docs/codec-status.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/codec-status.md).

## Updating

1. Back up the database (`pg_dump`; see [docs/postgresql.md](https://github.com/lordkitsuna/Foxden/blob/main/docs/postgresql.md#backups)).
2. Install the new package or binary and **replace the whole `web/` folder**.
3. Restart: `sudo systemctl restart foxden`. Database changes are applied at start.

Foxden can also make its own backups (Dashboard → Backups).

## Troubleshooting

| Symptom | Look at |
|---|---|
| The service keeps restarting | `journalctl -u foxden`: usually `DATABASE_URL` is wrong or PostgreSQL is not running. `/health` answers `Unhealthy` while the database is unreachable. |
| Libraries are empty | The `foxden` user cannot read the media folders. Check with `sudo -u foxden ls /path/to/media`. |
| Deleted files stay in the library | A scan removes nothing while a media folder is empty or a folder below it cannot be read: an unmounted share would otherwise empty the library. The log names the folder (`media folder is empty`, `cannot read folder`). |
| Titles, posters or seasons are wrong | The layout or NFO files; see [Media and Metadata](Media-and-Metadata). |
| Every client shows the proxy's address, or remote-access rules misfire | Add the proxy to **Known proxies**. |
| ffmpeg fails only under Foxden (drivers or fonts in unusual places) | Set `FOXDEN_SANDBOX=off` to rule out the sandbox. The log says when it is off. |
| No GPU in the log | The `render`/`video` groups, `PrivateDevices=`, and on Intel **IntelVulkanVideo**. |
| More detail in the log | `RUST_LOG=debug` in the environment file (or `RUST_LOG=info,foxden_media=debug` for one area). |
