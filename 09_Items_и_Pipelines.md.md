# 09. Ошибки и отладка

Эта глава про типичные сбои scraping-проекта и как их диагностировать шаг за шагом.

## Самые частые ошибки

1. Селектор вернул пусто после изменения верстки.
2. Отсутствует fallback для обязательных полей.
3. Сломанная навигация `follow` (неверные ссылки/цикл).
4. Слишком агрессивная скорость запросов (блокировки 403/429).
5. Логика очистки данных смешана с логикой навигации.

## Пример ошибки без Scrapy-подхода

```python
title = html.split("<h1>")[1].split("</h1>")[0]
```

Почему плохо:

- зависимость от буквального HTML-текста;
- ломается при небольшом изменении шаблона;
- трудно отлаживать на массовом потоке.

## Пример устойчивее (со Scrapy)

```python
title = response.css("h1::text").get(default="N/A")
price = response.css("span.price::text").get(default="0")
```

Почему лучше:

- декларативный селектор;
- fallback через `default=...`;
- легко локализовать проблему в конкретном поле.

## Диагностический алгоритм

1. Проверить `response.status` и `response.url`.
2. Проверить, что HTML действительно содержит нужный контейнер.
3. Проверить CSS/XPath для проблемного поля.
4. Проверить pipeline-валидацию и отбракованные items.

```mermaid
flowchart TD
    A["Плохой результат"] --> B["Проверить response status/url"]
    B --> C["Проверить HTML-контейнер"]
    C --> D["Проверить selector"]
    D --> E["Проверить pipeline validation"]
    E --> F["Исправить источник проблемы"]
```

## Отладка навигации (follow)

Если собраны не все карточки:

- логируйте количество ссылок из каталога;
- логируйте конечные URL в `response.follow`;
- проверяйте пагинацию отдельно.

```mermaid
sequenceDiagram
    participant C as parse_catalog
    participant F as follow
    participant P as parse_product
    C->>F: href list
    F->>P: product responses
    Note over C,P: Проверяем count ссылок и count items
```

## Практика из проекта

- навигация: `src/demo_03_spider_flow.py`
- selectors: `src/demo_02_selectors.py`
- валидация item: `src/demo_04_items_pipelines.py`
