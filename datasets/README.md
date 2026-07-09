# Датасеты

Все файлы — CSV с разделителем `;` и заголовком в первой строке. Кодировка UTF-8.

## Основные таблицы

| Файл | Описание | Ключ | Строк |
|------|----------|------|-------|
| `customers.csv` | Клиенты (B2B и B2C) | `CustomerID` | 25 |
| `products.csv` | Товары | `ProductID` | 30 |
| `categories.csv` | Категории товаров (двухуровневая иерархия) | `CategoryID` | 16 |
| `suppliers.csv` | Поставщики | `SupplierID` | 12 |
| `employees.csv` | Сотрудники отдела продаж | `EmployeeID` | 15 |
| `regions.csv` | Регионы РФ | `Region` | 8 |
| `orders.csv` | Шапки заказов | `OrderID` | ~600 |
| `order_items.csv` | Позиции заказов | `OrderItemID` | ~2100 |
| `exchange_rates.csv` | Курсы валют по месяцам | `Date`+`Currency` | 18 |

## Специальные датасеты

### `incremental/` — для incremental load
Три месячных файла продаж (`sales_202401.csv`, `sales_202402.csv`, `sales_202403.csv`).
В более поздних файлах есть **обновлённые** записи из предыдущих месяцев (тот же `SaleID`, новый `LastModified`) — это ключ для отработки паттерна incremental.

### `hierarchy/` — для задач с иерархиями
`org_structure.csv` — организационная структура: 4 уровня (Компания → Дирекция → Отдел → Группа) в виде parent-child.

### `generic/` — для Generic и Crosstab LOAD
- `product_attributes.csv` — таблица атрибутов в EAV-формате (ProductID, AttributeName, AttributeValue). Используется для Generic LOAD.
- `sales_crosstab.csv` — продажи по регионам, где кварталы разложены в колонки. Используется для Crosstable LOAD.

## Связи данных

```
customers.CustomerID  ─┐
                       ├─► orders.CustomerID
employees.EmployeeID ──┘
                        │
                        └─► order_items.OrderID
                             │
products.ProductID ──────────┘
                       │
categories.CategoryID ─┘
                       │
suppliers.SupplierID ──┘
```
