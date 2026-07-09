# Задание 4.1 — Generic LOAD и Crosstab LOAD

## Контекст
Два спецоператора для «нестандартных» форматов данных:
- **Generic LOAD** превращает EAV-формат (Entity-Attribute-Value: сущность, имя атрибута, значение) в нормальный набор колонок.
- **Crosstab LOAD** превращает крест-таблицу (много колонок-периодов) в «длинный» формат.

Это классические задачи разложения экспорта из ERP, Excel-выгрузок и подобного.

## Часть 1 — Generic LOAD

Файл `datasets/generic/product_attributes.csv`:
```
ProductID;AttributeName;AttributeValue
P0001;Экран;6.7 дюймов
P0001;Память;256 ГБ
P0001;Цвет;Черный
P0001;Вес;198 г
P0002;Экран;6.1 дюймов
...
```

### Задача
1. Загрузи этот файл через `GENERIC LOAD`. Результат должен быть **набор таблиц**, по одной на каждое уникальное значение `AttributeName`, каждая — с колонками `ProductID` и `<AttributeName>`.
2. Собери всё в одну таблицу `ProductAttributesWide` через последовательные JOIN на `ProductID`.
3. Итог: одна широкая таблица с полями `ProductID`, `Экран`, `Память`, `Цвет`, `Вес`, `ОЗУ`, `Процессор`, `Объем`, `Класс энергопотребления`, `Гарантия`, `Размер`, `Материал`, `Пол`.

## Часть 2 — Crosstab LOAD

Файл `datasets/generic/sales_crosstab.csv`:
```
Region;2022-Q1;2022-Q2;...;2024-Q2
Центральный;4520000;5140000;...
Северо-Западный;2380000;...
```

### Задача
1. Загрузи в «длинный» формат через `CROSSTABLE LOAD`.
2. Результат: таблица с колонками `Region`, `Period`, `Amount`.
3. Ожидается 7 регионов × 10 периодов = 70 строк.
4. Дополнительно: раздели `Period` на `Year` и `Quarter` (используй `SubField()`).

## Что проверить
- Generic: в модели появились временные таблицы вида `ProductAttributes.Экран`, `ProductAttributes.Память`, ... — их надо потом сджойнить в `ProductAttributesWide`.
- Crosstab: 70 строк, поля `Region`, `Period`, `Amount`, `Year`, `Quarter`.

## Подсказки

### Generic
```qlik
GENERIC LOAD ProductID, AttributeName, AttributeValue FROM [file.csv] (...);
```
Qlik сам создаст по таблице на каждое уникальное значение `AttributeName`, каждая с полями `ProductID` (ключ) и второй колонкой, названной по значению `AttributeName`.

Чтобы собрать всё в одну — цикл по названиям таблиц (после Generic).

### Crosstable
```qlik
CROSSTABLE (PeriodField, ValueField, NrOfQualifierFields)
LOAD * FROM [file.csv] (...);
```
- `NrOfQualifierFields` — сколько первых столбцов оставить «как есть» (в нашем случае 1 — `Region`).
- Остальные колонки станут парой `PeriodField × ValueField`.
