# Решение 2.4 — Функции работы с датами

## Скрипт

```qlik
SET DateFormat='YYYY-MM-DD';
SET TimestampFormat='YYYY-MM-DD hh:mm:ss';
SET MonthNames='янв;фев;мар;апр;май;июн;июл;авг;сен;окт;ноя;дек';
SET DayNames='пн;вт;ср;чт;пт;сб;вс';

Orders:
LOAD
    OrderID,
    Date#(OrderDate, 'YYYY-MM-DD') as OrderDate,
    CustomerID,
    EmployeeID,
    Status,
    SalesChannel,
    PaymentMethod,
    DiscountPercent,

    // Календарные атрибуты
    Year(Date#(OrderDate, 'YYYY-MM-DD'))            as Year,
    Quarter(Date#(OrderDate, 'YYYY-MM-DD'))         as Quarter,
    Month(Date#(OrderDate, 'YYYY-MM-DD'))           as Month,
    Date(Date#(OrderDate, 'YYYY-MM-DD'), 'MMM')     as MonthName,
    Week(Date#(OrderDate, 'YYYY-MM-DD'))            as Week,
    Day(Date#(OrderDate, 'YYYY-MM-DD'))             as Day,
    WeekDay(Date#(OrderDate, 'YYYY-MM-DD'))         as DayOfWeek,
    If(Weekday(Date#(OrderDate, 'YYYY-MM-DD')) >= 5, 1, 0) as IsWeekend,

    // Периодные
    Date(MonthStart(Date#(OrderDate, 'YYYY-MM-DD')), 'YYYY-MM') as YearMonth,
    Date(MonthStart(Date#(OrderDate, 'YYYY-MM-DD')), 'YYYY-MM-DD') as MonthStart,
    Date(MonthEnd(Date#(OrderDate, 'YYYY-MM-DD')), 'YYYY-MM-DD')   as MonthEnd,
    Date(QuarterStart(Date#(OrderDate, 'YYYY-MM-DD')), 'YYYY-MM-DD') as QuarterStart,

    // Расчётные
    Today() - Date#(OrderDate, 'YYYY-MM-DD')  as DaysSinceOrder,
    (Year(Today())*12 + Month(Today())) - (Year(Date#(OrderDate, 'YYYY-MM-DD'))*12 + Month(Date#(OrderDate, 'YYYY-MM-DD'))) as MonthsAgo,

    // Флаги относительно "сегодня"
    If(Year(Date#(OrderDate, 'YYYY-MM-DD')) = Year(Today()), 1, 0) as IsCurrentYear,
    If(Year(Date#(OrderDate, 'YYYY-MM-DD')) = Year(Today()) 
       AND Month(Date#(OrderDate, 'YYYY-MM-DD')) = Month(Today()), 1, 0) as IsCurrentMonth,
    If(InYearToDate(Date#(OrderDate, 'YYYY-MM-DD'), Today(), -1), 1, 0) as IsYTD_PY

FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
```

## Разбор

### Даты в Qlik — это числа
Под капотом дата = число дней с 1899-12-30 (примерно). Отсюда:
- `Today() - MyDate` → число дней между.
- `MyDate + 7` → дата через неделю.
- Форматирование через `Date(x, 'YYYY-MM-DD')` — просто применяется формат отображения к числу.

### `Date` vs `Date#`
| Функция | Что делает |
|---------|-----------|
| `Date(number, 'fmt')` | Форматирует число как строку даты в заданном формате. |
| `Date#('str', 'fmt')` | Парсит строку в число (дату) по указанному формату. |

Правило: `Date#` внутри данных (из файла), `Date()` для форматирования на выходе.

Двойное применение `Date(Date#(OrderDate, 'YYYY-MM-DD'), 'YYYY-MM-DD')` = «распарсить строку и выдать как дату» — стандартный приём.

### `Set DateFormat` — почему в начале скрипта
Системные переменные `SET DateFormat`, `SET MonthNames`, `SET DayNames` определяют, как Qlik по умолчанию парсит и печатает даты. Если ты меняешь их — все функции даты будут работать с этими форматами.

Практика: явно задавай их в начале скрипта. Иначе унаследуешь региональные настройки хоста (Qlik Cloud vs Desktop могут отличаться).

### Функции периодов
- `MonthStart(date)` — первое число месяца (как **дата**, не число).
- `MonthEnd(date)` — последнее число.
- `QuarterStart`, `QuarterEnd`, `YearStart`, `YearEnd`, `WeekStart`, `WeekEnd` — по аналогии.

Все они возвращают дату — поэтому в чарте по `MonthStart` месяцы сами сортируются в правильном порядке.

### `AddMonths`, `AddYears` — сдвиг во времени
```qlik
AddMonths(Today(), -12)   // ровно год назад
AddMonths(MonthStart(Today()), -1)  // первое число прошлого месяца
```

### `InYearToDate(date, base, offset)`
Возвращает true, если `date` находится в промежутке от начала года (offset относительно base) до самой base-даты.
- `InYearToDate(OrderDate, Today(), 0)` — этот год до сегодня.
- `InYearToDate(OrderDate, Today(), -1)` — прошлый год до сегодняшнего дня прошлого года.

Полезно для YoY-сравнений: сравниваем YTD текущего года с YTD прошлого.

Аналогично: `InMonthToDate`, `InQuarterToDate`, `InWeekToDate`.

## Проверка
- В **Preview data** глазами убедись, что даты распарсились (правая иконка календарика).
- Простая таблица: `Year`, `Sum(1) as Заказов` — должно быть 3 года.
- `MonthName` для `2024-03-15` → `мар`.
- `IsWeekend` = 1 в около 28% строк.

## Частые ошибки
- **`Year(OrderDate)` возвращает `null`** — `OrderDate` не распознан как дата. Оберни в `Date#(OrderDate, 'YYYY-MM-DD')`.
- **Сортировка месяцев `авг, апр, дек...` (по алфавиту)** — сделал `MonthName` через `Month(...)` без сортировки. Всегда сортируй по числу месяца или используй `Date(MonthStart(...), 'MMM YYYY')` — там дата под капотом, сортируется правильно.
- **`Today()` возвращает всегда одну и ту же дату** — Qlik захэшировал скрипт при последней перезагрузке. `Today()` фиксируется на момент запуска скрипта. Для «настоящего сейчас» в чарте используй `Today(1)`.
- **`Weekday()` начинается с 0 (понедельник) или 6 (воскресенье)** — зависит от `SET FirstWeekDay`. Проверь и явно задай в начале скрипта.
