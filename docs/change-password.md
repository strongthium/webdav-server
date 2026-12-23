<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Change the admin password

# Change the admin password

The admin's password, and if you like, the name to log in with. It opens from **Change the admin password** on the
[Status](status.md) page, and by itself the first time the window logs in with the default password, as
**Change the default password**.

<img src="change-password.png" width="39%" alt="Change the default password">

| | |
|---|---|
| **Current password** | the one you logged in with. It isn't asked for when the dialog comes up right after logging in, since you've just typed it |
| **New name to log in with (optional)** | a new name for the admin: 1 to 64 letters, digits, dots, dashes or underscores. Empty keeps the one there is |
| **New password** | at least 12 characters. A few words are easier to remember and harder to guess |
| **Again** | the new password again |
| **Change it** | changes it, or Enter |
| **Cancel** | leaves it as it is, or Esc |

When it's the default password, it says why: **Everyone knows the default login, so nothing else can be done with it
until it's changed. Anyone else logged in is logged out.** Cancelling it then leaves the window on
[Connect to a server](connect.md).

A new password logs out everyone else logged in to the admin port, with every other window that's connected. This one
stays logged in.

| It says | Because |
|---|---|
| **A password needs at least 12 characters.** | |
| **A password can have at most 1024 characters.** | |
| **That password repeats too few different characters.** | it needs at least 5 different ones |
| **The two new passwords aren't the same.** | **New password** and **Again** differ |
| **The new password has to be a different one.** | it's the current one, or `admin` |
| **The current password isn't right.** | It counts as a failed login on the admin port |
| **A name is 1 to 64 letters, digits, dots, dashes or underscores.** | |

On the server, `webdav-server --set-admin-password` does the same without the window, and `--reset-admin` puts the
default login back: see [When you can't get in](command-line.md#when-you-cant-get-in).

← [Status](status.md) · [Contents](README.md) · [Accounts](accounts.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
