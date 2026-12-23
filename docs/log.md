<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Log

# Log

Logins, failures, bans and what the admin has changed: the latest 1000, of up to 90 days kept. A login that keeps
working is noted once an hour. Passwords are never in it.

![Log](log.png)

| Column | |
|---|---|
| **When** | the time, on this PC's clock and in its way of writing dates |
| **What** | the kind of line: see below |
| **From** | the address it came from, as far as the server can tell: behind a trusted proxy, the client's own |
| **Account** | the account, or the name someone tried |
| **Where** | `*` for everything, `admin` for the admin port, `/` for the server's own address, or a path |
| **What happened** | in words |

| | |
|---|---|
| **Everything**, or one kind | the list at the top right shows every line, or one kind |
| **Refresh** | reads the log again |

## What's in it

| What | When |
|---|---|
| `login` | an account logged in: **Logged in.** Once an hour for each account and address, since WebDAV logs in with every request |
| `login-failed` | **Failed login 2 of 3.**, counted against the address. Up to 60 a minute are written, so that a flood can't fill the log |
| `ban` | an address was banned, by the server (**3 failed logins. Banned until ...**) or by the admin (**198.51.100.77 banned by the admin. Scanning the server.**) |
| `unban` | the admin lifted a ban: **203.0.113.200 let back in by the admin.** |
| `refused` | a login that was turned away without counting as a failure: **The account's whitelist needs DB-IP's database, which isn't there.**, or **The default admin password was tried from a public address.** |
| `warning` | something the server couldn't do, or thinks you should know: proxy headers from an address that isn't trusted, or DB-IP's files or Cloudflare's addresses that couldn't be downloaded |
| `admin-login` | the admin logged in to the window: **Logged in.**, or **Logged in with the default password.** |
| `admin-password` | the admin password was changed, from the window or on the server, or reset to the default with `--reset-admin` |
| `account` | an account was made, changed (**Account changed, with a new password.**) or deleted |
| `app-password` | an app password was made, by the window or a Nextcloud client's login, or taken away, by the window or a client logging out |
| `path` | a path was made, changed or deleted |
| `settings` | **The server's settings were changed.**, from the [Access](access.md) or [Proxy](proxy.md) page |

The server writes each line to its console too, which under systemd is in `journalctl -u webdav-server`. Lines older
than 90 days are deleted once a day.

← [Bans](bans.md) · [Contents](README.md) · [About](about.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
