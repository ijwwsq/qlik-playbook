# Решение 4.3 — Оптимизация модели и QVD

Это не «единственно верное» решение — это набор техник, применяемых по ситуации. Разберём каждую.

## 1. Убрать неиспользуемые поля

```qlik
// ❌ Плохо: LOAD *
Customers:
LOAD *
FROM [customers.qvd] (qvd);

// ✅ Хорошо: только нужные
Customers:
LOAD
    CustomerID,
    CustomerName,
    Segment,
    Region
FROM [customers.qvd] (qvd);
```

Как понять, что поле не используется:
- В **Insight Advisor → App overview** есть отчёт по неиспользуемым полям.
- Плагин **DataProfiler** (Qlik бесплатный) — статистика по каждому полю.
- Ручной аудит через `Sheets → Fields used`.

Каждое поле — это symbol table + index. Даже пустое поле стоит места.

## 2. Оптимизировать ключи

### AutoNumber
```qlik
Orders:
LOAD
    AutoNumber(OrderID, 'OrderKey') as %OrderKey,
    OrderID,   // оставляем для отображения при необходимости
    ...
FROM [...];

OrderItems:
LOAD
    AutoNumber(OrderID, 'OrderKey') as %OrderKey,
    OrderItemID,
    ...
FROM [...];

// Связывание идёт по %OrderKey — компактное число вместо строки 'ORD12345'
```

`AutoNumber(expr, 'namespace')` — генерирует последовательные числа (1, 2, 3...) для каждого уникального значения `expr`. Namespace нужен, если хочешь, чтобы одинаковые значения в разных таблицах получили один и тот же ID.

Плюсы:
- Числовой ключ = 4 байта на строку вместо 10+ для строки.
- Быстрее связи в модели.

Минусы:
- ID меняются при каждой перезагрузке. Не для экспорта, не для интеграции с другими системами.

### Hash-ключи для CompositeKey
```qlik
Sales:
LOAD
    Hash128(Region, YearMonth) as %LinkKey,
    ...
```
`Hash128` — 128-битный хэш, компактнее конкатенации при длинных значениях.

## 3. Разбить широкие таблицы

Плохо — «одна широкая витрина `SalesFlat` на 40 колонок»:
```qlik
SalesFlat:
LOAD
    OrderItemID, OrderID, CustomerID, CustomerName, CustomerEmail, CustomerPhone,
    CustomerAddress, CustomerNotes, ProductID, ProductName, ProductDescription,
    ProductSpecs, ..., Quantity, Amount, Discount, ...
```

Хорошо — тонкая fact + отдельные dimension таблицы:
```qlik
SalesFact:
LOAD OrderItemID, OrderID, CustomerID, ProductID, Quantity, Amount, Discount, ...;

Customers:
LOAD CustomerID, CustomerName, Segment, Region;   // основные атрибуты

CustomersDetails:
LOAD CustomerID, CustomerEmail, CustomerPhone, CustomerAddress, CustomerNotes;
// Подключается только к отдельному листу «Досье клиента»
```

## 4. Оптимизированная загрузка QVD

Правила (напомним из 2.5):
- ✅ `LOAD * FROM qvd;`
- ✅ `LOAD field1, field2 FROM qvd;` (без переименований и вычислений)
- ✅ `WHERE Exists(field)`, `WHERE field = 'x'`, `WHERE field IN ('a', 'b')`
- ❌ `LOAD field1 as fieldNew FROM qvd;` — переименование убивает оптимизацию
- ❌ `WHERE Year(date) = 2024` — функция от поля

Переноси все переименования и трансформации на transform-слой (при создании QVD), в presentation-слое делай только чистый `LOAD *`.

Как проверить: смотри лог перезагрузки — должно быть `(QVD optimized)`.

## 5. Partitioning больших QVD

```qlik
// При Transform — разбиваем по году
FOR EACH vYear IN 2022, 2023, 2024
    Temp:
    NOCONCATENATE
    LOAD * RESIDENT Sales WHERE Year = $(vYear);
    STORE Temp INTO [lib://qvd/sales_$(vYear).qvd] (qvd);
    DROP TABLE Temp;
NEXT

// При Load — читаем все или только нужные
FOR EACH vFile IN FILELIST('lib://qvd/sales_*.qvd')
    Sales:
    LOAD * FROM [$(vFile)] (qvd);
NEXT
```

Плюсы:
- Инкремент = обновление одного (последнего) QVD.
- Можно грузить только нужные периоды для конкретного приложения.
- Параллельная загрузка QVD-файлов (Qlik делает это внутри).

Минусы:
- Больше файлов = больше рутины.
- Надо продумать retention (когда удалять старые).

## 6. Symbol tables — самое узкое место

Каждое **уникальное** значение поля хранится один раз в symbol table. Индекс — маленький.

Проблема: 60M строк с полем `Comment`, каждый уникальный → 60M строк в symbol table.

Решения:
- **Не грузить `Comment`** в основную модель. Хранить в QVD, показывать по клику через on-demand app.
- **Разбить длинный текст**: например, тип комментария (перечисление, 5 значений) + свободный текст (грузить отдельно).
- **Сжать даты**: `Date` (10 байт) → `Num(Date)` (числовое представление, 8 байт).

### Пример: разложение timestamp
Не грузи как один timestamp `2024-01-15 12:34:56` (все 60M уникальных → symbol table на 60M). Разбей на:
- `Date` = 365 × 3 = 1095 уникальных.
- `Time` = ~86 400 уникальных (или округли до минут: 1440).

Итого symbol tables = 1095 + 1440 = 2 535 уникальных, вместо 60M. Экономия — на порядки.

## 7. Profiling

```qlik
LET vT0 = Now();
TRACE Starting Sales load;

Sales:
LOAD * FROM [sales.qvd] (qvd);

TRACE Sales loaded, elapsed: $(=Interval(Now() - $(vT0), 'mm:ss'));

// Проверка размеров
Metrics:
LOAD
    NoOfRows('Sales') as SalesRows,
    NoOfFields('Sales') as SalesFields
AutoGenerate 1;
```

- `Now()` — текущее время.
- `Interval(diff, 'mm:ss')` — форматирует разницу.
- `NoOfRows`, `NoOfFields` — метаинформация о таблице.

Тестовый прогон на подвыборке:
```qlik
LOAD FIRST 100000 * FROM [huge.qvd] (qvd);
```
`FIRST N` берёт первые N строк — удобно для дебага.

## Общая checklist оптимизации

- [ ] Нет `LOAD *` в presentation-слое, только явные поля.
- [ ] Ключи — числовые (через `AutoNumber` или `Hash*`).
- [ ] Все QVD-загрузки — `(QVD optimized)` в логе.
- [ ] Нет synthetic keys.
- [ ] Нет одиночных полей с >1M уникальных значений в фактовой таблице (кроме первичного ключа).
- [ ] Разбита timestamp = Date + Time.
- [ ] Большие фактовые QVD партиционированы.
- [ ] Есть инкрементальный load для больших таблиц.
- [ ] Скрипт оснащён `TRACE` для замера времени по этапам.

## Пример: экономия за счёт этих техник

| Приём | Экономия памяти | Экономия времени |
|-------|-----------------|------------------|
| Убрать 5 неиспользуемых полей из фактов | ~15% | ~10% |
| AutoNumber на ключах | ~5-10% | ~5% |
| Оптимизированная загрузка QVD | 0 | 50-100x на чтении |
| Timestamp → Date + Time | до 90% на этом поле | значительно |
| Разделить широкую фактовую | зависит | быстрее чарты |

## Частые ошибки при оптимизации
- **Убрали поле, которое используется в filter pane одного из листов** — сломается фильтр. Всегда сверяйся с master items и активными листами.
- **AutoNumber при инкременте** — числа перегенерируются на каждой загрузке. Если ты как-то ссылаешься на конкретный AutoNumber (например, из другой БД) — сломается. Используй только внутри одной перезагрузки.
- **Partitioning без CONCATENATE** — получишь 3 отдельных таблицы вместо одной, модель сломается.
- **`FIRST N` в проде** — оставил `LOAD FIRST 1000 *` после дебага. Проверяй перед деплоем.
