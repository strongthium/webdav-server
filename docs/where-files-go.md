<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Paths, and where files go

# Paths, and where files go

A **path** is an address clients connect to: `/team`, or `/` for the server's own address. Each path keeps its files
in one of three ways, and each account may use the paths it's given, each read and write or read only. Paths are made
on the [Paths](paths.md) page, and given to accounts on the [Accounts](accounts.md) page.

A new server has one path, `/dav`, keeping files by account.

## Where files are kept

| Files are kept | What it means | On disk |
|---|---|---|
| **By account** | Each account has its own, the same on every path kept this way | `files/users/alice/` |
| **By path** | Everyone allowed on the path shares one set of files | `files/paths/team/` |
| **By both** | Each account has its own, on this path alone | `files/paths/team/alice/` |

`files/` is in the data folder. A path can instead have **a folder of its own** anywhere on the server, a whole path
like `/srv/team` or `D:\Team`, and then:

| Files are kept | In a folder of its own |
|---|---|
| **By account** | `/srv/team/alice/` |
| **By path** | `/srv/team/` |
| **By both** | `/srv/team/alice/` |

The server's account has to be able to write there. On Linux, the service can't write outside its data folder until
the folder is added to the unit as `ReadWritePaths=` (see [Installing](installing.md#on-linux)). A path's folder can't
be the data folder, be inside it or hold it, or hold the certificate's files, however its name is written: links and
Windows' short names are followed first. On Windows it has to be on a drive of the server, not a network path.

Folder names are the account's name, and the path's name without its `/`, in small letters. The path `/` is
`files/paths/_root`.

## Names

| | |
|---|---|
| **An account** | 1 to 64 small letters, digits, dots, dashes or underscores, starting with a letter or digit. It's also its folder's name, so it can't be changed, and it can't be a name some system won't take for a folder |
| **A path** | `/`, or `/` and one name of up to 64 letters, digits, dots, dashes or underscores, starting with a letter or digit: `/team`, `/backups`. Not one of the names at the top of the address that Nextcloud clients use: `status.php`, `remote.php`, `index.php`, `public.php`, `cron.php`, `ocs`, `ocs-provider`, `ocm-provider`, `.well-known`, `avatar`, `login` and `apps`. Paths aren't told apart by case: `/Team` and `/team` are the same path |

## Quotas

| Files are kept | The quota that holds |
|---|---|
| **By account** | the account's, for everything it keeps on all paths kept this way together |
| **By path** | the path's, for everything everyone keeps there |
| **By both** | the account's, on each such path separately |

A quota holds as a file arrives, even when the client doesn't say how big it is, and uploads that haven't finished
count against it. Empty, or 0, is no limit. Besides quotas, **Largest single upload** on the [Access](access.md) page
limits any one file, chunked uploads included. A client that goes over a quota is answered `507 Insufficient Storage`, and
over the largest upload, `413 Payload Too Large`.

## What else is kept with the files

Each set of files has a folder of the server's own at the top, `.webdav-server`, for files on their way in: a `PUT` is
written there and then put in place in one step, so nobody sees half a file. Nextcloud clients' chunked uploads are
kept there too, each account's apart from the others', even on a shared path. Clients never see that folder, and can't
make one of that name. What's left in it by an upload that never finished goes after two days.

Symbolic links and junctions inside the files are never followed or listed, whoever made them.

Files put directly in the folders on the server are seen by clients, but only change the tag of the folder they're in,
so a sync client may not look there until something above it changes too. Let clients do the writing.

## The data folder

Everything else is in one folder: `/var/lib/webdav-server` on Linux, `%ProgramData%\Strongthium\webdav-server` on
Windows, or wherever `--data` says. Back it up, and the folders of paths kept elsewhere, and you have the lot.

| | |
|---|---|
| `webdav-server.json` | where the server listens, and its certificate: see [webdav-server.json](configuration.md) |
| `webdav-server.db` | the database: the admin login, accounts with their password hashes and app passwords' hashes, paths, settings, bans, the log, and files' ids and properties |
| `tls/` | the admin port's certificate and key, and WebDAV's when it's self-signed |
| `files/` | files of paths with no folder of their own |
| `geo/` | DB-IP's country and network files, once they've been downloaded |
| `cloudflare-ranges.txt` | Cloudflare's addresses, once they've been updated from cloudflare.com |

It's readable only by the server's account, since it holds password hashes and keys. Deleting an account or a path
leaves its files where they are.

← [webdav-server.json](configuration.md) · [Contents](README.md) · [WebDAV and Nextcloud clients](clients.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
