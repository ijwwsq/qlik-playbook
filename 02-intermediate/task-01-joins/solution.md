# Решение 2.1 — JOIN

## Скрипт для `SalesFlat`

```qlik
// 1. Стартовая таблица — позиции заказов
SalesFlat:
LOAD
    OrderItemID,
    OrderID,
    ProductID,
    Quantity,
    UnitPrice,
    Quantity * UnitPrice as LineAmount
FROM [lib://DataFiles/order_items.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// 2. Подтягиваем данные заказов
LEFT JOIN (SalesFlat)
LOAD
    OrderID,
    OrderDate,
    CustomerID,
    EmployeeID,
    Status
FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// 3. Подтягиваем данные клиентов
LEFT JOIN (SalesFlat)
LOAD
    CustomerID,
    CustomerName,
    Segment,
    Region
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// 4. Подтягиваем данные товаров
LEFT JOIN (SalesFlat)
LOAD
    ProductID,
    ProductName,
    CategoryID
FROM [lib://DataFiles/products.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
```

## Скрипт для `ActiveOrderItems`

```qlik
// Сначала грузим клиентов
Customers:
LOAD *
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// Держим только активных — фильтруем через WHERE после LOAD
// или через отдельный шаг ниже
ActiveCustomers:
NOCONCATENATE
LOAD CustomerID
RESIDENT Customers
WHERE IsActive = 1;

// Заказы
Orders:
LOAD *
FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// INNER JOIN оставит только заказы, где CustomerID есть в ActiveCustomers
INNER JOIN (Orders)
LOAD CustomerID
RESIDENT ActiveCustomers;

// Позиции заказов
ActiveOrderItems:
LOAD *
FROM [lib://DataFiles/order_items.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// INNER JOIN с Orders → останутся только позиции активных заказов
INNER JOIN (ActiveOrderItems)
LOAD OrderID
RESIDENT Orders;

// Убираем ненужные промежуточные таблицы
DROP TABLE Customers, ActiveCustomers, Orders;
```

## Разбор

### Три типа JOIN
| Тип | Что делает |
|-----|-----------|
| `LEFT JOIN (T)` | Все строки `T` остаются; из источника прилипают только совпадения по ключу. |
| `INNER JOIN (T)` | Остаются только строки, где ключ есть **и** в `T`, и в источнике. |
| `OUTER JOIN (T)` / просто `JOIN (T)` | Full outer — остаются все строки обеих таблиц. |

### Ключ JOIN — все общие поля
Qlik определяет ключ автоматически как пересечение имён. Если совпадает 2 поля (`OrderID`, `LineAmount`) — JOIN пойдёт по обоим одновременно. Это редко то, что тебе нужно.

Практика:
- Убирай ненужные общие поля через `as OtherName`.
- Или явно перечисляй только те поля, что реально нужны — как в решении.

### `LEFT JOIN` vs ассоциация
Оба соединяют таблицы. Разница:
- **Ассоциация** — таблицы остаются отдельными, связь по общим полям, Qlik сам разруливает.
- **JOIN** — таблицы физически сливаются в одну.

Когда JOIN оправдан:
- Строишь витрину (одна плоская таблица под конкретный отчёт).
- Хочешь избежать многозначных связей (например, у клиента много заказов → в чарте на уровне клиента `Sum(Amount)` в ассоциативной модели просто работает; но иногда JOIN упрощает выражения).
- Хочешь применить INNER JOIN как фильтр.

Когда JOIN **вреден**:
- Много-ко-многим — получишь декартово произведение и «раздуешь» строки. Продажи умножатся на цели → все агрегаты неверные.
- Тяжёлые таблицы фактов — JOIN всегда материализует новую таблицу в памяти.

Правило: **факты не джойнить между собой**. Пусть остаются отдельными и ссылаются на общие измерения.

### `RESIDENT` + `WHERE` вместо второго `LOAD FROM`
Мы читаем файл клиентов один раз в `Customers`, затем `RESIDENT` фильтруем в `ActiveCustomers`. Экономим чтение диска.

### `NOCONCATENATE`
Если ты создаёшь таблицу с **тем же набором полей**, что у уже загруженной, Qlik автоматически сделает CONCATENATE (задание 2.2). Чтобы этого не случилось — `NOCONCATENATE` перед `LOAD`.

### `DROP TABLE` — уборка
После построения витрины удаляй промежуточные таблицы. Иначе в модели будет мусор, и пользователи увидят лишние поля в фильтрах.

## Проверка
- `SalesFlat` — ~2100 строк, 13 колонок. В **Preview data** прогни, что `CustomerName` заполнен везде.
- `ActiveOrderItems` — меньше строк (заказы 2 неактивных клиентов исключены). Точное число зависит от того, сколько заказов у C0010 и C0020.

## Частые ошибки
- **Строки размножились** — JOIN пошёл по неожиданным полям. Проверь общий список полей источника и цели: `System fields` в **Data model viewer** покажет.
- **`Field OrderDate not found`** — забыл `LEFT JOIN`, Qlik сделал OUTER JOIN, поменял структуру, поле не выжило. Всегда указывай тип JOIN явно.
- **Циклическая связь** после JOIN — переменная поля из разных источников. Одно имя, но разный смысл. Переименуй одну из версий.
- **Обычная ошибка новичка**: сначала делать JOIN, потом добавлять WHERE. Наоборот эффективнее: сначала отсеки лишнее, потом соединяй.
