<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Paths

# Paths

The addresses WebDAV and Nextcloud clients connect to, where each keeps its files, and how many failed logins ban an
address from it. A new server has one, `/dav`.

![Paths](paths.png)

## The list

| Column | |
|---|---|
| **Path** | the address: `/team` is `https://files.example.com/team/`, and `/` is the server's own address |
| **Files are kept** | **by account**, **by path, shared**, or **by account and path**: see [Where files are kept](where-files-go.md#where-files-are-kept) |
| **In** | the path's folder of its own on the server, or **The data folder** |
| **State** | **Enabled**, or **Disabled**, when clients can't connect to it |
| **Nextcloud** | **Yes** if Nextcloud clients can connect there as well as WebDAV clients |
| **Bans after** | the rule on failed logins, like **5 in 15 minutes, for 1 day**, or **Never bans** |

## What can be done

| | |
|---|---|
| **Add a path** | opens [Add a path](path.md) |
| **Change** | opens the chosen path in the same dialog, as **Change /team**. A double-click does the same |
| **Delete** | after asking (**Delete /team? Clients won't be able to connect to it any more. Its files stay on the server.**), deletes the chosen path. A path an account still uses can't be deleted: **alice still uses /team. Take it away from them first.** |

A path is in force the moment it's saved. Its files stay where they are when it's deleted; making a path of the same
name again, kept the same way, gives them back.

Which accounts may use a path is set on each account, under [Paths it may use](account.md).

← [Add an account](account.md) · [Contents](README.md) · [Add a path](path.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
