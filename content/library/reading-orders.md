+++
title = "Reading orders"
weight = 55
description = "Read a series in the order you choose, follow one a friend made, and see what's up next."
[params]
eyebrow = "Library"
lede = "Some series have more than one right order. Choose the one you want to follow, or make your own, and ListenUp keeps track of what comes next."
+++

> [!IMPORTANT]
> Reading orders need **v0.9.21 or later**, on the server as well as in the app.

## Choosing an order

Every series page lets you choose its order, just above the list of books. On the web, that's the **Order** button. Two are built in:

- **Series order**, the default: by book number. If the series contains others, it goes through each of those in turn, then the series' own books.
- **Publication order**: by release date. Books with no date come last.

After those come any orders people on your server have made.

{{< shots >}}
{{< shot android="reading-orders-android.png" caption="Every order for a series" >}}
{{< shot android="series-order-android.png" caption="The series page, following one" >}}
{{< /shots >}}

Pick one and you're **following** it: the page lists the books in that order and picks out the one that's next. Change your mind and you can undo it, or pick another. Following is personal, so it changes the page for you and nobody else.

A book's own page lists the reading orders it's in, and its place in each. Open an order from there and you're **Just looking** until you choose to follow it.

### Series inside series

When you follow an order on a series, the series inside it use that order too. You can choose a different one on any of them, and that changes only that series and the ones inside it.

A smaller series might hold just some of an order's books. Its page shows those, with their numbers from the full order, and a link to see the whole thing.

## Up next

Follow an order someone made, finish a book in it, and Home shows an **Up next** card with the book that follows and your place, such as "Up next · 8 of 12."

- The card waits while you have a book from that order in progress.
- Following several? Home shows up to three, starting with the one you finished a book in most recently.

{{< webshot src="web-up-next.png" alt="Home in the web client, with an Up next card for The Sign of the Four, book 3 of 9 in Story order" caption="Home, after finishing the second book in an order: the third is up next" >}}

## Making an order

{{< steps >}}

{{< step "Start it from the series" >}}
On the series page, open the list of orders and choose **New reading order**. Give it a name.
{{< /step >}}

{{< step "Add books" >}}
Pick them from the series, or from any series inside it. They're added at the end.
{{< /step >}}

{{< step "Arrange them" >}}
Drag books into place, or use the buttons and menu beside each book to move it.
{{< /step >}}

{{< /steps >}}

{{< webshot src="web-reading-order-editor.png" alt="Editing a reading order in the web client, with the books in order on the left and the series' books to add on the right" caption="Arranging an order in the web client" >}}

You follow an order you make from the start.

To cover a whole universe, make the order on the **outermost** series, since an order can't include books from outside the series it's made on.

Changes save as you go. If you're offline, they're kept on your device and shared once you reconnect.

> [!TIP]
> When new books join the series later, the editor tells you which ones aren't in your order and offers to add them.

## Who can see and change an order

- **Everyone who can see the series** sees its orders and can follow them. Books hidden from someone by a [collection](/admin/collections/) are left out of the order they see, with no gap in the numbers.
- **Its maker and admins** can edit or delete it.
- **Making one** needs the **Make reading orders** permission. Members have it unless an admin turns it off. See [People & permissions](/admin/people/).

Deleting an order never touches books or progress. Anyone following it simply stops following it.

## Reading order or shelf?

Use a **reading order** when the books belong to one series and the sequence matters to more people than you. Use a [shelf](/library/shelves/) for a list of unrelated books, or one you'd rather keep private.
