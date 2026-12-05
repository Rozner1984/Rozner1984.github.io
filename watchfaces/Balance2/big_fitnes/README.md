# big fitnes

Циферблат для Amazfit Balance 2 (Zepp OS), создан в редакторе AmazFace.

![Часы с циферблатом и QR-кодом для установки](big_fitnes-watch-qr.png)

## Превью циферблата

| Дневной · основной | AOD |
| :--: | :--: |
| ![Дневной · основной](big_fitnes-watch.png) | ![AOD](big_fitnes-aod.png) |

## Зоны нажатия

Номера на циферблате соответствуют списку справа: там указано, что открывается по нажатию.

![Зоны нажатия](big_fitnes-tap-zones.png)

- **Версия:** 1.0.0
- **Опубликовано:** 2026-12-05T18:50:54.624Z
- **Установочный пакет:** [big_fitnes.zpk](https://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/big_fitnes/big_fitnes.zpk)
- **Ссылка для QR (zpkd1://):** `zpkd1://raw.githubusercontent.com/Rozner1984/Rozner1984.github.io/main/watchfaces/Balance2/big_fitnes/big_fitnes.zpk`

## Установка

1. Включите режим разработчика в Zepp App: Профиль → Настройки → О программе → семь раз нажмите на значок Zepp.
2. Профиль → ваши часы → «Режим разработчика» → «Сканировать» (часы должны быть подключены).
3. Отсканируйте QR-код циферблата. Ссылка на пакет постоянная: при обновлении циферблата тот же QR ставит актуальную версию (GitHub CDN может отдавать прежнюю версию до 5 минут).

## Файлы

- `big_fitnes.zpk` — установочный пакет
- `device.zip` — содержимое для устройства (то же, что внутри пакета)
- `project.zip` — полный проект Zepp OS
- `big_fitnes-watch.png` — дневной, основной циферблат в полном качестве
- `big_fitnes-aod.png` — превью AOD в полном качестве
- `big_fitnes-watch-200.png` — уменьшенный дневной мокап высотой 200 px
- `big_fitnes-watch-qr.png` — мокап часов с циферблатом и QR-кодом
- `big_fitnes-tap-zones.png` — карта зон нажатия: что открывается по тапу
- `big_fitnes.watchface.json` — исходник циферблата для редактора AmazFace («Открыть»)
- `amazface-publish.json` — служебный файл AmazFace: защищает папку от случайной перезаписи другим проектом
