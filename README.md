<p align="center">
  <a href="https://sligate.cc"><img src="assets/banner.png" width="100%" alt="Sligate — клиент для подписок"></a>
</p>

<p align="center"><b>Подключение к вашему сервису по ссылке подписки.</b></p>

<p align="center">
  <a href="https://github.com/SligWORK/sligate/releases/latest"><img src="https://img.shields.io/github/v/release/SligWORK/sligate?style=flat-square&label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=0e7c80&labelColor=0d1a1d" alt="Последняя версия"></a>
  <a href="#платформы"><img src="https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20Android%20%C2%B7%20Android%20TV-0e7c80?style=flat-square" alt="Платформы: Windows, Linux, Android, Android TV"></a>
</p>

<p align="center">
  <a href="https://github.com/SligWORK/sligate/releases/latest/download/Sligate-x64-setup.exe"><img src="assets/btn-windows.png" width="264" alt="Скачать для Windows 10/11, x64"></a>
  <a href="https://github.com/SligWORK/sligate/releases/latest/download/Sligate-android.apk"><img src="assets/btn-android.png" width="264" alt="Скачать для Android 8+ и Android TV"></a>
  <a href="https://github.com/SligWORK/sligate/releases/latest"><img src="assets/btn-linux.png" width="264" alt="Скачать для Linux x64: .deb, .rpm, .AppImage"></a>
</p>

<p align="center">После установки вставьте ссылку подписки от вашего сервиса и нажмите большую кнопку.</p>

<p align="center">
  <img src="assets/shot-locations.png" width="30%" alt="Список локаций с пингом, недоступная локация помечена">&nbsp;
  <img src="assets/shot-connected.png" width="30%" alt="Главный экран: подключено, выбран автовыбор локации">&nbsp;
  <img src="assets/shot-settings.png" width="30%" alt="Настройки: системный прокси, весь трафик, без сервера">
</p>

## Возможности

Ниже описана версия 0.2.5. По кнопкам выше можно скачать последнюю доступную версию.

<table>
  <tr>
    <td width="66"><img src="assets/ic-subs.png" width="40" alt="Подписки"></td>
    <td><b>Подписки и ключи серверов</b><br>Remnawave, Marzban, 3x-ui и другие панели. Можно добавить несколько подписок и переключаться между ними в один клик.</td>
  </tr>
  <tr>
    <td width="66"><img src="assets/ic-auto.png" width="40" alt="Пинг"></td>
    <td><b>Автовыбор и честный пинг</b><br>Самый быстрый сервер, пинг через сам сервер, неработающие помечены «недоступна».</td>
  </tr>
  <tr>
    <td width="66"><img src="assets/ic-traffic.png" width="40" alt="Трафик"></td>
    <td><b>Прокси или весь трафик</b><br>На компьютере — «Системный прокси» или «Весь трафик». На телефоне и ТВ можно выбрать, какие приложения будут выходить в интернет напрямую.</td>
  </tr>
  <tr>
    <td width="66"><img src="assets/ic-update.png" width="40" alt="Обновления"></td>
    <td><b>Обновления</b><br>На компьютере нажмите «Обновить», чтобы скачать новую версию с проверкой подписи. На Android приложение с сайта предложит скачать APK.</td>
  </tr>
  <tr>
    <td width="66"><img src="assets/ic-tv.png" width="40" alt="Телевизор"></td>
    <td><b>Android и Android TV</b><br>На телефоне — плитка Sligate в шторке. На ТВ — управление с пульта и добавление подписки с телефона по QR-коду.</td>
  </tr>
  <tr>
    <td width="66"><img src="assets/ic-noserver.png" width="40" alt="Без сервера"></td>
    <td><b>Режим «Без сервера» (только Windows)</b><br>YouTube и Discord напрямую, без сервера и без подписки.</td>
  </tr>
</table>

## Платформы

| Платформа | Скачать |
|---|---|
| Windows 10/11, x64 | [`.exe`](https://github.com/SligWORK/sligate/releases/latest/download/Sligate-x64-setup.exe) |
| Android 8+ и Android TV | [`.apk`](https://github.com/SligWORK/sligate/releases/latest/download/Sligate-android.apk) |
| Linux x64 | [`.deb`, `.rpm`, `.AppImage`](https://github.com/SligWORK/sligate/releases/latest) |
| macOS | скоро |
| iPhone и iPad | скоро |

Все версии: [Releases](https://github.com/SligWORK/sligate/releases) · Сайт: [sligate.cc](https://sligate.cc)

## Подробнее

<details>
<summary><b>Установка и файлы релиза</b></summary>

- **Windows:** скачайте `Sligate-x64-setup.exe` и запустите. SmartScreen может предупредить о неизвестном издателе: «Подробнее» → «Выполнить в любом случае».
- **Linux:** `.deb` — Ubuntu/Debian (`sudo apt install ./Sligate_<версия>_amd64.deb`), `.rpm` — Fedora (`sudo dnf install ./Sligate-<версия>-1.x86_64.rpm`), `.AppImage` — без установки, только режим прокси.
- **Android и Android TV:** скачайте `Sligate-android.apk` и разрешите установку из этого источника. На ТВ откройте приложение для загрузки файлов и введите `sligate.cc/apk`.

Версии 0.1 и 0.2.0 не умеют обновляться сами — один раз поставьте новую поверх, дальше обновления придут автоматически.

Файлы `module-*.zip`, `pack-*.zip` и `pack.json` в релизах служебные: их скачивает сама программа для режима «Без сервера», вручную скачивать их не нужно.

Проверить файл: SHA-256 каждого файла указан в описании релиза.

</details>

<details>
<summary><b>Режим «Без сервера» (только Windows)</b></summary>

YouTube и Discord напрямую, без сервера и без подписки. Файлы режима, около 7 МБ, скачиваются при первом включении. Telegram работает в приложении для компьютера, пока открыт Sligate. Звонки в Telegram режим не чинит, а перед игрой с античитом его нужно выключить.

</details>

<details>
<summary><b>Ещё возможности</b></summary>

- Полные конфиги Xray (XRAY_JSON) и ссылки `vless://`, `trojan://`, `ss://`, `vmess://`, `hysteria2://`, `socks://`. Несколько ключей можно вставить в одну строку — каждый станет отдельной локацией. На компьютере и телефоне кнопка «Вставить» только заполняет поле. Добавление нужно подтвердить.
- Если основной адрес подписки не отвечает, Sligate пробует запасные адреса сервиса и загрузку через действующее подключение.
- При «Нет связи» Sligate сам пробует обновить подписку. После нажатия «Продлить» он проверяет, изменился ли срок или лимит трафика. Проверка длится до 30 минут. Подключение при этом не запускается.
- На компьютере Sligate может напомнить о выбранной подписке за 2–3 дня до окончания и ещё раз в последние сутки. В режиме «Без сервера» напоминаний нет. Если подписка закончилась или подходила к концу, Sligate сообщит и о продлении.
- **Подключаться при запуске** — к последней, самой быстрой или любой доступной локации.
- «Российские сайты — напрямую» для подписок без своих правил.
- Системный прокси работает без прав администратора. В режиме «Весь трафик» DNS через туннель.
- **Лимит устройств Remnawave (HWID).** Если сервис передаёт лимит, он виден в настройках. Когда лимит исчерпан, Sligate показывает сообщение сервиса и кнопку «Поддержка сервиса», если есть ссылка.
- Объявление сервиса можно закрыть крестиком. На этом устройстве оно не появится снова, пока не изменится текст. Приветствие показывается один раз, сразу после добавления подписки.

</details>

<details>
<summary><b>Android и Android TV</b></summary>

- **«Приложения мимо подключения»** — выберите программы, которые будут работать напрямую. Список и ваш выбор остаются на устройстве. Если в Android запретить соединения вне туннеля, у выбранных программ не будет доступа в интернет.
- **«Подключаться после перезагрузки»** по умолчанию выключено. Если включить эту настройку, Sligate подключится при запуске системы, даже если перед перезагрузкой вы отключились вручную. После обновления приложения Sligate восстановит подключение, если оно работало.
- На телефоне добавьте плитку Sligate в шторку быстрых настроек, чтобы подключаться и отключаться, не открывая приложение.

</details>

<details>
<summary><b>Безопасность</b></summary>

- Подписки хранятся на устройстве. ID устройства получает только панель вашего сервиса для проверки лимита устройств. На Android подписки и ключи не попадают в резервную копию. После переустановки их нужно добавить заново.
- Раз в день Sligate отправляет разработчику отметку. В ней указаны версия приложения, система, примерный срок с первой успешной отметки и выбранный режим. О подписках Sligate сообщает только одно: добавлена ли хотя бы одна. При первой отправке Sligate также сообщает, что это новая установка. В сборке для Google Play отметки отправляются только с вашего согласия.
- Вместо точной даты передаётся только группа: сегодня, 1–7 дней назад, 8–30 дней назад или больше 30 дней назад. Для старых установок есть отдельная группа — «до начала учёта». В отметке нет номера устройства, ссылок, ключей и истории подключений. Сервер считает давность установки, наличие подписки и режим по отдельности, не связывая их между собой, с версией или системой.
- Сторонней телеметрии нет. Отчёт о проблеме уходит разработчику, только если вы сами его отправите. Подробно: [политика конфиденциальности](https://sligate.cc/privacy/).
- Обновления для компьютеров подписаны ключом разработчика и проверяются перед установкой.
- Локальные порты закрыты от других программ: SOCKS — только с одноразовым паролем, служебный API ядра не открывается. Подключение в режиме «Весь трафик» локальных портов не открывает. Единственное исключение — локальный прокси Telegram (`127.0.0.1`, только с секретом), если вы сами нажали кнопку Telegram в режиме «Без сервера».
- Ссылка `sligate://` никогда не добавляет подписку без вашего подтверждения.

</details>

<details>
<summary><b>Для владельцев сервисов</b></summary>

Чтобы подписчики получали в Sligate полный конфиг (балансер, ваши правила роутинга), добавьте в Remnawave одно правило ответа подписки: заголовок `user-agent`, REGEX `^Sligate/` (без учёта регистра) → **XRAY_JSON**, перед «Fallback Base64».

Кнопка в Telegram-боте: `https://sligate.cc/add/#<ссылка подписки, encodeURIComponent>` — страница откроет Sligate с предложением добавить подписку.

В `sub-welcome-text` можно передать приветствие до 200 символов, в `sub-device-limit` — лимит устройств. `notification-subs-expire: 0` отключает напоминания о конце подписки на компьютере.

Какие настройки сервиса понимает Sligate (название, срок, поддержка, «Продлить», маршруты, запасные адреса, пинг, подключение при запуске) — на [sligate.cc/owners](https://sligate.cc/owners/).

</details>

<details>
<summary><b>Сторонние компоненты</b></summary>

Sligate использует неизменённые официальные сборки [Xray-core](https://github.com/XTLS/Xray-core) (MPL-2.0), [libXray](https://github.com/XTLS/libXray) (MIT, Android) и [Wintun](https://www.wintun.net/) (WireGuard LLC, Windows). Режим «Без сервера» использует [zapret2](https://github.com/bol-van/zapret2) и [zapret](https://github.com/bol-van/zapret) (MIT), [WinDivert](https://github.com/basil00/WinDivert) (LGPLv3 или GPLv2), [Cygwin](https://cygwin.com) (LGPLv3), способы и списки [zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube) (MIT), а прокси Telegram сделан из [tg-ws-proxy-rs](https://github.com/valnesfjord/tg-ws-proxy-rs) (MIT). Подробности — в [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

</details>

<p align="center"><sub><a href="https://sligate.cc">sligate.cc</a> · <a href="https://sligate.cc/privacy/">Конфиденциальность</a> · <a href="THIRD-PARTY-NOTICES.md">Сторонние компоненты</a></sub></p>
