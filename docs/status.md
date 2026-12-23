<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Status

# Status

How the server is, read again every five seconds for as long as the page is showing. It's the page the window opens
on once it has connected.

![Status](status.png)

## What ought to be looked at

Down the top, in yellow, anything the server thinks you should know:

| | |
|---|---|
| **Proxy headers have come from ..., which isn't a trusted proxy, so they were ignored.** | A proxy seems to be in front of the server, but isn't named on the [Proxy](proxy.md) page. Until it is, every client looks like it, and one person's failed logins would ban them all |
| **A whitelist names countries or networks, but DB-IP's database isn't here yet, so nobody can be matched by them.** | Download it on the [Access](access.md) page. Until then, those connections are kept out, and not banned |
| **There are no accounts yet, so nobody can log in.** | Add one on the [Accounts](accounts.md) page |
| **An account has no path it may use.** | Give it one in its [dialog](account.md) |
| **WebDAV is using a self-signed certificate.** | Most clients won't connect until they've been told to trust it. Give the server a real one in [webdav-server.json](configuration.md), or put it [behind nginx or Cloudflare](proxies.md) |

## The numbers

| | |
|---|---|
| **connections open** | WebDAV, Nextcloud and admin connections open now |
| **closed at the door** | connections the server has closed without an answer since it started: at the door, before TLS, for banned addresses, addresses outside a whitelist and, with **Close any connection that doesn't come through a proxy**, those that went around it; and later, when a login from outside a whitelist or one failure too many cut one off |
| **bans in force** | see the [Bans](bans.md) page |
| **accounts, on N paths** | how many accounts and paths there are |

## The server

| | |
|---|---|
| **Version** | the server's version |
| **System** | the operating system it's running on |
| **Started** | when the server started |
| **WebDAV and Nextcloud** | the addresses it listens on for clients. `localhost` stands for every address, where it listens on all of them |
| **Admin port** | the address this window connects to |
| **Data folder** | where everything is kept: see [Paths, and where files go](where-files-go.md#the-data-folder) |
| **WebDAV certificate** | whom it's for, and until when |
| **Its key (SHA-256)** | the WebDAV certificate's key |
| **Countries and networks** | `DB-IP, 2026-11`, the month of DB-IP's files the server has, or **Not downloaded** |
| **Cloudflare's addresses** | how many networks the server knows as Cloudflare's |

The values can be selected and copied. Under them: **Which ports it listens on, and its certificate files, are in
webdav-server.json in the data folder, and take a restart to change. Everything else takes effect at once.**

## Change the admin password

**Change the admin password**, at the top right, opens [Change the admin password](change-password.md): a new
password, and if you like, a new name to log in with.

← [Connect to a server](connect.md) · [Contents](README.md) · [Change the admin password](change-password.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
