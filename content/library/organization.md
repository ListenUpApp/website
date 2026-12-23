+++
title = "Organizing your library"
weight = 5
description = "Which tool does what: folders, series, reading orders, genres, tags, shelves and collections."
[params]
eyebrow = "Library"
lede = "ListenUp has several ways to group books, and each answers a different question. Pick the one that matches yours, then follow the link for the details."
+++

## Which one do I want? {#which}

| You want to… | Use | Who can |
| --- | --- | --- |
| Get books into ListenUp correctly | [Folders](#folders) | Whoever runs the server |
| Keep a trilogy or a universe together | [Series](#series) | Anyone who can edit metadata |
| Read a series in a different order | [Reading orders](#series) | Every member, unless an admin turns it off |
| Browse by kind of book or by feel | [Genres, tags and moods](#genres) | Anyone who can edit metadata |
| Keep a list of your own | [Shelves](#shelves) | Every member |
| Decide who can see a book | [Collections](#collections) | Admins |

There is always just **one library**. You don't split it to separate the kids' books from yours, or fantasy from history; you group what's in it.

## Folders: how books get in {#folders}

Your folders tell ListenUp what a book *is*: which files belong together, and who wrote it. **Author / Series / Title** is the layout to aim for, with one folder per book. See [Folder structure](/library/folder-structure/).

After that, folders stop mattering for browsing. Nobody sees them in the apps, so there's no need to arrange them by genre or by reader.

Already have a messy folder? You have two choices:

- **Leave it.** Fix titles, authors and series [in the app](/library/metadata-matching/). Your files stay where they are.
- **Tidy it.** An admin can run **Organize library**, which previews every move before making any. The library must be mounted writable. See [Organising files](/admin/editing/#organising-files).

{{< webshot src="web-file-organization.png" alt="File organization in the web client, with choices for folder structure, series number style and author name style" caption="File organization: choose how folders are named before you organize" >}}

## Series and reading orders {#series}

A **series** holds books that belong together, each with its number. A series can sit **inside another**, so a trilogy can be part of a larger universe and still have its own page. See [Series](/admin/editing/#series).

A **reading order** is a route through a series: by release date, by story, or however a friend swears you should do it. Books stay in their series whatever order you follow, and two people can follow different ones. See [Reading orders](/library/reading-orders/).

## Genres, tags and moods {#genres}

All three describe a book, and tapping any of them shows every other book that shares it.

- **Genres** say what kind of book it is. They form a tree, so *Epic Fantasy* can sit under *Fantasy*. Matching a book usually fills these in.
- **Tags** are free-form labels: "award winner," "full cast," "road trip."
- **Moods** say how it feels.

These are shared with everyone on the server. For a label only you care about, use a shelf.

## Shelves: your own lists {#shelves}

A **shelf** is a list you make for yourself, in any order you like. Keep it private or let others see it. Putting a book on a shelf changes nothing for anyone else. See [Shelves](/library/shelves/).

## Collections: who sees what {#collections}

A **collection** controls access. Put a book in one and only the people with access to that collection can see it; for everyone else, it isn't there. See [Collections](/admin/collections/).

> [!WARNING]
> Don't use a collection just to group books. Adding a book to one **hides it** from everyone who doesn't have access. If you only want a list, use a shelf.

To check new books before anyone sees them, turn on the [Inbox](/admin/collections/#inbox).

## Tidying up duplicates {#duplicates}

The same author spelled two ways, or a series that arrived twice, is best **merged** rather than fixed book by book:

- **People:** see [Contributors](/library/contributors/).
- **Series and genres:** see [Editing your library](/admin/editing/#series).

Merging needs the **Curate library** permission. Series and genre merges can be undone.

## A good order to do it in {#order}

{{< steps >}}

{{< step "Sort the folders" >}}
One folder per book. It saves the most work later.
{{< /step >}}

{{< step "Match your books" >}}
[Matching](/library/metadata-matching/) fills in covers, series, genres and narrators.
{{< /step >}}

{{< step "Merge the duplicates" >}}
Authors first, then series. Matching brings in consistent names, so there's less to merge once it's done.
{{< /step >}}

{{< step "Set up access, then shelves" >}}
Make any [collections](/admin/collections/) before you invite people. Shelves can come whenever you like.
{{< /step >}}

{{< /steps >}}
