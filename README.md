# xreal-kmods — модули ядра для XREAL One Pro

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%D0%BE%D1%82%20%245-EA4AAA?labelColor=24292f&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/davnozdu) [![PayPal](https://img.shields.io/badge/PayPal-%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-00457C?labelColor=0070ba&logo=paypal&logoColor=white)](https://paypal.me/davnozdu) [![ЮMoney](https://davnozdu.github.io/support/badges/yoomoney.svg)](https://yoomoney.ru/to/41001241988579)

Модули Linux 4.9.38, собранные под ядро очков XREAL One Pro, и пакет `kmods` для
[xreal-installer](https://github.com/davnozdu/xreal-installer) (`xreal-pkg install kmods`).

## Что внутри

- **tun** — для [USB-туннеля](https://github.com/davnozdu/xreal-xbulk): через `xtun0` идут
  NFS- и SMB-монтирования ядра и статические программы (`busybox wget`, `xcurl`, `xtorr`).
- **cifs** + `md4`, `arc4`, `cmac` — SMB2/3 через ядро (файловый менеджер, `smb-mount.sh`).
- **zram**, **pstore/ramoops** (журнал ядра переживает сбой), wireguard, USB-сеть и USB-последовательные
  порты, snd-usb-audio, ntfs/udf/isofs/squashfs, overlay, v4l2loopback и др.
- Статические `ip`, `wg`, `iperf3`.

## Совместимость с ядром

Ядро очков — 4.9.38 с бэкпортом `THREAD_INFO_IN_TASK` и вставкой производителя в `task_struct`.
`patches/thread_info_in_task.py` повторяет это на ванильном 4.9.38, `config/` — конфиг ядра
очков и фрагмент с модулями, `tools/config_gate.py` не пускает сборку, если меняется
встроенная часть ядра.

`probe/abigate.c` (`abigate.ko`) сверяет смещения структур с живым ядром: он грузится,
пишет `abigate: PASS` или `FAIL` и сразу отказывается оставаться в памяти. `kmod.sh check`
проверяет это перед любой загрузкой.

## Как ставится и грузится

- Пакет при установке запускает `kmod.sh check`. Если ABI не совпал, создаётся
  `/usrdata/kmods/disable`, и ничего не грузится.
- При старте `/usrdata/kmods/kmods-boot.sh` (строка в `/etc/init.d/swapfile.sh`) через 15 с
  грузит `pstore`, `ramoops`, `cifs`, включает zram 256 МБ.
- **Защита от сбоя:** на время загрузки модулей ставится `/usrdata/kmods/.booting`; если очки
  упали именно тогда, следующая загрузка выключает загрузчик (`/usrdata/kmods/disable`).
  Включить снова: проверить `kmod.sh check` и удалить этот файл.
- Остальное грузится по требованию: `kmod.sh load <модуль>` (с зависимостями).

## Сборка

GitHub Actions (`.github/workflows/build.yml`): ванильное ядро с kernel.org, патч, конфиг,
модули и статические утилиты. Тег `v*` публикует релиз с `xreal-kmods.tar.gz`.

Модули и патчи — под GPL-2.0, как ядро Linux; сторонние модули (wireguard-linux-compat,
v4l2loopback) — под их лицензиями, исходники скачиваются при сборке.

## Поддержать проект

Проект делается в свободное время и бесплатно. Если он сэкономил вам время — можно отблагодарить:

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%D0%BE%D1%82%20%245-EA4AAA?labelColor=24292f&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/davnozdu) [![PayPal](https://img.shields.io/badge/PayPal-%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-00457C?labelColor=0070ba&logo=paypal&logoColor=white)](https://paypal.me/davnozdu) [![ЮMoney](https://davnozdu.github.io/support/badges/yoomoney.svg)](https://yoomoney.ru/to/41001241988579)

Спонсорство по желанию: код и релизы остаются открытыми для всех.
