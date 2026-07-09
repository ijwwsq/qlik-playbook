# Задание 2.1 — JOIN (LEFT / INNER / OUTER)

## Контекст
Ассоциативная модель Qlik автоматически связывает таблицы по одинаковым именам полей. Но иногда нужна явная операция, чтобы **склеить данные горизонтально** — например, обогатить заказы данными о клиентах и разложить всё в одну плоскую таблицу.

## Задача
Собери **одну денормализованную таблицу** `SalesFlat`, в которой для каждой позиции заказа известно:

- `OrderItemID`, `OrderID`, `ProductID`, `Quantity`, `UnitPrice`, `LineAmount`
- `OrderDate`, `CustomerID`, `EmployeeID`, `Status`
- `CustomerName`, `Segment`, `Region`
- `ProductName`, `CategoryID`

Также сделай **отдельную** таблицу `ActiveOrderItems` — позиции заказов только тех клиентов, у которых `IsActive = 1`, через `INNER JOIN`.

## Датасеты
- `datasets/customers.csv`
- `datasets/orders.csv`
- `datasets/order_items.csv`
- `datasets/products.csv`

## Что проверить
- `SalesFlat` содержит ~2100 строк (по числу позиций заказов).
- В `SalesFlat` НЕТ строк с пустыми `CustomerName` (значит, все заказы прилинковались к клиентам).
- `ActiveOrderItems` меньше `SalesFlat` — исключены позиции заказов неактивных клиентов.
- В **Data model viewer** должна остаться одна таблица `SalesFlat`, никаких лишних артефактов от промежуточных загрузок.

## Подсказки
- Синтаксис в Qlik:
  ```
  LEFT JOIN (TargetTable)
  LOAD ...
  FROM [...];
  ```
- Тип JOIN пишется **перед** словом `JOIN`: `LEFT JOIN`, `INNER JOIN`, `OUTER JOIN` (last = full outer).
- Без `LEFT/INNER/OUTER` слово `JOIN` = OUTER JOIN.
- В скобках указывается **имя целевой таблицы** — куда прилипают данные. Если скобки опустить, Qlik сам ищет таблицу с общими именами полей.
- Ключ JOIN — все общие поля между исходной и целевой таблицей. Хочешь ограничить — переименуй лишние поля через `as`.
- Промежуточные таблицы можно удалить через `DROP TABLE`.
