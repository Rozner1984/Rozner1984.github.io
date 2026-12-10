# komandir v1

Циферблат для Amazfit Balance 2 (Zepp OS), создан в редакторе AmazFace.

![Часы с циферблатом и QR-кодом для установки](komandir_v1-watch-qr.png)

## Превью циферблата

| Дневной · основной | Ночной | AOD |
| :--: | :--: | :--: |
| ![Дневной · основной](komandir_v1-watch.png) | ![Ночной](komandir_v1-night.png) | ![AOD](komandir_v1-aod.png) |

## Зоны нажатия

Номера на циферблате соответствуют списку справа: там указано, что открывается по нажатию.

![Зоны нажатия](komandir_v1-tap-zones.png)

- **Версия:** 1.0.0
- **Опубликовано:** 2026-12-10T07:15:59.424Z
- **Установочный пакет:** [komandir_v1.zpk](https://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/komandir_v1/komandir_v1.zpk)
- **Ссылка для QR (zpkd1://):** `zpkd1://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/komandir_v1/komandir_v1.zpk`

## Установка

1. Включите режим разработчика в Zepp App: Профиль → Настройки → О программе → семь раз нажмите на значок Zepp.
2. Профиль → ваши часы → «Режим разработчика» → «Сканировать» (часы должны быть подключены).
3. Отсканируйте QR-код циферблата. Ссылка на пакет постоянная: при обновлении циферблата тот же QR ставит актуальную версию (GitHub CDN может отдавать прежнюю версию до 5 минут).

## Файлы

- `komandir_v1.zpk` — установочный пакет
- `device.zip` — содержимое для устройства (то же, что внутри пакета)
- `project.zip` — полный проект Zepp OS
- `komandir_v1-watch.png` — дневной, основной циферблат в полном качестве
- `komandir_v1-night.png` — ночной циферблат в полном качестве
- `komandir_v1-aod.png` — превью AOD в полном качестве
- `komandir_v1-watch-200.png` — уменьшенный дневной мокап высотой 200 px
- `komandir_v1-watch-qr.png` — мокап часов с циферблатом и QR-кодом
- `komandir_v1-tap-zones.png` — карта зон нажатия: что открывается по тапу
- `komandir_v1.watchface.json` — исходник циферблата для редактора AmazFace («Открыть»)
- `amazface-publish.json` — служебный файл AmazFace: защищает папку от случайной перезаписи другим проектом
