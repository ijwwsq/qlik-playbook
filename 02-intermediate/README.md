# Уровень 2 — Средний

Здесь разбираются реальные приёмы: явные операции с таблицами (JOIN / CONCATENATE), справочники через MAPPING, работа с датами, QVD как формат хранения, и первый заход в Set Analysis.

## Задания

| № | Тема | Папка |
|---|------|-------|
| 1 | LEFT / INNER / OUTER JOIN | `task-01-joins/` |
| 2 | CONCATENATE — вертикальное объединение | `task-02-concatenate/` |
| 3 | MAPPING LOAD + ApplyMap | `task-03-mapping-load/` |
| 4 | Функции работы с датами | `task-04-date-functions/` |
| 5 | QVD-файлы — создание и оптимизированная загрузка | `task-05-qvd-files/` |
| 6 | Базовый Set Analysis | `task-06-set-analysis-basics/` |

## Что должно быть в голове после уровня 2
- Когда JOIN, когда CONCATENATE, когда MAPPING — и почему нельзя всё делать через JOIN.
- Что такое **preceding LOAD** и зачем он.
- QVD — «нативный» формат Qlik, оптимизированная загрузка и почему это важно.
- Синтаксис Set Analysis: `Sum({<Year={2024}>} Amount)` и когда он полезнее фильтра.
