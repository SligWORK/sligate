# Сторонние компоненты

Sligate содержит следующие компоненты. Все они без изменений, кроме прокси Telegram и способов режима «Без сервера» (см. ниже). Тексты лицензий для сетевого ядра, драйвера и прокси Telegram лежат рядом с ними:
Windows — в папке установки (`bin\LICENSE-xray.txt`, `bin\LICENSE-wintun.txt`, `bin\LICENSE-tg-ws-proxy.txt`), Linux — в пакете
(`/usr/lib/Sligate/bin/LICENSE-xray.txt`), Android — внутри приложения (`assets/licenses/`).

Файлы режима «Без сервера» в установщик не входят: они скачиваются при первом включении режима, и лицензии лежат в них же. На компьютере это `C:\ProgramData\Sligate\bypass\module\<хеш>\licenses\` и `C:\ProgramData\Sligate\bypass\pack\<версия>\licenses\`, в релизах — папка `licenses/` внутри архивов `module-*.zip` и `pack-*.zip`.

## Xray-core

- Что: сетевое ядро и базы маршрутизации (`xray`, `geoip.dat`, `geosite.dat`) — официальные сборки из релизов XTLS (`Xray-windows-64.zip`, `Xray-linux-64.zip`, `Xray-android-arm64-v8a.zip`), проверяются по SHA-256 из релиза.
- Лицензия: Mozilla Public License 2.0.
- Исходный код: https://github.com/XTLS/Xray-core

## libXray (Android)

- Что: Xray-core в виде библиотеки для Android (`libxray-android.zip` из релизов XTLS), проверяется по SHA-256.
- Лицензия: MIT, Copyright (c) 2023-2025 XTLS.
- Исходный код: https://github.com/XTLS/libXray

## Wintun (Windows)

- Что: драйвер виртуального сетевого адаптера для режима «Весь трафик» (`bin\wintun.dll`, версия 0.14.1), подписан WireGuard LLC.
- Лицензия: Prebuilt Binaries License, WireGuard LLC — распространяется без изменений вместе с программой, которая использует его через API.
- Сайт: https://www.wintun.net/

## Режим «Без сервера» (Windows)

### zapret2

- Что: основной движок режима (`winws2.exe`, файлы Lua), официальная сборка zapret2 1.0.6, проверяется по SHA-256.
- Лицензия: MIT, Copyright (c) 2016-2026 bol-van.
- Исходный код: https://github.com/bol-van/zapret2/tree/v1.0.6

### zapret

- Что: запасной движок режима (`winws.exe`), официальная сборка zapret 72.13, проверяется по SHA-256.
- Лицензия: MIT, Copyright (c) 2016-2024 bol-van.
- Исходный код: https://github.com/bol-van/zapret/tree/v72.13

### LuaJIT

- Что: вкомпилирован в `winws2.exe`, версия 2.1-20250826.
- Лицензия: MIT, Copyright (C) 2005-2025 Mike Pall.
- Исходный код: https://github.com/openresty/luajit2/tree/v2.1-20250826

### zlib

- Что: вкомпилирован в `winws2.exe` и `winws.exe`.
- Лицензия: zlib license.
- Сайт: https://zlib.net

### WinDivert

- Что: драйвер и библиотека для работы с сетевыми пакетами (`WinDivert.dll`, `WinDivert64.sys`), версия 2.2.2, из выпусков zapret2 и zapret. `WinDivert.dll` из выпуска zapret2 отличается только флагом DYNAMICBASE и контрольной суммой файла, код тот же. Библиотеку можно заменить своей сборкой с тем же интерфейсом.
- Лицензия: на выбор LGPLv3 или GPLv2.
- Исходный код: https://github.com/basil00/WinDivert/tree/v2.2.2

### Cygwin

- Что: библиотека `cygwin1.dll`, версия 3.4.10, из выпусков zapret2 и zapret. Её можно заменить своей сборкой с тем же интерфейсом.
- Лицензия: LGPLv3 или новее.
- Исходный код: https://github.com/cygwin/cygwin/tree/cygwin-3.4.10, сайт https://cygwin.com

### Способы и списки сайтов

Из них собран пакет `pack-*.zip`: списки сайтов и заготовки пакетов без изменений, способы переведены в формат пакета Sligate.

- [zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube/tree/1.10.4) 1.10.4: списки сайтов, заготовки пакетов и способы для zapret.
- [PR #18202](https://github.com/Flowseal/zapret-discord-youtube/pull/18202) этого проекта: способы для zapret2 и файл `lua/blobs.lua`, коммит [`84ca2eeb`](https://github.com/SnAnVl/zapret-discord-youtube/tree/84ca2eeb471982d9cc43e440c74301bf746c46e0) из SnAnVl/zapret-discord-youtube.
- Лицензия обоих: MIT, Copyright (c) 2016-2026 bol-van, Copyright (c) 2024-2026 Flowseal.

## Прокси Telegram (Windows)

### tg-ws-proxy-rs

- Что: локальный прокси Telegram, вкомпилирован в программу. Это урезанная и изменённая копия версии 2.5.10, коммит `14828a5`.
- Лицензия: MIT, Copyright (c) 2026 valnesfjord, текст в `bin\LICENSE-tg-ws-proxy.txt`.
- Исходный код: https://github.com/valnesfjord/tg-ws-proxy-rs/tree/14828a5dad73ca6a60d3bde1929af315f5626b9e

### tg-ws-proxy

- Что: исходный проект на Python, который tg-ws-proxy-rs переносит на Rust. С ним мы сверяли поведение (коммит `2085861`).
- Лицензия: MIT, Copyright (c) 2026 Flowseal.
- Исходный код: https://github.com/Flowseal/tg-ws-proxy

## Кнопка «Вставить» на компьютере

Для вставки текста из буфера обмена Sligate 0.2.5 использует следующие библиотеки:

- [arboard 3.7.0](https://github.com/1Password/arboard) — чтение текста из буфера обмена. MIT или Apache-2.0, Copyright (c) 2022 The Arboard contributors.
- [clipboard-win 5.4.3](https://github.com/DoumanAsh/clipboard-win) и [error-code 3.4.0](https://github.com/DoumanAsh/error-code) — работа с буфером обмена и кодами ошибок в Windows. Boost Software License 1.0 (BSL-1.0). Автор обеих библиотек — Douman <douman@gmx.se>.
- [x11rb 0.13.2](https://github.com/psychon/x11rb) и [x11rb-protocol 0.13.2](https://github.com/psychon/x11rb) — работа с X11 в Linux. MIT или Apache-2.0, Copyright 2019 x11rb Contributers.
- [gethostname 1.1.0](https://codeberg.org/swsnr/gethostname.rs) — получение имени компьютера для работы с X11. Apache-2.0, Copyright Sebastian Wiesner <sebastian@swsnr.de>.

<details>
<summary><b>MIT — arboard</b></summary>

```text
MIT License

Copyright (c) 2022 The Arboard contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details>
<summary><b>MIT — x11rb и x11rb-protocol</b></summary>

```text
Copyright 2019 x11rb Contributers

Permission is hereby granted, free of charge, to any
person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the
Software without restriction, including without
limitation the rights to use, copy, modify, merge,
publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software
is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice
shall be included in all copies or substantial portions
of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF
ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT
SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR
IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
```

</details>

<details>
<summary><b>Boost Software License 1.0 — clipboard-win и error-code</b></summary>

Текст из `LICENSE` библиотеки error-code совпадает с [лицензией clipboard-win 5.4.3](https://github.com/DoumanAsh/clipboard-win/blob/ed27008ae5d1f10cfbb266de039f0fb35fd05a56/LICENSE).

```text
Boost Software License - Version 1.0 - August 17th, 2003

Permission is hereby granted, free of charge, to any person or organization
obtaining a copy of the software and accompanying documentation covered by
this license (the "Software") to use, reproduce, display, distribute,
execute, and transmit the Software, and to prepare derivative works of the
Software, and to permit third-parties to whom the Software is furnished to
do so, all subject to the following:

The copyright notices in the Software and this entire statement, including
the above license grant, this restriction and the following disclaimer,
must be included in all copies of the Software, in whole or in part, and
all derivative works of the Software, unless such copies or derivative
works are solely in the form of machine-executable object code generated by
a source language processor.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE, TITLE AND NON-INFRINGEMENT. IN NO EVENT
SHALL THE COPYRIGHT HOLDERS OR ANYONE DISTRIBUTING THE SOFTWARE BE LIABLE
FOR ANY DAMAGES OR OTHER LIABILITY, WHETHER IN CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
```

</details>

<details>
<summary><b>Apache License 2.0 — gethostname, arboard, x11rb и x11rb-protocol</b></summary>

```text
                              Apache License
                        Version 2.0, January 2004
                     http://www.apache.org/licenses/

TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

1. Definitions.

   "License" shall mean the terms and conditions for use, reproduction,
   and distribution as defined by Sections 1 through 9 of this document.

   "Licensor" shall mean the copyright owner or entity authorized by
   the copyright owner that is granting the License.

   "Legal Entity" shall mean the union of the acting entity and all
   other entities that control, are controlled by, or are under common
   control with that entity. For the purposes of this definition,
   "control" means (i) the power, direct or indirect, to cause the
   direction or management of such entity, whether by contract or
   otherwise, or (ii) ownership of fifty percent (50%) or more of the
   outstanding shares, or (iii) beneficial ownership of such entity.

   "You" (or "Your") shall mean an individual or Legal Entity
   exercising permissions granted by this License.

   "Source" form shall mean the preferred form for making modifications,
   including but not limited to software source code, documentation
   source, and configuration files.

   "Object" form shall mean any form resulting from mechanical
   transformation or translation of a Source form, including but
   not limited to compiled object code, generated documentation,
   and conversions to other media types.

   "Work" shall mean the work of authorship, whether in Source or
   Object form, made available under the License, as indicated by a
   copyright notice that is included in or attached to the work
   (an example is provided in the Appendix below).

   "Derivative Works" shall mean any work, whether in Source or Object
   form, that is based on (or derived from) the Work and for which the
   editorial revisions, annotations, elaborations, or other modifications
   represent, as a whole, an original work of authorship. For the purposes
   of this License, Derivative Works shall not include works that remain
   separable from, or merely link (or bind by name) to the interfaces of,
   the Work and Derivative Works thereof.

   "Contribution" shall mean any work of authorship, including
   the original version of the Work and any modifications or additions
   to that Work or Derivative Works thereof, that is intentionally
   submitted to Licensor for inclusion in the Work by the copyright owner
   or by an individual or Legal Entity authorized to submit on behalf of
   the copyright owner. For the purposes of this definition, "submitted"
   means any form of electronic, verbal, or written communication sent
   to the Licensor or its representatives, including but not limited to
   communication on electronic mailing lists, source code control systems,
   and issue tracking systems that are managed by, or on behalf of, the
   Licensor for the purpose of discussing and improving the Work, but
   excluding communication that is conspicuously marked or otherwise
   designated in writing by the copyright owner as "Not a Contribution."

   "Contributor" shall mean Licensor and any individual or Legal Entity
   on behalf of whom a Contribution has been received by Licensor and
   subsequently incorporated within the Work.

2. Grant of Copyright License. Subject to the terms and conditions of
   this License, each Contributor hereby grants to You a perpetual,
   worldwide, non-exclusive, no-charge, royalty-free, irrevocable
   copyright license to reproduce, prepare Derivative Works of,
   publicly display, publicly perform, sublicense, and distribute the
   Work and such Derivative Works in Source or Object form.

3. Grant of Patent License. Subject to the terms and conditions of
   this License, each Contributor hereby grants to You a perpetual,
   worldwide, non-exclusive, no-charge, royalty-free, irrevocable
   (except as stated in this section) patent license to make, have made,
   use, offer to sell, sell, import, and otherwise transfer the Work,
   where such license applies only to those patent claims licensable
   by such Contributor that are necessarily infringed by their
   Contribution(s) alone or by combination of their Contribution(s)
   with the Work to which such Contribution(s) was submitted. If You
   institute patent litigation against any entity (including a
   cross-claim or counterclaim in a lawsuit) alleging that the Work
   or a Contribution incorporated within the Work constitutes direct
   or contributory patent infringement, then any patent licenses
   granted to You under this License for that Work shall terminate
   as of the date such litigation is filed.

4. Redistribution. You may reproduce and distribute copies of the
   Work or Derivative Works thereof in any medium, with or without
   modifications, and in Source or Object form, provided that You
   meet the following conditions:

   (a) You must give any other recipients of the Work or
       Derivative Works a copy of this License; and

   (b) You must cause any modified files to carry prominent notices
       stating that You changed the files; and

   (c) You must retain, in the Source form of any Derivative Works
       that You distribute, all copyright, patent, trademark, and
       attribution notices from the Source form of the Work,
       excluding those notices that do not pertain to any part of
       the Derivative Works; and

   (d) If the Work includes a "NOTICE" text file as part of its
       distribution, then any Derivative Works that You distribute must
       include a readable copy of the attribution notices contained
       within such NOTICE file, excluding those notices that do not
       pertain to any part of the Derivative Works, in at least one
       of the following places: within a NOTICE text file distributed
       as part of the Derivative Works; within the Source form or
       documentation, if provided along with the Derivative Works; or,
       within a display generated by the Derivative Works, if and
       wherever such third-party notices normally appear. The contents
       of the NOTICE file are for informational purposes only and
       do not modify the License. You may add Your own attribution
       notices within Derivative Works that You distribute, alongside
       or as an addendum to the NOTICE text from the Work, provided
       that such additional attribution notices cannot be construed
       as modifying the License.

   You may add Your own copyright statement to Your modifications and
   may provide additional or different license terms and conditions
   for use, reproduction, or distribution of Your modifications, or
   for any such Derivative Works as a whole, provided Your use,
   reproduction, and distribution of the Work otherwise complies with
   the conditions stated in this License.

5. Submission of Contributions. Unless You explicitly state otherwise,
   any Contribution intentionally submitted for inclusion in the Work
   by You to the Licensor shall be under the terms and conditions of
   this License, without any additional terms or conditions.
   Notwithstanding the above, nothing herein shall supersede or modify
   the terms of any separate license agreement you may have executed
   with Licensor regarding such Contributions.

6. Trademarks. This License does not grant permission to use the trade
   names, trademarks, service marks, or product names of the Licensor,
   except as required for reasonable and customary use in describing the
   origin of the Work and reproducing the content of the NOTICE file.

7. Disclaimer of Warranty. Unless required by applicable law or
   agreed to in writing, Licensor provides the Work (and each
   Contributor provides its Contributions) on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
   implied, including, without limitation, any warranties or conditions
   of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
   PARTICULAR PURPOSE. You are solely responsible for determining the
   appropriateness of using or redistributing the Work and assume any
   risks associated with Your exercise of permissions under this License.

8. Limitation of Liability. In no event and under no legal theory,
   whether in tort (including negligence), contract, or otherwise,
   unless required by applicable law (such as deliberate and grossly
   negligent acts) or agreed to in writing, shall any Contributor be
   liable to You for damages, including any direct, indirect, special,
   incidental, or consequential damages of any character arising as a
   result of this License or out of the use or inability to use the
   Work (including but not limited to damages for loss of goodwill,
   work stoppage, computer failure or malfunction, or any and all
   other commercial damages or losses), even if such Contributor
   has been advised of the possibility of such damages.

9. Accepting Warranty or Additional Liability. While redistributing
   the Work or Derivative Works thereof, You may choose to offer,
   and charge a fee for, acceptance of support, warranty, indemnity,
   or other liability obligations and/or rights consistent with this
   License. However, in accepting such obligations, You may act only
   on Your own behalf and on Your sole responsibility, not on behalf
   of any other Contributor, and only if You agree to indemnify,
   defend, and hold each Contributor harmless for any liability
   incurred by, or claims asserted against, such Contributor by reason
   of your accepting any such warranty or additional liability.

END OF TERMS AND CONDITIONS

APPENDIX: How to apply the Apache License to your work.

   To apply the Apache License to your work, attach the following
   boilerplate notice, with the fields enclosed by brackets "[]"
   replaced with your own identifying information. (Don't include
   the brackets!)  The text should be enclosed in the appropriate
   comment syntax for the file format. We also recommend that a
   file or class name and description of purpose be included on the
   same "printed page" as the copyright notice for easier
   identification within third-party archives.

Copyright [yyyy] [name of copyright owner]

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

</details>

## Прочее

- Шрифт Montserrat — SIL Open Font License 1.1.
- Флаги стран — [flag-icons](https://github.com/lipis/flag-icons), MIT.
- Оболочка приложения — [Tauri](https://tauri.app/), MIT / Apache-2.0.
- QR-коды на Android TV — [qrcode](https://github.com/kennytm/qrcode-rust), MIT / Apache-2.0.
- Шифрование в сетевых соединениях — [ring](https://github.com/briansmith/ring), Apache-2.0 и ISC.
- Обмен ключами при проверке сайтов в режиме «Без сервера» — [ml-kem](https://github.com/RustCrypto/KEMs), Apache-2.0 / MIT.
- При сборке программы и службы для Windows используется [static_vcruntime 3.0.0](https://github.com/ChrisDenton/static_vcruntime) — MIT, Apache-2.0 или Zlib, Copyright (c) 2021 Chris Denton. Это инструмент сборки, а не сама библиотека Microsoft Visual C++.
