# Уровень 4 — Экспертный

Здесь — вещи, которые не встретить в туториалах: Generic LOAD, Crosstab, работа с иерархиями, оптимизация модели и построение полноценного трёхслойного ETL-пайплайна.

## Задания

| № | Тема | Папка |
|---|------|-------|
| 1 | Generic LOAD + Crosstab LOAD | `task-01-generic-crosstable/` |
| 2 | Hierarchy и HierarchyBelongsTo | `task-02-hierarchy/` |
| 3 | Оптимизация QVD и большой модели | `task-03-optimized-qvd/` |
| 4 | Полный ETL-пайплайн: Extract → Transform → Load + reload chain | `task-04-etl-pipeline/` |

## Что должно быть в голове после уровня 4
- Как разложить EAV-таблицу или крест-таблицу в удобный для BI вид.
- Как работать с многоуровневыми иерархиями (drill-down, roll-up).
- Как заставить большую модель летать: partitioning, key optimization, dedup, dropping unused fields.
- Как проектировать многослойный пайплайн, чтобы через год его можно было поддерживать.
