# Задание 3.5 — Aggr() и продвинутый Set Analysis

## Контекст
Два самых мощных инструмента Qlik-выражений:
- **`Aggr()`** — «внутренний GROUP BY» прямо в выражении чарта. Позволяет считать метрику для одного уровня, а потом агрегировать её на другом.
- **Продвинутый Set Analysis** — Rank, TOP-N, вложенные Set, комбинация Set с `Aggr`.

Освоил обе — умеешь считать всё что угодно.

## Задача

Собери на одном листе следующие метрики (используй загрузку из 2.1 или 3.1 плюс master calendar):

### 1. Средний чек — правильно
- Наивная формула: `Sum(LineAmount) / Count(DISTINCT OrderID)`.
- Есть проблема: если у клиента 2 заказа по 1000 и один заказ на 100 000, средний = 34 000. Но клиент показал разное поведение в разных заказах.
- Задача: посчитать **средний чек = среднее по чекам**, а не «выручка / число чеков».
- Формула: `Avg(Aggr(Sum(LineAmount), OrderID))`.
- Разница: `Sum/Count` — среднее по позициям, `Avg(Aggr(...))` — среднее по заказам.

### 2. Топ-3 клиента по региону
- Bar chart: измерение `Region`, мера `Sum(LineAmount)` — но показать выручку **только тех клиентов, которые в топ-3 внутри своего региона**.
- Подсказка: `Sum({<CustomerID={"=Rank(Aggr(Sum(LineAmount), Region, CustomerID)) <= 3"}>} LineAmount)`.

### 3. Разница с предыдущим месяцем (MoM)
- Column chart по `YearMonth` с двумя мерами:
  - `Sum(LineAmount)` — текущий месяц.
  - `Above(Sum(LineAmount))` — предыдущий месяц (значение из предыдущей строки чарта).
  - `Sum(LineAmount) - Above(Sum(LineAmount))` — прирост.

### 4. Год-к-году (YoY)
- Bar chart `YearMonth × MonthName` × две меры:
  - Выручка текущего года.
  - Выручка прошлого года.
- Формула: сравнение `Year` через `Set`.

### 5. Rolling 3-month average
- Line chart: `YearMonth × RangeAvg(...)`.
- Формула: `RangeAvg(Above(Sum(LineAmount), 0, 3))` — среднее из 3-х последних месяцев, включая текущий.

### 6. Доля клиента в регионе
- Table: `Region`, `CustomerName`, `Sum(LineAmount)`, `Share%`.
- `Share%` = `Sum(LineAmount) / Aggr(NODISTINCT Sum(TOTAL <Region> LineAmount), Region)` × 100%.
- Или проще: `Sum(LineAmount) / Sum(TOTAL <Region> LineAmount)`.

### 7. Клиенты с растущей выручкой YoY
- KPI: сколько клиентов увеличили выручку в текущем году по сравнению с прошлым.
- Формула:
  ```
  Count({<CustomerID={"=Sum({<Year={$(=Year(Today()))}>} LineAmount) 
                    > Sum({<Year={$(=Year(Today())-1)}>} LineAmount)"}>} DISTINCT CustomerID)
  ```

## Что проверить
- 1: значения `Sum(LineAmount)/Count(DISTINCT OrderID)` и `Avg(Aggr(Sum(LineAmount), OrderID))` близки, но не равны.
- 2: в bar chart сумма меньше, чем `Sum(LineAmount)` за регион.
- 3: столбцы MoM показывают прирост/спад.
- 6: сумма долей по региону = 100%.
- 7: число клиентов с ростом — конкретное целое.

## Подсказки
- `Aggr(expr, dim1, dim2, ...)` — считает `expr` по группам dim1×dim2×..., возвращает виртуальную таблицу значений.
- `TOTAL` внутри агрегата — «не учитывать текущее измерение чарта» (или учитывать только заданные).
- `TOTAL <Region>` — считать всё в разрезе Region, игнорируя остальные измерения чарта.
- `Rank(expr)` — возвращает ранг текущей строки по expr.
- `Above(expr, offset, count)` — берёт значение из предыдущих строк чарта.
- `RangeAvg`, `RangeSum` — работают со списком значений, часто в связке с `Above()`.
