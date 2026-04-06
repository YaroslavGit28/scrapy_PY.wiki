# 10. Композиция и организация результата

Стабильность scraping-проекта во многом определяется настройками.

В ручном подходе настройки обычно расползаются по коду: `sleep`, “магические числа”, условия retry.
Scrapy собирает это в одно место: settings.

## Ключевые настройки

- `ROBOTSTXT_OBEY` — уважение robots.txt;
- `CONCURRENT_REQUESTS` — параллелизм;
- `DOWNLOAD_DELAY` — задержка между запросами;
- `AUTOTHROTTLE_ENABLED` — автоуправление скоростью;
- `FEEDS` — экспорт данных.

## Сравнение: без settings и со settings

### Без settings

- скорость запроса регулируется вручную,
- экспорт пишется самостоятельно,
- retry часто отсутствует или “самописный”.

### Со settings

- параметры crawling управляются централизованно,
- экспорт декларативный (FEEDS),
- проще менять поведение без переписывания spider.

## Пример из проекта

Смотрите `src/demo_05_settings_export.py`, где формируется словарь settings с `FEEDS`.

## Почему это важно

- снижает риск блокировок;
- делает нагрузку на сайт контролируемой;
- делает выгрузку данных повторяемой.

```mermaid
flowchart TD
    A["Spider output"] --> B["Pipeline"]
    B --> C["FEEDS exporter"]
    C --> D["products.json / csv / jsonl"]
```

## Блок‑схема “настройки → поведение”

```mermaid
flowchart TD
    S["Settings"] --> A["Speed control\n(CONCURRENT_REQUESTS, DOWNLOAD_DELAY)"]
    S --> B["Politeness\n(ROBOTSTXT_OBEY)"]
    S --> C["Auto throttling\n(AUTOTHROTTLE)"]
    S --> D["Export\n(FEEDS)"]
```

## Практический чек‑лист перед запуском в реальном мире

1. Включён ли `ROBOTSTXT_OBEY`?
2. Поставлена ли задержка (`DOWNLOAD_DELAY`)?
3. Есть ли авто‑throttle?
4. Настроен ли экспорт (куда и в каком формате)?
