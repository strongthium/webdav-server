<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

# webdav-server

[![Build and release](https://github.com/strongthium/webdav-server/actions/workflows/release.yml/badge.svg?branch=deploy)](https://github.com/strongthium/webdav-server/actions/workflows/release.yml)
[![Latest release](https://img.shields.io/github/v/release/strongthium/webdav-server?label=release)](https://github.com/strongthium/webdav-server/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

`webdav-server` is a file server of your own, for Linux and Windows. WebDAV clients and Nextcloud clients connect to the same
address and get the same files. You decide whether files are kept by account, by path or by both, how many failed logins ban an
address from each path, and where each account, or anyone at all, may connect from. Everything else is turned away: the socket is
closed before a byte of TLS, and the address is banned.

It's one small program that sets itself up as a service with `--install`, and a window for Windows, `webdav-server-admin`, that looks after it from across the
network. It runs on your own machine, and sends nothing about your files anywhere.

**In short:** self-hosted WebDAV server (RFC 4918, class 1 and 2), Nextcloud-compatible sync server, upload, download and sync by
user and/or path, per-path login failure bans, IP, ASN and country whitelists for each account and the whole server, Argon2id
passwords, app passwords, TLS 1.2 and 1.3 only, works behind nginx and Cloudflare, with a Windows admin GUI.

![Status](docs/status.png)

**[The manual](docs/README.md)** goes through every window, with what each part does and how to use it.

The pictures are of made-up data, using only the names and addresses set aside for documentation.

## Paths, and where files go

A **path** is an address clients connect to: `/team`, or `/` for the server's own address. Each keeps its files in one of three ways:

| Files are kept | What it means | On disk |
|---|---|---|
| **By account** | Each account has its own, the same on every path kept this way | `files/users/alice/` |
| **By path** | Everyone allowed on the path shares one set of files | `files/paths/team/` |
| **By both** | Each account has its own, on this path alone | `files/paths/team/alice/` |

`files/` is in the data folder, or a path can have a folder of its own anywhere on the server. An account may use the paths it's given,
each read and write or read only. Quotas are per account where files are kept by account, and per path where they're shared.

![Paths](docs/paths.png)

## WebDAV and Nextcloud, on one address

There's no `/nc/` to remember. The addresses a Nextcloud client uses are fixed names (`/status.php`, `/remote.php/…`, `/ocs/…`,
`/index.php/login/…`), which can't be the name of a path, and aren't files at the top of a path that serves Nextcloud clients. So
all of these are the same file:

```
https://files.example.com/team/report.pdf                                 WebDAV
https://files.example.com/team/remote.php/webdav/report.pdf               Nextcloud, at the path
https://files.example.com/remote.php/dav/files/alice/report.pdf           Nextcloud, at the server's own address
```

Give a Nextcloud client `https://files.example.com/team`, or just `https://files.example.com` for the path set as the account's home.
Files go through one piece of code however they're reached, so a lock taken over WebDAV holds against a Nextcloud client, and tags,
ids and quotas are the same either way. A path can be set to WebDAV alone.

**WebDAV:** RFC 4918 class 1 and 2: `GET`, `PUT`, `DELETE`, `MKCOL`, `COPY`, `MOVE`, `PROPFIND`, `PROPPATCH`, `LOCK`, `UNLOCK`, byte ranges,
conditional requests, and the quota properties of RFC 4331. A client's file times are kept, and `PUT`s are atomic: nobody sees half a file, and
someone downloading the old one carries on with the old one.

**Nextcloud:** `status.php`, capabilities and the user over OCS, the login flow that gives a client an app password (version 2, and
the older one mobile apps use), chunked uploads (version 2), checksums, file ids that survive a move, and tags that change on every
folder above a change, which is how sync clients find what's new.

**What isn't here:** sharing links, versions, a trash, a web page of files, and every Nextcloud app. Clients ask for these, are told calmly
that they aren't here, and carry on. Sync goes by tags and times: RFC 6578's sync reports aren't here either.

## Logging in, and being kept out

### Failed logins

Each path has its own rule: how many failures, over how long, ban an address from that path, and for how long. `0` never bans. One address
trying many accounts counts as one attacker, and logging in successfully doesn't clear the count, or one good account would give endless
tries. Accounts themselves are never locked, since that would let anyone lock their owner out. IPv6 is banned by the `/64`, which one machine
can hold whole.

All paths count together as well: 30 failures in an hour, by default, ban the address from everything, so that more paths don't mean more guesses. A ban
from a path holds however the path is reached, Nextcloud's addresses at the top of the server included.

### Whitelists

The whole server and each account can have a whitelist of addresses, networks, AS numbers and countries, one a line:

```
203.0.113.7
2001:db8::/32
AS64500
CA
```

| | From outside it |
|---|---|
| **Server** | The connection is closed the moment it's accepted, before TLS and before a byte is read, with a reset, so the socket is freed at once. The address is banned from all of WebDAV for a week, which you can change |
| **Account** | Even the right password fails. It's checked before the password, the connection is closed the same way, and the address is banned from all of WebDAV |

Countries and AS numbers go by [DB-IP](https://db-ip.com)'s free databases, about 12 MB, kept on the server: no address is ever sent anywhere to be
looked up. Until they're downloaded, rules like that can't match anyone, and connections they'd have to allow are closed but not banned, since it
isn't the client's fault. Status says so. Banned addresses are shut out the same way, at the door. A ban on WebDAV doesn't touch the admin port, and
the other way round.

Cutting off a login from outside an account's whitelist, as asked for, does tell whoever tries it that the account exists and has a whitelist,
at the price of their address.

![Access](docs/access.png)

![Bans](docs/bans.png)

### Passwords

Basic authentication over TLS, which is what every WebDAV client can do, and much stronger than Digest, which needs MD5 and a password
the server can read.

- **TLS only.** TLS 1.2 and 1.3. A login over plain HTTP is refused unless it's from this machine or a proxy that says the client's own connection was TLS.
- **Argon2id** for passwords, with 64 MiB and three passes. A wrong name takes as long as a wrong password. Checked passwords are remembered for five minutes as a keyed hash under a key that only exists in memory, since WebDAV logs in on every request.
- **App passwords**, one for each device, each of which can be taken away alone. An account can be set to log in with nothing else. They're 178 random bits, so a plain SHA-256 is all that's kept, and they're shown once. One can't be used to make another, so a leaked one doesn't outlive being taken away.

### What else stands in the way

| | |
|---|---|
| **Staying in its own files** | Paths are read from the raw request and every segment is checked, so `%2e%2e`, `%2f`, `%5c` and `%00` get nowhere. On Windows, so do alternate data streams, device names and short names like `WEBDAV~1`. Symbolic links and junctions are never followed or listed, whoever made them |
| **XML** | No DTDs, so no entity bombs and no XXE. No resolver. 1 MiB at most |
| **Uploaded files** | Always served as downloads, with `nosniff` and a sandboxing CSP, so uploaded HTML can't run from this address |
| **Running out of things** | `PROPFIND` with infinite depth is refused. Limits on connections, headers, hashing at once, locks and properties. Quotas hold as a file arrives, even with no declared length |
| **Other people's locks** | A lock token only counts from the account that took the lock |
| **The login page** | Only for Nextcloud's login flow. A strict CSP, nothing from elsewhere, and it says plainly what's being given to whom, because someone who sends you a link to it is after your files. Posts from other sites are refused, so a web page can't get its visitors banned |
| **Unfinished uploads** | Each account's are its own, even on a shared path. They count against the quota, and go after two days |
| **The data folder** | Readable only by the server's account. It can't be served as a path, however its name is written: links and short names are followed first, and network paths aren't taken |

## Behind nginx and Cloudflare

Behind a proxy, the socket's other end is the proxy, so bans and whitelists go by what the proxy says about who's connecting. That's only believed from
proxies named on the **Proxy** page, or Cloudflare by its published addresses. From anyone else `X-Forwarded-For` and friends are ignored, and anyone
can write them. `X-Forwarded-For` is read from the right, so what a client adds to the left of it gets nowhere, and `CF-Connecting-IP` only counts
when the address that passed the request on really is Cloudflare's.

Logins are only taken if the password has been safe the whole way: the proxy has to say the client's own connection was TLS, and the stretch from the proxy to here has to be TLS too or stay on this
machine. For a proxy on another machine over a network you trust with passwords, like the one between containers, there's a setting that allows that last stretch in the clear.

![Proxy](docs/proxy.png)

**nginx:** [`deploy/nginx.conf`](deploy/nginx.conf) has what it takes. The server listens in the clear on the loopback address, and `127.0.0.1` goes on
the trusted list. Make sure it sets `X-Forwarded-For` and `X-Forwarded-Proto` as that file does, since a client's own values pass straight through a proxy that doesn't. If yours can only
send `X-Real-IP`, tick the setting that says so: it's one header or the other, and the other is ignored.

**Cloudflare:** set SSL/TLS to **Full (strict)**. Flexible sends everything between Cloudflare and the server in the clear, so logins are refused. Free plans
limit a request to 100 MB: Nextcloud clients upload in chunks and get past that, and other WebDAV clients can't. Whether Cloudflare's rules let every
WebDAV method through depends on your zone, so try yours.

**Both:** name nginx, and tick Behind Cloudflare.

**Close any connection that doesn't come through a proxy** stops people going around it. The firewall is still the better place for that.

Behind a proxy the server can't close the client's own socket, only its own side. Over HTTP/1.1 that closes the connection to the proxy, and the client gets
an error from the proxy. Over HTTP/2 other people's requests may be on the same connection, so only that request is cut. A banned client costs the proxy
more than it would cost the server alone: for that, ban it at the proxy too.

## The admin window

`webdav-server-admin` runs on Windows 10 and 11, and looks after a server on Linux or Windows over its own port, 9443, which is always TLS and never serves files.

![Accounts](docs/accounts.png)

**The first time:** connect to the server, as `admin` with the password `admin`. You're shown the server's certificate key, to compare with what the server printed when it
started. Then you have to change the password, and nothing else can be done until you have.

<img src="docs/change-password.png" width="39%" alt="Changing the default password">

Everyone knows a default password, so until it's changed it only works from the server itself or a private network. On a server you reach over the internet, connect through an SSH
tunnel, or set the password on the server:

```
ssh -L 9443:localhost:9443 you@your-server      # then connect the window to localhost
sudo -u webdav-server -H webdav-server --set-admin-password
```

`"allowDefaultAdminPasswordFromAnywhere": true` in `webdav-server.json` lifts this, if you must. The admin port listens on every address by default, so it's worth closing it in the firewall,
giving it a whitelist on the **Access** page, or setting `"admin": { "address": "127.0.0.1", "port": 9443 }`.

The window keeps the server's certificate key, and warns you if it ever changes. No password is saved. The login lasts until 30 minutes of silence, and 8 hours at most. Five wrong passwords ban
the address from this port for an hour, and it won't let you save a whitelist or a ban that would shut you out.

| Page | What's on it |
|---|---|
| **Status** | What ought to be looked at, connections, bans, addresses, the certificate |
| **Accounts** | Who can log in, on which paths and from where, quotas and app passwords |
| **Paths** | Where each keeps its files, and how many failures ban an address |
| **Access** | The server's and the admin port's whitelists, ban lengths, DB-IP's files |
| **Proxy** | Trusted proxies, Cloudflare, and the address clients use |
| **Bans** | Who's turned away and why: lift a ban, or add one |
| **Log** | Logins, failures, bans and changes. 90 days, and never a password |

**If you shut yourself out**, with the server stopped, on the server:

```
webdav-server --reset-admin        # back to admin / admin, with the admin whitelist and admin bans cleared
webdav-server --unban 203.0.113.7  # lifts every ban on an address
webdav-server --fingerprint        # shows the admin port's certificate key
```

## Running it

You need the [ASP.NET Core 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) or a later one for the server, and the .NET 10 Desktop Runtime or a later one for the window. Download a zip from
[Releases](../../releases/latest), or take a file straight from [`public/`](public), which always holds the latest build:

| File | What it is |
|---|---|
| `webdav-server` | the server, for Linux |
| `webdav-server.exe` | the server, for Windows |
| `webdav-server-admin.exe` | the window, for Windows 10 and 11 |

On Linux, .NET needs OpenSSL 3. Fedora 45 and later come with OpenSSL 4, which .NET can't use yet: Fedora's own ASP.NET
Core (`sudo dnf install aspnetcore-runtime-10.0`) brings OpenSSL 3 with it, and with any other .NET, install it yourself
with `sudo dnf install openssl3-libs`. Without it, the server says so and stops.

**On Linux,** with systemd:

```
chmod +x webdav-server
sudo ./webdav-server --install
```

It finds free ports, 443 and 9443 when nothing else has them, and asks whether to use them. It asks for a certificate, and checks that it
goes with its key, hasn't run out, and can be read by the server. Then it writes `webdav-server.json` and sets the server up as a service. The
service runs as an account of its own, `webdav-server`, which can touch nothing but its data. The program goes in `/usr/local/bin`, the data in
`/var/lib/webdav-server`, and [`deploy/webdav-server.service`](deploy/webdav-server.service) in `/etc/systemd/system`. When it's done, it shows
the addresses and the admin port's certificate key. To serve a folder outside the data folder, add it to `ReadWritePaths` in the unit. The
steps for setting it up by hand are at the top of that file.

**On Windows,** from an administrator's prompt:

```
webdav-server.exe --install
```

It asks the same questions. The program goes in `C:\Program Files\Strongthium\webdav-server`, the data in `%ProgramData%\Strongthium\webdav-server`,
and the service runs as Local System. It also asks whether other computers may reach the WebDAV port and the admin port through Windows Firewall.

| | |
|---|---|
| `--data FOLDER` | keeps the data somewhere else |
| `--yes` | takes every suggestion without asking: the ports it found, a self-signed certificate, and on Windows, the WebDAV port opened in the firewall but not the admin port |
| Installing again | keeps the `webdav-server.json`, accounts and files that are there, and only puts the program and the service back |
| `--uninstall` | stops the server, and takes away the service, the program and the firewall rules. It asks before deleting the data folder, which is kept unless you type `delete`. Folders that paths keep elsewhere are never touched |

Or just run it, to try it: `webdav-server --data D:\webdav`. WebDAV is on port 8443 and the admin port on 9443.

**Everything is in one folder:** `/var/lib/webdav-server` on Linux, `%ProgramData%\Strongthium\webdav-server` on Windows, or wherever `--data` says. Back it up and you have the lot. What can't change while
the server runs is in `webdav-server.json` there; the rest is in the database, and is in force the moment it's saved.

```json
{
  "listen": [
    { "address": "*", "port": 443, "tls": true }
  ],
  "admin": { "address": "*", "port": 9443 },
  "certificateFile": "/etc/letsencrypt/live/files.example.com/fullchain.pem",
  "keyFile": "/etc/letsencrypt/live/files.example.com/privkey.pem",
  "maxConnections": 4096
}
```

With no certificate named, a self-signed one is made. Many WebDAV clients, and Windows Explorer among them, won't connect to one, so give it a real one. It's read again when it changes, so a renewal takes no
restart. The admin port always keeps its own, which the window pins.

**What's kept in memory** ends with a restart: locks, which time out anyway, and logins through the window. Files put directly in the folders on the server are seen, but only change the tag of the folder they're
in, so a sync client may not look there until something above it changes too. Let clients do the writing. Subfolders report no size to Nextcloud clients, which only use it to ask about syncing very large folders.

`webdav-server --about` says who makes it and whether there's a newer version, and `--update` installs it, asking first unless `--yes` is given. The window's **About** does the same for the window.

## What's sent where

| To | What | When |
|---|---|---|
| `download.db-ip.com` | A request for the month's files | A whitelist names a country or AS number, or you press Download. Monthly after that, unless turned off |
| `www.cloudflare.com` | A request for its list of addresses | Behind Cloudflare is ticked. Daily after that |
| `api.github.com` | The question of what the latest version is | Only from `--about`, `--update`, or the window's About |

Nothing else, and never a file, a name or an address.

## Building

You need Windows and the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```
.\build.ps1                 # tests, then the programs into public\  (or double-click build.cmd)
.\build.ps1 -Bump revision  # the same as a new version: 1.0.0.0 -> 1.0.0.1
```

`build.ps1` runs the tests (`-SkipTests` skips them), publishes the programs, and replaces what's in [`public/`](public) with them, their `SHA256SUMS` and the `VERSION` they were built as.

For working on it:

```
dotnet test --project tests/WebDavServer.Tests/WebDavServer.Tests.csproj
dotnet run --project src/WebDavServer -- --data D:\webdav-test
dotnet run --project src/WebDavServer.Admin
```

| Folder | What's in it |
|---|---|
| [`src/WebDavServer`](src/WebDavServer) | the server: the door and proxies (`Network`), logins and bans (`Security`), WebDAV (`Dav`), Nextcloud (`Nextcloud`), files and the database (`Storage`), and the admin port (`Admin`) |
| [`src/WebDavServer.Admin`](src/WebDavServer.Admin) | the window (WPF, with its Fluent theme) |
| [`src/WebDavServer.Shared`](src/WebDavServer.Shared) | what the two say to each other, whitelists, and updating |
| [`tests/WebDavServer.Tests`](tests/WebDavServer.Tests) | tests that start the real server on the loopback address and talk to it over real sockets, so that what they see closed really is closed, and the attacks that have been tried on it. The release workflow runs them on Windows and on Linux |
| [`deploy`](deploy) | a systemd unit, and a configuration for nginx |
| [`public`](public) | the latest build, made by `build.ps1` |

`master` holds the source. A push to `deploy` (a merge into it counts) runs [`.github/workflows/release.yml`](.github/workflows/release.yml), which runs the tests on Windows and Linux, builds the three programs, and publishes release
`v<VERSION>` with their zips and `SHA256SUMS`. A version is released once: to release again, raise it first.

## Reporting a vulnerability

Please don't open a public issue. The [security policy](https://github.com/strongthium/.github/blob/main/SECURITY.md) explains how to report one privately.

## Strongthium open-source tools

The other free, MIT-licensed tools from Strongthium Labs, each built by GitHub Actions from its source at [github.com/strongthium](https://github.com/strongthium):

<table>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/cd-keeper"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/cd.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/cd.svg" width="48" height="48" alt="Strongthium CD Keeper icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/cd-keeper"><b>Strongthium CD Keeper</b></a><br>
      <sub><b>CD ripper for Windows.</b> Audio CDs backed up to FLAC one after another, checked against CTDB and tagged from your own Music ID.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/emudhra-security-patch"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/certificate.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/certificate.svg" width="48" height="48" alt="Strongthium eMudhra Security Patch icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/emudhra-security-patch"><b>Strongthium eMudhra Security Patch</b></a><br>
      <sub><b>Certificate trust-store patch for Windows and Linux.</b> Finds eMudhra's G3B and G3C intermediate CAs, and the roots above them, and distrusts them.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/folder-size"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/treemap.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/treemap.svg" width="48" height="48" alt="Strongthium Folder Size icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/folder-size"><b>Strongthium Folder Size</b></a><br>
      <sub><b>Fast disk space analyzer for Windows.</b> Every folder added up, largest first, as a tree, a treemap, the largest files and the space by type.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/health-reminder"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/pill.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/pill.svg" width="48" height="48" alt="Strongthium Health Reminder icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/health-reminder"><b>Strongthium Health Reminder</b></a><br>
      <sub><b>Medication reminder, pill identifier and meal planner for Windows.</b> Insistent reminders of pills, meals and water, with a picture of the very pill to take.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/host-dossier"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/dossier.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/dossier.svg" width="48" height="48" alt="Strongthium Host Dossier icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/host-dossier"><b>Strongthium Host Dossier</b></a><br>
      <sub><b>Domain and IP lookup tool for Windows and Linux.</b> WHOIS, DNS, TLS, open ports and every mail record of a domain or an address, in one report.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/music-id"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/music.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/music.svg" width="48" height="48" alt="Strongthium Music ID icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/music-id"><b>Strongthium Music ID</b></a><br>
      <sub><b>Song identification server for Linux and Windows.</b> A song found by its fingerprint or its names, from MusicBrainz and AcoustID data kept on your own machine.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/outbound-watch"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/outbound.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/outbound.svg" width="48" height="48" alt="Strongthium Outbound Watch icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/outbound-watch"><b>Strongthium Outbound Watch</b></a><br>
      <sub><b>Outbound connection monitor for Windows.</b> Where every program on your PC connects to, live and as history, and a warning when one goes somewhere new.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/paste-file"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/clipboard.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/clipboard.svg" width="48" height="48" alt="Strongthium Paste File icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/paste-file"><b>Strongthium Paste File</b></a><br>
      <sub><b>Paste clipboard content as files, for Windows.</b> A copied picture, Excel cells or text, pasted or dragged into a folder as a new file, ready to be named.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/raw-convert"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/camera.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/camera.svg" width="48" height="48" alt="Strongthium RAW Convert icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/raw-convert"><b>Strongthium RAW Convert</b></a><br>
      <sub><b>Batch CR2 to PNG and TIFF converter for Windows.</b> Folders of Canon RAW photos made lossless PNG or TIFF at full size, with the date, camera and GPS kept.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/video-dispatch"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/video.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/video.svg" width="48" height="48" alt="Strongthium Video Dispatch icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/video-dispatch"><b>Strongthium Video Dispatch</b></a><br>
      <sub><b>TikTok and YouTube uploader and video editor for Windows.</b> One video queued to TikTok, YouTube and Shorts, cut and trimmed with Windows' own tools.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/which-windows"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/usb.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/usb.svg" width="48" height="48" alt="Strongthium Which Windows icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/which-windows"><b>Strongthium Which Windows</b></a><br>
      <sub><b>Windows installer USB and ISO version checker, for Windows.</b> Which Windows a setup USB drive or ISO installs: every edition, with its version, build and date.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/word-link"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/link.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/link.svg" width="48" height="48" alt="Strongthium Word Link icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/word-link"><b>Strongthium Word Link</b></a><br>
      <sub><b>Clue finder for word-association party games, for Windows.</b> The board by colour in, a one-word clue out: the word that links the most of yours and keeps clear of the rest.</sub>
    </td>
  </tr>
</table>

## More from Strongthium

Strongthium Labs also makes software for running your own servers and Windows PCs, for talking to your customers, for billing your hours, and for playing the music you own, at [strongthium.com](https://strongthium.com):

<table>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/linux-server-firewall"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/guard.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/guard.svg" width="48" height="48" alt="Strongthium Guard icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/linux-server-firewall"><b>Strongthium Guard</b></a><br>
      <sub><b>Linux server firewall.</b> Locks down your Linux servers, reads their logs and shuts out whoever attacks them, within seconds.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/self-hosted-mail-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/mail.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/mail.svg" width="48" height="48" alt="Strongthium Mail icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/self-hosted-mail-server"><b>Strongthium Mail</b></a><br>
      <sub><b>Self-hosted mail server for Linux and Windows.</b> Receives, checks and sends your mail, and tells you exactly why it refused what it refused.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/self-hosted-live-chat"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/chat.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/chat.svg" width="48" height="48" alt="Strongthium Chat icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/self-hosted-live-chat"><b>Strongthium Chat</b></a><br>
      <sub><b>Self-hosted live chat for Linux and Windows.</b> A chat on your websites and text messages in one inbox, answered from Windows or a browser.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/windows-ssh-client"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/remote.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/remote.svg" width="48" height="48" alt="Strongthium Remote icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/windows-ssh-client"><b>Strongthium Remote</b></a><br>
      <sub><b>Windows SSH client.</b> SSH terminal, file manager, editor, server task manager, database client and remote desktop in tabs, in one program.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/twilio-sms-desktop-app"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/sms.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/sms.svg" width="48" height="48" alt="Strongthium SMS icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/twilio-sms-desktop-app"><b>Strongthium SMS</b></a><br>
      <sub><b>Twilio text messages for Windows.</b> Sends and receives your own Twilio account's texts from Windows, and blocks senders by number or by country.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/time-tracking-invoicing-software"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/work.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/work.svg" width="48" height="48" alt="Strongthium Work icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/time-tracking-invoicing-software"><b>Strongthium Work</b></a><br>
      <sub><b>Time tracking and invoicing for Windows.</b> Logs the hours you work for each client, and turns them into invoices e-mailed as PDF, alone or with a team.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/windows-registry-editor"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/registry.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/registry.svg" width="48" height="48" alt="Strongthium Registry icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/windows-registry-editor"><b>Strongthium Registry</b></a><br>
      <sub><b>Windows registry editor.</b> Shows what each key and value means, finds any key in seconds, and backs up every change before it's made.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/cfml-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/dotcf.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/dotcf.svg" width="48" height="48" alt="Strongthium DotCF icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/cfml-server"><b>Strongthium DotCF</b></a><br>
      <sub><b>CFML server for Windows and Linux.</b> Runs applications written for Adobe ColdFusion and Lucee on .NET, web server and all, in one program.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/self-hosted-music-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/music-server.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/music-server.svg" width="48" height="48" alt="Strongthium Music icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/self-hosted-music-server"><b>Strongthium Music</b></a><br>
      <sub><b>Self-hosted music server for Windows and Linux.</b> Streams the songs you own to any browser, with karaoke, radios, podcasts and a studio to make your own.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/video-conferencing-dial-up-modem"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/convey.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/convey.svg" width="48" height="48" alt="Strongthium Convey icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/video-conferencing-dial-up-modem"><b>Strongthium Convey</b></a><br>
      <sub><b>Video conferencing for Windows.</b> Video, sound and text chat between Windows PCs, over the Internet, a dial-up modem or a cable.</sub>
    </td>
  </tr>
</table>

## License

MIT, see [LICENSE](LICENSE). Built on [Konscious.Security.Cryptography.Argon2](https://github.com/kmaragon/Konscious.Security.Cryptography) (MIT) and Microsoft.Data.Sqlite (MIT). The address data is [DB-IP](https://db-ip.com)'s, under CC BY 4.0, and is downloaded, not included.
