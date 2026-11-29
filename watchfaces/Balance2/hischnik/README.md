# хищник

Циферблат для Amazfit Balance 2 (Zepp OS), создан в редакторе AmazFace.

![Часы с циферблатом и QR-кодом для установки](hischnik-watch-qr.png)

## Превью циферблата

| Дневной · основной | AOD |
| :--: | :--: |
| ![Дневной · основной](hischnik-watch.png) | ![AOD](hischnik-aod.png) |

- **Версия:** 1.0.0
- **Опубликовано:** 2026-11-29T10:43:32.162Z
- **Установочный пакет:** [hischnik.zpk](https://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/hischnik/hischnik.zpk)
- **Ссылка для QR (zpkd1://):** `zpkd1://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/hischnik/hischnik.zpk`

## Установка

1. Включите режим разработчика в Zepp App: Профиль → Настройки → О программе → семь раз нажмите на значок Zepp.
2. Профиль → ваши часы → «Режим разработчика» → «Сканировать» (часы должны быть подключены).
3. Отсканируйте QR-код циферблата. Ссылка на пакет постоянная: при обновлении циферблата тот же QR ставит актуальную версию (GitHub CDN может отдавать прежнюю версию до 5 минут).

## Файлы

- `hischnik.zpk` — установочный пакет
- `device.zip` — содержимое для устройства (то же, что внутри пакета)
- `project.zip` — полный проект Zepp OS
- `hischnik-watch.png` — дневной, основной циферблат в полном качестве
- `hischnik-aod.png` — превью AOD в полном качестве
- `hischnik-watch-200.png` — уменьшенный дневной мокап высотой 200 px
- `hischnik-watch-qr.png` — мокап часов с циферблатом и QR-кодом
- `hischnik.watchface.json` — исходник циферблата для редактора AmazFace («Открыть»)
- `amazface-publish.json` — служебный файл AmazFace: защищает папку от случайной перезаписи другим проектом
