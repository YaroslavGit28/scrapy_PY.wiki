# 08. Интерактивность и автоматизация

`Spider flow` — это маршрут обхода сайта: от стартовых URL к карточкам, пагинации и связанным страницам.

В Scrapy spider — это не “одна функция parse”, а набор callbacks, которые описывают граф сайта.

## Базовый сценарий

1. `start_requests()` генерирует первые URL.
2. `parse_catalog()` вытаскивает ссылки.
3. `response.follow(...)` создаёт следующие requests.
4. `parse_product()` отдаёт готовые items.

## Сравнение: ручной обход vs spider callbacks

### Без Scrapy

Вы вручную делаете:

- очередь URL,
- visited set,
- правила обхода.

Это быстро становится сложным.

### Со Scrapy

Обход выражается через `yield Request` из callbacks. Движок сам управляет очередью и параллелизмом.

## Пример из проекта

Смотрите `src/demo_03_spider_flow.py`.

Ключевой фрагмент:

```python
links = response.css("a.product::attr(href)").getall()
for link in links:
    yield response.follow(link, callback=self.parse_product)
```

```mermaid
flowchart LR
    A["start_requests"] --> B["parse_catalog"]
    B --> C["follow(product link)"]
    C --> D["parse_product"]
    D --> E["yield item"]
```

Главная идея: crawler двигается по графу страниц, а callbacks определяют логику этого движения.

## Где добавить пагинацию (типовой вопрос)

Обычно в `parse_catalog`:

1. вы парсите ссылки на товары,
2. вы парсите ссылку “next page”,
3. `yield response.follow(next_page, callback=self.parse_catalog)`.

```mermaid
flowchart TD
    A["parse_catalog"] --> B["yield product requests"]
    A --> C["if next_page: yield follow(next_page)"]
    C --> A
```

## Мини‑чек‑лист spider flow

1. У вас есть стартовые URL.
2. Каталог выдаёт ссылки на карточки.
3. Карточка выдаёт item.
4. (Опционально) каталог обрабатывает пагинацию.
