<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Proxy

# Proxy

For a server behind nginx, Cloudflare or both. The socket's other end is then the proxy, so bans and whitelists have to
go by what the proxy says about who's connecting, and that's only believed from the proxies named here: from anyone
else, those headers are ignored. Nothing here changes until **Save**, and then it's in force at once. How it all fits
together is in [Behind nginx and Cloudflare](proxies.md).

![Proxy](proxy.png)

| | |
|---|---|
| **Trusted proxies** | one a line: an address or a network. For nginx on the same machine: `127.0.0.1` |
| **The proxy says who's connecting with X-Real-IP alone** | tick this only if your proxy sets `X-Real-IP` and not `X-Forwarded-For`. It's one or the other: the one that isn't set is whatever a client wrote |
| **Take logins from a proxy on another machine over plain HTTP** | passwords then cross that network in the clear. Only for a network you trust with them, like the one between containers on a machine. Otherwise, have the proxy connect with TLS. A proxy on this machine needs neither |
| **Behind Cloudflare** | believes Cloudflare's headers from its published networks, and from nowhere else. It says how many networks that is. The server keeps the list up to date from cloudflare.com while this is on, once a day |
| **Update Cloudflare's addresses now** | asks cloudflare.com for the list at once. If what comes back doesn't look like the list, the one there is stays |
| **Close any connection that doesn't come through a proxy** | so that nobody can reach the server directly and go around the proxy. Connections from this machine are still let through, and with **Behind Cloudflare**, Cloudflare's |
| **The address clients use** | like `https://files.example.com`. Nextcloud clients are sent to it to log in. Empty goes by what each request says |
| **Save** | saves it all, after reading the settings from the server again, so that what's on the [Access](access.md) page, or what another admin has just saved, stays |

## For nginx

The `location` block for nginx's configuration, to copy, and how to give the server a plain listener behind it: add
`{ "address": "127.0.0.1", "port": 8080, "tls": false }` to `listen` in [webdav-server.json](configuration.md), and
restart. Logins over it are refused unless nginx says the client's own connection was TLS. The whole of an nginx
`server` for it is in [`deploy/nginx.conf`](../deploy/nginx.conf).

## For Cloudflare

Set SSL/TLS to **Full (strict)**, with a real or Cloudflare origin certificate on the server. **Flexible** sends
everything between Cloudflare and the server in the clear, so logins are refused. Cloudflare's free plans limit a
single request to 100 MB: Nextcloud clients get past that by uploading in chunks, and other WebDAV clients can't.

## What it can say

| | |
|---|---|
| **"x" isn't an address or a network.** | a line of **Trusted proxies** that can't be read |
| **The public address has to be a whole address, like https://files.example.com.** | **The address clients use** isn't one: it needs `https://` or `http://`, and no `?` or `#` part |
| **Cloudflare's addresses couldn't be downloaded: ...** | from **Update Cloudflare's addresses now**, with the reason |

← [Access](access.md) · [Contents](README.md) · [Bans](bans.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
