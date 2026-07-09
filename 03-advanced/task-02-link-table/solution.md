# Решение 3.2 — Link Table

## Скрипт

```qlik
SET DateFormat='YYYY-MM-DD';
SET MonthNames='янв;фев;мар;апр;май;июн;июл;авг;сен;окт;ноя;дек';

// ==============================
// 1. Справочники
// ==============================
Customers:
LOAD
    CustomerID,
    CustomerName,
    Segment,
    Region as CustomerRegion   // переименовали, чтобы не путать с регионом продаж/планов
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

Products:
LOAD
    ProductID,
    ProductName,
    CategoryID,
    UnitPrice as ProductPrice
FROM [lib://DataFiles/products.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

CustomerRegionMap:
MAPPING LOAD CustomerID, Region
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// ==============================
// 2. Факт продаж
// ==============================
OrdersRaw:
LOAD
    OrderID,
    Date#(OrderDate, 'YYYY-MM-DD') as OrderDate,
    CustomerID,
    ApplyMap('CustomerRegionMap', CustomerID, 'Не определён') as Region,
    Date(MonthStart(Date#(OrderDate, 'YYYY-MM-DD')), 'YYYY-MM') as YearMonth
FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

Sales:
LOAD
    OrderItems.OrderItemID,
    OrderItems.OrderID as OrderID,
    OrderItems.ProductID as ProductID,
    OrderItems.Quantity as Quantity,
    OrderItems.UnitPrice as UnitPrice,
    OrderItems.Quantity * OrderItems.UnitPrice as SalesAmount,
    // %LinkKey — суррогат от Region + YearMonth (взяли из OrdersRaw)
    OrdersRaw.Region & '|' & OrdersRaw.YearMonth as %LinkKey,
    OrdersRaw.CustomerID as CustomerID,
    OrdersRaw.OrderDate as SaleDate
;
LOAD
    OrderItemID as [OrderItems.OrderItemID],
    OrderID as [OrderItems.OrderID],
    ProductID as [OrderItems.ProductID],
    Quantity as [OrderItems.Quantity],
    UnitPrice as [OrderItems.UnitPrice]
FROM [lib://DataFiles/order_items.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

LEFT JOIN (Sales)
LOAD
    OrderID as [OrderItems.OrderID],
    Region as [OrdersRaw.Region],
    YearMonth as [OrdersRaw.YearMonth],
    CustomerID as [OrdersRaw.CustomerID],
    OrderDate as [OrdersRaw.OrderDate]
RESIDENT OrdersRaw;

DROP TABLE OrdersRaw;

// ==============================
// 3. Факт планов
// ==============================
Plans:
LOAD
    Region & '|' & YearMonth as %LinkKey,
    PlanAmount
INLINE [
    Region, YearMonth, PlanAmount
    Центральный, 2024-01, 5500000
    Центральный, 2024-02, 5800000
    Центральный, 2024-03, 6000000
    Северо-Западный, 2024-01, 3000000
    Северо-Западный, 2024-02, 3200000
    Северо-Западный, 2024-03, 3300000
    Приволжский, 2024-01, 2600000
    Приволжский, 2024-02, 2700000
    Приволжский, 2024-03, 2800000
    Уральский, 2024-01, 2400000
    Уральский, 2024-02, 2500000
    Уральский, 2024-03, 2600000
    Сибирский, 2024-01, 2100000
    Сибирский, 2024-02, 2200000
    Сибирский, 2024-03, 2300000
    Южный, 2024-01, 2500000
    Южный, 2024-02, 2600000
    Южный, 2024-03, 2700000
    Дальневосточный, 2024-01, 1500000
    Дальневосточный, 2024-02, 1600000
    Дальневосточный, 2024-03, 1700000
];

// ==============================
// 4. Link Table — все уникальные комбинации ключа
// ==============================
LinkTable:
LOAD DISTINCT
    %LinkKey,
    SubField(%LinkKey, '|', 1) as Region,
    SubField(%LinkKey, '|', 2) as YearMonth
RESIDENT Sales;

CONCATENATE (LinkTable)
LOAD DISTINCT
    %LinkKey,
    SubField(%LinkKey, '|', 1) as Region,
    SubField(%LinkKey, '|', 2) as YearMonth
RESIDENT Plans;

// Дедупликация: после CONCATENATE могут быть дубли — уберём
LinkTable_Dedup:
NOCONCATENATE
LOAD DISTINCT
    %LinkKey,
    Region,
    YearMonth
RESIDENT LinkTable;

DROP TABLE LinkTable;
RENAME TABLE LinkTable_Dedup TO LinkTable;
```

## Итоговая модель

```
Sales ─── %LinkKey ─── LinkTable ─── %LinkKey ─── Plans
                          │
                          ├── Region
                          └── YearMonth
Sales ── CustomerID ── Customers
Sales ── ProductID  ── Products
```

- Прямых связей `Sales <-> Plans` нет — они «встречаются» через LinkTable.
- Измерения `Region` и `YearMonth` живут в LinkTable — общие для всех фактов.
- Фильтр по `Region = 'Уральский'` через LinkTable распространяется на обе таблицы фактов.

## Bar chart Fact vs Plan

- **Измерение**: `Region`
- **Мера 1**: `Sum(SalesAmount)` — «Факт»
- **Мера 2**: `Sum(PlanAmount)` — «План»
- Установи фильтр по `YearMonth`, чтобы видеть месячную картину.
- Добавь третью меру: `Sum(SalesAmount) / Sum(PlanAmount)` — «Выполнение плана», формат в проценты.

## Разбор

### Зачем Link Table?
Прямая модель с двумя фактами:

```
Sales ── Region ─┐
Sales ── YearMonth ─┐
                    ├─► Синтетический ключ (Region + YearMonth)
Plans ── Region ─┘
Plans ── YearMonth ┘
```

Qlik сам создаст `$Syn 1` — «синтетический ключ» — и в модели будет ад: цикл, неоднозначные связи, тормоза на больших объёмах. Link Table явно устанавливает единый ключ и убирает из фактов «связочные» измерения.

### Правила построения Link Table
1. Определи ключ связки: комбинация полей, по которой соединяются факты (часто `Region + YearMonth + Category` и т.п.).
2. Построй суррогатный ключ: конкатенация с разделителем или хэш.
3. Собери все уникальные комбинации из всех фактов (CONCATENATE + DISTINCT).
4. Из каждого факта удали «сырые» поля ключа — оставь только `%LinkKey`.

### Хэш или конкатенация?
- **Конкатенация** (`A & '|' & B`) — читаемая, дебажится глазами, но занимает больше памяти при длинных значениях.
- **Hash128 / Hash256** — компактнее, но нельзя восстановить обратно, нужен LinkTable для разбора.

Для нашего масштаба конкатенация лучше.

### Snowflake vs Star vs Link Table
- **Star schema** — центральный факт + справочники вокруг. Идеал для одного факта.
- **Snowflake** — иерархические справочники (категория → подкатегория). Нормализованная звезда.
- **Link Table** — для 2+ фактов. Плата — нельзя оставить прямые связи фактов к общим измерениям.

Если много фактов, но подавляющая часть работы на одном факте — иногда проще сделать несколько отдельных приложений, чем крутить Link Table.

## Проверка
- **Data model viewer**: нет пометки `Synthetic key`, нет loose tables.
- Кликни на `Region = 'Уральский'` → `Sum(SalesAmount)` и `Sum(PlanAmount)` — оба ушли в срез Урала.
- Фильтр `YearMonth = '2024-02'` — обе меры отфильтровались.

## Частые ошибки
- **Синтетический ключ выжил** — забыл убрать «сырое» поле `Region` из `Sales`. Осталась двойная связь.
- **NULL в LinkTable** — в одном факте есть `YearMonth`, которого нет в другом. Это норма, LinkTable покрывает все уникальные значения.
- **Дубли в LinkTable** — не использовал `DISTINCT`. Всегда `LOAD DISTINCT` в LinkTable.
- **Ключ не совпадает** — разный формат `YearMonth` в двух источниках (`2024-01` vs `2024-1`). Приведи к единому виду при загрузке.
- **Разные типы данных в `%LinkKey`** — число в одном факте, строка в другом. Qlik трактует как разные значения. Всегда явно приводи через `Text()`.
