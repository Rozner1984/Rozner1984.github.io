# woomen fit

Циферблат для Amazfit Balance 2 (Zepp OS), создан в редакторе AmazFace.

![Часы с циферблатом и QR-кодом для установки](woomen_fit-watch-qr.png)

## Превью циферблата

| Дневной · основной | AOD |
| :--: | :--: |
| ![Дневной · основной](woomen_fit-watch.png) | ![AOD](woomen_fit-aod.png) |

## Зоны нажатия

Номера на циферблате соответствуют списку справа: там указано, что открывается по нажатию.

![Зоны нажатия](woomen_fit-tap-zones.png)

- **Версия:** 1.0.0
- **Опубликовано:** 2026-12-05T20:56:25.678Z
- **Установочный пакет:** [woomen_fit.zpk](https://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/woomen_fit/woomen_fit.zpk)
- **Ссылка для QR (zpkd1://):** `zpkd1://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/woomen_fit/woomen_fit.zpk`

## Установка

1. Включите режим разработчика в Zepp App: Профиль → Настройки → О программе → семь раз нажмите на значок Zepp.
2. Профиль → ваши часы → «Режим разработчика» → «Сканировать» (часы должны быть подключены).
3. Отсканируйте QR-код циферблата. Ссылка на пакет постоянная: при обновлении циферблата тот же QR ставит актуальную версию (GitHub CDN может отдавать прежнюю версию до 5 минут).

## Файлы

- `woomen_fit.zpk` — установочный пакет
- `device.zip` — содержимое для устройства (то же, что внутри пакета)
- `project.zip` — полный проект Zepp OS
- `woomen_fit-watch.png` — дневной, основной циферблат в полном качестве
- `woomen_fit-aod.png` — превью AOD в полном качестве
- `woomen_fit-watch-200.png` — уменьшенный дневной мокап высотой 200 px
- `woomen_fit-watch-qr.png` — мокап часов с циферблатом и QR-кодом
- `woomen_fit-tap-zones.png` — карта зон нажатия: что открывается по тапу
- `woomen_fit.watchface.json` — исходник циферблата для редактора AmazFace («Открыть»)
- `amazface-publish.json` — служебный файл AmazFace: защищает папку от случайной перезаписи другим проектом
