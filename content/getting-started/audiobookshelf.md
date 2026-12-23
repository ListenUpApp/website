+++
title = "Moving from Audiobookshelf"
weight = 20
description = "Bring your books, listening progress and history across, and keep both servers running while you decide."
[params]
eyebrow = "Getting Started"
lede = "ListenUp reads the same folders as Audiobookshelf and can import your listening history. You can run both side by side until you're sure."
+++

## What comes across

| | |
| --- | --- |
| **Books** | ✅ Scanned from the same folders |
| **Listening progress** | ✅ Imported, for each person |
| **Listening history** | ✅ Imported, and counted in stats |
| **Details you edited in Audiobookshelf** | Only if they're saved beside your books. [See step 1](#metadata) |
| **Accounts and passwords** | ❌ Each person makes a ListenUp account |
| **Bookmarks, collections and playlists** | ❌ |
| **Podcasts** | ❌ ListenUp is for audiobooks only |

Not sure yet? See [how the two compare](/getting-started/introduction/).

> [!TIP]
> **It's safe to try.** Mount your audiobooks read-only (`:ro`) and ListenUp can't change a thing in the folder. Audiobookshelf carries on as before.

## 1. Save your edits beside your books {#metadata}

If you've corrected titles or series in Audiobookshelf, those edits normally live in its own data folder, where ListenUp can't see them. To bring them along, open Audiobookshelf's settings and turn on **Store metadata with item**. Turn on **Store covers with item** too if you've chosen covers there.

From then on, Audiobookshelf writes a `metadata.json` into a book's folder, and ListenUp [reads it before anything else](/library/folder-structure/#extra-metadata-sidecar-files).

> [!NOTE]
> Turning this on doesn't write files for books you already have. Each one gets its file the next time Audiobookshelf saves a change to it.

Haven't edited much? Skip this step. ListenUp reads your tags and folder names, and you can [match books](/library/metadata-matching/) afterwards.

## 2. Install ListenUp and scan {#scan}

[Install the server](/getting-started/installation/) and point it at the folder Audiobookshelf uses. The two use different default ports, so they can share a machine.

Wait for the first scan to finish. The import can only match books that ListenUp already has.

## 3. Add your people {#people}

Everyone whose history you want needs a ListenUp account first. [Invite them](/admin/people/#invites), and use **the same email address** as in Audiobookshelf if you can. It makes it easier to tell who is who when you import.

## 4. Import {#import}

{{< steps >}}

{{< step "Make a backup in Audiobookshelf" >}}
In its settings, open **Backups**, choose **Create Backup**, and download the `.audiobookshelf` file.
{{< /step >}}

{{< step "Upload it to ListenUp" >}}
Open **Administration → Import from Audiobookshelf** (**Admin → Imports** on the web) and choose the file. ListenUp looks through it and matches the books. Nothing is written yet.
{{< /step >}}

{{< step "Say who is who" >}}
Choose the ListenUp account for each Audiobookshelf user. **Anyone you leave undecided is skipped**, and none of their history comes across.
{{< /step >}}

{{< step "Check the books" >}}
Books are paired by ASIN, then ISBN, then folder path, then exact title and author. If more than one book fits, ListenUp asks you rather than guessing.
{{< /step >}}

{{< step "Apply" >}}
Progress and history are written, stats are worked out again, and everyone's apps pick it up.
{{< /step >}}

{{< /steps >}}

{{< shots >}}
{{< shot android="import-review-android.png" caption="Assign each person, or skip them" >}}
{{< /shots >}}

## Good to know

- **Books that aren't in ListenUp are skipped**, and the result tells you how many. Add them, scan, and import again.
- **Importing twice is safe.** Upload the backup again; nothing is counted twice.
- **The most recent listening wins.** If you've already gone further in ListenUp, an older position from the backup won't replace it.
- **Streaks can shift by a day.** Imported listening is dated in UTC, so late-evening sessions may land on the next day.

## When you're ready to switch

Once everyone's history looks right, stop Audiobookshelf. Before you delete its data folder, keep one last backup file somewhere safe.
