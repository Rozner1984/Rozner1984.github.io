# Desktop

Циферблат для Amazfit Balance 2 (Zepp OS), создан в редакторе AmazFace.

![Часы с циферблатом и QR-кодом для установки](Desktop-watch-qr.png)

## Превью циферблата

| Дневной · основной | Ночной | AOD |
| :--: | :--: | :--: |
| ![Дневной · основной](Desktop-watch.png) | ![Ночной](Desktop-night.png) | ![AOD](Desktop-aod.png) |

## Зоны нажатия

Номера на циферблате соответствуют списку справа: там указано, что открывается по нажатию.

![Зоны нажатия](Desktop-tap-zones.png)

- **Версия:** 1.0.0
- **Опубликовано:** 2026-12-09T21:28:08.213Z
- **Установочный пакет:** [Desktop.zpk](https://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/Desktop/Desktop.zpk)
- **Ссылка для QR (zpkd1://):** `zpkd1://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/Desktop/Desktop.zpk`

## Установка

1. Включите режим разработчика в Zepp App: Профиль → Настройки → О программе → семь раз нажмите на значок Zepp.
2. Профиль → ваши часы → «Режим разработчика» → «Сканировать» (часы должны быть подключены).
3. Отсканируйте QR-код циферблата. Ссылка на пакет постоянная: при обновлении циферблата тот же QR ставит актуальную версию (GitHub CDN может отдавать прежнюю версию до 5 минут).

## Файлы

- `Desktop.zpk` — установочный пакет
- `device.zip` — содержимое для устройства (то же, что внутри пакета)
- `project.zip` — полный проект Zepp OS
- `Desktop-watch.png` — дневной, основной циферблат в полном качестве
- `Desktop-night.png` — ночной циферблат в полном качестве
- `Desktop-aod.png` — превью AOD в полном качестве
- `Desktop-watch-200.png` — уменьшенный дневной мокап высотой 200 px
- `Desktop-watch-qr.png` — мокап часов с циферблатом и QR-кодом
- `Desktop-tap-zones.png` — карта зон нажатия: что открывается по тапу
- `Desktop.watchface.json` — исходник циферблата для редактора AmazFace («Открыть»)
- `amazface-publish.json` — служебный файл AmazFace: защищает папку от случайной перезаписи другим проектом
