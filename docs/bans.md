<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Bans

# Bans

Who's being turned away. From everything is all of WebDAV and Nextcloud, and those are closed at the door, before TLS.
From a path is that path alone. The admin port has its own bans, so a ban on WebDAV can't lock you out of here.

![Bans](bans.png)

## The list

The bans in force, the newest first. A ban that has run out is gone from the list.

| Column | |
|---|---|
| **Address** | an address, or a network: an IPv6 ban covers a `/64`, unless **IPv6 bans cover a /** on the [Access](access.md) page says otherwise |
| **Banned from** | **Everything**, **The admin port**, **The server's address**, or a path, like `/team` |
| **Since** | when it was made |
| **Until** | when it ends, or **Never ends** |
| **Why** | what the server said, like **3 failed logins.**, **30 failed logins across all paths.**, **Connected from outside the server's whitelist.** or **Tried to log in as bob from outside the account's whitelist.**, or what you wrote |

| | |
|---|---|
| **Lift the ban** | lifts the chosen ban at once, and forgets that address's failures there |
| **Refresh** | reads the list again |

## Ban an address

| | |
|---|---|
| The first box | an address or a network: `203.0.113.7`, `203.0.113.0/24`, `2001:db8::/32` |
| **Everything**, **The admin port**, or a path | what it's banned from |
| The third box | how many minutes. Empty never ends |
| The fourth box | why, for whoever reads this later |
| **Ban** | bans it, at once |

A ban you make covers exactly the network you give, and can be as wide as you like. The server won't ban the address
you're at from the admin port: **That would ban 192.0.2.10, where you are now.**

| It says | Because |
|---|---|
| **That isn't an address or a network.** | |
| **The minutes have to be a whole number, or empty for a ban that never ends.** | |
| **There's no such ban.** | it ran out, or someone else lifted it, before **Lift the ban** |

On the server, `webdav-server --unban ADDRESS` lifts every ban on an address, from everywhere, with the server
stopped: see [When you can't get in](command-line.md#when-you-cant-get-in).

← [Proxy](proxy.md) · [Contents](README.md) · [Log](log.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
