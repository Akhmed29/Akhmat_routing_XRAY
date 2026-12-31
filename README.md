# Akhmat Routing XRAY

Automated nightly builds of compressed geodata databases (`geoip.dat.gz` and `geosite.dat.gz`) for [Xray-core](https://github.com).

Based on upstream [Loyalsoldier/v2ray-rules-dat](https://github.com) rules, a daily GitHub Actions workflow fetches the latest releases, re-packs them using maximum `gzip` compression, and publishes them under the `latest` release tag. This significantly reduces bandwidth overhead for mobile clients and speeds up proxy startup.

## Direct Download Links (English)

Using the `latest` tag ensures these URLs always point to the most recent nightly build:

* [geoip.dat.gz](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip.dat.gz)
* [geosite.dat.gz](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite.dat.gz)

## Usage in Xray-core

Starting from version `1.8.0`, Xray-core natively supports downloading and decompressing `.gz` geodata archives on the fly.

Add the following `geodata` block to your server or client `config.json` to enable automatic daily updates:

```json
"geodata": {
  "cron": "0 4 * * *",
  "assets": [
    {
      "url": "https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip.dat.gz",
      "file": "geoip.dat"
    },
    {
      "url": "https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite.dat.gz",
      "file": "geosite.dat"
    }
  ],
  "outbound": "direct"
}
```

---

## Описание на русском

Автоматически обновляемые базы геоданных для Xray-core.

Файлы собираются на основе правил Loyalsoldier. Скрипт GitHub Actions каждый день забирает свежие версии, сжимает их с максимальной компрессией в формат `.gz` и публикует в релизах. Это экономит трафик мобильных клиентов и ускоряет запуск прокси.

### Прямые ссылки на актуальные версии

В ссылках используется тег `latest`, поэтому они всегда ведут на самую свежую ночную сборку:

* [geoip.dat.gz](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip.dat.gz)
* [geosite.dat.gz](https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite.dat.gz)

### Использование в Xray

Ядро Xray (начиная с версии 1.8.0) умеет скачивать и распаковывать `.gz` архивы на лету.

Добавьте этот блок `geodata` в серверный или клиентский `config.json`. Xray будет сам проверять обновления раз в сутки:

```json
"geodata": {
  "cron": "0 4 * * *",
  "assets": [
    {
      "url": "https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geoip.dat.gz",
      "file": "geoip.dat"
    },
    {
      "url": "https://github.com/Akhmed29/Akhmat_routing_XRAY/releases/latest/download/geosite.dat.gz",
      "file": "geosite.dat"
    }
  ],
  "outbound": "direct"
}
```
