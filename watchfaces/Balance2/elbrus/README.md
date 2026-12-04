# эльбрус

Циферблат для Amazfit Balance 2 (Zepp OS), создан в редакторе AmazFace.

![Часы с циферблатом и QR-кодом для установки](elbrus-watch-qr.png)

## Превью циферблата

| Дневной · основной | Ночной | AOD |
| :--: | :--: | :--: |
| ![Дневной · основной](elbrus-watch.png) | ![Ночной](elbrus-night.png) | ![AOD](elbrus-aod.png) |

- **Версия:** 1.0.0
- **Опубликовано:** 2026-12-04T19:36:06.405Z
- **Установочный пакет:** [elbrus.zpk](https://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/elbrus/elbrus.zpk)
- **Ссылка для QR (zpkd1://):** `zpkd1://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/elbrus/elbrus.zpk`

## Установка

1. Включите режим разработчика в Zepp App: Профиль → Настройки → О программе → семь раз нажмите на значок Zepp.
2. Профиль → ваши часы → «Режим разработчика» → «Сканировать» (часы должны быть подключены).
3. Отсканируйте QR-код циферблата. Ссылка на пакет постоянная: при обновлении циферблата тот же QR ставит актуальную версию (GitHub CDN может отдавать прежнюю версию до 5 минут).

## Файлы

- `elbrus.zpk` — установочный пакет
- `device.zip` — содержимое для устройства (то же, что внутри пакета)
- `project.zip` — полный проект Zepp OS
- `elbrus-watch.png` — дневной, основной циферблат в полном качестве
- `elbrus-night.png` — ночной циферблат в полном качестве
- `elbrus-aod.png` — превью AOD в полном качестве
- `elbrus-watch-200.png` — уменьшенный дневной мокап высотой 200 px
- `elbrus-watch-qr.png` — мокап часов с циферблатом и QR-кодом
- `elbrus.watchface.json` — исходник циферблата для редактора AmazFace («Открыть»)
- `amazface-publish.json` — служебный файл AmazFace: защищает папку от случайной перезаписи другим проектом
