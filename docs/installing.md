<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Installing and updating

# Installing and updating

`webdav-server` is one program, for Linux and for Windows, that sets itself up as a service. The admin window,
`webdav-server-admin`, is a separate program for Windows 10 and 11, which looks after the server over the network.

## What it needs

| | |
|---|---|
| **The server** | the [ASP.NET Core 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) or a later one, on x64 Linux or Windows |
| **The window** | the .NET 10 Desktop Runtime or a later one, on x64 Windows 10 or 11 |
| **On Linux** | OpenSSL 3 (`libssl.so.3`), which .NET uses for TLS. Fedora 45 and later come with OpenSSL 4, which .NET can't use yet: Fedora's own ASP.NET Core (`sudo dnf install aspnetcore-runtime-10.0`) brings OpenSSL 3 with it, and with any other .NET, install it with `sudo dnf install openssl3-libs`. Without it, the server says so and stops |
| **`--install` on Linux** | systemd, and root |
| **`--install` on Windows** | an administrator's prompt |

Download a zip from [Releases](https://github.com/strongthium/webdav-server/releases/latest), or a file straight from [`public/`](../public):

| File | What it is |
|---|---|
| `webdav-server` | the server, for Linux |
| `webdav-server.exe` | the server, for Windows |
| `webdav-server-admin.exe` | the window, for Windows 10 and 11 |

## On Linux

```
chmod +x webdav-server
sudo ./webdav-server --install
```

It asks a few questions, each with a suggestion in brackets that Enter takes:

| Question | What it wants |
|---|---|
| **Port for WebDAV and Nextcloud clients** | 443 if nothing else has it, then 8443, then the first free port after that |
| **Port for the admin window** | 9443 if it's free, or the next free one. It can't be the WebDAV port |
| **Certificate file** | a PEM certificate, like Let's Encrypt's `fullchain.pem`. Enter makes a self-signed one, which many clients won't connect to, Windows Explorer among them |
| **Its key file** | the PEM key, like `privkey.pem`. Enter if the key is in the certificate's file |

The certificate is checked before it's taken: that the file is there, that the key goes with it, that it hasn't run
out, and that the server's account can read it. Home folders (`/home`, `/root`, `/run/user`) are hidden from the
service, and a path with spaces, quotes or percent signs can't go in a systemd unit, so files there are refused too.
For Let's Encrypt, copy the files somewhere the account can read in a deploy hook.

Then it:

- makes an account of its own, `webdav-server`, which the server runs as, with no shell, and which can touch nothing but its data;
- makes the data folder, `/var/lib/webdav-server`, readable by that account alone, and writes `webdav-server.json` in it;
- copies the program to `/usr/local/bin/webdav-server`;
- writes [`deploy/webdav-server.service`](../deploy/webdav-server.service) to `/etc/systemd/system/webdav-server.service`,
  with the ability to listen on a port below 1024 (`AmbientCapabilities=CAP_NET_BIND_SERVICE`) when one of the ports is;
- gives the data folder to the account, and enables and starts the service;
- waits up to 20 seconds for the admin port to answer, and if it doesn't, shows the last 20 lines of
  `journalctl -u webdav-server`.

When it's done it shows the addresses, the admin port, its certificate key (SHA-256), which the window asks you to
compare the first time it connects, and the data folder. If there's a firewall, open the WebDAV port, and the admin
port if the window is on another computer.

The unit runs the server with most of the system out of reach: `ProtectSystem=strict`, `ProtectHome=yes`,
`PrivateTmp=yes`, `NoNewPrivileges=yes` and the rest are in the file. To serve a folder outside the data folder, add it
to the unit as `ReadWritePaths=/srv/team`, then:

```
sudo systemctl daemon-reload && sudo systemctl restart webdav-server
```

Installing again keeps the `ReadWritePaths` and `AmbientCapabilities` lines that are there. The steps for setting it
up by hand, without `--install`, are at the top of the unit file.

## On Windows

From an administrator's prompt:

```
webdav-server.exe --install
```

It asks the same questions, and then:

| | |
|---|---|
| **The program** | goes in `C:\Program Files\Strongthium\webdav-server\webdav-server.exe` |
| **The data** | goes in `%ProgramData%\Strongthium\webdav-server`, readable only by Local System, administrators and the account that installed it |
| **The service** | `webdav-server`, shown as **Strongthium WebDAV Server**, starts with Windows and runs as Local System. If it stops on its own it's started again: after 5 seconds, 5 seconds, then a minute |
| **Windows Firewall** | it asks **Let other computers reach WebDAV, on port 443, through Windows Firewall?** (yes unless you say no) and **And the admin port, 9443, for the admin window on another computer?** (no unless you say yes). The rules are named **Strongthium WebDAV Server** and **Strongthium WebDAV Server (admin)**, and are for this program only |

When it's done it shows the same summary as on Linux.

## Options for installing

| | |
|---|---|
| `--data FOLDER` | keeps the data somewhere else. It can't be the top of a drive, since it's made readable by the server alone |
| `--yes` | takes every suggestion without asking: the ports it found, a self-signed certificate, and on Windows, the WebDAV port opened in the firewall but not the admin port |
| **Installing again** | stops the server that's there, keeps the `webdav-server.json`, accounts and files in the data folder as they are, and only puts the program and the service back |

## Trying it without installing

Run it, and it serves until Ctrl+C:

```
webdav-server --data D:\webdav-test
```

```
webdav-server 1.0.0.3, data in D:\webdav-test
WebDAV and Nextcloud on https://localhost:8443
Admin on https://localhost:9443, certificate SHA-256 70C4E8EEF7BCD4FD048D8CCEC745822E292D7DC3E94BDADE009801AC7103FC5F
The admin login is still the default, admin / admin. Connect with the admin window and change it now.
```

The first time, it writes a `webdav-server.json` with WebDAV on port 8443 and the admin port on 9443, both on every
address, and makes a self-signed certificate for each. Without `--data`, the data goes in
`%ProgramData%\Strongthium\webdav-server` on Windows; on Linux, in `/var/lib/webdav-server` when run as root or when
that folder exists, and otherwise in `~/.local/share/webdav-server`.

## Updating

The server and the window each check for themselves, and only when asked:

| | |
|---|---|
| `webdav-server --about` | says who makes it, and whether there's a newer version |
| `webdav-server --update` | downloads the newer version, checks it against the release's `SHA256SUMS`, and puts it in place of the program. It asks first, unless `--yes` is given. Then restart the server |
| The window's **About** | the same for the window, which restarts itself. See [About](about.md) |

For the installed server, run it as root or as administrator, since it replaces the program where it's installed:

```
sudo webdav-server --update && sudo systemctl restart webdav-server
```

On Windows, from an administrator's prompt, `"C:\Program Files\Strongthium\webdav-server\webdav-server.exe" --update`,
then `sc.exe stop webdav-server` and `sc.exe start webdav-server`.

## Taking it away

```
sudo webdav-server --uninstall          # Linux
webdav-server.exe --uninstall           # Windows, as administrator
```

It stops the server, and takes away the service, the program and the firewall rules. Then it asks about the data
folder, with the settings, accounts, certificates and every file kept in it: type `delete` to delete it as well, which
can't be undone, or press Enter to keep it. With `--yes`, it's kept. Folders that paths keep elsewhere are never
touched. On Linux, the `webdav-server` account goes with the data folder, or stays with it, since it owns it;
installing again picks both up as they are.

[Contents](README.md) · [The command line](command-line.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
