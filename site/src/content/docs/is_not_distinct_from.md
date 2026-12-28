---
title: "IS [NOT] DISTINCT FROM в Firebird: сравнение, которое понимает NULL"
old_id: is_not_distinct_from
section: glossary
type: term
updated: "2026-12-28"
firebird:
  since: 
  until: 
  deprecated: false
---

# IS [NOT] DISTINCT FROM в Firebird

`IS NOT DISTINCT FROM` — сравнение на равенство, которое считает два `NULL`
равными, а `NULL` и обычное значение — разными. В отличие от `=`, оно всегда
возвращает `TRUE` или `FALSE` и никогда `NULL`.

## Пример с выводом

Три пары значений: равные, «одно `NULL`» и «два `NULL`».

```sql
WITH vals (a, b) AS (
  SELECT 1, 1 FROM RDB$DATABASE UNION ALL
  SELECT 1, CAST(NULL AS INT) FROM RDB$DATABASE UNION ALL
  SELECT CAST(NULL AS INT), CAST(NULL AS INT) FROM RDB$DATABASE
)
SELECT a, b,
       a = b                   AS eq,
       a IS NOT DISTINCT FROM b AS not_distinct,
       a IS DISTINCT FROM b     AS is_distinct
FROM vals;
```

| A | B | EQ | NOT_DISTINCT | IS_DISTINCT |
|---|---|---|---|---|
| 1 | 1 | true | true | false |
| 1 | NULL | NULL | false | true |
| NULL | NULL | NULL | true | false |

Обычное `=` с любым `NULL` в операндах даёт `NULL` — «неизвестно», и такая
строка не пройдёт ни через `WHERE a = b`, ни через `WHERE a <> b`.
`IS NOT DISTINCT FROM` всегда даёт определённый ответ.

## Когда применять

- **Сравнение колонок, допускающих `NULL`:** найти записи с одинаковым
  значением настройки, даже если у обеих оно не задано, —
  `WHERE a.manager_id IS NOT DISTINCT FROM b.manager_id`.
- **Соединение по колонке с `NULL`:** `ON child.parent_id IS NOT DISTINCT FROM
  parent.alt_id` находит и пары, где `NULL` у обеих сторон, — обычное
  равенство такие пары отбрасывает.
- **В триггере — отследить изменение поля, допускающего `NULL`:**

  ```sql
  IF (NEW.job IS DISTINCT FROM OLD.job) THEN
    POST_EVENT 'JOB_CHANGED';
  ```

  Проверка `NEW.job <> OLD.job` пропустит момент, когда значение стало
  `NULL` или перестало им быть.

- **Индекс используется:** `WHERE x IS NOT DISTINCT FROM 5` даёт тот же план
  с индексом, что и `WHERE x = 5`; индекс работает и при сравнении с `NULL`.

`IS DISTINCT FROM` — противоположность: «различны», то есть значения не
равны или одно из них `NULL`. Это `<>`, который понимает `NULL`.

## Версии сервера
| 1.0 | 1.5 | 2.0 | 2.1 | 2.5 | 3.0 |
|---|---|---|---|---|---|
| Нет | Нет | Да | Да | Да | Да |

## Доступно в
[DSQL](/raznovidnosti_jazyka_sql/),  [ISQL](/raznovidnosti_jazyka_sql/),  [PSQL](/raznovidnosti_jazyka_sql/)

## Формат
```
Value1 is [not] distinct from Value2
```

## Описание
Тестирование различия (is distinct from) или отсутствия различия (is not distinct from) двух значений.
Два операнда признаются различными, если имеют разные значения, либо если одно из них NULL, а второе не NULL.
И наоборот: два операнда не являются различными, если они имеют одинаковое значение, либо если оба они являются NULL.

Таким образом, сравнение двух значений с помощью is not distinct from в целом подобно их сравнению на равенство ( = ) за исключением случая, когда в сравнении участвует NULL.
Операция сравнения на равенство ( = ) может возвратить три результата: истину, ложь и NULL. Последнее случается, если любой из операндов сравнения сам является NULL. Хотя в логическом контексте NULL эквивалентно лжи, тем не менее это отдельное (третье) состояние.
Тестирование же на отсутствие различий (is not distinct from) всегда возвращает либо истину, либо ложь. В частности, если один и только один из операндов является NULL, то результатом будет ложь (зафиксировано различие). А если оба операнда NULL - тогда истина (зафиксировано отсутствие различий).

Аналогичные рассуждения верны в отношении пары операторов неравенства (<>) и различия (is distinct from).

## Примеры, возвращающие "истину"
```sql
1 is not distinct from 1
1 is distinct from 0
1 is distinct from NULL
NULL is not distinct from NULL
```

## См. также
[COALESCE](/coalesce/), [NULLIF](/nullif/)
