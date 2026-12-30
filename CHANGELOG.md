# Level Flight 1.0.0

**Android · ARM64 and x86-64 · English and Russian**

Install `LevelFlight.apk` on Android 8 or later and import your own profiles. Your phone may ask for permission to install from the app that opened the APK. Confirm the system VPN prompt when connecting.

- Assign apps to a second route on Android 10 or later. Select an available network and optional backup per route.
- Run a local SOCKS5 or HTTP CONNECT proxy with optional domain rules for the second route.
- Check HTTPS reachability, measure downloads and inspect separate traffic counters. A secondary download source is available if the first fails.
- Import profiles from a link, a file or a direct HTTPS subscription. The profile library identifies unsupported settings.
- The VPN checks HTTPS and DNS before switching the primary route to a backup. The route card shows the active profile and tests it on demand. If both profiles fail during a session, the VPN keeps the tunnel open and tries again.

**Limits** · IPv4 TCP and DNS only in VPN mode. No built-in kill switch. Review the [user guide](docs/guide.md) and [privacy information](privacy.md) before connecting.

---

**Android · ARM64 и x86-64 · Русский и английский**

Установите `LevelFlight.apk` на Android 8 или новее и импортируйте свои профили. При подключении подтвердите системный запрос VPN.

- Выбирайте приложения для второго канала на Android 10 и новее. Для каждого канала доступны выбор сети и резервный профиль.
- Запускайте локальный прокси SOCKS5 или HTTP CONNECT с правилами для отдельных доменов.
- Проверяйте доступность HTTPS, скорость загрузки и счётчики трафика. Если первый тестовый сервер недоступен, приложение попробует второй.
- Импортируйте ссылки, файлы и прямые HTTPS-подписки. Список профилей показывает причины несовместимости.
- Перед переключением первого канала на резерв VPN проверяет HTTPS и DNS. Карточка канала показывает имя активного профиля и позволяет проверить его скорость. Если во время работы откажут оба профиля, VPN сохранит туннель и повторит проверку.

**Ограничения** · В VPN доступны TCP по IPv4 и DNS. Встроенной блокировки на случай обрыва нет. Перед подключением ознакомьтесь с [инструкцией](docs/guide.ru.md) и [описанием конфиденциальности](privacy.ru.md).
