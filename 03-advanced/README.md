# Уровень 3 — Продвинутый

Здесь ты работаешь как настоящий Qlik-разработчик: строишь master calendar, разбираешься с многофактовой моделью, делаешь incremental load, настраиваешь безопасность через Section Access, используешь `Aggr()` и продвинутый Set Analysis.

## Задания

| № | Тема | Папка |
|---|------|-------|
| 1 | Master Calendar (полноценный календарь) | `task-01-master-calendar/` |
| 2 | Link Table — модель с несколькими фактами | `task-02-link-table/` |
| 3 | Incremental Load — реальный ETL-паттерн | `task-03-incremental-load/` |
| 4 | Section Access — row-level security | `task-04-section-access/` |
| 5 | Aggr() и продвинутый Set Analysis | `task-05-aggr-advanced-setanalysis/` |

## Что должно быть в голове после уровня 3
- Master calendar — это отдельная таблица дат, к которой цепляются все факты.
- Разница между звездой, снежинкой, link table.
- Incremental load — «отгрузи только новое и обновлённое, старое возьми из QVD».
- Section Access — фильтрация строк на этапе загрузки в зависимости от пользователя.
- `Aggr()` — динамическое агрегирование в измерении. Второй уровень группировки.
