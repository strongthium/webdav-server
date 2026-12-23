<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › The command line

# The command line

```
webdav-server [--data FOLDER]
```

With nothing else on the command line, the server runs, until Ctrl+C, systemd or the Windows service manager stops
it. Everything it keeps is in one folder, `--data`: the settings file [`webdav-server.json`](configuration.md), the
database, the certificates, and by default the files.

## Running and installing

| | |
|---|---|
| `--data FOLDER` | the data folder. Without it: `%ProgramData%\Strongthium\webdav-server` on Windows; on Linux, the service's state folder, `/var/lib/webdav-server` when run as root or when that folder exists, and `~/.local/share/webdav-server` otherwise |
| `--install` | sets the server up as a service that starts with the machine: systemd on Linux, the service manager on Windows. It finds free ports and asks about a certificate, then writes `webdav-server.json`. Run as root or from an administrator's prompt, from the downloaded program itself, not through `dotnet`. See [Installing and updating](installing.md) |
| `--uninstall` | stops the server, takes the service, the program and the firewall rules away, and asks before it deletes the data folder |
| `--yes` | with `--install`, takes every suggestion without asking; with `--uninstall`, keeps the data folder; with `--update` or `--about`, installs a newer version without asking |
| `--help`, `-h`, `-?` | shows the options |
| `--version` | shows the version, four numbers: `1.0.0.3` |

## When you can't get in

These work on the data folder directly, on the server itself, each with the server stopped. Give them the same
`--data` as the server, if it has one. On Linux, run them as the server's own account, so that what they write stays
its own:

```
sudo systemctl stop webdav-server
sudo -u webdav-server -H webdav-server --reset-admin
sudo systemctl start webdav-server
```

On Windows, from an administrator's prompt, `sc.exe stop webdav-server`, then the command, then
`sc.exe start webdav-server`.

| | |
|---|---|
| `--set-admin-password` | asks for a new admin password, twice, and keeps the admin's name. It has to be run at a terminal. The rules are the window's: at least 12 characters, and at least 5 different ones. Afterwards: **Done. Log in as admin.** |
| `--reset-admin` | the admin login back to `admin` / `admin`, which has to be changed the next time it's used, with the admin whitelist and every ban on the admin port cleared |
| `--unban ADDRESS` | lifts every ban that covers the address, or that the network covers, from everywhere: `webdav-server --unban 203.0.113.7`, `webdav-server --unban 2001:db8::/32`. It says how many it lifted |
| `--fingerprint` | shows the admin port's certificate key, `Admin port: SHA-256 70C4E8EE...`, to compare with what the window shows the first time it connects |

`--set-admin-password` and `--reset-admin` are noted in the [Log](log.md).

## About and updates

| | |
|---|---|
| `--about` | the name and version, the license and source, what Strongthium Labs does and its other products (Guard, Mail, Chat, Remote, SMS, Work, Registry, DotCF and Convey) with their addresses, then whether there's a newer version. If there is, it offers to install it, as `--update` does |
| `--update` | if there's a newer version: downloads it from the release on GitHub, checks it against the release's `SHA256SUMS`, and puts it in place of the program that's running. It asks first, unless `--yes` is given. Restart the server to run it |

Both ask GitHub (`api.github.com`) for the latest release, and nothing else. What they can say:

| | |
|---|---|
| **You have the latest version.** | |
| **This is newer than the latest release, 1.0.0.2.** | a build of your own, from newer source than the release |
| **Version 1.0.0.4 is out. You have 1.0.0.3. What's new: ...** | followed, for `--update`, by **Update to 1.0.0.4 now? It's checked against the release's checksums first. [y/N]** |
| **Updated to 1.0.0.4. Restart the server to run it.** | |
| **--update asks before it changes anything; pass --yes when nobody is there to answer.** | `--update` was run with no terminal to answer, as from a script |
| **This program can't be replaced from here: ... needs an administrator to change it.** | run it as root, or from an administrator's prompt |
| **GitHub has had too many questions from this address for now. Try again in an hour.** | |
| **GitHub took too long to answer.** | |
| **GitHub's answer couldn't be read.** | |

When it can't update, it says where the releases are, to download one by hand.

## What it says when it starts

```
webdav-server 1.0.0.3, data in /var/lib/webdav-server
WebDAV and Nextcloud on https://localhost:443
Admin on https://localhost:9443, certificate SHA-256 70C4E8EEF7BCD4FD048D8CCEC745822E292D7DC3E94BDADE009801AC7103FC5F
The admin login is still the default, admin / admin. Connect with the admin window and change it now.
```

`localhost` stands for every address, where the server listens on all of them. The last line is only there until the
default password has been changed. After that, it writes a line for each thing that goes in the [Log](log.md), which
under systemd is in `journalctl -u webdav-server`.

## Exit codes

| | |
|---|---|
| `0` | done, or the server stopped normally |
| `1` | it couldn't do it, and said why |
| `2` | an option it doesn't know: **I don't know what ... means.**, followed by the options |

← [Installing and updating](installing.md) · [Contents](README.md) · [webdav-server.json](configuration.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
