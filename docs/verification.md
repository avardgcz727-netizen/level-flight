# Release checks · Level Flight 1.0.0

[English guide](guide.md) · [Инструкция на русском](guide.ru.md) · [APK checksum](../SHA256SUMS.txt)

## What was tested

| Check | Result |
| --- | --- |
| Rust test suite | 37 tests passed. Includes local Hysteria2 sessions with and without Salamander, WebSocket over TLS, VLESS, Trojan, HTTP CONNECT, SOCKS5, hostname validation, backup selection, DNS-over-HTTPS, search, removal confirmation and cancellation. |
| Startup retry | A test server refused the first check on the second route. With no backup configured, the app retried that route once and kept the first route in place. |
| Profiles and updates | Updated an existing installation with two encrypted test profiles. Imported SQLite and text files through the Android picker, searched the list, confirmed removal of one entry and reopened the app. |
| Cancel a subscription download | A local test server accepted the connection and deliberately stalled. After switching tabs and tapping Cancel, the server saw the socket close before the timeout. The existing profiles remained available. |
| Backup at startup | With the original profile unreachable, the VPN connected through the backup. A TCP exchange, the manual HTTPS check and the download test all used the backup. |
| Lost DNS during a session | When the first profile could still handle HTTPS but its DNS endpoint stopped responding, the app switched to the backup and cleared the old latency result. The next TCP exchange succeeded without restarting the VPN. |
| Android 15 emulator, x86-64 | Installed the signed build, opened the app in English and Russian and verified that saved profiles survived an update. |
| Two-route VPN | A test app and a separate TCP client sent the same payload. Two independent test endpoints each received one request and returned the expected reply. Each route showed 8 bytes sent and 17 bytes received. |
| Local proxy | Both ports relayed an HTTP CONNECT request after the status changed to Connected. |
| Download test | A blocked primary download triggered a successful fallback. Tests also cover incomplete and oversized responses. |
| APK | Verified Android v2 and v3 signatures, native libraries for both architectures, 16 KiB alignment and the bundled license notices. |

All connection tests used test profiles. Results do not establish throughput on your device. The ARM64 build was compiled and inspected. Physical devices, carrier networks, concurrent Wi-Fi and cellular use, and individual providers were not tested.

**Signing certificate SHA-256**

`7D:59:45:E4:6F:5B:4E:A8:E7:E5:D4:8C:D0:BA:F5:85:48:FD:DD:3B:6A:2B:9B:25:54:B1:0A:B4:67:8F:56:D0`

The fingerprint identifies the signing key. The separate [SHA-256 file](../SHA256SUMS.txt) identifies this exact APK.

## Результаты проверки

Прошли все 37 тестов Rust. В эмуляторе Android 15 проверены установка и обновление, русский и английский интерфейсы, сохранение профилей, раздельная передача данных через два канала VPN, локальный прокси и резервный источник тестовой загрузки. В проверке двух каналов отдельное тестовое приложение и второй клиент передали по 8 байт и получили по 17 байт через разные серверы.

В тесте запуска без резерва сервер второго канала отклонил первую проверку. Приложение автоматически повторило её на этом канале. Повторно проверять исправный первый канал не потребовалось.

После обновления сохранились оба зашифрованных тестовых профиля. Через системное окно Android импортированы база SQLite и текстовый файл. Проверены поиск, подтверждение удаления, перезапуск приложения и отключение VPN из уведомления.

В тесте отмены загрузки локальный сервер принял подключение и задержал ответ. После смены вкладки и нажатия «Отменить» сервер зафиксировал закрытие соединения до истечения тайм-аута. Сохранённые профили остались на месте.

При недоступном основном профиле через резерв прошли передача данных, ручная проверка HTTPS и замер скорости. В отдельном тесте во время работы VPN оборвалась только связь с DNS. Приложение переключилось на резерв, убрало старое значение задержки и передало данные без перезапуска VPN.

Подписи APK v2 и v3 проверены. Сборка содержит библиотеки ARM64 и x86-64. Тесты на физическом телефоне, в сотовой сети и при одновременной работе Wi-Fi и мобильной сети не проводились. Скорость зависит от вашего устройства и провайдера.
