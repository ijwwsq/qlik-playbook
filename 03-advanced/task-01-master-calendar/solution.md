# Решение 3.1 — Master Calendar

## Скрипт

```qlik
SET DateFormat='YYYY-MM-DD';
SET MonthNames='янв;фев;мар;апр;май;июн;июл;авг;сен;окт;ноя;дек';
SET DayNames='пн;вт;ср;чт;пт;сб;вс';
SET FirstWeekDay=0;  // Понедельник — 0

// 1. Загружаем факты
Orders:
LOAD
    OrderID,
    Date#(OrderDate, 'YYYY-MM-DD') as Date,   // переименовали для связи с календарём
    CustomerID,
    EmployeeID,
    Status,
    SalesChannel,
    PaymentMethod,
    DiscountPercent
FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

OrderItems:
LOAD
    OrderItemID,
    OrderID,
    ProductID,
    Quantity,
    UnitPrice,
    Quantity * UnitPrice as LineAmount
FROM [lib://DataFiles/order_items.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// 2. Определяем диапазон дат
Temp:
LOAD
    Min(Date) as MinDate,
    Max(Date) as MaxDate
RESIDENT Orders;

LET vMinDate = Num(Peek('MinDate', 0, 'Temp'));
LET vMaxDate = Num(Peek('MaxDate', 0, 'Temp'));

DROP TABLE Temp;

// 3. Строим Master Calendar

MasterCalendar:
LOAD
    Date,
    Year(Date)                    as Year,
    'Q' & Quarter(Date)           as Quarter,
    Month(Date)                   as Month,
    Num(Month(Date), '00')        as MonthNum,        // для сортировки
    Date(Date, 'MMM')             as MonthName,
    Week(Date)                    as Week,
    Day(Date)                     as Day,
    WeekDay(Date)                 as DayOfWeek,
    Weekday(Date)                 as DayOfWeekNum,
    Date(MonthStart(Date), 'YYYY-MM')   as YearMonth,
    MonthStart(Date)              as MonthStart,
    QuarterStart(Date)            as QuarterStart,
    YearStart(Date)               as YearStart,
    If(Weekday(Date) >= 5, 1, 0)  as IsWeekend,

    // Праздники (упрощённо — фиксированные)
    If(Match(Date(Date, 'DD-MM'), '01-01', '02-01', '03-01', '04-01', '05-01', '06-01', '07-01', '08-01',
                                  '23-02', '08-03', '01-05', '09-05', '12-06', '04-11'), 1, 0) as IsHoliday,

    // Флаги относительно Today()
    If(Year(Date) < Year(Today()), 'Прошлое',
       If(Year(Date) = Year(Today()), 'Настоящий год',
       'Будущее')) as RelativePeriod,

    If(Year(Date) = Year(Today()) AND Month(Date) = Month(Today()), 1, 0) as IsCurrentMonth,
    If(Year(Date) = Year(Today()),                                  1, 0) as IsCurrentYear,
    If(Year(Date) = Year(Today()) - 1,                              1, 0) as IsLastYear,

    // MTD, YTD и их прошлогодние аналоги
    If(Year(Date) = Year(Today()) AND Month(Date) = Month(Today()) AND Day(Date) <= Day(Today()), 1, 0) as IsMTD,
    If(InYearToDate(Date, Today(),  0), 1, 0) as IsYTD,
    If(Year(Date) = Year(Today()) - 1 AND Month(Date) = Month(Today()) AND Day(Date) <= Day(Today()), 1, 0) as IsLastMTD,
    If(InYearToDate(Date, Today(), -1), 1, 0) as IsLastYTD

;
LOAD
    Date($(vMinDate) + IterNo() - 1) as Date
AUTOGENERATE 1
WHILE $(vMinDate) + IterNo() - 1 <= $(vMaxDate);
```

## Разбор

### Диапазон дат — динамически, не хардкод
```qlik
Temp:
LOAD Min(Date) as MinDate, Max(Date) as MaxDate RESIDENT Orders;
LET vMinDate = Num(Peek('MinDate', 0, 'Temp'));
```
- `Peek('field', row, 'table')` — читает конкретную ячейку из таблицы. Строки нумеруются с 0.
- `LET` вычисляет выражение и сохраняет результат. `SET` — сохраняет строку как есть.
- `Num()` конвертирует дату в число — с ним удобнее работать в цикле.

### Генерация ряда дат — `AUTOGENERATE` + `WHILE`

```qlik
LOAD
    Date($(vMinDate) + IterNo() - 1) as Date
AUTOGENERATE 1
WHILE $(vMinDate) + IterNo() - 1 <= $(vMaxDate);
```

- `AUTOGENERATE 1` — читаем «виртуальный» источник из одной строки.
- `WHILE` — повторяем LOAD, пока условие истинно.
- `IterNo()` — номер итерации, начиная с 1.
- Итог: столько строк, сколько дат в диапазоне.

Альтернативный синтаксис — `AUTOGENERATE N` без `WHILE`:
```qlik
LOAD
    Date($(vMinDate) + RecNo() - 1) as Date
AUTOGENERATE ($(vMaxDate) - $(vMinDate) + 1);
```

### Preceding LOAD с богатыми атрибутами
Верхний уровень LOAD добавляет все календарные атрибуты, работая с `Date` из нижнего. Это чистый preceding-load паттерн.

### Связь с фактами
Ключевое условие — поле `Date` есть **и в `MasterCalendar`, и в `Orders`**. Qlik сам их свяжет. Если в модели несколько таблиц фактов (продажи по OrderDate, отгрузки по ShipmentDate, платежи по PaymentDate) — все три можно переименовать в `Date` при загрузке, и все они прицепятся к одному календарю.

Но! Если разные факты требуют одновременного анализа по своим датам — простое переименование не подходит: получишь конфликт значений. Тогда нужен **canonical date** трюк или отдельные календари. Смотри задание 3.2 (Link Table).

### Флаги MTD/YTD в календаре — идиома
Вместо сложного Set Analysis по диапазонам дат:
```qlik
Sum({<Date={">=$(=YearStart(Today()))<=$(=Today())"}>} LineAmount)
```

пишешь просто:
```qlik
Sum({<IsYTD={1}>} LineAmount)
```

Быстрее, чище, повторно используется во всех метриках.

### Сортировка месяцев
`MonthName` — строка, `авг`, `дек`. Если сортировать по ней алфавитно, получишь `авг, апр, дек...`. Решения:
1. Сортировать по `MonthNum` — числу месяца.
2. Использовать `MonthStart` (реальная дата) как измерение → отображать как `Date(MonthStart, 'MMM YYYY')`.
3. Задать «Sort by expression → `Match(MonthName, 'янв', 'фев', ...)`».

## Проверка
- В **Data model viewer** одна таблица `MasterCalendar`, связана с `Orders` через `Date`.
- Календарь содержит N ≈ 1095 строк.
- Фильтр по `Year=2024, IsYTD=1` в filter pane → в чартах только текущий YTD-период.
- Bar chart по `YearMonth` — все месяцы за 3 года.

## Частые ошибки
- **Календарь и факты «оторвались»** — типы `Date` не совпадают. Убедись, что в фактах `Date` парсится через `Date#()`, а в календаре — тоже дата (не строка).
- **AUTOGENERATE зациклился** — забыл `+1` в WHILE, или `vMinDate` не число (`Peek` вернул строку). Всегда через `Num()`.
- **`IsCurrentYear` пустой в 2024, когда сейчас 2026** — календарь построен до 2024, `Today()` в 2026. Расширь диапазон: `LET vMaxDate = Num(Today());` — тогда календарь не заканчивается на максимальной дате продаж.
- **Дубли ключей в календаре** — если ты по ошибке загрузил `Orders` с несколькими `Date` под одним ID (например, JOIN с shipments), в календаре появятся строки-дубли. Всегда `Distinct` при генерации.
