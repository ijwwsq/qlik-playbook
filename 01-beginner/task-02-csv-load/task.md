# Задание 1.2 — Загрузка из CSV-файла

## Контекст
INLINE годится для примеров, но реальные данные обычно приходят из файлов. Разберись с классической связкой `LOAD ... FROM ... (txt, delimiter is ';', embedded labels)`.

## Задача
1. Положи файл `datasets/customers.csv` в тот источник данных, откуда Qlik его сможет прочитать:
   - **Qlik Sense Desktop** → в папку `C:\Users\<user>\Documents\Qlik\Sense\Apps\` или подключай через `lib://` connection.
   - **Qlik Cloud** → загрузи файл в space, создай **Data connection** к нему.
2. Загрузи ВСЕ поля из `customers.csv` в таблицу `Customers`.
3. Отдельно загрузи `products.csv` в таблицу `Products`, но только поля `ProductID`, `ProductName`, `CategoryID`, `UnitPrice`.
4. Убедись, что:
   - `Customers` содержит 25 строк.
   - `Products` — 30 строк и в ней 4 колонки.
5. Открой **Data model viewer** и посмотри, как связались таблицы (по общему полю? какому?).

## Что проверить
- Разделитель `;` (точка с запятой), не запятая — иначе всё сольётся в одну колонку.
- В `products.csv` НЕТ поля, связывающего его с `customers.csv` напрямую. Это нормально — таблицы окажутся несвязанными до тех пор, пока не добавишь заказы.

## Подсказки
- Синтаксис в общем виде:
  ```
  TableName:
  LOAD Field1, Field2
  FROM [lib://Connection/path/file.csv]
  (txt, codepage is 65001, embedded labels, delimiter is ';', msq);
  ```
- `codepage is 65001` — UTF-8.
- `embedded labels` — первая строка файла содержит имена полей.
- `msq` — modern style quotes: строки в двойных кавычках допускают переводы строк внутри.
