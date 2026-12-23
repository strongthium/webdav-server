<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Your data, and what's sent where

# Your data, and what's sent where

The server runs on your own machine, and sends nothing about your files anywhere. Its only requests to anywhere else
are for three things, each only when it's needed or asked for.

## What's sent where

| To | What | When |
|---|---|---|
| `download.db-ip.com` | a request for the month's country and network files | while a whitelist names a country or AS number and **Keep them up to date, once a whitelist uses them** is on, once a day, downloading only when a new month's files are out; or when you press **Download now** on the [Access](access.md) page |
| `www.cloudflare.com` | a request for its list of addresses | while **Behind Cloudflare** is ticked, once a day; or when you press **Update Cloudflare's addresses now** on the [Proxy](proxy.md) page |
| `api.github.com`, and `github.com` for a download | the question of what the latest version is, and the release's files when updating | only from `webdav-server --about` and `--update`, or the window's [About](about.md) page |

Nothing else, and never a file, a name or an address. Each request says which program is asking and its version, as
`webdav-server/1.0.0.3` or `webdav-server-admin/1.0.0.3`, and nothing more. Countries and AS numbers are looked up in
the downloaded files, on the server: no address is ever sent anywhere to be looked up.

The window talks to nothing but the server's admin port, and GitHub from its About page.

## What the server keeps

Everything is in the data folder: see [The data folder](where-files-go.md#the-data-folder).

| | |
|---|---|
| **Files** | as they were uploaded, in ordinary folders, with ids, tags and the properties clients set kept in the database |
| **Accounts** | their names, what they're shown as, their paths, quotas and whitelists, and their passwords as Argon2id hashes. App passwords are kept as SHA-256 hashes, with what each is for, when it was made and when it was last used |
| **The admin** | the name, and the password as an Argon2id hash |
| **The log** | 90 days of logins, failures, bans and changes, with the addresses and the names tried. Never a password |
| **Bans** | the address or network, what it's from, why, and until when |
| **In memory only** | the admin window's logins, passwords checked in the last five minutes (as keyed hashes, under a key that's never written down), failed logins being counted, and locks. All of it ends with a restart |

The data folder is readable only by the server's account, since it holds password hashes and keys.

## What the window keeps

`%LOCALAPPDATA%\Strongthium\webdav-server-admin\servers.json`: the servers this PC has connected to, each with its name
or address, its admin port, the name last used to log in, and its certificate's key. Never a password. The login the
server gives back is kept in memory, and ends when the window closes.

When the window updates itself, the download goes in a temporary folder, which is deleted afterwards, and the old
program steps aside as `webdav-server-admin.exe.old` until the new one has started and deletes it.

## Clients

A Nextcloud client that logs in is given an app password named after the client, as it introduces itself (its `User-Agent`, up
to 120 characters), which is what the account's list of app passwords shows. Logging the client out takes it away.

← [About](about.md) · [Contents](README.md) · [Messages](messages.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
