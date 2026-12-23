+++
title = "Troubleshooting"
weight = 5
description = "Fixes for the problems people hit most: connecting, playback, missing books, sync and downloads."
[params]
eyebrow = "Help"
lede = "Find what you're seeing, and try the fixes in order. If none of them work, the last section covers what to send us."
+++

> [!TIP]
> **Try this first: update both the server and the app.** New features often need both, and an older server is a common cause of a setting that won't stick. Your app shows both versions in **Settings → About**.

## Connecting

### The app doesn't find my server {#not-found}

1. **Same network?** Your phone must be on the same network as the server, on Wi-Fi, and not on a guest network.
2. **Permission.** On iPhone, turn on **Local Network** for ListenUp in the Settings app. On Android, allow **Nearby devices** in the app's permissions.
3. **Docker networking.** Discovery only works with host networking. See [Networking & discovery](/getting-started/installation/#networking).
4. **Type the address instead.** This always works if the server is reachable: `http://your-host:8080`.

### Typing the address doesn't work either {#cant-connect}

Open `http://your-host:8080/healthz` in your phone's browser.

- **You see `"status":"ok"`:** the server is fine. Check the address in the app, including `http://` or `https://` and the port.
- **Nothing loads:** the server isn't running, or a firewall is in the way. Check `docker logs listenup`.

### The server stops as soon as it starts {#wont-start}

The last lines of `docker logs listenup` say why. The usual reasons:

- **It can't write to its data directory.** See [Data directory permissions](/getting-started/installation/#data-directory-permissions).
- **Another copy is already using the same data directory.**
- **A setting has a value it can't read.** The message names it. Check it against [Configuration](/server/configuration/).

### It works at home but not away {#away}

Your server is on your private network, so you need a way in, such as a VPN. See [Reverse proxy & HTTPS](/server/reverse-proxy/).

If it connects but keeps dropping behind a proxy, the proxy is probably buffering or timing out. The [Nginx example](/server/reverse-proxy/#nginx) shows the settings it needs.

### Everyone gets locked out of signing in {#locked-out}

One person's failed sign-ins are being counted against everyone, because the server can't tell people apart behind your proxy. See [Tell the server it's behind a proxy](/server/reverse-proxy/#trust-proxy).

## Playback

When a book can't start, the player says why. Here's what each message means:

| Message | What to do |
| --- | --- |
| **Can't reach your server** | Check the server is running and you're connected. Downloaded books still play. |
| **You're offline** | This book isn't downloaded. Reconnect, or play one that is. |
| **Can't play this audio** | Your device can't decode the format. Try another device. |
| **Can't play this book here** | Your device can't decode it, and the server can't convert it. [See below](#cant-convert). |
| **No longer in your library** | The book was removed, or an admin changed who can see it. |
| **Waiting in the Inbox** | An admin needs to [release it](/admin/collections/#inbox). |
| **Tap Play to start** | Your browser wants a tap before it plays sound. |
| **Your session expired** | Sign in again. Downloaded books keep playing meanwhile. |

### "Can't play this book here" {#cant-convert}

The server normally converts books a device can't play. If it can't:

- Check that `LISTENUP_TRANSCODE_CACHE_BYTES` isn't `0`, which turns conversion off.
- Make sure the server is on **v0.9.15 or later**, which fixed conversion in the official image.
- Running your own build? It needs FFmpeg. See [Transcoding](/server/transcoding/).

### The book paused by itself {#paused}

- **The volume reached zero.** On phones, that [pauses the book](/listening/player/#turning-the-volume-to-zero).
- **A sleep timer ran out.** Check whether [Bedtime](/listening/player/#bedtime) is on.

## Books and scanning

### A book is missing {#missing-book}

1. **Can an admin see it?** If so, it's in a [collection](/admin/collections/) you don't have access to, or waiting in the [Inbox](/admin/collections/#inbox).
2. **Check Needs attention.** An admin will find it in the Inbox. It lists folders the scan couldn't turn into a book, with the reason and the fix.
3. **Check its folder.** Hidden folders, folders with a `.ignore` file, and unfinished downloads are [skipped](/library/folder-structure/#what-listenup-skips).
4. **Can the server read the files?** It runs as its own user, so the files must be readable by it.
5. **Rescan.** On some network shares, ListenUp isn't told about new files. See [Rescanning by hand](/library/scanning/#rescanning-by-hand).

### One book shows up as several {#split-book}

Its files are spread across folders like `Part 1` and `Part 2`, and each folder counts as a book. Put them in one folder, or rename the folders `CD1`, `CD2`. See [Multi-disc books](/library/folder-structure/#multi-file-and-multi-disc-books).

### Several books show up as one {#merged-books}

They share a folder. Give each book its own.

### The title, author or series is wrong {#wrong-details}

ListenUp is reading it from the files or the folder names. [Match the book or edit it](/library/metadata-matching/); your changes [survive later scans](/library/metadata-matching/#will-my-changes-stick).

## Sync and downloads

### My progress is different on another device {#progress}

Open ListenUp on the device you listened on, with a connection, and give it a moment. Listening you did offline is sent when that device reconnects.

On the web, the sidebar says when it last synced. Choose **Refresh now** there to check again.

### A setting turns itself back off {#setting-reverts}

The server is older than the app and doesn't know that setting. [Update the server](/server/updating/).

### A download won't start {#download-waiting}

It says what it's waiting for. By default, downloads wait for Wi-Fi; you can change that with **Download on Wi-Fi only** in Settings. See [Downloads & storage](/apps/downloads-and-storage/).

### The web client reloads everything each visit {#web-reloads}

Browsers only let ListenUp keep your library over HTTPS. It still works over plain HTTP; it just starts fresh each time. See [Web](/apps/web/#https).

## Signing in

### I forgot my password {#password}

Choose **Forgot password?** on the sign-in screen, and an admin can approve it. If you're the only admin, see [When the owner is locked out](/admin/people/#root-reset).

### My account is waiting {#waiting}

New accounts need an admin's approval by default. Ask yours to look under **Pending registrations**.

## Still stuck? {#report}

[Open an issue on GitHub](https://github.com/ListenUpApp/ListenUp/issues/new) with:

- **What you did, what happened,** and what you expected.
- **Your versions**, app and server, from **Settings → About**.
- **Your device** and its iOS, Android or browser version.
- **The app's log:** **Settings → About → Share logs** (**Download logs** on the web).
- **The server's log**, if you run the server. See [Logs & health](/server/logs/).

> [!WARNING]
> GitHub issues are public. Look through a log before you attach it, and remove anything you'd rather not share, such as your server's address.
