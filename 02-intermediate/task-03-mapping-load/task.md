# Задание 2.3 — MAPPING LOAD и ApplyMap

## Контекст
`JOIN` для справочника — тяжеловат: он материализует новую таблицу, размножает строки, если ключ не уникален. Для **обогащения** таблицы одним-двумя атрибутами из справочника есть более лёгкий инструмент — `MAPPING LOAD` + `ApplyMap()`.

## Задача
1. Загрузи `suppliers.csv` как **mapping-таблицу** `SupplierNameMap` (ProductID → SupplierName).

   Стоп. У нас в `suppliers.csv` ключ — `SupplierID`, не `ProductID`. Значит, `SupplierNameMap` должна маппить `SupplierID → SupplierName`, а потом при загрузке `Products` применяем его.

2. Аналогично сделай `CategoryNameMap`: `CategoryID → CategoryName` из `categories.csv`.

3. Загрузи `products.csv` в таблицу `Products` и добавь вычисляемые поля:
   - `SupplierName` — по `SupplierID` через `ApplyMap('SupplierNameMap', SupplierID, 'Неизвестный поставщик')`.
   - `CategoryName` — по `CategoryID` через `ApplyMap('CategoryNameMap', CategoryID, 'Без категории')`.

4. **Regional Mapping** — обогати `orders.csv`:
   - Создай mapping `CustomerRegionMap`: `CustomerID → Region` из `customers.csv`.
   - При загрузке `Orders` добавь поле `Region` через `ApplyMap`.

5. **Preceding LOAD** — покажи, что понимаешь его. Загрузи `products.csv` через два уровня LOAD: нижний читает файл и добавляет `SupplierName`, верхний берёт нижний как источник и добавляет флаг `IsExpensive = If(UnitPrice > 30000, 'Да', 'Нет')`.

## Что проверить
- `Products` содержит поля `SupplierName` и `CategoryName` — заполнены для всех 30 строк.
- `Orders` содержит поле `Region`.
- `Products` содержит поле `IsExpensive`.
- В **Data model viewer** маппинг-таблиц НЕТ (они удаляются после `Load data` автоматически).

## Подсказки
- Синтаксис маппинга:
  ```
  MapName:
  MAPPING LOAD KeyField, ValueField
  FROM [...] (...);
  ```
- Применение: `ApplyMap('MapName', SourceKey, DefaultIfNotFound)`.
- Маппинг может иметь только **2 столбца**: ключ и значение. Если нужно вернуть несколько полей — либо несколько маппингов, либо конкатенация значений через `KeepChar`/`SubField`.
- Preceding LOAD — это `LOAD ...; LOAD ... FROM [...];` записанные без `;` между ними, то есть один блок:
  ```
  LOAD Field1, Field2, Field1 + Field2 as Sum;
  LOAD ... FROM [...];
  ```
  Верхний берёт результат нижнего.
