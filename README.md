# BT Mega Spam

20-режимный BLE-спаммер для Flipper Zero с максимальной мощностью передатчика
и рандомным MAC на каждый пакет.

- 20 режимов: Apple (AirPods/Beats/TV/HomePod/Watch/iPhone/iPad, iOS17 lockup),
  Android Fast Pair, Samsung Buds/Watch, Windows Swift Pair, Find My, Name Flood, ALL.
- +6 dBm (потолок стека), каналы 37/38/39, интервал от 20 мс.
- Случайный MAC на каждый пакет — телефон не дедуплицирует, список забивается.
- Сохраняет и восстанавливает предыдущий beacon-конфиг при выходе.

## Сборка
1. Форкни репо, залей файлы.
2. Actions -> build -> Run workflow -> скачай артефакт.
3. `.fap` на SD в `apps/Bluetooth/`.

Локально: `ufbt` в папке проекта.

## Управление
- OK — старт/стоп
- влево/вправо — режим
- вверх/вниз — мощность TX
