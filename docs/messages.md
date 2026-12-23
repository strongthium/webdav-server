<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Messages

# Messages

What the server and the window say when something is wrong, and what to do about it. Messages that belong to one
dialog or page are on its own page too.

## Connecting

On [Connect to a server](connect.md):

| It says | What to do |
|---|---|
| **That isn't a server's name and port.** | Write it as `files.example.com`, `files.example.com:9443`, `192.0.2.10:9443` or `[2001:db8::10]:9443` |
| **Nothing is listening at that address and port. Is the server running?** | Start the server, or check the admin port in [webdav-server.json](configuration.md) |
| **The server closed the connection without answering. This address may be banned, or outside the admin whitelist. On the server, webdav-server --unban ADDRESS lets it back in.** | Your address is banned from the admin port, or isn't in the **Admin whitelist**. See [When you can't get in](command-line.md#when-you-cant-get-in) |
| **The server took too long to answer.** | It's out of reach, or something in between is holding the connection |
| **That name or password isn't right.** | It counts as a failed login: 5 in 15 minutes ban the address from the admin port for an hour, by default |
| **The default password only works from the server itself or a private network. Connect through an SSH tunnel, or set a password on the server with: webdav-server --set-admin-password** | See [The first time](connect.md#the-first-time) |
| **The default password has to be changed before the server can be looked after.** | The window was asked to change the default password, and it wasn't. Connect again, and change it |
| **The server is busy. Try again in a moment.** | Too many passwords are being checked at once |
| **The server answered 404.** (or another number) | Something other than a `webdav-server` admin port answered. Check the port |
| **Is this your server?** | The first connection to a server: compare the key with `webdav-server --fingerprint`. See [The first time](connect.md#the-first-time) |
| **The server's certificate has changed** | See [When the certificate has changed](connect.md#when-the-certificate-has-changed) |

## While connected

| It says | What to do |
|---|---|
| **The login has timed out, so you've been logged out. Log in again.** | 30 minutes passed without a word from the window, 8 hours passed, the admin password was changed elsewhere, or the server was restarted |
| **The server closed the connection without answering. ...** | The address you're at was banned from the admin port, or left out of the **Admin whitelist**, while you were connected |
| **That admin whitelist doesn't include ..., where you are now, so you'd be shut out and banned.** | Add where you are to the **Admin whitelist** on the [Access](access.md) page, or leave it empty. Nothing was saved |
| **That would ban ..., where you are now.** | A ban from the admin port that covers your own address isn't made |
| **... still uses /team. Take it away from them first.** | A path an account may use can't be deleted: untick it in the account's [dialog](account.md) first |
| **There's no such account.**, **There's no such path.**, **There's no such ban.**, **There's no such app password.** | It was deleted, or ran out, since the page was shown. Go to the page again |
| **DB-IP's files couldn't be downloaded: ...** | The server couldn't reach `download.db-ip.com`, with the reason. Rules naming countries and AS numbers match nobody until it can |
| **Cloudflare's addresses couldn't be downloaded: ...** | The server couldn't reach `www.cloudflare.com`, or what came back wasn't the list. The list it has stays |

The rules each field has to follow are on the page of the dialog or page it's in: [Change the admin
password](change-password.md), [Add an account](account.md#what-it-can-say), [Add a path](path.md#what-it-can-say),
[Access](access.md#what-it-can-say), [Proxy](proxy.md#what-it-can-say) and [Bans](bans.md).

Anything the window didn't expect is shown in a box headed **webdav-server-admin**, and the window carries on.

## On Status

The yellow lines on the [Status](status.md#what-ought-to-be-looked-at) page are what the server thinks you should look
at: an untrusted proxy, DB-IP's files missing, no accounts, an account with no paths, and a self-signed certificate.

## The server

| It says | What to do |
|---|---|
| **This needs OpenSSL 3 (libssl.so.3), which .NET uses for TLS, and it isn't installed.** | On Linux. Install OpenSSL 3: see [What it needs](installing.md#what-it-needs) |
| **I don't know what ... means.** | An option it doesn't know, followed by the ones it does |
| **This asks for the password, so it has to be run at a terminal.** | `--set-admin-password` was run with no terminal to type into |
| **They weren't the same. Nothing was changed.** | `--set-admin-password`: the two passwords differ |
| **... isn't an address or a network.** | `--unban` was given something else |

Clients that log in over plain HTTP from elsewhere are told **This server only takes logins over TLS.** See
[Logging in](clients.md#logging-in).

## Installing

| It says | What to do |
|---|---|
| **--install has to be run as root: sudo webdav-server --install** | On Linux, with `sudo` |
| **--install has to be run from an administrator's prompt.** | On Windows: right-click Terminal or Command Prompt, **Run as administrator** |
| **--install copies the program that's running, so it has to be run from the downloaded program, not through dotnet.** | Run `webdav-server` or `webdav-server.exe` itself |
| **--install sets the server up as a systemd service, and this machine isn't running systemd.** | Use whatever starts services there instead, with [`deploy/webdav-server.service`](../deploy/webdav-server.service) as a guide |
| **Something is already using port 443.** | Choose another port, or stop what has it |
| **That's the WebDAV port. The admin window needs a port of its own.** | |
| **There's no file ...**, **That certificate, for ..., ran out on ...**, **That isn't a PEM certificate with its key: ...**, **It can't be read: ...** | The certificate or key given isn't one the server can use. Give another, or Enter for a self-signed one |
| **The server runs as webdav-server, which can't read ....** | Give the account read access, or for Let's Encrypt, copy the files somewhere it can read in a deploy hook |
| **The service can't see ...: home folders are hidden from it.** | Use a folder outside `/home`, `/root` and `/run/user` |
| **... has spaces, quotes or percent signs in it, which a systemd unit can't take.** | Use a path without them |
| **The data folder can't be ... itself: it's made readable by the server alone.** | Give `--data` a folder of its own, not the top of a drive |
| **.NET is in ..., where the service can't reach it.** | Install the ASP.NET Core 10 Runtime for the whole machine |
| **It's installed, but it didn't start.** | On Linux, it shows what `journalctl` says; on Windows, how to run it by hand to see why |
| **The server that's installed wouldn't stop: ...** | Stop the service yourself, and run it again |

## Updating

From `webdav-server --update` and the window's [About](about.md):

| It says | What to do |
|---|---|
| **This program can't be replaced from here: ... needs an administrator to change it.** | Run it as root, or as administrator |
| **GitHub has had too many questions from this address for now. Try again in an hour.** | |
| **GitHub took too long to answer.** | |
| **The download of ... doesn't match the release's SHA256SUMS, so nothing was changed.** | Try again later, or download the release by hand and check it |
| **The release has no ...**, **The release has no SHA256SUMS to check it against.**, **SHA256SUMS doesn't list ...**, **The download doesn't hold ...** | The release isn't what's expected, so nothing was changed. Download it from the release's page |

← [Your data, and what's sent where](your-data.md) · [Contents](README.md)

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
