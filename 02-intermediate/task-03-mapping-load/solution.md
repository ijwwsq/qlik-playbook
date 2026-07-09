# Решение 2.3 — MAPPING LOAD и ApplyMap

## Скрипт

```qlik
// 1. Маппинги
SupplierNameMap:
MAPPING LOAD
    SupplierID,
    SupplierName
FROM [lib://DataFiles/suppliers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

CategoryNameMap:
MAPPING LOAD
    CategoryID,
    CategoryName
FROM [lib://DataFiles/categories.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

CustomerRegionMap:
MAPPING LOAD
    CustomerID,
    Region
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// 2. Products с preceding LOAD:
// нижний LOAD — читает файл, добавляет SupplierName / CategoryName
// верхний LOAD — берёт результат нижнего и добавляет IsExpensive
Products:
LOAD
    *,
    If(UnitPrice > 30000, 'Да', 'Нет') as IsExpensive
;
LOAD
    ProductID,
    ProductName,
    CategoryID,
    SupplierID,
    UnitPrice,
    UnitCost,
    LaunchDate,
    ApplyMap('SupplierNameMap', SupplierID, 'Неизвестный поставщик') as SupplierName,
    ApplyMap('CategoryNameMap', CategoryID, 'Без категории') as CategoryName
FROM [lib://DataFiles/products.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// 3. Orders с обогащением регионом
Orders:
LOAD
    OrderID,
    OrderDate,
    CustomerID,
    EmployeeID,
    Status,
    SalesChannel,
    PaymentMethod,
    DiscountPercent,
    ApplyMap('CustomerRegionMap', CustomerID, 'Не определён') as Region
FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
```

## Разбор

### `MAPPING LOAD` — не таблица в модели
Таблица помечена как mapping — она **не остаётся в модели** после завершения скрипта. Она нужна только для того, чтобы её вызывал `ApplyMap()`.

Ограничения:
- Ровно 2 поля: первое — ключ, второе — значение.
- Ключ должен быть уникален; дубликаты → берётся первое совпадение (или последнее, зависит от версии — лучше сразу дедуплицировать).

### `ApplyMap(mapName, key, defaultValue)`
- `mapName` — строка, имя маппинга (в кавычках!).
- `key` — значение, по которому ищем.
- `defaultValue` — что вернуть, если не нашли. Опциональный, но КРАЙНЕ рекомендуется задавать явно: без него `null` может сломать выражения.

### Когда MAPPING лучше JOIN?
| MAPPING | JOIN |
|---------|------|
| Обогащение 1-2 полями | Полноценное слияние таблиц |
| Не размножает строки | Может размножить при m:n |
| Быстрее и легче | Тяжелее |
| Только 2 колонки в источнике | Любое число колонок |
| Не остаётся в модели | Становится частью модели |

Правило: для «прикатывания» справочника (регион по клиенту, название по коду) → MAPPING. Для полноценной денормализации → JOIN.

### Preceding LOAD

```qlik
LOAD *, If(UnitPrice > 30000, 'Да', 'Нет') as IsExpensive;
LOAD ProductID, ..., ApplyMap(...) as SupplierName
FROM [file.csv] (...);
```

Читается снизу вверх:
1. **Нижний** LOAD читает файл и уже включает `SupplierName`, `CategoryName`.
2. **Верхний** LOAD берёт результат нижнего как источник (нет `FROM`) и добавляет `IsExpensive`.

Зачем нужен:
- Использовать в верхнем `LOAD` поля, которые появились в нижнем через `as`. Внутри одного `LOAD` ссылаться на новые имена нельзя, а между уровнями — можно.
- Разделять «чтение источника» и «бизнес-логику».
- Сохранять читаемость больших LOADs.

Замечу точку с запятой: `;` стоит **только** в конце самого верхнего оператора. Между двумя `LOAD` — ничего.

## Проверка
- `Products` → 30 строк, среди полей `SupplierName`, `CategoryName`, `IsExpensive`.
- `Orders` → ~600 строк, есть `Region`.
- **Data model viewer**: нет таблиц `SupplierNameMap`, `CategoryNameMap`, `CustomerRegionMap`.

Мини-чарт: bar `SupplierName` × `Count(ProductID)`.

## Частые ошибки
- **`ApplyMap` вернул `null`** — маппинг был загружен ПОСЛЕ вызова `ApplyMap`. Порядок строг: сначала mapping, потом использование.
- **Маппинг остался в модели** — забыл `MAPPING` перед `LOAD`. Без ключевого слова получается обычная таблица.
- **`ApplyMap('SupplierNameMap', SupplierID)` без дефолта** — если ключ не найден, поле будет `null`. Всегда указывай `default`.
- **Более 2 полей в MAPPING LOAD** — Qlik ругнётся. Оставь только ключ и значение; либо через несколько маппингов, либо через конкатенацию: `KeyField, ValueField1 & '|' & ValueField2 as CompositeValue`, а потом на выходе `SubField(ApplyMap(...), '|', 1)`.
