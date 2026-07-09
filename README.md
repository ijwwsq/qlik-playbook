# Qlik Sense — курс от нуля до профи))

Курс из 21 задачи, разбитый на 4 уровня, с общими датасетами и структурой «задание → своё решение → сверить с эталоном».

Фокус — **скрипты загрузки** (extract / transform / модель данных). Визуализациям посвящено меньше времени, но они присутствуют почти в каждой задаче — без чарта загруженные данные не проверишь.

## Как проходить

1. Открой Qlik Sense — **Desktop** (Windows) или **Cloud** (браузер, есть бесплатный тариф).
2. Загрузи датасеты из папки `datasets/` в тот же space (Cloud) или в папку с приложениями (Desktop).
3. Иди по уровням снизу вверх. В каждой папке:
   - Читай `task.md` — там условие, требования, подсказки.
   - Сначала **сам** пиши скрипт.
   - Только потом открывай `solution.md` — там разбор с объяснением каждого приёма и типичных ошибок.
4. Ленивое решение — «прочитал решение и запустил» — работает плохо. Мышцы качаются, когда ты пишешь свой вариант, натыкаешься на ошибки и потом видишь, как надо было.

## Оглавление

### Уровень 1 — Начальный ([`01-beginner/`](./01-beginner/))
Базовый LOAD, работа с CSV, простые преобразования, первый дашборд.

| № | Задание |
|---|---------|
| 1.1 | [Первый LOAD (INLINE)](./01-beginner/task-01-inline-load/task.md) |
| 1.2 | [Загрузка из CSV-файла](./01-beginner/task-02-csv-load/task.md) |
| 1.3 | [Переименование полей и вычисляемые столбцы](./01-beginner/task-03-field-renaming/task.md) |
| 1.4 | [Фильтрация через WHERE](./01-beginner/task-04-where-filter/task.md) |
| 1.5 | [Агрегации в скрипте (GROUP BY)](./01-beginner/task-05-basic-aggregation/task.md) |
| 1.6 | [Первые визуализации](./01-beginner/task-06-basic-viz/task.md) |

### Уровень 2 — Средний ([`02-intermediate/`](./02-intermediate/))
JOIN, CONCATENATE, MAPPING, даты, QVD, базовый Set Analysis.

| № | Задание |
|---|---------|
| 2.1 | [JOIN (LEFT / INNER / OUTER)](./02-intermediate/task-01-joins/task.md) |
| 2.2 | [CONCATENATE](./02-intermediate/task-02-concatenate/task.md) |
| 2.3 | [MAPPING LOAD и ApplyMap](./02-intermediate/task-03-mapping-load/task.md) |
| 2.4 | [Функции работы с датами](./02-intermediate/task-04-date-functions/task.md) |
| 2.5 | [QVD-файлы](./02-intermediate/task-05-qvd-files/task.md) |
| 2.6 | [Базовый Set Analysis](./02-intermediate/task-06-set-analysis-basics/task.md) |

### Уровень 3 — Продвинутый ([`03-advanced/`](./03-advanced/))
Master calendar, link table, incremental load, section access, Aggr.

| № | Задание |
|---|---------|
| 3.1 | [Master Calendar](./03-advanced/task-01-master-calendar/task.md) |
| 3.2 | [Link Table (многофактовая модель)](./03-advanced/task-02-link-table/task.md) |
| 3.3 | [Incremental Load](./03-advanced/task-03-incremental-load/task.md) |
| 3.4 | [Section Access](./03-advanced/task-04-section-access/task.md) |
| 3.5 | [Aggr() и продвинутый Set Analysis](./03-advanced/task-05-aggr-advanced-setanalysis/task.md) |

### Уровень 4 — Экспертный ([`04-expert/`](./04-expert/))
Generic/Crosstab, иерархии, оптимизация, полноценный ETL-пайплайн.

| № | Задание |
|---|---------|
| 4.1 | [Generic LOAD и Crosstab LOAD](./04-expert/task-01-generic-crosstable/task.md) |
| 4.2 | [Hierarchy и HierarchyBelongsTo](./04-expert/task-02-hierarchy/task.md) |
| 4.3 | [Оптимизация модели и QVD](./04-expert/task-03-optimized-qvd/task.md) |
| 4.4 | [Полный ETL-пайплайн](./04-expert/task-04-etl-pipeline/task.md) |

## Датасеты

Все файлы — в папке [`datasets/`](./datasets/). См. подробное описание в [`datasets/README.md`](./datasets/README.md).

Кратко:
- `customers.csv` (25), `products.csv` (30), `orders.csv` (~600), `order_items.csv` (~2100).
- `categories.csv`, `suppliers.csv`, `employees.csv`, `regions.csv`, `exchange_rates.csv`.
- `incremental/` — три месячных файла для incremental load.
- `hierarchy/org_structure.csv` — иерархия организации.
- `generic/` — EAV-таблица атрибутов и крест-таблица продаж по регионам/кварталам.

Разделитель — `;`, кодировка UTF-8, первая строка — заголовки.

## Настройка окружения

### Qlik Sense Cloud (бесплатный тариф) — рекомендую
1. Регистрируйся на https://qlikcloud.com.
2. Создай space (по умолчанию — `Personal`).
3. В space **Data → Add data** → загрузи все CSV из `datasets/`.
4. Автоматически создастся data connection типа `DataFiles`.
5. В скриптах используй `lib://DataFiles/customers.csv` и т.п.
6. Для QVD-задач — создай отдельные folder-connections `qvd`, `logs`, `qvs` в space.

### Qlik Sense Desktop (Windows)
1. Скачай с https://www.qlik.com/us/trial/download-qlik-sense.
2. По умолчанию файлы кладутся в `Documents/Qlik/Sense/Apps/DataFiles/`.
3. В скриптах путь тот же: `lib://DataFiles/customers.csv`.

### Расширенная схема (для задачи 4.4)
Дополнительно создай folder-connections:
- `qvd` — для QVD-хранилища (папки `extract/`, `transform/`, `incremental/`)
- `logs` — для журналов ETL
- `qvs` — для include-файлов (`config.qvs`)

## План прохождения

Ориентировочные оценки:
- Beginner — 1-2 вечера.
- Intermediate — 3-4 вечера.
- Advanced — неделя.
- Expert — 1-2 недели с учётом сборки полного pipeline.

Итого: **2-4 недели**, если проходить не спеша, разбирая каждое решение и делая свои эксперименты поверх.

## Что дальше

После этого курса можно двигаться в сторону:
- **Server administration** (Qlik Sense Enterprise on Windows / Kubernetes).
- **Advanced NPrinting / Reporting** для расшаренных PDF/Excel-отчётов.
- **Automation & Talend** — интеграция с внешними API, DAG-пайплайны.
- **Qlik AutoML / Qlik Answers** — LLM-функциональность поверх ассоциативной модели.
- **Custom extensions** — свои визуализации на React/D3.

## Лицензия
Датасеты синтетические, полностью придуманные, не имеют отношения к реальным компаниям и людям. Используй как хочешь.
