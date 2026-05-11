### 1. Структура проекта
Создайте папку для проекта и разместите в ней следующие файлы:
* `.env`
* `CLAUDE.md`
* `get_history.js`
* `add_to_cart.js`

---

### 2. Конфигурация: `.env`
Сюда вы будете вставлять актуальный токен авторизации.
```env
KORZINA_TOKEN=25ac37aa-c8fa-46ec-8882-3e41b2bfaeda
```

---

### 3. Инструкции для агента: `CLAUDE.md`
Этот файл Claude Code прочитает автоматически при запуске в папке.

```markdown
# Автоматизация закупок KorzinaVdom

## Контекст
Проект автоматизирует еженедельную закупку продуктов. Взаимодействие происходит через приватный API `api.korzinavdom.kz`. Авторизация работает через Bearer токен, хранящийся в `.env` (переменная KORZINA_TOKEN).

## Твой алгоритм работы (Выполняй строго по шагам)

**Шаг 1. Сбор данных**
Когда я прошу "собрать корзину" или "что покупаем", запусти скрипт `node get_history.js`. Он вернет JSON с последним заказом.

**Шаг 2. Анализ и диалог**
Проанализируй полученный список продуктов. Выведи мне в консоль красиво оформленный список: Название товара и его ID (`quantumNumber`). 
Спроси меня: "Это базовый список из прошлого заказа. Что из этого берем, сколько штук, и нужно ли поискать что-то еще?".

**Шаг 3. Формирование корзины**
Дождись моего ответа. Я могу сказать "убери яйца, добавь 2 молока". 
Если нужно добавить товар несколько раз, его `quantumNumber` должен повторяться в массиве (API работает через инкремент `{"action":"INC"}`).
Сформируй итоговый массив только из чисел (`quantumNumber`) и сохрани его в файл `cart.json` в корне проекта. Пример: `[1079, 1079, 543]`.

**Шаг 4. Отправка в API**
После создания `cart.json`, запусти скрипт `node add_to_cart.js`. Доложи об успешном выполнении или ошибках.
```

---

### 4. Скрипт парсинга истории: `get_history.js`
[Inference] Предполагается, что структура ответа на `GET /client/orders/{id}` содержит массив `items`, внутри которого лежат объекты товаров с полем `quantumNumber`. Скрипт вытягивает последний заказ и получает его детали.

```javascript
const fs = require('fs');

// Загрузка токена из .env
const env = fs.readFileSync('.env', 'utf8');
const tokenMatch = env.match(/KORZINA_TOKEN=(.+)/);
if (!tokenMatch) {
    console.error("Ошибка: KORZINA_TOKEN не найден в .env");
    process.exit(1);
}
const token = tokenMatch[1].trim();

const HEADERS = {
    'Authorization': `Bearer ${token}`,
    'Accept': 'application/json',
    'User-Agent': 'Mozilla/5.0 (iPhone; CPU iPhone OS 18_5 like Mac OS X)'
};

async function getLatestOrder() {
    try {
        // 1. Получаем список заказов (первая страница, 1 элемент)
        const listRes = await fetch('https://api.korzinavdom.kz/client/orders?page=0&size=1', { headers: HEADERS });
        if (!listRes.ok) throw new Error(`HTTP Error: ${listRes.status}`);
        const listData = await listRes.json();
        
        if (!listData.content || listData.content.length === 0) {
            console.log("Заказы не найдены.");
            return;
        }
        
        const latestOrderId = listData.content[0].id;
        
        // 2. Получаем детали последнего заказа
        const detailsRes = await fetch(`https://api.korzinavdom.kz/client/orders/${latestOrderId}`, { headers: HEADERS });
        if (!detailsRes.ok) throw new Error(`HTTP Error: ${detailsRes.status}`);
        const detailsData = await detailsRes.json();

        // Форматируем вывод для Claude
        console.log(JSON.stringify(detailsData, null, 2));

    } catch (error) {
        console.error("Ошибка при получении истории:", error);
    }
}

getLatestOrder();
```

---

### 5. Скрипт добавления в корзину: `add_to_cart.js`
Скрипт читает `cart.json` и последовательно отправляет запросы.

```javascript
const fs = require('fs');

const env = fs.readFileSync('.env', 'utf8');
const tokenMatch = env.match(/KORZINA_TOKEN=(.+)/);
if (!tokenMatch) {
    console.error("Ошибка: KORZINA_TOKEN не найден в .env");
    process.exit(1);
}
const token = tokenMatch[1].trim();

const HEADERS = {
    'Authorization': `Bearer ${token}`,
    'Accept': 'application/json',
    'Content-Type': 'application/json',
    'User-Agent': 'Mozilla/5.0 (iPhone; CPU iPhone OS 18_5 like Mac OS X)'
};

async function addToCart() {
    if (!fs.existsSync('cart.json')) {
        console.error("Ошибка: Файл cart.json не найден.");
        process.exit(1);
    }

    const items = JSON.parse(fs.readFileSync('cart.json', 'utf8'));
    
    console.log(`Начинаю добавление ${items.length} позиций в корзину...`);

    for (const quantumNumber of items) {
        const payload = {
            action: "INC",
            quantity: null,
            quantumNumber: quantumNumber
        };

        try {
            const res = await fetch('https://api.korzinavdom.kz/client/basket/items', {
                method: 'PUT',
                headers: HEADERS,
                body: JSON.stringify(payload)
            });

            if (res.ok) {
                console.log(`[УСПЕХ] Добавлен товар ID: ${quantumNumber}`);
            } else {
                console.error(`[ОШИБКА] Не удалось добавить товар ID: ${quantumNumber}. Статус: ${res.status}`);
            }
            
            // Небольшая задержка, чтобы не словить Rate Limit от сервера
            await new Promise(resolve => setTimeout(resolve, 500));
            
        } catch (error) {
            console.error(`[ОШИБКА СЕТИ] Товар ID: ${quantumNumber}`, error);
        }
    }
    console.log("Процесс завершен.");
}

addToCart();
```

### 6. Справочник по API (Для отладки)
* **Base URL:** `https://api.korzinavdom.kz`
* **Headers обязательно:** `Authorization: Bearer <TOKEN>`, `Accept: application/json`
* **GET `/client/orders?page=0&size=16`** — Список заказов.
* **GET `/client/orders/{id}`** — Детали заказа (тут искать названия и `quantumNumber`).
* **PUT `/client/basket/items`** — Добавление товара. Требует `Content-Type: application/json`. Тело: `{"action":"INC","quantity":null,"quantumNumber":1079}`. Товар добавляется по одной штуке (инкремент).