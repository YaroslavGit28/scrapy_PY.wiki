# 06. Ключевые механизмы работы

В Scrapy запрос и ответ — центральная “пара”, связанная callback-функциями.

Идея: вы не “скачали страницу и парсите”, а строите **поток сообщений**:

- Request описывает, что скачать и куда вернуть результат,
- Response попадает в callback, который либо выдаёт items, либо выдаёт новые requests.

## Что важно в Request

- `url`;
- `method`;
- `headers`/`cookies`;
- `callback`;
- `meta` (контекст между шагами).

### Что такое `meta` простыми словами

`meta` — это способ “нести контекст” между шагами, например:

- из каталога в карточку передать категорию,
- передать номер страницы пагинации,
- передать флаги “это retry” или “это особый режим”.

## Что важно в Response

- `url`, `status`;
- `text`/`body`;
- `css()` и `xpath()` для извлечения;
- `follow()` для перехода по ссылкам.

### Почему `response.follow` удобнее ручного join ссылок

В ручном подходе вы часто делаете:

```python
absolute = base + href  # ломается на относительных/сложных ссылках
```

В Scrapy `follow` делает корректный переход по относительной ссылке в контексте текущей страницы.

## Пример из проекта

В `src/demo_03_spider_flow.py` видно:

- стартовый `Request` в `start_requests`;
- получение `TextResponse`;
- генерация следующих запросов через `response.follow`.

```mermaid
sequenceDiagram
    participant S as Spider
    participant D as Downloader
    S->>D: Request(url, callback)
    D-->>S: Response
    S->>S: parse(response)
    S->>D: follow(new_link)
```

## Ментальная модель: “callback либо item, либо новые requests”

```mermaid
flowchart TD
    A["callback(response)"] --> B["yield item"]
    A --> C["yield Request (follow/Request)"]
    C --> D["ещё один Response"]
    D --> A
```

## Мини‑упражнение

1) В какой момент у вас появляется HTML?  
2) Кто решает, на какие страницы идти дальше?  
3) Где правильнее валидировать поля (в parse или в pipeline)?
