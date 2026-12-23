<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Connect to a server

# Connect to a server

The page the window opens on, and comes back to after **Disconnect**: the admin port of a `webdav-server`, on this PC
or across the network. Until it has connected, the pages down the side are greyed out.

![Connect to a server](connect.png)

| | |
|---|---|
| **Server** | the server's name or address, and its admin port if that isn't 9443: `files.example.com`, `files.example.com:9443`, `192.0.2.10:9443`, `[2001:db8::10]:9443`. The list holds the servers this PC has connected to, the latest first; choosing one fills in the name it last logged in with |
| **Name** | the admin's name: `admin` on a new server |
| **Password** | `admin` on a new server. Enter connects, as **Connect** does |
| **Connect** | connects, checks it's the right server, and logs in |

`webdav-server-admin --server files.example.com:9443` starts with **Server** filled in, and `--theme light` or
`--theme dark` sets the window's look rather than following Windows'.

The password isn't saved. The server's certificate is: the window doesn't ask who signed it, since nobody vouches for
the admin port's own certificate, but holds on to its key once you've said it's the right one, and refuses any other.

## The first time

1. **Is this your server?** The first time the window connects to a server, it shows the key of the server's
   certificate (SHA-256), and asks whether it matches. Compare it with what the server showed when it was installed or
   started, or with `webdav-server --fingerprint` on the server. Your password is only sent if you say **Yes**.
2. **Change the default password.** A new server's login is `admin` / `admin`, which everyone knows, so the
   [Change the default password](change-password.md) dialog comes up at once, and nothing else can be done until it's
   changed. **Cancel** leaves the window here, with **The default password has to be changed before the server can be
   looked after.**

The default password only works from the server itself or a private network. To look after a server you reach over the
internet, connect through an SSH tunnel, with `localhost` as the **Server**:

```
ssh -L 9443:localhost:9443 you@your-server
```

or set the password on the server first: `sudo -u webdav-server -H webdav-server --set-admin-password`.

## When the certificate has changed

If a server shows a different certificate from the one trusted before, the window says **The server's certificate
has changed**, with both keys. That happens if the server's data folder was replaced, and it also happens if someone
is listening in between. Compare with `webdav-server --fingerprint` on the server, and only say **Yes** if you know why
it changed. **No** connects to nothing.

## Logged in

The server's address and the admin's name are shown at the foot of the side panel, as `admin on files.example.com`,
with **Disconnect** under them, which logs out. A login lasts until 30 minutes pass without a word from the window, and
8 hours at most; then the window comes back here with **The login has timed out, so you've been logged out. Log in
again.**

What can go wrong when connecting is in [Messages](messages.md#connecting).

← [Behind nginx and Cloudflare](proxies.md) · [Contents](README.md) · [Status](status.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
