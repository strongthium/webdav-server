<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Add a path

# Add a path

The dialog for one path: **Add a path** for a new one, from the [Paths](paths.md) page, and **Change** with its name,
like **Change /team**, for one that's there.

<img src="path-dialog.png" width="47%" alt="Change /team: kept by path, failed logins 3 in 10 minutes for a week, quota 500 GB">

| | |
|---|---|
| **Path** | a single name, like `/team`, or `/` for the server's own address. Clients connect to `https://files.example.com/team/`, and Nextcloud clients to the same address. A new one starts as `/`. It can't be changed later. See [Names](where-files-go.md#names) |
| **Where files are kept** | **By account: each account has its own, the same on every path kept this way**; **By path: everyone allowed here shares one set of files**; or **By both: each account has its own on this path alone**. See [Where files are kept](where-files-go.md#where-files-are-kept) |
| **In a folder of its own on the server (optional)** | a whole path, on the server: `/srv/team`, `D:\Team`. Empty keeps files in the data folder. The server's account has to be able to write there; on Linux, add it to the service's unit as `ReadWritePaths=` |
| **Failed logins** | three numbers: how many **failures ban an address (0 never does)**, the **minutes they're counted over**, and the **minutes the ban lasts (1440 is a day)**. A new path has 5, 15 and 1440. See [Failed logins](logins.md#failed-logins) |
| **Quota, in GB, when kept by path** | the most everyone together may keep on a path kept by path. Empty is no limit. On a path kept by account, or by both, each account's own quota holds instead |
| **This path is open** | off, clients can't connect to it, and it answers `404`. Its files and accounts stay as they are |
| **Nextcloud clients can connect here as well as WebDAV clients** | off, the path serves WebDAV alone |
| **Save** | saves it, and closes the dialog. Enter does the same |
| **Close** | closes it without saving, or Esc |

Changing how a path keeps its files, or its folder, doesn't move any files: the path then looks for them in the other
place.

## What it can say

| | |
|---|---|
| **The number of failures and the minutes have to be whole numbers.** | |
| **The quota has to be a number of gigabytes, or empty.** | |
| **A path is / or a single name: /team. It's up to 64 letters, digits, dots, dashes or underscores, starting with a letter or digit.** | |
| **/ocs is one of the addresses Nextcloud clients use.** | so it can't be a path's name |
| **There's already a path /Team.** | paths aren't told apart by case |
| **A path's folder has to be a whole path on the server.** | like `/srv/team` or `D:\Team`, not `team` |
| **A path's folder has to be on a drive of the server, not a network or device path.** | on Windows, a folder starting `\\` |
| **That folder holds the server's own data.** | or **That folder is inside the server's own data.**, or **That folder holds the server's certificate.** Serving those would give away password hashes and keys |
| **Failures are counted over at least a minute.** | |
| **A ban lasts at least a minute.** | |

← [Paths](paths.md) · [Contents](README.md) · [Access](access.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
