+++
title = "Reverse proxy & HTTPS"
weight = 20
description = "ListenUp is built for private networks. If you must reach it from outside, prefer a VPN — or proxy at your own risk."
[params]
eyebrow = "Server Setup"
lede = "ListenUp belongs on your private network. For access from outside, reach for a VPN first — a reverse proxy is the at-your-own-risk alternative."
+++

The server speaks plain HTTP on its `PORT` (default `8080`). A reverse proxy sits in front, terminates TLS, and forwards requests to it. ListenUp keeps connections open for **WebSocket** (live RPC streaming) and **Server-Sent Events** (the cross-device sync feed), so the one thing every proxy config must get right is **letting those streams through without buffering or premature timeouts**.

> [!WARNING]
> **ListenUp is designed for private networks.** The server is hardened for a household of trusted users, not for hostile internet traffic. Keep it on your LAN, or reach it from outside over a VPN like Tailscale or WireGuard — the apps then connect straight to `http://your-host:8080`, no proxy or certificate required. **The [web client](/apps/web/) still works there**, but cannot keep your library on the device without TLS — browsers only allow its local storage on a secure origin, so it reloads from the server each visit. Exposing the server directly to the public internet is unsupported: if you do it anyway, it's at your own risk — keep the server updated and prefer a proxy that fails closed.

## Caddy

Caddy is the shortest path: it provisions and renews certificates automatically, and proxies WebSocket and SSE correctly out of the box.

```caddyfile {file="Caddyfile"}
listen.example.com {
    reverse_proxy localhost:8080
}
```

## Nginx

Nginx needs a little more: the WebSocket upgrade mapping, and `proxy_buffering off` so SSE messages flush immediately rather than piling up in a buffer.

```nginx {file="nginx.conf"}
# In the http { } block, maps the Upgrade header for WebSockets.
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl;
    server_name listen.example.com;

    # ssl_certificate     /path/to/fullchain.pem;
    # ssl_certificate_key /path/to/privkey.pem;

    location / {
        proxy_pass         http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header   Host $host;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection $connection_upgrade;

        # Server-Sent Events: stream immediately, don't buffer or time out.
        proxy_buffering    off;
        proxy_read_timeout 1h;
    }
}
```

## Traefik

Traefik streams responses without buffering by default, so a standard `Host`-rule router pointed at the container on port `8080` works for both WebSocket and SSE. No special middleware required. Use its built-in ACME resolver for automatic certificates.

## Tell the server it's behind a proxy {#trust-proxy}

Behind a proxy, every request reaches ListenUp from the proxy's address. The server limits sign-in attempts per address, so without help it sees all your users as one visitor, and one person's failed sign-ins can lock everyone out for a minute.

Your proxy adds the real address in the `X-Forwarded-For` header. ListenUp believes that header only when it comes from a proxy it trusts.

- **Proxy or tunnel on the same host, reaching ListenUp at `127.0.0.1`:** nothing to set. The server's own host is trusted by default. This is the usual case with host networking.
- **Proxy in another container, or on another machine:** list its address in `LISTENUP_TRUSTED_PROXIES`. The same goes for a ListenUp container on bridge networking, which sees even a proxy on its own host arrive from Docker's gateway address.

The setting takes addresses and ranges, separated by commas. It replaces the default, so keep the first two entries if something on the host itself also forwards to ListenUp:

```bash
LISTENUP_TRUSTED_PROXIES=127.0.0.1/32,::1/128,172.18.0.0/16
```

To find the range a Docker network uses, run `docker network inspect <network>` and look for `Subnet`.

> [!WARNING]
> List only your proxies, never a range your listeners connect from. Anyone at a trusted address can claim to be someone else and dodge the limits.

An entry that isn't an address or a range stops the server at startup, and the error names it.

> [!NOTE]
> **Upgrading from v0.9.17 or earlier?** `LISTENUP_TRUST_PROXY` no longer does anything. The server ignores it and logs a warning. Replace it with `LISTENUP_TRUSTED_PROXIES`, or just remove it if your proxy is on the same host.

## Set the Remote URL

Whichever proxy you use, finish in the app: open **Administration → Settings** and set the **Remote URL** to your public address (`https://listen.example.com`). That's the address ListenUp bakes into invite links and advertises on your network.

> [!TIP]
> There's no base-URL environment variable to set. ListenUp builds media URLs relative to whatever address the app is connected to, so the only thing to configure is the **Remote URL** above, used for invite links and local discovery.
