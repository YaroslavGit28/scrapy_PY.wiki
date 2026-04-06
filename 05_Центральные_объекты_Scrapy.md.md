# 05. Центральные объекты и архитектура

Эта глава — “словарь” Scrapy. Если вы уверенно понимаете объекты ниже, вам легче читать чужие spiders и писать свои.

## Базовые сущности

- `Spider` — определяет точки входа и callbacks.
- `Request` — описывает HTTP-запрос.
- `Response` — содержит тело ответа и инструменты извлечения.
- `Selector` — API для CSS/XPath.
- `Item` — структура данных результата.
- `Pipeline` — постобработка item.

## Сравнение: без Scrapy и со Scrapy (на уровне объектов)

### Без Scrapy

Часто получаются “безымянные” сущности:

- URL строка,
- HTML строка,
- dict с полями,
- список результатов.

Это работает, но со временем логика теряется.

### Со Scrapy

Сущности становятся явными:

- `Request` хранит URL, callback и контекст (`meta`);
- `Response` хранит данные ответа и методы извлечения;
- `Item` задаёт контракт данных;
- `Pipeline` задаёт контракт обработки.

## Пример из кода

В `src/demo_01_basics.py`:

```python
request = Request(url="https://example.com/catalog", callback=spider.parse)
response = TextResponse(url=request.url, body=html, encoding="utf-8", request=request)
```

Это базовая пара Request/Response, на которой строится весь цикл.

## Что важно запомнить по каждому объекту (практика)

- **Spider**: методы `start_requests` и callbacks (обычно `parse*`) описывают маршрут.
- **Request**: “заказ” на скачивание страницы + куда передать результат.
- **Response**: результат скачивания + API для извлечения.
- **Selector**: инструмент “достать данные” из HTML.
- **Item**: структура результата для pipelines/экспорта.
- **Pipeline**: место, где вы гарантируете качество (валидность и формат).

```mermaid
flowchart LR
    A["Spider"] --> B["Request"]
    B --> C["Response"]
    C --> D["Selector parsing"]
    D --> E["Item"]
```

## Блок‑схема полного конвейера (в одном месте)

```mermaid
flowchart TD
    S["Spider"] --> RQ["Request"]
    RQ --> DL["Downloader"]
    DL --> RS["Response"]
    RS --> SEL["Selectors"]
    SEL --> IT["Item"]
    IT --> PL["Pipelines"]
    PL --> EX["Export/DB"]
```
