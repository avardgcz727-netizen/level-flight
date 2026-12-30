<p align="center"><img src="media/mark.svg" width="82" alt=""></p>
<h1 align="center">Level Flight</h1>
<p align="center">Two routes for your Android apps, with a Rust networking core.</p>
<p align="center"><a href="https://github.com/avardgcz727-netizen/level-flight/releases"><b>Android releases</b></a> · <a href="docs/guide.md">Quick start</a> · <a href="README.ru.md">Русский</a> · <a href="privacy.md">Privacy</a></p>

Keep your browser on one connection and send a download app through another. Level Flight lets you pick a profile, a network and a backup for each route. Start with one profile and add the second when you need it.

<p align="center">
<img src="media/routes.png" width="31%" alt="Two connected routes with distinct traffic counters">
<img src="media/profiles.png" width="31%" alt="Profile library with import and search">
<img src="media/settings.png" width="31%" alt="VPN and proxy modes with network and backup settings">
</p>

## Get connected

1. Look for **LevelFlight.apk** under **Assets** in [Releases](https://github.com/avardgcz727-netizen/level-flight/releases). Install the signed APK and have your own profile or subscription ready. No servers or credentials are bundled.
2. Tap **Import**, paste a link or open a file, and run **Check** on the primary route.
3. Tap **Connect** and approve Android’s VPN prompt. Use **Add second route** to choose a different profile for selected apps.

| Feature | How it works |
| --- | --- |
| App routing | Assign launchable apps to the second route on Android 10+. Other apps use the primary route. |
| Networks | Use Android’s default network or select an active Wi-Fi or mobile IPv4 network for each route. |
| Checks | Measure HTTPS response time, test download speed and see separate traffic counters. |
| Local proxy | Connect a client to SOCKS5 or HTTP CONNECT on `127.0.0.1:2080` or `127.0.0.1:12081`. |
| Import | Open links, Base64 lists, HTTPS subscriptions, JSON outbounds and compatible SQLite databases. |
| Languages | Switch between English and Russian from the top bar. |

## Compatibility

Android 8 or later · ARM64 and x86-64 · `app.levelflight`

Supports Hysteria2 with optional Salamander, Trojan and VLESS with TLS over TCP or WebSocket, SOCKS5, and HTTP CONNECT. Profiles that require REALITY, XTLS Vision, gRPC or disabled certificate checks are unsupported.

**VPN coverage is limited to IPv4 TCP and DNS.** Other UDP traffic, ICMP and IPv6 are unsupported. Some games and calls may fail. There is no built-in kill switch. Direct traffic can resume when the VPN stops. In proxy mode, other apps on the same device can use the local ports without a password.

## Release and verification

[Release notes](CHANGELOG.md) · [Test results](docs/verification.md) · [SHA-256](SHA256SUMS.txt) · [Third-party notices](LICENSES.md)

Rust handles connections, profile storage, import, the VPN service and screen behavior. A small Java bridge passes Android lifecycle and input events to Rust. The application source and signing keys are private.

The [Releases page](https://github.com/avardgcz727-netizen/level-flight/releases) lists public builds. If it is empty, the APK is not yet available for download. The screenshots use test profiles on Android 15. Please keep subscription URLs, passwords and server details out of public issues.
