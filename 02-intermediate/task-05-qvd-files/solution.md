# Решение 2.5 — QVD-файлы

## Extract_Orders (приложение 1)

```qlik
SET DateFormat='YYYY-MM-DD';
SET TimestampFormat='YYYY-MM-DD hh:mm:ss';

Customers:
LOAD *
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

Products:
LOAD *
FROM [lib://DataFiles/products.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

Orders:
LOAD *
FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

OrderItems:
LOAD *
FROM [lib://DataFiles/order_items.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// Сохраняем
STORE Customers  INTO [lib://qvd/extract/Customers.qvd]  (qvd);
STORE Products   INTO [lib://qvd/extract/Products.qvd]   (qvd);
STORE Orders     INTO [lib://qvd/extract/Orders.qvd]     (qvd);
STORE OrderItems INTO [lib://qvd/extract/OrderItems.qvd] (qvd);
```

## Transform_Sales (приложение 2)

```qlik
SET DateFormat='YYYY-MM-DD';

// 1. Маппинг регионов
CustomerRegionMap:
MAPPING LOAD CustomerID, Region
FROM [lib://qvd/extract/Customers.qvd] (qvd);

// 2. Обогащаем Orders
Orders_Enriched:
LOAD
    *,
    ApplyMap('CustomerRegionMap', CustomerID, 'Не определён') as Region,
    Date(MonthStart(OrderDate), 'YYYY-MM') as YearMonth
FROM [lib://qvd/extract/Orders.qvd] (qvd);

STORE Orders_Enriched INTO [lib://qvd/transform/Orders_Enriched.qvd] (qvd);

// 3. Обогащаем OrderItems
OrderItems_Enriched:
LOAD
    *,
    Quantity * UnitPrice as LineAmount
FROM [lib://qvd/extract/OrderItems.qvd] (qvd);

STORE OrderItems_Enriched INTO [lib://qvd/transform/OrderItems_Enriched.qvd] (qvd);

// 4. Строим агрегат MonthlyRevenue
// Сначала джойним OrderItems с Orders чтобы получить YearMonth и Region на каждой позиции
Temp_Joined:
NOCONCATENATE
LOAD
    OrderID,
    LineAmount
RESIDENT OrderItems_Enriched;

LEFT JOIN (Temp_Joined)
LOAD
    OrderID,
    YearMonth,
    Region
RESIDENT Orders_Enriched;

MonthlyRevenue:
LOAD
    YearMonth,
    Region,
    Sum(LineAmount)          as SalesAmount,
    Count(DISTINCT OrderID)  as OrdersCount
RESIDENT Temp_Joined
GROUP BY YearMonth, Region;

DROP TABLE Temp_Joined;

STORE MonthlyRevenue INTO [lib://qvd/transform/MonthlyRevenue.qvd] (qvd);
```

## App_SalesReport (приложение 3)

```qlik
SET DateFormat='YYYY-MM-DD';

// Оптимизированная загрузка — простое LOAD *
Customers:
LOAD *
FROM [lib://qvd/extract/Customers.qvd] (qvd);

Products:
LOAD *
FROM [lib://qvd/extract/Products.qvd] (qvd);

Orders:
LOAD *
FROM [lib://qvd/transform/Orders_Enriched.qvd] (qvd);

OrderItems:
LOAD *
FROM [lib://qvd/transform/OrderItems_Enriched.qvd] (qvd);

MonthlyRevenue:
LOAD *
FROM [lib://qvd/transform/MonthlyRevenue.qvd] (qvd);
```

Ожидаемый лог: у каждого `LOAD` — суффикс `(QVD optimized)`.

## Демонстрация оптимизации

```qlik
// 1. Полностью оптимизированная
Test1:
LOAD *
FROM [lib://qvd/extract/Customers.qvd] (qvd);
// Лог: "Customers.qvd" (QVD optimized) → загружено за миллисекунды

// 2. Всё ещё оптимизированная — WHERE по константе
Test2:
LOAD *
FROM [lib://qvd/extract/Customers.qvd] (qvd)
WHERE Region = 'Центральный';
// Лог: "(QVD optimized)" — фильтр по константе не ломает оптимизацию

// 3. НЕ оптимизированная — функция в WHERE
Test3:
LOAD *
FROM [lib://qvd/extract/Customers.qvd] (qvd)
WHERE Year(RegistrationDate) = 2020;
// Лог: без "(QVD optimized)" — Qlik парсит файл построчно

// 4. НЕ оптимизированная — вычисляемое поле в LOAD
Test4:
LOAD *, Upper(CustomerName) as CustomerNameUpper
FROM [lib://qvd/extract/Customers.qvd] (qvd);
// Лог: без "(QVD optimized)"
```

## Разбор

### Почему QVD быстрее CSV
CSV — текст. Каждое число нужно распарсить, каждая дата — распознать формат. QVD хранит:
- Заголовок (XML со схемой полей).
- Таблицу уникальных значений (symbol table) для каждого поля.
- Битовые индексы, ссылающиеся на символы.

При **оптимизированной** загрузке Qlik просто читает битовую матрицу — почти без CPU.

### Правила оптимизации
Оптимизированная загрузка сохраняется, если:
- ✅ `LOAD * FROM ... (qvd);`
- ✅ Перечисление полей БЕЗ преобразований: `LOAD Field1, Field2 FROM ...;`
- ✅ `WHERE Exists(Field)` или `WHERE Not Exists(Field)`.
- ✅ `WHERE Field = 'value'` (константа с одним полем).
- ✅ `WHERE Field IN ('a', 'b', 'c')` — работает.

Оптимизация ломается, если:
- ❌ Есть вычисляемые поля (`as`).
- ❌ Есть переименование через `as` (даже без вычислений!).
- ❌ `WHERE` с функциями: `WHERE Year(Date) = 2024`.
- ❌ `WHERE` по нескольким разным полям с `AND` (в старых версиях; в новых — работает для простых сравнений).
- ❌ `JOIN`, `CONCATENATE (если поля отличаются)`, `GROUP BY`.

Проверка в логе — самое надёжное. Пометка `(QVD optimized)` в скобках после имени файла.

### Практика: слои
- **Extract** — тонкий слой, максимально сырые данные из систем-источников. Часто **инкрементально** дозагружается (задание 3.3).
- **Transform** — здесь все бизнес-правила, обогащение, агрегаты.
- **Load (Presentation)** — приложение с дашбордом. Только читает QVD, никаких трансформаций.

Плюсы:
- Один и тот же extract-слой питает несколько transform-приложений.
- Пересчёт витрины не грузит источники повторно.
- Публикация нового отчёта = новое presentation-приложение, часы разработки, а не дни.

## Частые ошибки
- **`Cannot open file`** — папки `qvd/extract` не существует. В Qlik Cloud надо создать space и подключить его. В Desktop — просто создать папку.
- **Загрузка не оптимизирована** — переименование поля через `as` в `LOAD` из QVD убивает оптимизацию. Лучше сделать переименование в Transform-слое, а в Presentation читать `LOAD *`.
- **QVD не обновляется** — забыл `Load data`. STORE — обычная команда, выполняется во время перезагрузки.
- **Дискового места нет** — QVD-файлы тоже места занимают. Продумай retention: удаляй старые снапшоты.
