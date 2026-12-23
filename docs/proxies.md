<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Behind nginx and Cloudflare

# Behind nginx and Cloudflare

Behind a proxy, the socket's other end is the proxy, so bans and whitelists have to go by what the proxy says about
who's connecting. That's only believed from proxies named on the [Proxy](proxy.md) page, or from Cloudflare by its
published addresses. From anyone else, `X-Forwarded-For` and the rest are ignored, since anyone can write them.

## Who's believed

| Header | How it's read |
|---|---|
| `X-Forwarded-For` | from the right: each proxy adds to its end, so the first address that isn't a trusted proxy (or Cloudflare) is the client, and whatever a client wrote further left gets nowhere |
| `X-Real-IP` | only with **The proxy says who's connecting with X-Real-IP alone** ticked, and then `X-Forwarded-For` is ignored. It's one header or the other: a proxy that sets one passes on whatever a client wrote in the other |
| `CF-Connecting-IP` | only when the address that passed the request on really is Cloudflare's, so a request sent straight to nginx with that header in it gets nowhere |
| `X-Forwarded-Proto` | whether the client's own connection was TLS. Every hop has to say `https` |
| `X-Forwarded-Host` | the address the client used, for the addresses the server gives back, like Nextcloud's login |
| `X-Forwarded-Prefix` | when the proxy serves the server under a longer address, like `/files/`: the part it takes off |

If proxy headers come from an address that isn't trusted, they're ignored, the [Log](log.md) says so once, and
[Status](status.md) says: **Proxy headers have come from 127.0.0.1, which isn't a trusted proxy, so they were
ignored.** Until that proxy is trusted, every client looks like it, and one person's failed logins would ban them all.

## Logins through a proxy

A login is only taken if the password has been safe the whole way:

- the proxy has to say the client's own connection was TLS (`X-Forwarded-Proto: https`), and
- the stretch from the proxy to the server has to be TLS too, or stay on this machine.

For a proxy on another machine over a network you trust with passwords, like the one between containers on a machine,
**Take logins from a proxy on another machine over plain HTTP** allows that last stretch in the clear. Otherwise,
have the proxy connect with TLS.

## nginx

[`deploy/nginx.conf`](../deploy/nginx.conf) has what it takes. The server listens in the clear on the loopback address,
which takes this in [webdav-server.json](configuration.md), and a restart:

```json
"listen": [{ "address": "127.0.0.1", "port": 8080, "tls": false }]
```

Then on the [Proxy](proxy.md) page, add `127.0.0.1` to **Trusted proxies**, and **Save**. The page shows the `location`
block, under **For nginx**; the file has the same, with the server around it, and `X-Forwarded-Host` as well:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_request_buffering off;
    proxy_buffering off;
    client_max_body_size 0;
    proxy_read_timeout 1h;
    proxy_send_timeout 1h;
}
```

| | |
|---|---|
| `X-Forwarded-For $proxy_add_x_forwarded_for` | added to, not replaced, since the server reads it from the right. Make sure nginx sets it and `X-Forwarded-Proto`, since a client's own values pass straight through a proxy that doesn't |
| `client_max_body_size 0`, `proxy_request_buffering off`, `proxy_buffering off` | what's uploaded goes straight through to the server, which holds it to the quotas as it arrives. Left at their defaults, these turn a large upload into a large file in nginx's own temporary folder, or a `413` |
| Under a longer address | `location /files/ { proxy_pass http://127.0.0.1:8080/; proxy_set_header X-Forwarded-Prefix /files; ... }` |

If your proxy can only send `X-Real-IP`, tick **The proxy says who's connecting with X-Real-IP alone**.

## Cloudflare

Tick **Behind Cloudflare** on the [Proxy](proxy.md) page. The server then believes Cloudflare's headers from its
published networks, and from nowhere else. The list is built in, and while this is ticked the server updates it from
`www.cloudflare.com` once a day; **Update Cloudflare's addresses now** does it at once.

| | |
|---|---|
| **SSL/TLS** | set it to **Full (strict)**, with a real certificate or a Cloudflare origin certificate on the server. **Flexible** sends everything between Cloudflare and the server in the clear, so logins are refused |
| **100 MB** | Cloudflare's free plans limit a single request to 100 MB. Nextcloud clients get past that by uploading in chunks; other WebDAV clients can't |
| **Methods** | whether Cloudflare's rules let every WebDAV method through depends on your zone, so try yours |

**Both:** name nginx as a trusted proxy, and tick **Behind Cloudflare**.

## Going around the proxy

**Close any connection that doesn't come through a proxy** closes every connection that isn't from a trusted proxy,
Cloudflare (when ticked) or this machine, at the door. The firewall is still the better place for that.

## Bans behind a proxy

Behind a proxy the server can't close the client's own socket, only its own side. Over HTTP/1.1 that closes the
connection to the proxy, and the client gets an error from the proxy. Over HTTP/2 other people's requests may be on
the same connection, so only that request is cut. A banned client costs the proxy more than it would cost the server
alone: for that, ban it at the proxy too.

## The address clients use

**The address clients use** on the [Proxy](proxy.md) page, like `https://files.example.com`, is where Nextcloud
clients are sent to log in. Empty, the server goes by what each request says.

← [Logins, bans and whitelists](logins.md) · [Contents](README.md) · [Connect to a server](connect.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
