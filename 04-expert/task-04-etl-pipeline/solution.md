# Решение 4.4 — Полный ETL-пайплайн

Это референсная реализация. Реальные пайплайны отличаются в деталях (инструментарий, источники, требования к SLA), но структура одна.

## Диаграмма

```
┌─────────────┐      ┌─────────────┐      ┌──────────────┐
│  Sources    │  ->  │ 01_Extract  │  ->  │ qvd/extract/ │
│ (CSV, DB,   │      │             │      │              │
│  API...)    │      └─────────────┘      └──────┬───────┘
└─────────────┘             │                    │
                            v                    v
                    ┌─────────────┐      ┌──────────────┐
                    │  Logs       │      │ 02_Transform │
                    │ (metrics,   │      │              │
                    │  errors)    │      └──────┬───────┘
                    └─────────────┘             │
                                                v
                                        ┌───────────────────┐
                                        │ qvd/transform/    │
                                        │ - Sales_Fact.qvd  │
                                        │ - Customer_Dim    │
                                        │ - MasterCalendar  │
                                        └────────┬──────────┘
                                                 │
                                                 v
                                        ┌───────────────────┐
                                        │ 03_SalesReport    │
                                        │ (Presentation)    │
                                        └───────────────────┘
```

## `config.qvs` — общий конфиг

```qlik
// ==============================
// PATHS
// ==============================
SET vSourceRaw      = 'lib://DataFiles';
SET vSourceInc      = 'lib://DataFiles/incremental';
SET vQvdExtract     = 'lib://qvd/extract';
SET vQvdTransform   = 'lib://qvd/transform';
SET vLogs           = 'lib://logs';

// ==============================
// SETTINGS
// ==============================
SET DateFormat      = 'YYYY-MM-DD';
SET TimestampFormat = 'YYYY-MM-DD hh:mm:ss';
SET MonthNames      = 'янв;фев;мар;апр;май;июн;июл;авг;сен;окт;ноя;дек';
SET DayNames        = 'пн;вт;ср;чт;пт;сб;вс';
SET FirstWeekDay    = 0;
SET ThousandSep     = ' ';
SET DecimalSep      = ',';

// ==============================
// FEATURE FLAGS
// ==============================
SET vDebugMode = 1;
SET vRunID     = '$(=Timestamp(Now(), 'YYYYMMDD_hhmmss'))';

// ==============================
// UTILS
// ==============================
// Использование:
//   $(Log(TableName, RowsLoaded, ElapsedSeconds, 'OK'));
SUB Log(_table, _rows, _elapsed, _status)
    CONCATENATE (RunLog)
    LOAD
        '$(vRunID)'      as RunID,
        Now()            as Timestamp,
        '$(_table)'      as TableName,
        $(_rows)         as RowsLoaded,
        $(_elapsed)      as DurationSeconds,
        '$(_status)'     as Status
    AutoGenerate 1;
END SUB

SUB InitLog
    RunLog:
    LOAD * INLINE [ RunID, Timestamp, TableName, RowsLoaded, DurationSeconds, Status ];
END SUB

SUB PersistLog(_pipeline)
    STORE RunLog INTO [$(vLogs)/$(_pipeline)_$(vRunID).qvd] (qvd);
END SUB
```

## Приложение 1 — `01_Extract`

```qlik
$(Include=lib://qvs/config.qvs);

CALL InitLog;

// --------- Customers ---------
LET vT0 = Now();
Customers:
LOAD *
FROM [$(vSourceRaw)/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
STORE Customers INTO [$(vQvdExtract)/Customers.qvd] (qvd);
LET vRows = NoOfRows('Customers');
LET vElapsed = Interval(Now() - $(vT0), 'ss');
CALL Log('Customers', $(vRows), $(vElapsed), 'OK');
DROP TABLE Customers;

// --------- Products ---------
LET vT0 = Now();
Products:
LOAD *
FROM [$(vSourceRaw)/products.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
STORE Products INTO [$(vQvdExtract)/Products.qvd] (qvd);
LET vRows = NoOfRows('Products');
LET vElapsed = Interval(Now() - $(vT0), 'ss');
CALL Log('Products', $(vRows), $(vElapsed), 'OK');
DROP TABLE Products;

// --------- Categories ---------
LET vT0 = Now();
Categories:
LOAD *
FROM [$(vSourceRaw)/categories.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
STORE Categories INTO [$(vQvdExtract)/Categories.qvd] (qvd);
CALL Log('Categories', NoOfRows('Categories'), Interval(Now() - $(vT0), 'ss'), 'OK');
DROP TABLE Categories;

// --------- Suppliers ---------
LET vT0 = Now();
Suppliers:
LOAD *
FROM [$(vSourceRaw)/suppliers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
STORE Suppliers INTO [$(vQvdExtract)/Suppliers.qvd] (qvd);
CALL Log('Suppliers', NoOfRows('Suppliers'), Interval(Now() - $(vT0), 'ss'), 'OK');
DROP TABLE Suppliers;

// --------- Orders ---------
LET vT0 = Now();
Orders:
LOAD *
FROM [$(vSourceRaw)/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
STORE Orders INTO [$(vQvdExtract)/Orders.qvd] (qvd);
CALL Log('Orders', NoOfRows('Orders'), Interval(Now() - $(vT0), 'ss'), 'OK');
DROP TABLE Orders;

// --------- OrderItems ---------
LET vT0 = Now();
OrderItems:
LOAD *
FROM [$(vSourceRaw)/order_items.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
STORE OrderItems INTO [$(vQvdExtract)/OrderItems.qvd] (qvd);
CALL Log('OrderItems', NoOfRows('OrderItems'), Interval(Now() - $(vT0), 'ss'), 'OK');
DROP TABLE OrderItems;

// --------- Incremental Sales ---------
LET vT0 = Now();
LET vHistoricalExists = 0;
FOR EACH f IN FILELIST('$(vQvdExtract)/Sales_History.qvd')
    LET vHistoricalExists = 1;
NEXT

IF $(vHistoricalExists) = 0 THEN
    Sales:
    LOAD * FROM [$(vSourceInc)/sales_202401.csv]
    (txt, codepage is 65001, embedded labels, delimiter is ';', msq);
ELSE
    HistoryMax:
    LOAD Max(LastModified) as vMaxLastMod FROM [$(vQvdExtract)/Sales_History.qvd] (qvd);
    LET vMaxLastMod = Timestamp(Peek('vMaxLastMod', 0, 'HistoryMax'), 'YYYY-MM-DD hh:mm:ss');
    DROP TABLE HistoryMax;

    // Определяем последний неподгруженный месячный файл
    // (в реальности — из списка ожидающих или API)
    Sales:
    LOAD *
    FROM [$(vSourceInc)/sales_*.csv]
    (txt, codepage is 65001, embedded labels, delimiter is ';', msq)
    WHERE Timestamp#(LastModified, 'YYYY-MM-DD hh:mm:ss') > Timestamp#('$(vMaxLastMod)', 'YYYY-MM-DD hh:mm:ss');

    CONCATENATE (Sales)
    LOAD * FROM [$(vQvdExtract)/Sales_History.qvd] (qvd)
    WHERE NOT EXISTS(SaleID);
END IF

STORE Sales INTO [$(vQvdExtract)/Sales_History.qvd] (qvd);
CALL Log('Sales_Incremental', NoOfRows('Sales'), Interval(Now() - $(vT0), 'ss'), 'OK');
DROP TABLE Sales;

CALL PersistLog('extract');
```

## Приложение 2 — `02_Transform`

```qlik
$(Include=lib://qvs/config.qvs);

CALL InitLog;

// --------- Справочники (dim) ---------
LET vT0 = Now();

CategoryNameMap:
MAPPING LOAD CategoryID, CategoryName
FROM [$(vQvdExtract)/Categories.qvd] (qvd);

SupplierNameMap:
MAPPING LOAD SupplierID, SupplierName
FROM [$(vQvdExtract)/Suppliers.qvd] (qvd);

Customer_Dim:
LOAD
    CustomerID,
    CustomerName,
    Segment,
    Region,
    City,
    Year(RegistrationDate) as RegistrationYear,
    If(IsActive = 1, 'Активный', 'Неактивный') as CustomerStatus
FROM [$(vQvdExtract)/Customers.qvd] (qvd);
STORE Customer_Dim INTO [$(vQvdTransform)/Customer_Dim.qvd] (qvd);
CALL Log('Customer_Dim', NoOfRows('Customer_Dim'), Interval(Now() - $(vT0), 'ss'), 'OK');
DROP TABLE Customer_Dim;

LET vT0 = Now();
Product_Dim:
LOAD
    ProductID,
    ProductName,
    CategoryID,
    ApplyMap('CategoryNameMap', CategoryID, 'Без категории') as CategoryName,
    SupplierID,
    ApplyMap('SupplierNameMap', SupplierID, 'Неизвестный') as SupplierName,
    UnitPrice,
    UnitCost,
    UnitPrice - UnitCost as UnitMargin
FROM [$(vQvdExtract)/Products.qvd] (qvd);
STORE Product_Dim INTO [$(vQvdTransform)/Product_Dim.qvd] (qvd);
CALL Log('Product_Dim', NoOfRows('Product_Dim'), Interval(Now() - $(vT0), 'ss'), 'OK');
DROP TABLE Product_Dim;

// --------- Sales_Fact ---------
LET vT0 = Now();

CustomerRegionMap:
MAPPING LOAD CustomerID, Region
FROM [$(vQvdExtract)/Customers.qvd] (qvd);

Sales_Fact:
LOAD
    OrderItems.OrderItemID as OrderItemID,
    OrderItems.OrderID as OrderID,
    OrderItems.ProductID as ProductID,
    OrderItems.Quantity as Quantity,
    OrderItems.UnitPrice as UnitPrice,
    OrderItems.Quantity * OrderItems.UnitPrice as LineAmount,
    OrdersData.OrderDate as Date,
    OrdersData.CustomerID as CustomerID,
    OrdersData.EmployeeID as EmployeeID,
    OrdersData.Status as OrderStatus,
    OrdersData.SalesChannel as SalesChannel,
    OrdersData.Region as Region
;
LOAD
    OrderItemID as [OrderItems.OrderItemID],
    OrderID as [OrderItems.OrderID],
    ProductID as [OrderItems.ProductID],
    Quantity as [OrderItems.Quantity],
    UnitPrice as [OrderItems.UnitPrice]
FROM [$(vQvdExtract)/OrderItems.qvd] (qvd);

LEFT JOIN (Sales_Fact)
LOAD
    OrderID as [OrderItems.OrderID],
    Date#(OrderDate, 'YYYY-MM-DD') as [OrdersData.OrderDate],
    CustomerID as [OrdersData.CustomerID],
    EmployeeID as [OrdersData.EmployeeID],
    Status as [OrdersData.Status],
    SalesChannel as [OrdersData.SalesChannel],
    ApplyMap('CustomerRegionMap', CustomerID, 'Не определён') as [OrdersData.Region]
FROM [$(vQvdExtract)/Orders.qvd] (qvd);

STORE Sales_Fact INTO [$(vQvdTransform)/Sales_Fact.qvd] (qvd);
CALL Log('Sales_Fact', NoOfRows('Sales_Fact'), Interval(Now() - $(vT0), 'ss'), 'OK');

// --------- Master Calendar ---------
LET vT0 = Now();
TempDates:
LOAD Min(Date) as MinD, Max(Date) as MaxD RESIDENT Sales_Fact;
LET vMinD = Num(Peek('MinD', 0, 'TempDates'));
LET vMaxD = Num(Today());  // календарь до сегодня, независимо от фактов
DROP TABLE TempDates;

MasterCalendar:
LOAD
    Date,
    Year(Date) as Year,
    'Q' & Quarter(Date) as Quarter,
    Month(Date) as Month,
    Date(MonthStart(Date), 'YYYY-MM') as YearMonth,
    MonthStart(Date) as MonthStart,
    Week(Date) as Week,
    WeekDay(Date) as DayOfWeek,
    If(Weekday(Date) >= 5, 1, 0) as IsWeekend,
    If(InYearToDate(Date, Today(),  0), 1, 0) as IsYTD,
    If(InYearToDate(Date, Today(), -1), 1, 0) as IsLastYTD
;
LOAD Date($(vMinD) + IterNo() - 1) as Date
AUTOGENERATE 1
WHILE $(vMinD) + IterNo() - 1 <= $(vMaxD);

STORE MasterCalendar INTO [$(vQvdTransform)/MasterCalendar.qvd] (qvd);
CALL Log('MasterCalendar', NoOfRows('MasterCalendar'), Interval(Now() - $(vT0), 'ss'), 'OK');
DROP TABLES Sales_Fact, MasterCalendar;

// --------- Monthly_Regional_Sales ---------
LET vT0 = Now();
Sales_Fact:
LOAD * FROM [$(vQvdTransform)/Sales_Fact.qvd] (qvd);

Monthly_Regional_Sales:
LOAD
    Date(MonthStart(Date), 'YYYY-MM') as YearMonth,
    Region,
    Sum(LineAmount)          as SalesAmount,
    Count(DISTINCT OrderID)  as OrdersCount,
    Sum(Quantity)            as QuantitySold
RESIDENT Sales_Fact
GROUP BY Date(MonthStart(Date), 'YYYY-MM'), Region;

STORE Monthly_Regional_Sales INTO [$(vQvdTransform)/Monthly_Regional_Sales.qvd] (qvd);
CALL Log('Monthly_Regional_Sales', NoOfRows('Monthly_Regional_Sales'), Interval(Now() - $(vT0), 'ss'), 'OK');

DROP TABLES Sales_Fact, Monthly_Regional_Sales;

CALL PersistLog('transform');
```

## Приложение 3 — `03_SalesReport`

```qlik
$(Include=lib://qvs/config.qvs);

// Presentation-слой — только чистые оптимизированные LOAD
Customer_Dim:
LOAD * FROM [$(vQvdTransform)/Customer_Dim.qvd] (qvd);

Product_Dim:
LOAD * FROM [$(vQvdTransform)/Product_Dim.qvd] (qvd);

Sales_Fact:
LOAD * FROM [$(vQvdTransform)/Sales_Fact.qvd] (qvd);

MasterCalendar:
LOAD * FROM [$(vQvdTransform)/MasterCalendar.qvd] (qvd);

Monthly_Regional_Sales:
LOAD * FROM [$(vQvdTransform)/Monthly_Regional_Sales.qvd] (qvd);
```

Все 5 `LOAD` должны быть с меткой `(QVD optimized)` в логе.

## Reload chain

```
Расписание:

01_Extract      → каждый час, в :00
02_Transform    → каждые 4 часа, в :20  (даём Extract время на завершение)
03_SalesReport  → триггером по завершении 02_Transform

Реализация в Qlik Cloud:
- Automations → создать automation
  Step 1: Trigger — schedule "every hour"
  Step 2: Reload app "01_Extract"
  Step 3: If success → next; if fail → send email + stop
  Step 4: (в 4-часовой) Reload app "02_Transform"
  Step 5: If success → Reload "03_SalesReport"
  Step 6: If fail → send Slack alert
```

## Обработка ошибок

```qlik
// 1. Не падать на неверных CSV
SET ErrorMode = 0;

Try:
LOAD * FROM [$(vSourceRaw)/customers.csv] (...);

IF ScriptError <> 0 THEN
    CALL Log('Customers', 0, 0, 'ERROR: $(ScriptErrorMessage)');
    // Опционально: EXIT SCRIPT если критично
END IF

SET ErrorMode = 1;
```

Стратегии:
- **Fail fast** (`ErrorMode = 1`) — пайплайн падает при первой ошибке. Хорошо для критических данных.
- **Best effort** (`ErrorMode = 0`) — продолжаем, логируем ошибки. Хорошо для многих источников: один упал — остальные пришли.
- **Circuit breaker** — при N ошибках подряд остановиться и алертить. Реализуется через Automation-логику.

## Разбор

### Слои и когда что где
| Слой | Кто пишет | Что делает |
|------|-----------|-----------|
| Extract | Data Engineer | Сырые данные из источников. Минимум логики. |
| Transform | Data Engineer / BI Dev | Бизнес-логика, обогащение, витрины. |
| Load / Presentation | BI Developer | Только читает готовые витрины. Дашборды. |

Преимущества:
- Извлечение не блокирует презентацию — если Extract идёт 30 минут, дашборд читает предыдущий Transform.
- Один Extract питает несколько Transform-приложений (разные направления анализа).
- Пересчёт витрины при изменении бизнес-логики — не грузит источники повторно.

### Include-файлы
- Config в одном месте.
- Разные окружения (dev / test / prod) — свой config для каждого.
- Удобно менять пути одной правкой.

### SUB и CALL
Собственные процедуры. Могут принимать параметры. Используются как обёртки для повторяемых операций (логирование, error handling).

### Метрики
`RunLog` — таблица метрик каждого прогона. Сохраняется в отдельный QVD. Отдельное приложение может читать все `logs/*.qvd`, строить дашборд «мониторинг ETL» — какие таблицы падали, сколько строк выросло, кто дольше всех идёт.

## Что ещё можно улучшить
- **Партиционирование** Sales_Fact по годам (см. 4.3).
- **Data quality checks** в Transform: `Assert row count > 0`, `Assert no nulls in key fields`.
- **Schema evolution**: если в источнике добавили поле — как реагировать?
- **Data lineage**: трекать, из каких файлов пришли какие строки в фактовую (поле `SourceFile`).
- **Backfill**: возможность переиграть исторический период (например, если бизнес-правило изменилось).
- **Version control**: скрипты в Git. В Qlik Cloud — через API или в связке с внешним репозиторием.

## Частые ошибки
- **Разные версии `config.qvs` в приложениях** — забыли обновить в одном. Всегда include из одного места.
- **`STORE ... INTO ...` перезаписал важный QVD** — оператор перезаписывает без вопросов. Продумай retention / бэкапы.
- **Логика в Presentation-слое** — вкралось преобразование, оптимизация qvd сломалась. Строгий код-ревью.
- **Логи растут вечно** — каждая перезагрузка добавляет файл. Раз в неделю — clean-up через отдельный маленький script.
