# Решение 3.3 — Incremental Load

## Полный скрипт

```qlik
SET DateFormat='YYYY-MM-DD';
SET TimestampFormat='YYYY-MM-DD hh:mm:ss';

// ==============================
// 1. Определяем, какой файл грузить в этот прогон
// ==============================
// В реальной жизни — приходят по расписанию, тут — переменной:
SET vSourceFile = 'lib://DataFiles/incremental/sales_202403.csv';
// Смени на 202401 для дня 1, на 202402 для дня 2, на 202403 для дня 3.

// Путь к историческому QVD
SET vHistoricalQVD = 'lib://qvd/Sales_History.qvd';

// ==============================
// 2. Проверяем, есть ли исторический QVD
// ==============================
LET vHistoricalExists = 0;
FOR EACH file IN FILELIST('$(vHistoricalQVD)')
    LET vHistoricalExists = 1;
NEXT

TRACE Historical QVD exists: $(vHistoricalExists);

// ==============================
// 3a. Первый запуск — читаем всё
// ==============================
IF $(vHistoricalExists) = 0 THEN

    TRACE ==== FIRST LOAD ====;

    Sales:
    LOAD
        SaleID,
        Date#(SaleDate, 'YYYY-MM-DD') as SaleDate,
        CustomerID,
        ProductID,
        Quantity,
        Amount,
        Timestamp#(LastModified, 'YYYY-MM-DD hh:mm:ss') as LastModified
    FROM [$(vSourceFile)]
    (txt, codepage is 65001, embedded labels, delimiter is ';', msq);

ELSE

// ==============================
// 3b. Инкрементальный запуск
// ==============================
    TRACE ==== INCREMENTAL LOAD ====;

    // Шаг 1: определяем max(LastModified) в историческом QVD
    HistoryMax:
    LOAD Max(LastModified) as vMaxLastMod
    FROM [$(vHistoricalQVD)] (qvd);

    LET vMaxLastMod = Timestamp(Peek('vMaxLastMod', 0, 'HistoryMax'), 'YYYY-MM-DD hh:mm:ss');
    DROP TABLE HistoryMax;

    TRACE Max LastModified in history: $(vMaxLastMod);

    // Шаг 2: грузим из источника только новые/обновлённые записи
    Sales:
    LOAD
        SaleID,
        Date#(SaleDate, 'YYYY-MM-DD') as SaleDate,
        CustomerID,
        ProductID,
        Quantity,
        Amount,
        Timestamp#(LastModified, 'YYYY-MM-DD hh:mm:ss') as LastModified
    FROM [$(vSourceFile)]
    (txt, codepage is 65001, embedded labels, delimiter is ';', msq)
    WHERE Timestamp#(LastModified, 'YYYY-MM-DD hh:mm:ss') > Timestamp#('$(vMaxLastMod)', 'YYYY-MM-DD hh:mm:ss');

    // Шаг 3: докладываем историческое, исключая уже подгруженные SaleID
    CONCATENATE (Sales)
    LOAD *
    FROM [$(vHistoricalQVD)] (qvd)
    WHERE NOT EXISTS(SaleID);

END IF

// ==============================
// 4. Сохраняем обновлённый снапшот
// ==============================
STORE Sales INTO [$(vHistoricalQVD)] (qvd);

TRACE ==== DONE ====;
TRACE Rows in Sales: ;
LOAD 'Total rows' as Metric, Count(*) as Value RESIDENT Sales;
```

## Разбор

### Классический паттерн inc load
Пять шагов:
1. **Проверить**, есть ли исторический QVD.
2. Если нет → **полная загрузка** + сохранение.
3. Если есть → **найти водяной знак** (`max(LastModified)`).
4. **Прочитать источник**, где `LastModified > водяной знак`.
5. **Смерджить** с историческим QVD: сначала новая порция, затем историческое с `WHERE NOT EXISTS(ID)` — старые записи, которых нет в новой порции.
6. **Перезаписать** QVD.

Порядок в шаге 5 важен: сначала новое (свежее), потом старое. `Exists(SaleID)` истинно, если `SaleID` встречался в **уже** загруженной таблице `Sales`. Значит, «дубликаты» отсекутся — останется только свежая версия.

### `WHERE NOT EXISTS(SaleID)` — key trick
`Exists(field)` — «встречалось ли текущее значение в поле `field` в уже загруженных таблицах».
- Если `SaleID` уже в `Sales` (из свежей порции) — `Exists(SaleID) = true` → `NOT EXISTS` отсеет.
- Если `SaleID` только в историческом QVD — `NOT EXISTS = true` → возьмём его.

Результат: одна строка на `SaleID`, самая свежая.

### FILELIST-трюк для проверки существования файла
```qlik
LET vHistoricalExists = 0;
FOR EACH file IN FILELIST('$(vHistoricalQVD)')
    LET vHistoricalExists = 1;
NEXT
```
Если файла нет, `FILELIST` вернёт пустой список — цикл не выполнится ни разу.

Альтернативы:
- `IF Alt(FileSize('$(vHistoricalQVD)'), 0) > 0 THEN ...`
- `TRY / CATCH` вокруг `LOAD * FROM QVD FIRST 1;`

### Timestamp-парсинг
Для строгого сравнения дат/времени всё приводим через `Timestamp#(str, fmt)` → получаем числа → сравниваем. Иначе Qlik может сравнить как строки, что даст сюрпризы.

### Что делать с удалёнными записями?
Наш скрипт **не обрабатывает удаления**. Если в источнике `SaleID = S00001` исчезла — она останется в QVD навсегда.

Обработка удалений в incremental — отдельная задача:
1. Или источник даёт «журнал удалений» — грузишь из него и делаешь `WHERE NOT EXISTS()` в обратную сторону.
2. Или раз в неделю делаешь **полный сверчок**: реб грузишь всё, удаляя старый QVD.

### Инкрементальные варианты
- **Insert only** — источник только добавляет, нет ни обновлений, ни удалений (лог событий). Тогда WHERE `> vMaxID` или `> vMaxDate`.
- **Insert + Update** — наш случай.
- **Insert + Update + Delete** — плюс отдельный поток удалений.
- **Full snapshot** — периодически полное обновление, между ними — инкремент.

## Проверка (симулируем 3 дня)

### День 1
```qlik
SET vSourceFile = 'lib://DataFiles/incremental/sales_202401.csv';
```
Запусти. В логе `FIRST LOAD`. `Sales_History.qvd` = 200 строк.

### День 2
```qlik
SET vSourceFile = 'lib://DataFiles/incremental/sales_202402.csv';
```
Запусти. В логе:
- `Historical QVD exists: 1`
- `Max LastModified in history: 2024-01-XX ...`
- `INCREMENTAL LOAD`
- Из source прочитано ≈ 180 новых + 3 обновления.
- `Sales_History.qvd` = 380 строк.

Проверь: `SaleID` из January, обновлённые в Feb-файле — их `LastModified` = `2024-02-15 10:00:00`, а не оригинальный январский timestamp.

### День 3
```qlik
SET vSourceFile = 'lib://DataFiles/incremental/sales_202403.csv';
```
Запусти. `Sales_History.qvd` = 600 строк.

## Частые ошибки
- **Пропали строки** — забыл `CONCATENATE`. При инкрементальном запуске второй `LOAD` создал отдельную таблицу.
- **Дубли** — забыл `WHERE NOT EXISTS(SaleID)` при подгрузке исторического.
- **Timestamp не сравнивается** — не распарсил обе стороны через `Timestamp#()`. Строковое сравнение `'2024-01-15 12:00:00' > '2024-01-14 23:59:59'` работает случайно, но `'01-01-2024' > '31-12-2023'` — нет.
- **QVD не обновился** — забыл `STORE ... INTO ...` в конце. Или сохранил под другим именем.
- **Первый запуск загружает все 3 файла, а надо только 202401** — переменная `vSourceFile` жёстко указывает файл. В реальном пайплайне это управляется извне (планировщиком).
