<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[webdav-server](../README.md) › [Manual](README.md) › Logins, bans and whitelists

# Logins, bans and whitelists

Who may connect, and who is turned away, is decided in this order, for every connection and again for every request:

1. **Banned?** An address banned from everything is closed at the door, before TLS and before a byte is read, with a
   reset, so the socket is freed at once.
2. **Outside the server's whitelist?** Closed the same way, and banned.
3. **Banned from this path?** Cut off.
4. **TLS the whole way?** If not, no login is asked for.
5. **Outside the account's whitelist?** Cut off and banned, before the password is even looked at.
6. **The right password?** If not, it counts as a failure, which in time bans the address.

Behind a proxy, "the address" is the client's, as the proxy says, when the proxy is trusted: see
[Behind nginx and Cloudflare](proxies.md).

## Failed logins

Each path has its own rule, set in its [dialog](path.md): how many failures, over how many minutes, ban an address from
that path, and for how long. The server's own address, where Nextcloud clients connect to their home and WebDAV
clients see the list of paths, has a rule of its own on the [Access](access.md) page.

| | |
|---|---|
| **By address, not by account** | One address trying many accounts is one attacker. Accounts themselves are never locked, since that would let anyone lock their owner out |
| **Counted from the first failure** | The minutes start at the first failure, and the count starts again once they've passed |
| **A success doesn't clear it** | Logging in successfully doesn't clear the count, or one good account would give endless tries |
| **All paths together** | Failures on all paths are counted together as well: 30 in an hour, by default, ban the address from everything, so that more paths don't mean more guesses. That ban lasts as long as a ban at the server's own address. `0` never bans |
| **`0` never bans** | on a path, too |
| **IPv6** | is banned by the `/64`, which one machine can hold whole. **IPv6 bans cover a /** on the Access page changes it, from `/32` to `/128` |
| **However the path is reached** | A ban from a path holds however the path is reached, Nextcloud's addresses at the top of the server included |
| **What counts** | a wrong password, a name that doesn't exist, an account that can't log in, the account's own password when it only takes app passwords, and a login header that can't be read |

A new path bans after 5 failures in 15 minutes, for a day. Up to 60 failures a minute go in the [Log](log.md), so that
a flood of them can't fill it; bans always do.

## Bans

| Banned from | What it covers |
|---|---|
| **Everything** | all of WebDAV and Nextcloud. Closed at the door, before TLS |
| **A path** | that path alone, however it's reached |
| **The server's address** | the server's own address, which is the path `/` when there is one |
| **The admin port** | the admin window's port alone |

A ban on WebDAV doesn't touch the admin port, and the other way round, so a ban from everything can't lock you out of
the window. Bans outlast a restart, a longer ban already in force isn't shortened, and a ban ends by itself when its
time is up. See them, lift them and add them on the [Bans](bans.md) page, or with `webdav-server --unban ADDRESS` on the
server.

## Whitelists

The whole server, each account, and the admin port can have a whitelist, one rule a line:

```
203.0.113.7
2001:db8::/32
AS64500
CA
```

| Rule | |
|---|---|
| An address | `203.0.113.7`, `2001:db8::5` |
| A network | `203.0.113.0/24`, `2001:db8::/32` |
| An AS number | `AS64500`: the addresses DB-IP lists for that network |
| A country | `CA`: two letters |

An address is let in if any rule matches it. An empty whitelist lets in everyone.

| Whitelist | Set on | From outside it |
|---|---|---|
| **Server whitelist** | [Access](access.md) | The connection is closed the moment it's accepted, before TLS and before a byte is read, with a reset. The address is banned from all of WebDAV for a week, which **How long that ban lasts, in minutes** changes |
| **An account's** | its [dialog](account.md), **May log in from** | Even the right password fails. It's checked before the password, the connection is cut, and the address is banned from all of WebDAV for the same time |
| **Admin whitelist** | [Access](access.md) | The window can't connect, and the address is banned from the admin port for the same time |

Cutting off a login from outside an account's whitelist does tell whoever tries it that the account exists and has a
whitelist, at the price of their address.

### Countries and AS numbers

These go by [DB-IP](https://db-ip.com)'s free databases, about 12 MB, which the server downloads and looks addresses up
in itself: no address is ever sent anywhere to be looked up. Until they're downloaded, rules like that can't match
anyone. A connection they'd have to let in is closed, but not banned, since it isn't the client's fault, and
[Status](status.md) says so. Download them on the [Access](access.md) page.

## Passwords

| | |
|---|---|
| **TLS only** | Basic authentication, over TLS 1.2 or 1.3. A login over plain HTTP is refused unless it's from this machine or a trusted proxy that says the client's own connection was TLS |
| **Argon2id** | with 64 MiB and three passes. A wrong name takes as long as a wrong password |
| **What makes a password** | at least 12 characters, at most 1024, and at least 5 different ones |
| **Remembered for five minutes** | WebDAV logs in on every request, so a password that's been checked is remembered for five minutes, as a keyed hash under a key that only exists in memory. Changing the password makes it useless |
| **Busy** | only so many passwords are checked at once. Past that, a client is told to try again in five seconds, and it doesn't count as a failure |
| **App passwords** | 178 random bits, so a plain SHA-256 is all that's kept, and they're shown once |

## The admin's login

The admin window logs in on its own port, 9443 by default, which is always TLS, with a certificate the window pins,
and never serves files.

| | |
|---|---|
| **The default** | `admin` / `admin`. Nothing else can be done with it until it's changed, and until then it only works from the server itself and private networks, unless `allowDefaultAdminPasswordFromAnywhere` is set in [webdav-server.json](configuration.md). From elsewhere, connect through an SSH tunnel, or set a password on the server with `webdav-server --set-admin-password` |
| **Failed logins** | 5 in 15 minutes ban the address from the admin port for an hour, by default. Change it on the [Access](access.md) page |
| **A login** | lasts until 30 minutes pass without a word from the window, and 8 hours at most. It's kept in memory, so it ends with a restart |
| **A new password** | logs out everyone else who's logged in |
| **Shutting yourself out** | the server won't save an admin whitelist that doesn't include where you are, or ban the address you're at from the admin port |

If you shut yourself out anyway, see [When you can't get in](command-line.md#when-you-cant-get-in).

← [WebDAV and Nextcloud clients](clients.md) · [Contents](README.md) · [Behind nginx and Cloudflare](proxies.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <b>WebDAV Server</b> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
