# Решение 4.1 — Generic LOAD и Crosstab LOAD

## Часть 1 — Generic LOAD

### Шаг A: разложить EAV в отдельные таблицы

```qlik
ProductAttributes:
GENERIC LOAD
    ProductID,
    AttributeName,
    AttributeValue
FROM [lib://DataFiles/generic/product_attributes.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
```

После этого в модели появятся таблицы вида:
- `ProductAttributes.Экран`  — колонки `ProductID`, `Экран`
- `ProductAttributes.Память` — `ProductID`, `Память`
- `ProductAttributes.Цвет`   — `ProductID`, `Цвет`
- и так далее по каждому уникальному `AttributeName`

Именование: `<TableName>.<AttributeValue>`.

### Шаг B: склеить их в одну через цикл

```qlik
// Собираем список сгенерированных таблиц
ProductAttributesWide:
LOAD DISTINCT ProductID
RESIDENT ProductAttributes.Экран;

// Пробегаем по всем сгенерированным таблицам и джойним
FOR i = 0 TO NoOfTables() - 1
    LET vTableName = TableName($(i));
    IF WildMatch('$(vTableName)', 'ProductAttributes.*') > 0 THEN
        LEFT JOIN (ProductAttributesWide)
        LOAD * RESIDENT [$(vTableName)];
        DROP TABLE [$(vTableName)];
    END IF
NEXT

// Тестовый вывод
TRACE Wide table built;
```

**Итог**: `ProductAttributesWide` содержит `ProductID` и по колонке на каждый атрибут. Для товаров, у которых атрибут не задан, значение будет `null`.

### Альтернативный подход — без Generic

Иногда проще без Generic — через `Pick(Match(...))`:
```qlik
ProductAttributesWide:
LOAD
    ProductID,
    Only({<AttributeName={'Экран'}>} AttributeValue)  as Экран,
    Only({<AttributeName={'Память'}>} AttributeValue) as Память,
    ...
FROM [file.csv] (...) 
GROUP BY ProductID;
```
Но нужно заранее знать все имена атрибутов.

Generic хорош тем, что автоматически разбирается со всеми атрибутами, включая новые.

## Часть 2 — Crosstab LOAD

```qlik
SalesLong:
CROSSTABLE (Period, Amount, 1)
LOAD * FROM [lib://DataFiles/generic/sales_crosstab.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// Обогащаем разделением периода
SalesLongEnriched:
NOCONCATENATE
LOAD
    Region,
    Period,
    Amount,
    SubField(Period, '-', 1)                    as Year,
    SubField(Period, '-', 2)                    as Quarter,
    MakeDate(SubField(Period, '-', 1), 
             Num(Replace(SubField(Period, '-', 2), 'Q', '')) * 3 - 2, 1)  as QuarterStart
RESIDENT SalesLong;

DROP TABLE SalesLong;
RENAME TABLE SalesLongEnriched TO Sales;
```

### Разбор

**`CROSSTABLE (PeriodField, ValueField, NrOfQualifierFields)`**:
- `PeriodField` — имя нового поля, куда пойдут заголовки колонок.
- `ValueField` — имя нового поля значений.
- `NrOfQualifierFields` — сколько первых колонок оставить как есть (не превращать в pivot).

В нашем файле:
- Колонки: `Region | 2022-Q1 | 2022-Q2 | ... | 2024-Q2`.
- `NrOfQualifierFields = 1` → оставить `Region`.
- Остальные 10 колонок → пары `(Period, Amount)`.
- Итог: 7 × 10 = 70 строк.

**`SubField(str, delim, n)`** — берёт n-ю часть строки, разделённой delim.
- `SubField('2024-Q2', '-', 1)` = `'2024'`.
- `SubField('2024-Q2', '-', 2)` = `'Q2'`.

**`MakeDate(y, m, d)`** — собирает дату из чисел. Формула для начала квартала:
- Q1 → месяц 1 (Q1 * 3 - 2 = 1)
- Q2 → 4 (2 * 3 - 2 = 4)
- Q3 → 7, Q4 → 10.

`Num(Replace('Q2', 'Q', ''))` = `2`.

## Разбор

### Когда использовать Generic
- Данные приходят в EAV (Entity-Attribute-Value).
- Атрибутов много, они могут добавляться со временем.
- Не все сущности имеют все атрибуты (разреженная таблица).

Плюс: гибкость. Минус: широкая таблица + сложный код склейки.

### Когда использовать Crosstab
- Данные из Excel с временными периодами в колонках.
- Отчёты, где столбцы — категории, а значения в ячейках.

Плюс: строчки в BI гораздо удобнее — можно свободно фильтровать по периоду, регионам, и т.п.

### Проверка
- Generic: `ProductAttributesWide` — 6 товаров (P0001, P0002, P0005, P0006, P0012, P0022), 13+ колонок атрибутов.
- Crosstab: `Sales` — 70 строк, поля `Region`, `Period`, `Amount`, `Year`, `Quarter`, `QuarterStart`.

## Частые ошибки
- **Generic создал одну таблицу вместо многих** — забыл `GENERIC` перед `LOAD`. Без него получишь обычную EAV-таблицу.
- **Generic-таблицы не появились в модели** — проверил через `NoOfTables()`; они там. Просто скрыты, если ты уже сделал JOIN. Открой лог: имена всех созданных таблиц в трассировке.
- **Crosstab перепутал колонки** — `NrOfQualifierFields` неверное. Пересчитай: сколько первых колонок оставить.
- **Числа в Crosstab-выходе стали строками** — если в файле встречается пустое значение или текст в числовом столбце. Приведи к числу: `Num(Amount) as Amount`.
- **JOIN раздул таблицу** — забыл `LEFT JOIN`, сделал OUTER; или ключ дублируется. Всегда `DISTINCT` на первичном ключе + `LEFT JOIN`.
