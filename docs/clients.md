<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › WebDAV and Nextcloud clients

# WebDAV and Nextcloud clients

WebDAV clients and Nextcloud clients connect to the same address and get the same files. Files go through one piece of
code however they're reached, so a lock taken over WebDAV holds against a Nextcloud client, and tags, ids and quotas
are the same either way.

## The addresses

With the server at `files.example.com` on port 443 (add `:8443` or whichever port it's on otherwise):

| Give a client | And it gets |
|---|---|
| `https://files.example.com/team/` | **WebDAV:** the path `/team` |
| `https://files.example.com/team` | **Nextcloud:** the path `/team` |
| `https://files.example.com` | **Nextcloud:** the account's home path, set in [its dialog](account.md) |
| `https://files.example.com/` | **WebDAV:** a folder for each path the account may use, with nothing else in it, unless there's a path `/` |

So all of these are the same file:

```
https://files.example.com/team/report.pdf                                 WebDAV
https://files.example.com/team/remote.php/webdav/report.pdf               Nextcloud, at the path
https://files.example.com/remote.php/dav/files/alice/report.pdf           Nextcloud, at the server's own address
```

There's no `/nc/` to remember: the addresses a Nextcloud client uses (`/status.php`, `/remote.php/…`, `/ocs/…`,
`/index.php/login/…`) are fixed names, which can't be the name of a path.

A Nextcloud client connecting to the server's own address gets the account's home: the path chosen in its dialog,
or with **The first it may use**, the path `/` if it may use it, and otherwise the first of its paths, in order of
name, that's open and lets Nextcloud clients in. A path with **Nextcloud clients can connect here as well as WebDAV
clients** off serves WebDAV alone; a path that isn't open answers `404` to everyone.

## Logging in

Every client logs in with a name and a password, over TLS: Basic authentication, which every WebDAV client can do.
Over plain HTTP the server answers **This server only takes logins over TLS.**, unless the client is on this machine
or behind a [trusted proxy](proxies.md) that says its connection was TLS.

The password can be the account's own, or one of its app passwords. An account set to **Only with app passwords, not
this password** takes nothing but app passwords. A wrong password, a name that doesn't exist and an account that
can't log in all fail the same way, and each counts as a failed login from that address: see
[Logins, bans and whitelists](logins.md).

### App passwords

An app password is a password for one device, which can be taken away without touching the others. It looks like
`k7mq2p-x9hd4t-...`: six groups of six letters and digits. Make one in the account's dialog, under
[App passwords](account.md#app-passwords), and it's shown once; the server keeps only its hash. Or a Nextcloud
client makes its own, by its login.

### A Nextcloud client's login

A Nextcloud client opens a page of the server's in a browser, **Connect a client**. It names the client as the client
introduces itself (its `User-Agent`, or **Nextcloud client** if it doesn't say), and says what's being given to whom:

> Connecting **the client** to your files. It will be able to read and change them until you take its password away.
>
> Only go on if you started this yourself, in your own client. If someone sent you this link, close this page.

Enter the account's name and password, and **Connect**. The page says **Connected**, and the client is given a new
app password, named after the client as it introduced itself, which appears in the account's list of app passwords. The password typed on the
page isn't given to the client. Logging in on the page with an app password gives the client that same app password
back, so an account that only logs in with app passwords can still connect a Nextcloud client: make one in the window
and use it here.

The page is only for this. It's small, takes nothing from anywhere else, and only the login it was opened for can use
it, for 20 minutes:

| | |
|---|---|
| **That name or password isn't right.** | try again. It counts as a failed login |
| **Enter a name and a password.** | one of them was empty |
| **The server is busy. Try again in a moment.** | too many logins are being checked at once |
| **This login has expired** | the 20 minutes are up, or it was used already. Start again from your client |
| **This login has to be started from here** | the form was sent from another web site, which is refused, so that a page elsewhere can't get its visitors banned. Start again from your client |

The older login, which mobile apps use, works the same way. When a Nextcloud client logs out, its app password goes
with it. An app password can't be used to make another, so a leaked one doesn't outlive being taken away.

## What a client can do

**WebDAV:** RFC 4918, class 1 and 2: `GET`, `HEAD`, `PUT`, `DELETE`, `MKCOL`, `COPY`, `MOVE`, `PROPFIND`, `PROPPATCH`,
`LOCK` and `UNLOCK`, byte ranges, conditional requests, and the quota properties of RFC 4331. A client's file times
are kept, and a `PUT` is put in place whole: nobody sees half a file, and someone downloading the old one carries on
with the old one.

**Nextcloud:** `status.php`, the capabilities and the user over OCS, the login flow (version 2, and the older one),
chunked uploads (version 2), checksums, file ids that survive a move, and tags that change on every folder above a
change, which is how sync clients find what's new.

| | |
|---|---|
| **Read only** | an account given a path read only can list and download, and nothing else |
| **Locks** | as long as the client asks, up to a day, or an hour if it doesn't say, and a lock token only counts for the account that took the lock. Locks are kept in memory, so they end with a restart |
| **`PROPFIND` with infinite depth** | refused: clients ask one folder at a time |
| **Uploaded files** | always served as downloads, never as a page that could run in a browser |
| **Folder sizes** | folders below the top report no size to Nextcloud clients, which only use it to ask about syncing very large folders |

**What isn't here:** sharing links, versions, a trash, a web page of files, every Nextcloud app, and RFC 6578's sync
reports. Clients ask for these, are told calmly that they aren't here, and carry on.

## Certificates

Many clients won't connect to a self-signed certificate, Windows Explorer among them. Give the server a real one
in [webdav-server.json](configuration.md), or put it [behind nginx or Cloudflare](proxies.md).

← [Paths, and where files go](where-files-go.md) · [Contents](README.md) · [Logins, bans and whitelists](logins.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
