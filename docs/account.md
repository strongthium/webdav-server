<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Add an account

# Add an account

The dialog for one account: **Add an account** for a new one, from the [Accounts](accounts.md) page, and **Change**
with its name, like **Change bob**, for one that's there. Nothing is changed until **Save**, except app passwords,
which are made and taken away at once.

<img src="account-dialog.png" width="53%" alt="Change bob: name, shown as, new password, the paths it may use, home and quota">

| | |
|---|---|
| **Name** | small letters, digits, dots, dashes and underscores, up to 64, starting with a letter or digit. It can't be changed later: it's also the name of the account's folder |
| **Shown as** | the name clients are given for it, which Nextcloud clients show. Empty is its name |
| **Password**, twice | at least 12 characters, at most 1024, with at least 5 different ones. For an account that's there, it's **New password**, and left empty, the one it has is kept. A new account needs one, unless it's to log in only with app passwords |
| **Make one** | makes a password of 24 letters and digits that can't be mistaken for one another, puts it in both boxes, and shows it, to copy: once the dialog is closed it can't be read back from anywhere |
| **This account can log in** | off, every login fails, and counts as a failed login from that address. Nothing else about the account changes |
| **Only with app passwords, not this password** | the account's own password is refused over WebDAV, and only its app passwords log in. WebDAV clients keep the password they're given, and an app password can be taken away from one device without touching the others |
| **Paths it may use** | every path, with how it keeps its files: tick those it may use, and **Read only** for those it may only read |
| **Home, for Nextcloud clients connecting to the server's own address** | which of its paths a Nextcloud client given just `https://files.example.com` gets. **The first it may use** is the path `/` if it may use it, and otherwise the first of its paths, in order of name, that's open and lets Nextcloud clients in. A home has to be one of the paths it may use |
| **Quota, in GB** | empty is no limit. It holds on paths that keep files by account, and by both; a path that keeps files by path has a quota of its own. See [Quotas](where-files-go.md#quotas) |
| **May log in from** | its whitelist, one rule a line: an address (`203.0.113.7`), a network (`203.0.113.0/24`), an AS number (`AS64500`) or a country (`CA`). Empty is anywhere. A login from anywhere else is cut off and the address banned, even with the right password. See [Whitelists](logins.md#whitelists) |
| **Save** | saves it, and closes the dialog |
| **Close** | closes it without saving, or Esc |

## App passwords

For an account that's there, below the rest:

<img src="account-dialog-app-passwords.png" width="53%" alt="Change bob, further down: May log in from, and App passwords">

| | |
|---|---|
| **For** | what each is for: the name given to it here, or for one a Nextcloud client made, the client as it introduced itself (its `User-Agent`) |
| **Made** | the day it was made |
| **Last used** | when it last logged in, to within an hour |
| The box, and **Make one** | type what the new one is for, like `Phone` or `Nextcloud on bob-laptop`, and **Make one** |
| **Take it away** | takes the chosen one away, at once. The device that had it can't log in with it any more |

A new app password is shown under the list, once: **Copy it now. It's only shown this once: the server keeps nothing
it could be read back from.** It's six groups of six letters and digits, like `k7mq2p-x9hd4t-...`, and works as the
password in any WebDAV or Nextcloud client. See [App passwords](clients.md#app-passwords).

## What it can say

| | |
|---|---|
| **The two passwords aren't the same.** | |
| **A password needs at least 12 characters.** | and the other rules of [Passwords](logins.md#passwords) |
| **A new account needs a password, unless it's to log in only with app passwords.** | |
| **An account's name is 1 to 64 small letters, digits, dots, dashes or underscores, starting with a letter or digit.** | |
| **"con" can't be used as a folder name on every system.** | a name Windows keeps for itself, or one ending in a dot |
| **An account's home has to be one of the paths it may use.** | tick the path, or choose another home |
| **The quota has to be a number of gigabytes, or empty.** | |
| **"x" isn't an address, a network (203.0.113.0/24), an AS number (AS64500) or a two-letter country (CA).** | a line of **May log in from** that can't be read |
| **Give it a name, of what it's for.** | **Make one** for an app password, with the box empty |

← [Accounts](accounts.md) · [Contents](README.md) · [Paths](paths.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
