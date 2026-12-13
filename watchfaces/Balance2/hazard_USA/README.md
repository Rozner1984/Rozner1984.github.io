# hazard USA

Циферблат для Amazfit Balance 2 (Zepp OS), создан в редакторе AmazFace.

![Часы с циферблатом и QR-кодом для установки](hazard_USA-watch-qr.png)

## Превью циферблата

| Дневной · основной | Ночной | AOD |
| :--: | :--: | :--: |
| ![Дневной · основной](hazard_USA-watch.png) | ![Ночной](hazard_USA-night.png) | ![AOD](hazard_USA-aod.png) |

## Зоны нажатия

Номера на циферблате соответствуют списку справа: там указано, что открывается по нажатию.

![Зоны нажатия](hazard_USA-tap-zones.png)

- **Версия:** 1.0.0
- **Опубликовано:** 2026-12-13T06:10:11.744Z
- **Установочный пакет:** [hazard_USA.zpk](https://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/hazard_USA/hazard_USA.zpk)
- **Ссылка для QR (zpkd1://):** `zpkd1://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/hazard_USA/hazard_USA.zpk`

## Установка

1. Включите режим разработчика в Zepp App: Профиль → Настройки → О программе → семь раз нажмите на значок Zepp.
2. Профиль → ваши часы → «Режим разработчика» → «Сканировать» (часы должны быть подключены).
3. Отсканируйте QR-код циферблата. Ссылка на пакет постоянная: при обновлении циферблата тот же QR ставит актуальную версию (GitHub CDN может отдавать прежнюю версию до 5 минут).

## Файлы

- `hazard_USA.zpk` — установочный пакет
- `device.zip` — содержимое для устройства (то же, что внутри пакета)
- `project.zip` — полный проект Zepp OS
- `hazard_USA-watch.png` — дневной, основной циферблат в полном качестве
- `hazard_USA-night.png` — ночной циферблат в полном качестве
- `hazard_USA-aod.png` — превью AOD в полном качестве
- `hazard_USA-watch-200.png` — уменьшенный дневной мокап высотой 200 px
- `hazard_USA-watch-qr.png` — мокап часов с циферблатом и QR-кодом
- `hazard_USA-tap-zones.png` — карта зон нажатия: что открывается по тапу
- `hazard_USA.watchface.json` — исходник циферблата для редактора AmazFace («Открыть»)
- `amazface-publish.json` — служебный файл AmazFace: защищает папку от случайной перезаписи другим проектом
