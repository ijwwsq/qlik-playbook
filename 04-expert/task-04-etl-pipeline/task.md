# Задание 4.4 — Полный ETL-пайплайн

## Контекст
Финальное задание. Ты собираешь всё, что узнал, в один production-style пайплайн:
1. **Extract** — тянет данные из источников, сохраняет «сырые» QVD.
2. **Transform** — применяет бизнес-логику, строит витрины, сохраняет обогащённые QVD.
3. **Load** (Presentation) — читает готовые QVD, никаких трансформаций, только чарты.

Пайплайн должен:
- Работать инкрементально.
- Обрабатывать ошибки.
- Логировать метрики (число строк, время выполнения).
- Быть перезапускаемым с любого шага.
- Использовать переменные и include-файлы для конфигурации.

## Задача

### Часть 1 — Extract-приложение `01_Extract`
- Загружает `customers.csv`, `products.csv`, `orders.csv`, `order_items.csv` из основной папки.
- Инкрементально загружает `sales_YYYYMM.csv` из `datasets/incremental/`.
- Сохраняет в `qvd/extract/`.
- Пишет лог в `logs/extract_YYYYMMDD.qvd` со строками: `Timestamp`, `TableName`, `RowsLoaded`, `DurationSeconds`, `Status`.

### Часть 2 — Transform-приложение `02_Transform`
- Читает из `qvd/extract/`.
- Строит:
  - `Sales_Fact.qvd` — денормализованная витрина (позиция + заказ + клиент).
  - `MasterCalendar.qvd`.
  - `Customer_Dim.qvd`, `Product_Dim.qvd`.
  - Агрегат `Monthly_Regional_Sales.qvd`.
- Пишет лог в `logs/transform_YYYYMMDD.qvd`.

### Часть 3 — Presentation-приложение `03_SalesReport`
- Только `LOAD * FROM qvd` — никаких трансформаций.
- Все QVD-загрузки оптимизированы.
- Собран дашборд с KPI, top-N, MoM, YoY.

### Часть 4 — Конфигурация
Вынеси в отдельный include-файл `config.qvs`:
- Пути к data sources.
- Пути к QVD.
- Даты границы (для тестирования на подмножестве).
- Флаг `vDebugMode = 1/0` — если 1, добавляются TRACE-логи.

Подключение include:
```qlik
$(Include=lib://qvs/config.qvs);
```

### Часть 5 — Reload chain
В Qlik Cloud приложения запускаются последовательно через **Automation** или **Reload chain**.

Опиши в `pipeline-schedule.md`:
- Порядок запуска: `01_Extract → 02_Transform → 03_SalesReport`.
- Расписание: `01_Extract` — каждый час; `02_Transform` — раз в 4 часа; `03_SalesReport` — по завершении Transform.
- Что делать при падении на каждом этапе (ретрай, алерт, откат).

## Что сдать
Один документ `pipeline-plan.md` с:
1. Диаграммой пайплайна (ASCII-арт).
2. Полными скриптами трёх приложений.
3. Содержимым `config.qvs`.
4. Расписанием и стратегией обработки ошибок.

## Подсказки

### Обработка ошибок
```qlik
SET ErrorMode = 0;   // не падать, продолжать

Try:
LOAD * FROM [suspicious.csv] (...);

IF ScriptError <> 0 THEN
    TRACE Error loading file: $(ScriptErrorMessage);
    // Отправить алерт (в Qlik Cloud — через Automation)
    EXIT SCRIPT;   // либо продолжить дальше
END IF

SET ErrorMode = 1;   // вернуть fail-fast режим
```

### Логирование
```qlik
Logs:
LOAD * INLINE [Timestamp, TableName, RowsLoaded, DurationSeconds, Status];

// В процессе — накидываем строки:
CONCATENATE (Logs)
LOAD
    Now() as Timestamp,
    'Customers' as TableName,
    $(vRowsLoaded) as RowsLoaded,
    $(vElapsed) as DurationSeconds,
    'OK' as Status
AutoGenerate 1;

// В конце
STORE Logs INTO [lib://logs/extract_$(=Date(Today(),'YYYYMMDD')).qvd] (qvd);
```

### Reload chain
- Qlik Cloud → **Automations** → создай automation, шаги: reload app 1 → wait success → reload app 2 → ...
- Или **Automate hub** для более сложных сценариев.
- Плюс — можно вызывать через API + внешний планировщик (Airflow).
