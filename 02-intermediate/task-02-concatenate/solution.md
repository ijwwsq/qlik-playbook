# Решение 2.2 — CONCATENATE

## Вариант 1 — явно, три оператора

```qlik
Sales:
LOAD
    SaleID,
    SaleDate,
    CustomerID,
    ProductID,
    Quantity,
    Amount,
    LastModified,
    'sales_202401.csv' as SourceFile
FROM [lib://DataFiles/incremental/sales_202401.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

CONCATENATE (Sales)
LOAD
    SaleID,
    SaleDate,
    CustomerID,
    ProductID,
    Quantity,
    Amount,
    LastModified,
    'sales_202402.csv' as SourceFile
FROM [lib://DataFiles/incremental/sales_202402.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

CONCATENATE (Sales)
LOAD
    SaleID,
    SaleDate,
    CustomerID,
    ProductID,
    Quantity,
    Amount,
    LastModified,
    'sales_202403.csv' as SourceFile
FROM [lib://DataFiles/incremental/sales_202403.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
```

## Вариант 2 — цикл `FOR EACH ... FILELIST`

```qlik
FOR EACH vFile IN FILELIST('lib://DataFiles/incremental/sales_*.csv')

    Sales:
    LOAD
        SaleID,
        SaleDate,
        CustomerID,
        ProductID,
        Quantity,
        Amount,
        LastModified,
        SubField('$(vFile)', '/', -1) as SourceFile
    FROM [$(vFile)]
    (txt, codepage is 65001, embedded labels, delimiter is ';', msq);

NEXT vFile;
```

Тут первый проход создаёт таблицу `Sales`, следующие проходы автоматически конкатенируются (одинаковый набор полей).

Если хочешь быть явным и безопасным:

```qlik
FOR EACH vFile IN FILELIST('lib://DataFiles/incremental/sales_*.csv')

    IF NoOfTables() = 0 OR NOT TableExists('Sales') THEN
        Sales:
        LOAD ... ; // как выше
    ELSE
        CONCATENATE (Sales)
        LOAD ... ;
    END IF

NEXT vFile;
```

Но в реальной жизни короткий вариант с автомагией используется чаще — все три файла имеют одинаковую схему.

## Разбор

### Автоматический vs явный CONCATENATE
- **Автоматический**: если второй `LOAD` без явного имени таблицы и с теми же полями, что предыдущая таблица — CONCATENATE происходит сам.
- **Явный** `CONCATENATE (Sales)`: гарантированно прилипает к `Sales`.
- `NOCONCATENATE`: наоборот, запрещает автоматическое слияние.

Практика: всегда пиши явно. Автомагия ломается, когда через месяц кто-то поменяет схему одного файла.

### Разные схемы полей
Если у файлов разные наборы полей — CONCATENATE всё равно сработает. Итоговая таблица получит объединение полей, недостающие значения будут `null`. Это удобно для «эволюционирующих» источников.

### `SubField()` для имени файла
Наш путь имеет вид `lib://DataFiles/incremental/sales_202401.csv`. `SubField(path, '/', -1)` вернёт последний фрагмент — имя файла. Альтернативно:
- `FileName()` — только внутри активного LOAD FROM
- `FileBaseName()` — то же без расширения

В цикле `FOR EACH` эти функции не работают на `$(vFile)` напрямую, потому что `vFile` — это переменная, а не файл. Отсюда `SubField()`.

### `FILELIST` — динамика по маске
`FILELIST('path/pattern')` возвращает список файлов, подошедших под маску. Классика для инкрементальных пайплайнов, когда каждый день падает новый файл.

## Проверка
- Одна таблица `Sales`, ~605 строк.
- Filter pane по `SourceFile` покажет 3 значения.
- Простой bar chart: `SourceFile` × `Sum(Amount)`.

## Частые ошибки
- **Получилось 3 таблицы вместо одной** — забыл `CONCATENATE (Sales)` или у таблиц отличаются наборы полей и Qlik не сделал автомагию. Проверь **Data model viewer**.
- **`Table not found`** в `CONCATENATE (Sales)` — впервой итерации таблицы ещё нет. Оберни в `IF TableExists('Sales')` или используй автомагию.
- **Дубликаты `SaleID`** — в файлах есть перекрывающиеся ID (см. задание incremental load — 3.3). CONCATENATE их не деупит; для дедупликации используй `LOAD DISTINCT` или `WHERE NOT Exists()`.
