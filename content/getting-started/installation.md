+++
title = "Installation"
weight = 10
description = "Run the ListenUp server with Docker, then finish setup from the app or an HTTPS browser session."
aliases = ["/setup/"]   # short address the apps show; keep it working
[params]
eyebrow = "Getting Started"
lede = "Stand up your own ListenUp server with Docker: one container, one data volume, and your audiobooks. Then finish setup from the app."
+++

> [!NOTE]
> ListenUp is **server software you host yourself**. There's no cloud account and nothing to sign up for. You run the server, then reach it from a browser or connect the apps to it. Your files and listening history never leave your machine.

## System requirements

ListenUp's server is a small native binary, so it's happy on modest hardware.

- **CPU & OS**: a 64-bit **x86 (amd64)** Linux host with Docker. The server currently ships as a native `linux/amd64` image; arm64 isn't supported yet.
- **Memory**: light. There's no JVM, so a small VPS, a NAS, or a spare home server is plenty.
- **Storage**: room for your audiobooks, plus a little for ListenUp's own data directory (the database and cached cover art). If people will listen in a browser, allow up to 10 GB more for [transcoded audio](/server/transcoding/).
- **Apps**: iOS 26 or later, Android 11 or later (Android TV included), tvOS 26 or later, or any current browser.

> [!TIP]
> **Already running a media server?** ListenUp sits comfortably alongside Plex, Jellyfin or *arr stacks. Give it its own port (default `8080`) and point it at a read-only mount of your audiobook folder.

## Install with Docker

ListenUp ships as a single image: `ghcr.io/listenupapp/listenup-server`. It needs one persistent volume for its own data (the directory pointed to by `LISTENUP_HOME`) and a mount for your audiobooks. Run it with **host networking** so the apps discover it automatically on your LAN — see [Networking & discovery](#networking) for why, and for the reverse-proxy alternative.

```bash {file="terminal"}
docker run -d --name listenup \
    --network host \
    -v listenup-data:/data \
    -v /mnt/media/audiobooks:/audiobooks:ro \
    -e LISTENUP_HOME=/data \
    -e LISTENUP_LIBRARY_PATH=/audiobooks \
    --restart unless-stopped \
    ghcr.io/listenupapp/listenup-server:latest
```

Most people prefer a **Compose file** they can version-control. Drop this in a `docker-compose.yml` and run `docker compose up -d`:

```yaml {file="docker-compose.yml"}
services:
  listenup:
    image: ghcr.io/listenupapp/listenup-server:latest
    container_name: listenup
    network_mode: host
    environment:
      LISTENUP_HOME: /data
      LISTENUP_LIBRARY_PATH: /audiobooks
    volumes:
      - listenup-data:/data
      - /mnt/media/audiobooks:/audiobooks:ro
    restart: unless-stopped

volumes:
  listenup-data:
```

> [!NOTE]
> These examples mount your audiobooks **read-only** (`:ro`), which guarantees ListenUp can't change anything in that folder. That's the cautious choice, and a few features need the opposite. See [Read-only or writable?](#read-only-or-writable) below.

`LISTENUP_LIBRARY_PATH` is optional: leave it unset to start with an empty library and add your folders later from the app. Multiple folders are separated by `:` (for example `-e LISTENUP_LIBRARY_PATH=/audiobooks:/podcasts`). See the [Configuration reference](/server/configuration/) for every setting.

### Read-only or writable? {#read-only-or-writable}

ListenUp **never changes your audio files**: it doesn't write tags into them or re-encode them. What it can do, when the folder is writable, is work *around* them.

| | Read-only (`:ro`) | Writable |
| --- | --- | --- |
| Scanning, playback, matching, editing | ✅ | ✅ |
| Edits saved beside each book in a `listenup.json` file | ❌ kept in the database only | ✅ |
| [Uploading books](/admin/editing/#uploading-books) from the apps | ❌ | ✅ |
| [Organising files](/admin/editing/#organising-files) into folders | ❌ | ✅ |
| [Deleting a book](/admin/editing/#deleting-a-book) from the apps | ❌ | ✅ |

With a read-only mount those features report that the folder isn't writable, and everything else carries on. The server notes it in the log at startup.

Choose **read-only** if another tool manages your files, or you simply want the guarantee. Choose **writable** (drop the `:ro`) if you want ListenUp to manage the library: with it, the only files it creates unasked are the small `listenup.json` beside a book you've edited and a momentary empty file at startup to test the folder. Moving and deleting only ever happen when an admin asks.

### Data directory permissions {#data-directory-permissions}

The server runs as a **non-root user (uid 65532)** and writes its database, server secret, and cached cover art under `/data`. How you mount `/data` decides whether that just works:

- **Named volume** (the examples above — `listenup-data:/data`) — **just works.** A fresh volume inherits the right ownership automatically. This is the recommended setup.
- **Bind mount** (`-v /your/host/path:/data`) — your host folder is owned by *your* user, which uid 65532 can't write, so the server stops at startup with a data-directory permission error. Fix it either way:
  - **Run as your host user** — add `--user $(id -u):$(id -g)` (Compose: `user: "1000:1000"`). Your folder is owned by you, so this is usually cleanest. **Or**
  - **Give the container's user ownership** — `chown -R 65532:65532 /your/host/path`.

If startup fails with a message about not being able to write its data directory, this is why.

### Networking & discovery {#networking}

ListenUp announces itself on your LAN over mDNS, so the apps find it with no setup. That announcement only reaches your network with **host networking** (`--network host` / `network_mode: host`) — which is why the recipes above use it. On Docker's default bridge network the announcement stays trapped inside the container and discovery silently fails. Host networking is Linux-host only and shares the host's network stack, so the server binds the host's `:8080` directly (no port mapping).

Prefer to keep the container isolated, run on Docker Desktop (macOS/Windows), or put ListenUp behind a reverse proxy for internet access? Use **bridge networking** instead — publish the port and skip auto-discovery:

```bash {file="terminal"}
docker run -d --name listenup \
    -p 8080:8080 \
    -v listenup-data:/data \
    -v /mnt/media/audiobooks:/audiobooks:ro \
    -e LISTENUP_HOME=/data \
    --restart unless-stopped \
    ghcr.io/listenupapp/listenup-server:latest
```

On bridge networking the apps won't discover the server automatically — enter its address by hand instead (for example `http://your-host:8080`). ListenUp is designed for private networks — for remote access, prefer a VPN like Tailscale; a public [reverse proxy](/server/reverse-proxy/) is the at-your-own-risk alternative.

### Verify it's running

Once the container is up, check the health endpoint. A `200 OK` whose body starts with `"status":"ok"` means the server is ready; the rest is the version and uptime.

```bash {file="terminal"}
curl http://localhost:8080/healthz
# {"status":"ok", …}
```

## First-run setup {#first-run}

Set the server up **from the phone app**, or **from a browser** — either works. Either one walks you through creating the owner account, and everything below works the same in both.

> [!NOTE]
> The [web client](/apps/web/) works over plain `http://` too, but cannot keep your library on the device there — browsers only allow its local storage on a secure origin, so it reloads from the server each visit and says so. With HTTPS in front, it persists. The apps are unaffected. See [Reverse proxy & HTTPS](/server/reverse-proxy/).

{{< steps >}}

{{< step "Connect the app, or open the server" >}}
**In the app:** get ListenUp for [iOS](/apps/ios/) or [Android](/apps/android/). On the same LAN it discovers your server automatically; if you used bridge networking or you're on a different network, enter its address instead (for example `http://your-host:8080`).

**In a browser:** go to your server's address (for example `http://your-host:8080`). The web client is served by the server itself, so there is nothing to install and no server to choose — see the note above on what plain `http://` costs.
{{< /step >}}

{{< step "Create the owner account" >}}
The first account you make becomes the server **owner**, with full control over users, libraries, collections, and settings. There's no email reset; this is your server, so pick a strong password.
{{< /step >}}

{{< step "Add your library" >}}
If you didn't set `LISTENUP_LIBRARY_PATH`, add your audiobook folders from **Administration**. ListenUp walks the folders, groups files into books, and reads embedded tags. A few thousand titles take a couple of minutes, and books stream in as they're found.
{{< /step >}}

{{< step "Match metadata" >}}
For anything missing a cover or author, fetch details by title, author, or ASIN: covers, series order, narrators, and descriptions, all in one pass.
{{< /step >}}

{{< /steps >}}

> [!TIP]
> To bring in family or friends, open **Administration → Invites** and share an invite link. New sign-ups otherwise follow your [registration policy](/server/configuration/) (an approval queue by default).

## Next steps

With the server running and the app connected, the Server Setup guides cover the rest:

- **[Configuration](/server/configuration/)**: every environment variable.
- **[Reverse proxy & HTTPS](/server/reverse-proxy/)**: remote-access options — VPN first, proxy at your own risk.
- **[Updating](/server/updating/)**: pull a new image and restart.
- **[Transcoding](/server/transcoding/)**: what the server converts for browsers, and how to tune it.
- **[Backups](/server/backups/)**: snapshots and restore.
- **[Moving from Audiobookshelf](/getting-started/audiobookshelf/)**: bring your progress and history across.
- **[Logs & health](/server/logs/)**: where to look when something goes wrong.
