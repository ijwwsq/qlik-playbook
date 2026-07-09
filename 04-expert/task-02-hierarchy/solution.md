# Решение 4.2 — Иерархии

## Часть 1 — HIERARCHY

```qlik
OrgHierarchy:
HIERARCHY (
    NodeID,
    ParentNodeID,
    NodeName,
    ,             // ParentSource — не используем
    NodeName,     // PathName — путь будет по именам узлов
    '/',          // разделитель
    Depth         // имя поля глубины
)
LOAD
    NodeID,
    NodeName,
    ParentNodeID,
    NodeType
FROM [lib://DataFiles/hierarchy/org_structure.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
```

После загрузки в таблице `OrgHierarchy` появятся дополнительные поля:
- `NodeName1`, `NodeName2`, `NodeName3`, `NodeName4` — имена узлов по уровням.
- `NodeName` — теперь содержит **путь** от корня (например, `Компания/Дирекция по продажам/Отдел продаж Центр/Группа B2B Москва`).
- `Depth` — глубина.

Немного странно, что `NodeName` теперь означает путь. Если это мешает — переименуй поля:

```qlik
OrgHierarchyClean:
LOAD
    NodeID,
    NodeType,
    NodeName1 as Level1,
    NodeName2 as Level2,
    NodeName3 as Level3,
    NodeName4 as Level4,
    NodeName  as Path,
    Depth,
    // Восстанавливаем исходное имя узла — берём последний сегмент пути
    SubField(NodeName, '/', -1) as OriginalName
RESIDENT OrgHierarchy;

DROP TABLE OrgHierarchy;
RENAME TABLE OrgHierarchyClean TO OrgHierarchy;
```

## Часть 2 — HIERARCHYBELONGSTO

```qlik
OrgBridge:
HIERARCHYBELONGSTO (
    NodeID,
    ParentNodeID,
    NodeName,
    AncestorID,
    AncestorName,
    DepthDifference
)
LOAD
    NodeID,
    ParentNodeID,
    NodeName
FROM [lib://DataFiles/hierarchy/org_structure.csv]
(txt, codepage is 65001, embedded labels, delimiter is ';', msq);
```

Итог — bridge-таблица с полями:
- `NodeID` — исходный узел.
- `AncestorID` — предок (может быть равен `NodeID` — сам себе предок с глубиной 0).
- `AncestorName` — имя предка.
- `DepthDifference` — расстояние от узла до предка.

Для листа `NodeID=8` (Группа B2B Москва) получишь 4 строки:
| NodeID | AncestorID | AncestorName | DepthDifference |
|--------|-----------|--------------|-----------------|
| 8 | 8 | Группа B2B Москва | 0 |
| 8 | 5 | Отдел продаж Центр | 1 |
| 8 | 2 | Дирекция по продажам | 2 |
| 8 | 1 | Компания ТОРГ+ | 3 |

## Часть 3 — Drill-down

### Master item «Организация» → Drill-down
В **Assets panel → Master items → Dimensions → Create new** → выбери **Drill-down** и добавь поля в порядке:
1. `Level1`
2. `Level2`
3. `Level3`
4. `Level4`

В чарте используешь это измерение — Qlik сам покажет верхний уровень, при клике раскроет следующий.

### Treemap
- Измерение — либо drill-down, либо все 4 `Level*` подряд.
- Мера — `Sum(SalesAmount)` (если есть факт продаж по узлу).

## Разбор

### HIERARCHY — параметры
```
HIERARCHY (
    NodeID,          // 1. Ключ узла (обязательный)
    ParentID,        // 2. Ключ родителя (обязательный)
    NodeName,        // 3. Имя, которое пойдёт в NodeNameN
    ParentSource,    // 4. Для мульти-иерархий (обычно пусто)
    PathName,        // 5. Куда сложить путь
    PathDelimiter,   // 6. Разделитель пути
    Depth            // 7. Имя поля глубины
)
```

Параметры 4-7 — опциональные, но полезные.

### HIERARCHY vs HIERARCHYBELONGSTO
| HIERARCHY | HIERARCHYBELONGSTO |
|-----------|-------------------|
| «Разложить дерево в уровни» | «Развернуть отношения предок-потомок» |
| Одна строка на узел | N строк на узел (по числу предков) |
| Годится для drill-down | Годится для фильтра «под этим узлом» |
| Level1, Level2, ... | AncestorID, DepthDifference |

Часто используют **обе** одновременно: HIERARCHY для навигации, HIERARCHYBELONGSTO для агрегатов «в поддереве».

### Использование HIERARCHYBELONGSTO для фильтра
Пример: пользователь выбрал `AncestorName = 'Дирекция по продажам'` в фильтре. Bridge-таблица связывает `Ancestor` с `NodeID`. Через `NodeID` → факт (например, продажи узла). Результат: сумма по всем узлам под Дирекцией.

Если бы не было bridge, пришлось бы писать `Sum({<Level1={'Дирекция'}> + <Level2={'Дирекция'}> + <Level3={'Дирекция'}>} ...)` — костыль.

### Ограничения
- `HIERARCHY` создаёт **фиксированное** число уровней — по максимальной глубине.
- Если структура позже изменится (появится 5-й уровень), скрипт пересчитается автоматически, но чарты с явным `Level4` могут сломаться. Используй master dimensions.
- Циклическая иерархия (A → B → A) — Qlik выдаст ошибку.

## Проверка
- `OrgHierarchy` — 20 строк, поля `NodeID`, `NodeType`, `Level1..Level4`, `Path`, `Depth`.
- `OrgBridge` — больше строк (по сумме предков). Для 20 узлов с максимальной глубиной 4 — ~50 строк.
- В drill-down chart: клик на «Дирекция по продажам» — раскрывается 3 отдела, потом группы.

## Частые ошибки
- **`Level4` пустой у половины узлов** — они дерева на 3 уровня. Это норма, не баг.
- **Циклический граф** — Qlik ругнётся `Circular hierarchy`. Проверь исходник: `A.ParentID = B`, `B.ParentID = A`.
- **Корень отсутствует** — `ParentNodeID` у корневого узла пусто (null). Qlik это обрабатывает. Но если там `-1` или строка `'null'` — Qlik не поймёт, что это корень. Приведи к настоящему null: `If(ParentNodeID = 'null', Null(), ParentNodeID) as ParentNodeID`.
- **HIERARCHYBELONGSTO не связался с фактами** — забыл про поле `NodeID` в таблице фактов. Оно должно совпадать. Или используй `AncestorID` (если ищешь всё в поддереве).
