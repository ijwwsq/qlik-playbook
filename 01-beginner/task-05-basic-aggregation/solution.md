# Решение 1.5 — Агрегации в скрипте (GROUP BY)

## Скрипт

```qlik
// 1. Сырые данные — оставим их в модели или удалим в конце (см. ниже)
OrderItemsRaw:
LOAD
    OrderItemID,
    OrderID,
    ProductID,
    Quantity,
    UnitPrice,
    Quantity * UnitPrice as LineAmount
FROM [lib://DataFiles/order_items.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// 2. Агрегат по заказам
OrderTotals:
LOAD
    OrderID,
    Count(OrderItemID) as TotalLines,
    Sum(LineAmount) as TotalAmount,
    Sum(Quantity) as TotalQuantity
RESIDENT OrderItemsRaw
GROUP BY OrderID;

// 3. Агрегат по товарам
ProductSales:
LOAD
    ProductID,
    Sum(Quantity) as SalesQuantity,
    Sum(LineAmount) as SalesAmount,
    Count(DISTINCT OrderID) as OrdersCount
RESIDENT OrderItemsRaw
GROUP BY ProductID;

// 4. Сводка: одна строка с общими числами
Summary:
LOAD
    Count(DISTINCT OrderID) as TotalOrders,
    Count(DISTINCT ProductID) as TotalProducts,
    Sum(LineAmount) as GrandTotal,
    Sum(LineAmount) / Count(DISTINCT OrderID) as AvgOrderSize
RESIDENT OrderItemsRaw;

// Если сырая таблица больше не нужна — удали её
// DROP TABLE OrderItemsRaw;
```

## Разбор

### `RESIDENT` — читаем уже загруженную таблицу
`FROM [file]` — читаем с диска. `RESIDENT table` — читаем из памяти. Это быстрее, но требует, чтобы `table` уже был загружен раньше в скрипте.

Паттерн «загрузить → агрегировать → удалить исходник» — стандарт при построении витрин.

### `GROUP BY`
- Работает как в SQL: перечисляешь все поля-измерения, а остальные обязаны быть агрегатными функциями.
- Порядок полей в `LOAD` неважен, но в `GROUP BY` — сюда попадают ТОЛЬКО те поля, что были в `LOAD` без агрегации.

### Агрегат без `GROUP BY` — одна строка
Если ВСЕ поля в `LOAD` — агрегаты, `GROUP BY` не нужен. Получишь одну строку. Это удобно для метрик уровня приложения (`Summary`).

Если попробовать смешать агрегаты и не-агрегаты без `GROUP BY` — Qlik ругнётся.

### `Count()` vs `Count(DISTINCT ...)`
- `Count(field)` — сколько непустых значений (с повторами).
- `Count(DISTINCT field)` — сколько уникальных.

### Ловушка: производные поля в агрегатах
`Sum(Quantity * UnitPrice)` — работает, но чище посчитать `LineAmount` в исходной таблице и потом `Sum(LineAmount)`. Помогает переиспользовать значение и не путать читателя.

## Проверка
- В **Data model viewer**: `OrderTotals` → ~600 строк, `ProductSales` → 30, `Summary` → 1.
- Связи: `OrderID` связывает `OrderTotals` с `OrderItemsRaw`; `ProductID` — `ProductSales` с `OrderItemsRaw`.
- Внимание: две таблицы с общим ключом (`OrderID`) → появится синтетический ключ или циклическая связь, если в разных таблицах есть несколько одинаковых имен. Разберём в задании 2.1 (JOIN) и в 3.2 (Link Table).

### Мини-визуализация для проверки
- Table: `ProductID`, `=Sum(SalesQuantity)`, `=Sum(SalesAmount)` — быстро видно топ-товары.
- KPI: `=Only(GrandTotal)` и `=Only(TotalOrders)` (`Only()` берёт единственное значение из таблицы с одной строкой).

## Частые ошибки
- **`Invalid expression: OrderID`** — в `LOAD` есть неагрегатное поле, но его нет в `GROUP BY`. Или наоборот.
- **`RESIDENT` не находит таблицу** — блок с `RESIDENT` идёт РАНЬШЕ загрузки этой таблицы. Порядок в скрипте линеен, сверху вниз.
- **Средний чек равен целому числу** — целочисленное деление. Убедись, что оба поля числовые. Явное приведение: `Num(Sum(LineAmount)) / Count(DISTINCT OrderID)`.
