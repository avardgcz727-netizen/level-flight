# Level Flight · Privacy

Android 1.0.0 · `app.levelflight` · [Русский](privacy.ru.md) · [User guide](docs/guide.md)

Level Flight runs on your device. It has no account system, advertising SDK or analytics service. You choose the servers that relay your traffic. Their operators and the services below have their own data practices.

## On the device

- Saved profiles may contain passwords, tokens and server addresses. The app stores them with subscription URLs, app selections and routing rules in a private file encrypted with AES-256-GCM. Android Keystore holds the key. The file is excluded from Android backup.
- The file picker reads a file you select. SQLite import creates a temporary, unencrypted copy in the app’s private cache and requests its deletion when the import ends. The original file stays where you saved it.
- Android provides the available networks and the list of launchable apps. For per-app VPN routing, Level Flight checks which app owns each TCP connection. The app list and traffic counters stay on the device. Status notifications let you disconnect while another app is open.

## Network requests

| When | Destination and data |
| --- | --- |
| You import or refresh a subscription | The app requests the full HTTPS URL directly, outside its own tunnel. The provider can see your connecting IP address and any token in the URL. |
| You connect or test a route | Android can resolve the server hostname through the system resolver. The selected server receives the connection, authentication data and destination addresses. A backup server may receive the same when tested or used. |
| At connection start, roughly every 90 seconds while active, and on a manual HTTPS check | Each tested route requests `www.gstatic.com/generate_204` over HTTPS. Failed checks can trigger retries. |
| In VPN mode | The app checks DNS for `www.gstatic.com` before connecting, about every 90 seconds and before switching the primary route to a backup. DNS checks and intercepted UDP port 53 queries go to Cloudflare at `cloudflare-dns.com` over HTTPS through the primary route, including queries from secondary apps. |
| You run a speed test | The selected profile requests 2 MB from `speed.cloudflare.com`. On failure it tries 1 MiB from `proof.ovh.net`. |

Test services see the exit IP address of the tested route. A relay operator can see traffic timing, volume and any unencrypted content. Plain SOCKS5 and HTTP proxy connections do not encrypt the link to the server by themselves. Use trusted providers and HTTPS.

**Local proxy mode** opens unauthenticated ports on the device’s loopback interface. Other apps can use them while the proxy runs. **VPN mode** has no built-in kill switch. Traffic may go directly if the VPN stops.

## Remove data

Deleting one profile leaves its subscription URL saved. **Settings → Clear all profiles** resets profiles, subscriptions and routing choices. You can also clear app storage in Android or uninstall the app. These actions do not delete files you imported or records held by external services. Never post profile links, credentials or subscription URLs in public issues.
