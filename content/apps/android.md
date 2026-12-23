+++
title = "Android"
weight = 20
description = "Install and connect on Android"
[params]
eyebrow = "Apps"
lede = "Get the ListenUp beta on Android, connect to your server, and sign in."
+++

## Get the beta

Install ListenUp from [Google Play](https://play.google.com/store/apps/details?id=com.calypsan.listenup.client). The [GitHub Releases page](https://github.com/ListenUpApp/ListenUp/releases) has the same app as an APK, if you'd rather install it yourself.

## Connect to your server {#connect}

{{< steps >}}

{{< step "Find your server" >}}
On first launch, ListenUp looks for servers on your local network via **mDNS** and lists what it finds, alongside any servers you've connected to before. Pick yours and continue — or hit **rescan** if it hasn't shown up yet.
{{< /step >}}

{{< step "Or enter it manually" >}}
If your server doesn't show up — bridge networking, a different network, or a reverse proxy in front of it — use **Add server manually** to type the address directly (for example `http://your-host:8080`). See [Networking & discovery](/getting-started/installation/#networking) for why discovery sometimes can't reach the server.
{{< /step >}}

{{< /steps >}}

## Sign in

Three ways to get into a server, depending on your situation:

- **Fresh server?** The first account you create becomes the server owner. See [First-run setup](/getting-started/installation/#first-run).
- **Invited by someone?** Open the invite link on your phone and it deep-links straight into the join flow, with the server and an invite code already filled in. A code can also be typed in by hand.
- **Already have an account?** Sign in, or register a new one — new sign-ups follow the server's [registration policy](/server/configuration/), an approval queue by default.

## Next steps

- **[Downloads & storage](/apps/downloads-and-storage/)**: how offline listening and on-device storage work.
- **[Siri & assistants](/apps/assistants/)**: play a book or set a sleep timer by asking.
- **[Installation](/getting-started/installation/)**: setting up the server itself.
