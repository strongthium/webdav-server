<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Accounts

# Accounts

Who can log in, on which paths, and from where. Deleting an account leaves its files on the server.

![Accounts](accounts.png)

## The list

| Column | |
|---|---|
| **Name** | what the account logs in with. It's also the name of its folder |
| **Shown as** | the name clients are given for it, which Nextcloud clients show. Empty is its name |
| **State** | **Enabled**; **App passwords**, when it logs in only with app passwords; or **Disabled**, when it can't log in at all |
| **Paths** | the paths it may use, with **(read)** after those it may only read, or **None** |
| **May log in from** | its whitelist, or **Anywhere** |
| **Quota** | the most it may keep, or **None** |
| **App passwords** | how many it has |

## What can be done

| | |
|---|---|
| **Add an account** | opens [Add an account](account.md) |
| **Change** | opens the chosen account in the same dialog, as **Change alice**. A double-click does the same |
| **Delete** | after asking (**Delete alice? Nobody will be able to log in with it, and its app passwords go with it. Its files stay on the server.**), deletes the chosen account |

An account is in force the moment it's saved: a new password, a path taken away or a whitelist added holds for the
next request. Its files stay where they are when it's deleted; making an account of the same name again, with the same
paths, gives it them back.

On the [Status](status.md) page, **There are no accounts yet, so nobody can log in.** and **An account has no path it
may use.** say when something here needs doing.

← [Change the admin password](change-password.md) · [Contents](README.md) · [Add an account](account.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
