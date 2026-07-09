# Задание 2.5 — QVD-файлы

## Контекст
QVD (**Q**lik**V**iew **D**ata) — нативный бинарный формат Qlik. Читается в 10-100 раз быстрее CSV, потому что Qlik использует **оптимизированную загрузку**: не парсит текст, а сразу подгружает уже проиндексированные значения.

Классическая архитектура ETL в Qlik: **Extract → Transform → Load**, где на каждом шаге лежит свой QVD-слой.

## Задача

### Шаг 1 — Extract
Создай приложение `Extract_Orders`, которое:
1. Читает `customers.csv`, `products.csv`, `orders.csv`, `order_items.csv`.
2. Сохраняет каждую таблицу в QVD в папку `qvd/extract/`:
   - `Customers.qvd`
   - `Products.qvd`
   - `Orders.qvd`
   - `OrderItems.qvd`

### Шаг 2 — Transform
Создай приложение `Transform_Sales`, которое:
1. Читает `qvd/extract/*.qvd`.
2. Делает следующие преобразования:
   - Обогащает `Orders` полем `Region` через маппинг из `Customers`.
   - Считает `LineAmount = Quantity * UnitPrice` в `OrderItems`.
   - Строит агрегат `MonthlyRevenue`: `YearMonth`, `Region`, `SalesAmount`, `OrdersCount`.
3. Сохраняет результаты в `qvd/transform/`:
   - `Orders_Enriched.qvd`
   - `OrderItems_Enriched.qvd`
   - `MonthlyRevenue.qvd`

### Шаг 3 — Load
Создай приложение `App_SalesReport`, которое:
1. Читает **только** QVD из `qvd/transform/` + справочники из `qvd/extract/`.
2. Проверь, что загрузка **оптимизирована** — в логе должно быть `(QVD optimized)`.
3. Собери один KPI: общая выручка через `MonthlyRevenue`.

### Шаг 4 — Оптимизированная vs неоптимизированная
Продемонстрируй разницу:
1. Загрузка `Customers.qvd` без каких-либо преобразований — оптимизированная.
2. Загрузка с `WHERE Region = 'Центральный'` — **всё ещё оптимизированная** (простой `WHERE Exists()`/`Match()`/сравнение поля с константой не ломает оптимизацию).
3. Загрузка с `WHERE Year(RegistrationDate) = 2020` — **не оптимизированная** (функция от поля).

## Что проверить
- В папке `qvd/extract/` — 4 файла.
- В `qvd/transform/` — 3 файла.
- В приложении `App_SalesReport` в логе для каждого `LOAD FROM ...qvd` есть пометка «(QVD optimized)» либо, наоборот, её нет.

## Подсказки
- Синтаксис сохранения: `STORE TableName INTO [lib://qvd/extract/file.qvd] (qvd);`
- Синтаксис чтения: `LOAD * FROM [lib://qvd/extract/file.qvd] (qvd);`
- Оптимизированная загрузка требует: (1) `LOAD * FROM qvd;` или простое перечисление полей БЕЗ преобразований, (2) `WHERE` — только `Exists()`, `Not Exists()` или сравнение с константой по одному полю.
- Функции, вычисляемые поля, JOIN, GROUP BY в момент чтения QVD → оптимизация теряется.
- Лог виден после `Load data` в **Data load editor → Progress**.
