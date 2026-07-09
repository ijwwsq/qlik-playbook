# Решение 3.4 — Section Access

## Скрипт

```qlik
SET DateFormat='YYYY-MM-DD';

// ==============================
// SECTION ACCESS — таблица прав
// ==============================
SECTION ACCESS;

AccessTable:
LOAD * INLINE [
    ACCESS, USEREMAIL, REGION
    ADMIN, admin@company.ru,
    ADMIN, boss@company.ru,
    ADMIN, ijwwsq@icloud.com,           //  ⬅ ВСЕГДА добавь себя!
    USER,  manager.center@company.ru,   Центральный
    USER,  manager.ural@company.ru,     Уральский
    USER,  manager.siberia@company.ru,  Сибирский
    USER,  manager.south@company.ru,    Южный
    USER,  manager.south@company.ru,    Северо-Кавказский
];

SECTION APPLICATION;
// ==============================

Customers:
LOAD
    CustomerID,
    CustomerName,
    Segment,
    Upper(Region) as REGION,   // связка с SECTION ACCESS — case-sensitive UPPER
    Region as RegionName       // для отображения оставляем как есть
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

Orders:
LOAD
    OrderID,
    Date#(OrderDate, 'YYYY-MM-DD') as OrderDate,
    CustomerID,
    EmployeeID,
    Status,
    SalesChannel,
    PaymentMethod
FROM [lib://DataFiles/orders.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

OrderItems:
LOAD
    OrderItemID,
    OrderID,
    ProductID,
    Quantity,
    UnitPrice,
    Quantity * UnitPrice as LineAmount
FROM [lib://DataFiles/order_items.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

Products:
LOAD *
FROM [lib://DataFiles/products.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
```

Но! Значения в CSV — на кириллице (`Уральский`, `Центральный`). А в `SECTION ACCESS INLINE` — тоже кириллица. Они должны совпадать после `Upper()`. Проверь, что в обеих сторонах — одинаковая кодировка. При сомнении используй код региона (лат.), не кириллицу.

### Улучшенная версия — через код региона

```qlik
SECTION ACCESS;
LOAD * INLINE [
    ACCESS, USEREMAIL, REGIONCODE
    ADMIN, admin@company.ru,
    ADMIN, ijwwsq@icloud.com,
    USER,  manager.center@company.ru,   CFO
    USER,  manager.ural@company.ru,     UFO
    USER,  manager.siberia@company.ru,  SFO
    USER,  manager.south@company.ru,    YFO
    USER,  manager.south@company.ru,    SKFO
];

SECTION APPLICATION;

// Маппинг регион → код
RegionCodeMap:
MAPPING LOAD Region, RegionCode
FROM [lib://DataFiles/regions.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

Customers:
LOAD
    CustomerID,
    CustomerName,
    Segment,
    Region as RegionName,
    Upper(ApplyMap('RegionCodeMap', Region, 'UNKNOWN')) as REGIONCODE
FROM [lib://DataFiles/customers.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);

// далее — обычная загрузка Orders, OrderItems, Products
```

Это надёжнее: код региона (ASCII) не зависит от кодировки.

## Разбор

### Как работает связка
- Section Access и обычная модель связываются по **общим ИМЕНАМ полей в UPPERCASE**.
- В нашем случае связка идёт по полю `REGION` (или `REGIONCODE`).
- Для текущего пользователя Qlik находит соответствующие строки в `AccessTable` → набор его регионов → это становится «принудительным фильтром» на модель.
- Дальше ассоциативная модель: фильтр по `REGION` распространяется через `Customers` на `Orders` и `OrderItems`.

### Обязательные поля Section Access
- `ACCESS` — `ADMIN` (полный доступ, игнорирует фильтры) или `USER` (обычный, фильтруется).
- Один из: `USERID`, `NTNAME`, `USEREMAIL`, `GROUP`. В Qlik Cloud обычно `USEREMAIL` (или `USERID = subject claim`).
- Плюс любые поля фильтрации: `REGION`, `COUNTRY`, `DEPARTMENT` — по одному на измерение.

### Пустое значение = «все»
Для админа:
```
ADMIN, admin@company.ru,
```
Пустой `REGION` означает «нет фильтра». Такой пользователь видит всё.

Для USER — пустой `REGION` тоже даст «все регионы», что плохо. Правильно: USER всегда должен иметь хотя бы одну строку с непустым фильтром.

### Несколько регионов на пользователя
Просто пишешь несколько строк:
```
USER, manager.south@company.ru, Южный
USER, manager.south@company.ru, Северо-Кавказский
```
Qlik сделает `OR` — пользователь увидит все свои строки.

### Проверка — Section Access simulator
В **Data load editor** → верхнее меню → `Debug` → `Simulate` (или через **App overview** → Reload dialog).

Или проще: залогинься под нужным пользователем.

### `Upper()` — обязательно
Section Access внутренне сравнивает значения в UPPER CASE. Если в модели у тебя `Уральский` (mixed case), а в Section Access `УРАЛЬСКИЙ` — не совпадёт. Решение — принудительный `Upper()` при загрузке.

### Секретность полей
Иногда даже название региона хочешь скрыть от пользователя. Есть трюк с **hidden fields**:
```qlik
SECTION ACCESS;
LOAD * INLINE [
    ACCESS, USEREMAIL, %REDUCTION
    ...
];
```
Поле с `%` — Qlik скрывает его из UI. Пользователь ничем не догадается, по чему фильтруется.

## Проверка

1. Открой приложение как `admin@company.ru` (или добавь свой email в ADMIN).
2. `Count(DISTINCT OrderID)` = ~600.
3. Смоделируй `manager.ural@company.ru`.
4. Обнови приложение — `Count(DISTINCT OrderID)` = сильно меньше (только уральские заказы).
5. В `Customers` доступны только уральские клиенты.

## ⚠️ Опасности Section Access

### Ты можешь заблокировать сам себя
Если в Section Access **нет** ни одной строки с твоим email/USERID и режимом `ADMIN` — после перезагрузки ты не сможешь открыть приложение. **Всегда добавь себя первым**.

Спасательный круг: в Qlik Cloud есть возможность удалить section access через админку. В Desktop — редактируешь `.qvf` файл вручную. В обоих случаях — это боль.

### Case sensitivity
`Урал` ≠ `урал` ≠ `УРАЛ`. При Section Access все сравнения — в UPPER. Приводи явно.

### Numbers vs strings
`REGIONCODE = 5` (число) не равен `REGIONCODE = '5'` (строка). Приводи к тексту через `Text()` в обеих сторонах.

## Частые ошибки
- **Пользователь не видит ничего** — Section Access строка есть, но фильтр не совпал ни с одной строкой в модели. Проверь UPPER и точное значение.
- **`ADMIN` видит только один регион** — забыл оставить `REGION` пустым для админа.
- **Открывается пустое приложение** — забыл добавить себя. Быстро войди через admin console и удали Section Access.
- **Пользователь видит все данные, а должен только свои** — забыл `SECTION APPLICATION;` перед основной моделью. Без этого весь скрипт считается частью Section Access.
