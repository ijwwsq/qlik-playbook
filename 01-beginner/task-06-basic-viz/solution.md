# Решение 1.6 — Первые визуализации

## Скрипт загрузки

```qlik
Customers:
LOAD *
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

Products:
LOAD *
FROM [lib://DataFiles/products.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

Orders:
LOAD *
FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

OrderItems:
LOAD *
FROM [lib://DataFiles/order_items.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
```

После загрузки в **Data model viewer** увидишь:
- `Customers` — `CustomerID` → `Orders`
- `Orders` — `OrderID` → `OrderItems`
- `Products` — `ProductID` → `OrderItems`
- `Orders` — `EmployeeID` (нет `Employees`, оборвётся, если не загрузить его — но для этой задачи не критично).

## Визуализации

### 1. KPI-блок

Три KPI-объекта в одной строке.

**Общая выручка**
- Мера: `Sum(Quantity * UnitPrice)`
- Формат: Money, знаков после запятой = 0.

**Количество заказов**
- Мера: `Count(DISTINCT OrderID)`

**Уникальных клиентов**
- Мера: `Count(DISTINCT CustomerID)`

> `DISTINCT` внутри `Count()` обязателен: `OrderID` встречается в модели много раз (по числу позиций).

### 2. Bar chart — Топ-10 товаров

- **Измерение**: `ProductName`
- **Мера**: `Sum(Quantity * UnitPrice)` (можно назвать «Выручка»)
- **Свойства измерения → Limitation → Fixed number = 10**
- **Show others** = off (иначе появится столбец «Others»).
- **Sort** → по мере, по убыванию.

Альтернатива с горизонтальным баром: **Orientation → Horizontal** — лучше читается, когда названия длинные.

### 3. Line chart — Динамика по месяцам

- **Измерение**: создай выражение `MonthStart(OrderDate)` и залей в формат `Date(MonthStart(OrderDate), 'MMM YYYY')`.
- **Мера**: `Sum(Quantity * UnitPrice)`
- **Sort** → по измерению, по возрастанию (чтобы месяцы шли по порядку).
- Тип: **Line chart** или **Combo chart** (если хочешь добавить столбцы количества заказов).

### 4. Pie chart — По сегментам

- **Измерение**: `Segment`
- **Мера**: `Sum(Quantity * UnitPrice)`

Часто вместо пирога лучше **donut** (та же настройка, но пустой центр) или **treemap** для 3+ категорий. Пирог годится для 2–4 срезов.

### 5. Table — По регионам

- **Измерения**: `Region`
- **Меры**:
  - `Count(DISTINCT OrderID)` — Заказов
  - `Sum(Quantity * UnitPrice)` — Выручка
  - `Sum(Quantity * UnitPrice) / Count(DISTINCT OrderID)` — Средний чек
- Включи **Totals** внизу таблицы.

### 6. Filter pane

Один объект **Filter pane** со списком полей:
- Добавляй поля через `+` внутри объекта.
- Для года: сначала добавь в скрипт `Year(OrderDate) as Year` в таблицу `Orders`, потом фильтруй по `Year`.

## Ключевые концепции

### Ассоциативная модель (сердце Qlik)
Ты не пишешь JOIN между таблицами. Qlik сам связывает их по одинаково названным полям. Клик на любом значении → зелёные (выбрано), белые (доступны с учётом выбора), серые (недоступны).

Если поле должно быть в обеих таблицах, но не должно связывать — **переименовывай его при загрузке**. Классический пример: `CreatedDate` есть в `Orders` и `Customers`. Если оставить как есть — свяжется странно (заказ, созданный тогда же, когда зарегистрирован клиент). Переименуй: `CreatedDate as OrderCreatedDate` в одной таблице.

### Измерение vs Мера
- **Измерение** (Dimension) — по какому полю группируем (клиент, продукт, дата).
- **Мера** (Measure) — что считаем (сумма, количество, среднее).

Правило: всё внутри `Sum()`, `Count()`, `Avg()` и т.п. — мера. Всё остальное — измерение.

## Частые ошибки
- **Одинаковое значение во всех KPI, независимо от фильтров** — забыл, что мера считается по модели с учётом текущего выбора. Проверь, что не использовал `TOTAL` внутри `Sum()`.
- **Bar chart показывает все 30 товаров** — не установил `Fixed number = 10`. Или не отключил `Show others`.
- **Line chart прыгает** — не отсортировал по измерению.
- **`Count(OrderID)` возвращает 2100, а не 600** — забыл `DISTINCT`. `OrderID` дублируется в `OrderItems` по строке на каждую позицию.
