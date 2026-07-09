# Задание 3.1 — Master Calendar

## Контекст
До сих пор ты добавлял поля года, месяца, квартала прямо в таблицу заказов. Это работает, но:
- Если у тебя несколько таблиц фактов с разными датами (заказы, отгрузки, оплаты), каждой нужны свои поля — модель раздувается.
- Нет строк для «пустых» дат — если в этом месяце заказов не было, месяц не появится в фильтре.
- Логику календаря (кварталы, фискальные годы, флаг выходных) хочется держать в одном месте.

Решение — **Master Calendar**: отдельная таблица, где каждая строка — один день, а колонки — все возможные группировки. Все таблицы фактов ссылаются на неё через `DateID`.

## Задача

### Шаг 1
Загрузи `orders.csv` и `order_items.csv` в модель. Свяжи их через `OrderID`.

### Шаг 2
Построй Master Calendar со следующими требованиями:
1. Диапазон дат — от минимальной до максимальной даты в `Orders` (не хардкод!).
2. Одна строка на каждый день.
3. Поля календаря:
   - `Date` (первичное поле, привязка к фактам)
   - `Year`, `Quarter`, `Month`, `MonthName`, `Week`, `Day`, `DayOfWeek`
   - `YearMonth` (в формате `2024-01`)
   - `MonthStart`, `QuarterStart`, `YearStart`
   - `IsWeekend`
   - `IsHoliday` — праздничный день (для примера — 1 и 8 января, 8 марта, 1 и 9 мая, 12 июня, 4 ноября)
   - Флаги относительно `Today()`:
     - `RelativePeriod` — `'Прошлое'` / `'Настоящий год'` / `'Будущее'`
     - `IsCurrentMonth`, `IsCurrentYear`, `IsLastYear`
     - `IsMTD`, `IsYTD`, `IsLastMTD`, `IsLastYTD`

### Шаг 3
Свяжи `MasterCalendar` с `Orders`. Ключом должна быть **дата заказа**. В таблице `Orders` переименуй `OrderDate` в `Date` (или в скрипте календаря используй имя `OrderDate` — важно, чтобы совпадало).

### Шаг 4 — визуализация
Собери:
- Bar chart: продажи по месяцам за 3 года (используй `YearMonth`).
- Line chart: сравнение YTD текущего года с прошлым (используй `Sum({<IsYTD={1}>}...)` vs `Sum({<IsLastYTD={1}>}...)`).

## Что проверить
- Календарь содержит N дней, где N = `max(OrderDate) - min(OrderDate) + 1` (около 1095 для 3 лет).
- В **Data model viewer** `MasterCalendar` связан с `Orders` через `Date`.
- Клики по `YearMonth` в filter pane меняют графики.

## Подсказки
- Диапазон дат:
  ```
  Temp:
  LOAD Min(OrderDate) as MinD, Max(OrderDate) as MaxD RESIDENT Orders;
  LET vMinD = Peek('MinD', 0, 'Temp');
  LET vMaxD = Peek('MaxD', 0, 'Temp');
  DROP TABLE Temp;
  ```
- Цикл дат:
  ```
  MasterCalendar:
  LOAD
      Date($(vMinD) + IterNo() - 1) as Date,
      ...
  AUTOGENERATE 1
  WHILE $(vMinD) + IterNo() - 1 <= $(vMaxD);
  ```
- Или проще — через явное указание количества итераций.
- Праздники: `Match(Date, MakeDate(2024,1,1), MakeDate(2024,1,8), ...)`.
