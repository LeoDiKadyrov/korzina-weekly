# Korzina Weekly — автоматизация еженедельной закупки

## Что это

Node.js-проект, автоматизирующий заказ продуктов через приватный API `api.korzinavdom.kz`. Workflow: вытащить историю прошлого заказа → согласовать корзину с пользователем → отправить инкрементальные `PUT`-запросы в `/client/basket/items`.

**Status:** spec-only. Скрипты ещё не реализованы — см. `based.md` (полный blueprint с готовым кодом).

## Setup

```bash
# .env (никогда не коммитить)
KORZINA_TOKEN=<bearer_token>
```

Токен — Bearer для `api.korzinavdom.kz`. Срок действия не задокументирован — обновлять при `401`.

## Файлы (план)

| Файл | Назначение |
|-|-|
| `based.md` | Spec: API-контракт, готовые скрипты, шаги workflow |
| `get_history.js` | (TODO) `node get_history.js` → JSON последнего заказа |
| `add_to_cart.js` | (TODO) Читает `cart.json`, шлёт `PUT /client/basket/items` по одному товару |
| `cart.json` | (генерируется) массив `quantumNumber`, дубли = инкремент |
| `.env` | Bearer токен |

## Workflow agent-протокол

1. **«Собрать корзину»** → `node get_history.js` → распарсить `items[].quantumNumber` + название.
2. Показать пользователю: `Название (ID: <quantumNumber>)`. Спросить: что берём, сколько, добавить ли что-то.
3. По ответу собрать `cart.json` — массив чисел. Дубли = N инкрементов одного товара (API не принимает `quantity`, только `INC`).
4. `node add_to_cart.js` — последовательная отправка с задержкой 500ms (rate limit).

## API quirks

- `GET /client/orders?page=0&size=1` → `{content: [{id, ...}]}` (Spring pagination).
- `GET /client/orders/{id}` → детали с массивом `items`.
- `PUT /client/basket/items` body: `{"action":"INC","quantity":null,"quantumNumber":<int>}`. **Только `INC`** — добавление по одной штуке. Для N штук — N запросов.
- Headers: `Authorization: Bearer <token>`, `Accept: application/json`, мобильный `User-Agent` (iPhone). Без iOS UA — возможен block.

## Gotchas

- `quantity: null` обязателен в payload — не убирать.
- 500ms между запросами — иначе rate limit.
- Токен в `.env` парсится regex `KORZINA_TOKEN=(.+)` — не добавлять пробелы вокруг `=`.
