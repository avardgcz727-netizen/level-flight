# Level Flight for Android · Quick start

[Русский](guide.ru.md) · [Privacy](../privacy.md) · [Third-party notices](../LICENSES.md)

**Version 1.0.0** runs on Android 8 or later on ARM64 and x86-64 devices. Install the APK from [Releases](../../../releases/latest). The package name is `app.levelflight`. You need your own server profile or subscription.

## Connect for the first time

1. On **Home**, tap **Import**. Paste a profile link or choose a file. Confirm any subscription downloads.
2. Select a compatible profile under **Primary**. Leave the network on **Auto** and run the HTTPS check. The result in milliseconds includes connection setup and the time until the response headers arrive.
3. Tap **Connect** and approve Android’s VPN request. Wait for the connected status, then open a website in another app.
4. Tap **Disconnect** in the app or notification before switching modes or editing routes.

**IPv4 VPN** handles TCP and DNS over UDP on port 53. Other UDP traffic, ICMP and IPv6 are unsupported. Some games and calls may fail. There is no built-in kill switch. Normal network access can resume when the VPN stops.

## Manage profiles

Open **Profiles → Add profiles** to import another source. Use **All profiles** to search, select and remove entries. A subscription refresh adds new configurations and skips duplicates. Remove obsolete entries manually. An entry can reappear if the subscription still includes it.

- Import one link per line, a Base64 list, a JSON object or array, or JSON with `outbounds`. Compatible SQLite files need `groups` and `profiles` tables with `outbound_json` profile data. Import subscription links separately.
- Use direct HTTPS subscription URLs. Redirects are disabled. The limits are 8 subscriptions, 10,000 profiles and 8 MiB each for an import, a subscription response and the saved configuration.
- Supported profiles include Hysteria2 with optional Salamander, Trojan and VLESS over TLS with TCP or WebSocket, SOCKS5 and HTTP CONNECT. REALITY, XTLS Vision, gRPC, port hopping and disabled TLS verification are unsupported.

## Choose a second route

On **Home**, tap **Add second route** and select its profile. In VPN mode on Android 10 or later, open **Apps on route two** and select at least one installed app. Other apps and connections whose owner Android cannot identify use the first route. Both routes use the first route for VPN DNS.

In **Settings**, choose a network and an optional backup profile for each route. Wi-Fi or mobile data must already have IPv4 connectivity. Some phones cannot keep both networks active. A backup uses the same network and takes over new connections after a failed check. Reconnect to retry the original profile.

## Use a local proxy

In **Settings**, switch to local proxy mode and start it on **Home**. Configure your client for SOCKS5 or HTTP CONNECT. Only apps configured to use the proxy send traffic to it.

| Address | Route |
| --- | --- |
| `127.0.0.1:2080` | First route by default |
| `127.0.0.1:12081` | Second route when enabled |

To send selected domains on port 2080 to the second route, enter comma-separated names in **Settings → Route two domains**, such as `example.org, example.net`. Each rule includes subdomains. The client must send the hostname. Other apps on the phone can use these ports without a password.

## If pages do not load

Start with one route on **Auto**. If the HTTPS check fails, try another profile. A DNS error means the first route could not complete its DNS check. If a running connection becomes unstable, the service keeps the tunnel open and checks again.

Use the speed test to estimate download throughput through the selected profile. It requests 2 MB from Cloudflare and may request another 1 MiB from OVHcloud if the first test fails. The result can vary by server and network.
