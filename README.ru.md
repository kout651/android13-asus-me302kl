# Android 13 (LineageOS 20) для ASUS MeMO Pad FHD 10 LTE (ME302KL, «duma»)

[English](README.md)

Неофициальный порт Android 13 (LineageOS 20, сборка Nexus 7 «deb» LTE от 30.08.2023) на ASUS MeMO Pad FHD 10 LTE (ME302KL, APQ8064) с кастомным ядром 3.4 (ядро flo followmsi-13 плюс поддержка платы duma и панели Orise).

> Неофициальная экспериментальная сборка. Прошивайте на свой страх и риск. Всё проверено только на одном устройстве.

## Статус

**Работает:** экран, тачскрин, Wi-Fi, Bluetooth, звук, GPS, датчики, камеры, USB, microSD (FAT, нужен `duma_sdcard_fstab.zip`). Система загружается и полностью пригодна для использования.

**Не работает / известные проблемы:**
- Иногда в камере, особенно при повороте планшета, экран становится чёрным при горящей подсветке или появляются синие полосы. Android при этом кадр собирает правильно (скриншот нормальный), ошибок в логе ядра нет. Помогает короткое нажатие кнопки питания. Причина ищется
- В настройках устройство всё ещё называется «Nexus 7» (есть zip для переименования: `duma_device_name_v2.zip`)
- SELinux в режиме permissive, нет KCAL (цветокоррекции)
- В ядре нет exFAT и NTFS, только FAT

## Установка (Windows, fastboot + TWRP 3.2.3)

1. Сделайте резервную копию через TWRP.
2. Прошейте образ системы в TWRP 3.2.3.
3. Прошейте ядро: `fastboot flash boot boot_a13_v15.img` (или `duma-v15-AK3.zip` через TWRP). Предупреждение про `super` безвредно
4. Снова загрузитесь в TWRP и прошейте `duma_firmware_a13.zip` (нужен для Wi-Fi, звука и датчиков).
5. Перезагрузитесь. Первая загрузка занимает 2–3 минуты.
6. Для microSD: прошейте `duma_sdcard_fstab.zip` в TWRP (добавляет слот в `fstab.flo`). Без него карта видна ядру, но не Android
7. По желанию: прошейте `duma_device_name_v2.zip`, чтобы в настройках менялась модель устройства.

Файлы для скачивания на странице Releases.

## Что нового в v15

- microSD: пин 34, указанный как детект карты, занят под WPC_POK, поэтому детект убран, слот опрашивается (`CONFIG_MMC_MSM_SDC3_POLLING=y`). Чтобы Android увидел карту, в `fstab.flo` нужна строка `/devices/platform/msm_sdcc.3/mmc_host/mmc1* auto auto defaults voldmanaged=sdcard1:auto`, её добавляет `duma_sdcard_fstab.zip`.

## Что нового в v10–v14

**Тачскрин (`ektf3k.c`)**
- Убран `printk "dt2w x=%d y=%d"`.
- Новый resume: пауза 30 мс после команды питания, до 3 повторных чтений до reset, 8 попыток вместо 5, hello-пакет `55 55 55 55` считается успехом.
- Исправлена гонка: обработчик прерывания запоминает свой ответ о состоянии питания (`elan_wake_pwr_state`), а resume принимает его вместо лишнего reset.

**Плата (`board-duma.c`)**
- В `add_i2c_anx7808_device` на duma сразу `return`: slimport больше не занимает GPIO 7.
- В `duma_touch_power_cycle` добавлены `gpio_request` для питания и reset тача.

**Сборка и конфиг**
- `arch/arm/tools/mach-types`: добавлена строка `apq8064_duma ... 7803` (без неё патч v9 не собирался).
- `duma_defconfig`: `CONFIG_RT_GROUP_SCHED` выключен (из-за него Bluetooth на Android 13 падал), `CONFIG_LOG_BUF_SHIFT=20` (буфер лога 1 МБ вместо 128 КБ).

**Чистка лога** (переведено в `pr_debug`, по умолчанию молчит)
- `ektf3k.c`: пустые пакеты `FF`, служебные строки resume.
- `bq27541_battery.c`: макрос `BAT_NOTICE` (дамп батареи каждые 10 с).
- `smb345-charger.c`: 8 периодических строк про термоконтроль, новый макрос `SMB_DBG`.
- `wakeup.c`: сообщение `msm_hsic_host activate skipped`.
- `msm_iommu.c`: дамп IOMMU-ошибки печатается не чаще 16 раз за 60 секунд (логика обработки ошибки не менялась).

**Не ядро**
- `duma_device_name_v2.zip`: меняет `ro.product.*.model` во всех шести `build.prop`, включая два файла `odm`, которые старый zip пропускал.

Код дисплея (`mdp4_*`) и камеры не менялся.

## Исходный код (GPL-2.0)

- `kernel/duma-on-flo-kernel-v15.patch` — изменения ядра (diff относительно ядра flo followmsi-13, Linux 3.4)
- `kernel/duma_v15.config` — конфиг ядра сборки v15
- `tools/repack_boot.py` — заменяет только ядро внутри boot.img
- `tools/make_system_img.py` — собирает system.img из OTA-архива LineageOS

## Благодарности

- Команда **LineageOS** — основа системы (LineageOS 20, сборка Nexus 7 «deb»)
- **retiredtab** — Android 13 для Nexus 7 и ядро flo (ветка followmsi-13)
- **followmsi** — работа над ядром flo
- **yatto / ElementalX** — ядро duma (GPL-2.0), источник поддержки платы
- **ASUS** — исходники оригинального ядра и прошивки duma
- Сообщество **4PDA** — тестирование и отзывы, особенно в теме ME302KL
- **Claude (Anthropic)** — помощь в портировании ядра (плата, панель, тачскрин, отладка)

Порт и тестирование: **xiamist** (kout651).

## Лицензия

Изменения ядра распространяются под GPL-2.0, как и ядро Linux. Компоненты LineageOS и Android сохраняют исходные лицензии (Apache-2.0 и другие). Это не официальная сборка LineageOS.
