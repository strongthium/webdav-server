<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › webdav-server.json

# webdav-server.json

What the server has to know before it can start, and needs a restart to change, is in `webdav-server.json` in the data
folder: where it listens, and its certificate. Everything else (accounts, paths, whitelists, bans, proxies) is in the
database, is changed from the [admin window](status.md), and is in force the moment it's saved.

The server writes the file the first time it starts in a data folder, and `--install` writes it from your answers.
Installing again keeps it as it is. Like the rest of the data folder, it's readable only by the account that wrote it (on
Windows, also Local System and administrators).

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

Names can be written in any case, and comments (`//` and `/* */`) and a comma after the last item are allowed. After a
change, restart the server: `sudo systemctl restart webdav-server`, or on Windows, `sc.exe stop webdav-server` and
`sc.exe start webdav-server`.

## Every setting

| Setting | Default | What it does |
|---|---|---|
| `listen` | one listener, `*` on port 8443, with TLS | where WebDAV and Nextcloud clients connect. Any number of listeners, each as below |
| `admin` | `*` on port 9443 | where the admin window connects. It's always TLS, with a certificate of its own, and never serves files |
| `certificateFile` | empty | a PEM certificate for WebDAV, with the chain after it, like Let's Encrypt's `fullchain.pem`. Empty makes a self-signed one, the first time it starts |
| `keyFile` | empty | its PEM key. Empty if the key is in `certificateFile` |
| `maxConnections` | `4096` | the most connections the server keeps open at once |
| `allowDefaultAdminPasswordFromAnywhere` | `false` | `true` lets the default admin password, `admin`, work from anywhere, not only from the server itself and private networks |

Each listener, in `listen` and as `admin`:

| Setting | Default | What it does |
|---|---|---|
| `address` | `*` | `*` for every address, IPv4 and IPv6; `localhost` for this machine's own; or one IP address, like `127.0.0.1` or `192.168.1.10` |
| `port` | `8443`, and `9443` for `admin` | |
| `tls` | `true` | `false` listens in plain HTTP, for a proxy on the same machine. Logins over it are refused unless they come from this machine, or from a [trusted proxy](proxy.md) that says the client's own connection was TLS. Ignored for `admin` |

## Certificates

The certificate is read again when its files change (they're looked at once a minute), so a renewal needs no
restart. While a renewal is half written, the one already loaded keeps working.

With no `certificateFile`, the server makes a self-signed certificate for WebDAV the first time it starts, for this
computer's name, `localhost`, `127.0.0.1` and `::1`, good for ten years, and keeps it in `tls/webdav.crt` and
`tls/webdav.key` in the data folder. Many WebDAV clients won't connect to one, Windows Explorer among them, and
[Status](status.md) says so: give the server a real one, or put it [behind nginx or Cloudflare](proxies.md).

The admin port always has its own self-signed certificate, `tls/admin.crt` and `tls/admin.key`, which the window pins
by its key. `webdav-server --fingerprint` shows that key. Deleting those files makes a new one at the next start, and the window then
warns that the server's certificate has changed.

## Examples

Only on this machine, for nginx in front of it:

```json
{
  "listen": [ { "address": "127.0.0.1", "port": 8080, "tls": false } ],
  "admin": { "address": "*", "port": 9443 }
}
```

The admin port only on this machine, reached from elsewhere through an SSH tunnel
(`ssh -L 9443:localhost:9443 you@your-server`):

```json
"admin": { "address": "127.0.0.1", "port": 9443 }
```

TLS on 443 for clients, and a plain listener on the loopback address for nginx, at once:

```json
"listen": [
  { "address": "*", "port": 443, "tls": true },
  { "address": "127.0.0.1", "port": 8080, "tls": false }
]
```

On Linux, a port below 1024 needs `AmbientCapabilities=CAP_NET_BIND_SERVICE` in the service's unit, which `--install`
adds when one of the ports it's given is.

← [The command line](command-line.md) · [Contents](README.md) · [Paths, and where files go](where-files-go.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
