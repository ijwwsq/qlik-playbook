# Решение 1.4 — Фильтрация через WHERE

## Скрипт

```qlik
ActiveCustomers:
LOAD *
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq)
WHERE IsActive = 1;

RecentOrders:
LOAD *
FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq)
WHERE OrderDate >= MakeDate(2024, 1, 1);

PremiumProducts:
LOAD *
FROM [lib://DataFiles/products.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq)
WHERE UnitPrice >= 50000;
```

## Разбор

### `WHERE` фильтрует строки на этапе загрузки
После фильтрации в модели останутся только прошедшие условие строки. Это отличается от фильтра в чарте: там данные все загружены, а фильтр применяется в момент отрисовки.

Плюс скриптового фильтра — размер модели и скорость. Минус — данные, отфильтрованные `WHERE`, уже недоступны нигде в приложении.

### Даты в `WHERE`
Строка в CSV `2024-01-15` — это текст. Qlik пытается автоматически распознать в ней дату, если сталкивается со сравнением. Три надёжных варианта:

1. **`MakeDate(y, m, d)`** — самый чистый:
   ```qlik
   WHERE OrderDate >= MakeDate(2024, 1, 1)
   ```
2. **`Date#('2024-01-01', 'YYYY-MM-DD')`** — явный парсинг строки:
   ```qlik
   WHERE OrderDate >= Date#('2024-01-01', 'YYYY-MM-DD')
   ```
3. **Функция от поля**:
   ```qlik
   WHERE Year(OrderDate) = 2024
   ```
   Работает всегда, но каждая строка обрабатывается функцией → медленнее. На 600 строках разницы нет, на 60 млн — есть.

### Составные условия
`AND`, `OR`, скобки — как в SQL:
```qlik
WHERE UnitPrice >= 50000 AND CategoryID IN ('CAT02', 'CAT03')
```

### `IN` и `NOT IN`
Удобно для перечислений:
```qlik
WHERE CategoryID IN ('CAT02', 'CAT03', 'CAT05')
WHERE Segment NOT IN ('Enterprise')
```

### `WHERE EXISTS(...)` — фильтр по значению другой таблицы
Один из мощнейших приёмов. Например, «загрузи только те заказы, для которых уже есть клиент в таблице `ActiveCustomers`»:
```qlik
LOAD *
FROM [orders.csv] (...)
WHERE Exists(CustomerID);
```
`Exists(fieldName)` проверяет, встречалось ли текущее значение `CustomerID` в уже загруженных таблицах. Классика для фильтрации фактов по актуальной справочной таблице.

## Проверка
- `ActiveCustomers` — 23 строки (2 неактивных клиента отсеяно).
- `RecentOrders` — ~200 строк (заказы 2024 года).
- `PremiumProducts` — 9-11 строк (ноутбуки, дорогие смартфоны, крупная техника).

## Частые ошибки
- **`WHERE Year(OrderDate) = 2024` не работает** — Qlik не распознал дату. Добавь явный парсинг: `WHERE Year(Date#(OrderDate, 'YYYY-MM-DD')) = 2024`.
- **`WHERE` до `FROM`** — синтаксическая ошибка. Порядок всегда: `LOAD ... FROM ... (format) WHERE ...;`.
- **Строковое сравнение с числом** — `WHERE Segment = Enterprise` (без кавычек) сравнивает поле `Segment` с полем `Enterprise` (которого нет). Строки — в одинарные кавычки.
