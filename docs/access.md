<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Access

# Access

Where connections may come from at all, and the rules on failed logins that aren't a path's own. Each account can
narrow it further with a whitelist of its own. Nothing here changes until **Save**, and then it's in force at once:
**Saved. It's in force now.**

![Access](access.png)

## WebDAV and Nextcloud

| | |
|---|---|
| **Server whitelist** | one rule a line: an address (`203.0.113.7`), a network (`203.0.113.0/24`), an AS number (`AS64500`) or a country (`CA`). Empty is anywhere. A connection from anywhere else is closed at once, before TLS, and the address banned. See [Whitelists](logins.md#whitelists) |
| **How long that ban lasts, in minutes** | `10080` is a week. It's the same for accounts' own whitelists, and the admin whitelist |
| **Failed logins at the server's own address** | three numbers: how many **failures ban an address (0 never does)**, the **minutes they're counted over**, and the **minutes the ban lasts**: 5, 15 and 1440 to begin with. For Nextcloud clients connecting to the server itself, not one of its paths. Each path has its own rule, under [Paths](paths.md) |
| **Failed logins across all paths, in an hour, that ban an address from everything** | `30` to begin with. Each path counts its own too; this is so that more paths don't mean more guesses. That ban lasts as long as one at the server's own address. `0` never bans |
| **IPv6 bans cover a /** | `64` is what one customer usually holds. A smaller number covers more: `/32` to `/128` |
| **Largest single upload, in GB** | the largest file anyone may upload, chunked uploads included. Empty is no limit but the quota |

## The admin port

| | |
|---|---|
| **Admin whitelist** | the same, for this window. It has to include where you are now: the server won't save one that doesn't. If you ever do shut yourself out, `webdav-server --reset-admin` on the server clears it |
| **Failures that ban** | failed admin logins that ban the address from the admin port: 5 to begin with. At least 1 |
| **Counted over, minutes** | 15 to begin with |
| **Ban lasts, minutes** | 60 to begin with |

A ban from the admin port doesn't touch WebDAV, and a ban from WebDAV doesn't touch the admin port.

## Countries and networks

Whitelist rules naming a country or AS number go by [DB-IP](https://db-ip.com)'s free databases, about 12 MB, which
the server keeps and looks addresses up in itself: no address is ever sent anywhere. Until they're there, those rules
can match nobody: connections they'd need to let in are closed, but not banned.

| | |
|---|---|
| The first line | **The server has DB-IP's files for 2026-11.**, or **The server hasn't got DB-IP's files.** |
| **Keep them up to date, once a whitelist uses them** | on, while any whitelist names a country or an AS number, the server looks once a day, and downloads a new month's files when they're out, deleting the old ones. Saved with **Save** |
| **Download now** | downloads this month's files at once (or last month's, early in a month before the new ones are out), whatever the setting, unless the server has them already |

IP geolocation and AS data by DB-IP, under CC BY 4.0. The files are kept in `geo/` in the data folder.

## What it can say

| | |
|---|---|
| **The numbers have to be whole numbers.** | |
| **The largest upload has to be a number of gigabytes, or empty.** | |
| **"x" isn't an address, a network (203.0.113.0/24), an AS number (AS64500) or a two-letter country (CA).** | a line of a whitelist that can't be read |
| **That admin whitelist doesn't include 192.0.2.10, where you are now, so you'd be shut out and banned.** | add where you are, or leave it empty |
| **An IPv6 ban covers between /32 and /128.** | |
| **A ban lasts at least a minute.** | |
| **Failures are counted over at least a minute.** | |
| **The number of failures can't be negative: 0 never bans.** | |
| **The admin port has to ban after some number of failures.** | **Failures that ban** can't be 0 |
| **DB-IP's files couldn't be downloaded: ...** | from **Download now**, with the reason |

**Save** reads the settings from the server again first, so what's on the [Proxy](proxy.md) page, or what another
admin has just saved there, stays.

← [Add a path](path.md) · [Contents](README.md) · [Proxy](proxy.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
