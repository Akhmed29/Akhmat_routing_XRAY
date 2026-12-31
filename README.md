# 🎖️ AKHMAT Routing XRAY

Automated daily GeoIP and GeoSite databases based on [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat), with compact variants for Russian routing profiles.

Ежедневные сборки GeoIP и GeoSite: полные базы и оптимизированные варианты для российских профилей маршрутизации.

[![Build](https://github.com/Akhmed29/Akhmat_routing_XRAY/actions/workflows/build.yml/badge.svg)](https://github.com/Akhmed29/Akhmat_routing_XRAY/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/Akhmed29/Akhmat_routing_XRAY)](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest)

## Download / Скачать

| Variant / Вариант | DAT / gzip* | DAT (Happ, INCY) | GZIP (Xray) |
|---|---:|---|---|
| Full | 28.3 MiB / 7.4 MiB | [GeoIP](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip.dat) · [GeoSite](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite.dat) | [GeoIP](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip.dat.gz) · [GeoSite](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite.dat.gz) |
| RU Lite | 113 KiB / 31 KiB | [GeoIP](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip-ru-lite.dat) · [GeoSite](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite-ru-lite.dat) | [GeoIP](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip-ru-lite.dat.gz) · [GeoSite](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite-ru-lite.dat.gz) |
| RU Plus | 531 KiB / 115 KiB | [GeoIP](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip-ru-plus.dat) · [GeoSite](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite-ru-plus.dat) | [GeoIP](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip-ru-plus.dat.gz) · [GeoSite](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite-ru-plus.dat.gz) |

\* Example combined file sizes from release `20261231234611`. Actual sizes vary with upstream updates. / Пример суммарных размеров из релиза; при обновлениях размеры меняются.

## Which version to use?

- **Full**: complete upstream categories; recommended for arbitrary routing configurations.
- **RU Lite**: only the 15 domain categories and `geoip:private` used by the AKHMAT VPN routing profile.
- **RU Plus**: RU Lite plus `geoip:ru`, `geosite:category-ru` and `geosite:tld-ru`.

Compact databases preserve each selected upstream category without modifying its contents. They do not automatically change routing policy. Choose Full if your configuration references categories not present in the compact databases.

## Какую версию выбрать?

- **Full** — полные базы Loyalsoldier для произвольных профилей.
- **RU Lite** — минимальный набор для текущего профиля AKHMAT VPN: 15 категорий GeoSite и GeoIP Private.
- **RU Plus** — RU Lite с добавлением российских IP-сетей и дополнительных геокатегорий для расширения правил.

> Наличие категории в базе не меняет правила автоматически. Если в вашем профиле есть другие категории, используйте Full. Состав компактных файлов указан в `ru-geodata-manifest.json` в каждом релизе.

## Happ / INCY

Use plain `.dat` URLs in the routing profile. / Используйте ссылки на обычные DAT-файлы. Пример для RU Lite:

```json
{
  "Geoipurl": "https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip-ru-lite.dat",
  "Geositeurl": "https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite-ru-lite.dat"
}
```

Это фрагмент существующего профиля, а не полный профиль. Сохраняйте свои DNS и правила. Для RU Plus меняется только суффикс файла.

Хеши `.dat.sha256` доступны рядом с DAT-файлами: INCY может пропускать загрузку неизменившейся базы. [Happ routing](https://www.happ.su/main/ru/dev-docs/routing) · [INCY routing](https://docs.incy.cc/routing/).

## Xray-core

For core versions supporting the [geodata configuration](https://xtls.github.io/en/config/geodata.html), compressed files can be downloaded and decompressed by the core. Example for the RU Lite pair:

```json
{
  "geodata": {
    "cron": "0 6 * * *",
    "assets": [
      {
        "url": "https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip-ru-lite.dat.gz",
        "file": "geoip.dat"
      },
      {
        "url": "https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite-ru-lite.dat.gz",
        "file": "geosite.dat"
      }
    ]
  }
}
```

The example requires existing target DAT files in the core resource directory and matching routing categories. Cron uses the runtime's local time zone. / Для примера нужны уже существующие целевые DAT в каталоге ресурсов ядра и совместимые правила маршрутизации.

## Build & integrity / Сборка и целостность

- Daily GitHub Actions build at 02:00 UTC (05:00 Moscow time), subject to runner scheduling.
- Downloads both databases and upstream SHA-256 files from the same release.
- Verifies selected categories, gzip decompression and file hashes.
- Stores the upstream release, sizes, category names and SHA-256 in the manifest.
- Keeps the five most recent geodata releases.

## Attribution / Источники и лицензии

Geodata derived from [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat). See `LICENSE-Loyalsoldier.txt` and `NOTICE-GEODATA.md` attached to every release for upstream repository license and provenance. Underlying data sources may have separate licensing and attribution terms.

Build source: [GitHub Actions workflow](.github/workflows/build.yml).
