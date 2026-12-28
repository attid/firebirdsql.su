---
title: "AVG в Firebird: среднее значение с примерами"
old_id: avg
section: glossary
type: term
updated: "2026-12-28"
firebird:
  since: 
  until: 
  deprecated: false
---

# AVG в Firebird

`AVG()` — агрегатная функция: среднее значение выражения по группе строк, при
этом `NULL` не учитывается, а для целого аргумента дробная часть
отбрасывается. Пустая группа даёт `NULL`.

## Пример с выводом

Зарплаты по трём отделам; в первом одна из сумм — `NULL`:

```sql
WITH salary (dept, amount) AS (
  SELECT 1, 100 FROM RDB$DATABASE UNION ALL
  SELECT 1, 200 FROM RDB$DATABASE UNION ALL
  SELECT 1, CAST(NULL AS INT) FROM RDB$DATABASE UNION ALL
  SELECT 2, 300 FROM RDB$DATABASE UNION ALL
  SELECT 3, 100 FROM RDB$DATABASE UNION ALL
  SELECT 3, 100 FROM RDB$DATABASE UNION ALL
  SELECT 3, 200 FROM RDB$DATABASE
)
SELECT dept,
       COUNT(*)             AS rows_cnt,
       COUNT(amount)        AS not_null,
       AVG(amount)          AS avg_all,
       AVG(DISTINCT amount) AS avg_distinct
FROM salary
GROUP BY dept
ORDER BY dept;
```

| DEPT | ROWS_CNT | NOT_NULL | AVG_ALL | AVG_DISTINCT |
|---|---|---|---|---|
| 1 | 3 | 2 | 150 | 150 |
| 2 | 1 | 1 | 300 | 300 |
| 3 | 3 | 3 | 133 | 150 |

Что здесь видно:

- Отдел 1: три строки, а среднее посчитано по двум — (100 + 200) / 2 = 150.
  `NULL` выпал и из числителя, и из знаменателя.
- Отдел 3: (100 + 100 + 200) / 3 = 133,33, а в результате 133. Аргумент
  целый, поэтому и результат целый: дробная часть отброшена, а не округлена.
- `AVG(DISTINCT amount)` в отделе 3 равно 150: среднее по уникальным
  значениям (100 и 200), повторы не считаются.

## Подводные камни

**Целый аргумент — целый результат.** `AVG` по `SMALLINT`, `INTEGER` или
`BIGINT` возвращает `BIGINT` (в первом диалекте — `INTEGER`), усечённый до
целого. Чтобы получить среднее с дробной частью, приводите *аргумент*, а не
результат:

```sql
SELECT AVG(x)        AS avg_int,     -- 2:    (1 + 2 + 4) / 3, отброшено до целого
       AVG(x * 1.00) AS avg_scaled   -- 2.33: аргумент стал дробным
FROM (SELECT 1 AS x FROM RDB$DATABASE UNION ALL
      SELECT 2 FROM RDB$DATABASE UNION ALL
      SELECT 4 FROM RDB$DATABASE) t;
```

| AVG_INT | AVG_SCALED |
|---|---|
| 2 | 2.33 |

Умножать на 1.00 *результат* бесполезно: `AVG(x) * 1.00` даст `2.00` — дробь
уже отброшена.

**Пустая группа или одни `NULL` — это `NULL`, а не ноль.**

```sql
SELECT AVG(x) AS avg_empty, COALESCE(AVG(x), 0) AS coalesced
FROM (SELECT 1 AS x FROM RDB$DATABASE WHERE 1 = 0) t;
```

| AVG_EMPTY | COALESCED |
|---|---|
| NULL | 0 |

Ноль, если он нужен, доставляет [COALESCE](/coalesce/).

**Тип результата повторяет тип аргумента:** `FLOAT` и `DOUBLE PRECISION` дают
`DOUBLE PRECISION`; `DECIMAL`/`NUMERIC` с точностью до 18 — `DECIMAL(18, n)` с
тем же масштабом; `DECFLOAT` — свой `DECFLOAT`.

**Условие на среднее** ставится в [HAVING](/having/), а не в `WHERE`:
`HAVING AVG(amount) > 100`.

## Версии сервера
| 0.9 | 1.0 | 1.5.3 | 1.5.4 | 1.5.5 | 2.0 | 2.1 | 2.5 | 3.0 |
|---|---|---|---|---|---|---|---|---|
| Да | Да | Да | Да | Да | Да | Да | Да | Да |

## Формат
```
AVG ([ALL] <val> | DISTINCT <val>);
```

| Аргумент | Описание |
|---|---|
| ALL | Возвращает среднее всех значений. |
| DISTINCT | Устраняет повторяющиеся значения, затем вычисляется среднее. |
| <val> | Столбец или выражение, которое вычисляется к численному типу данных. |

⚠️ Аргумент ALL или DISTINCT при вызове конструкции может быть пропущен. Если аргумент не задан, то по умолчанию считается ALL.

## Описание
AVG() --- это агрегатная функция, которая возвращает среднее значение для указанного столбца или выражения. В качестве параметра допустимы только числовые типы данных.

NULL и неизвестные значения автоматически исключаются при вычислениях. Это устраняет
влияние на средние незначащих данных.

AVG() вычисляет свое значение на диапазоне выбранных строк. Если количество строк, возвращенное [SELECT](/select/), равно нулю, то AVG() возвращает значение NULL.

## Ещё пример
Следующая инструкция демонстрирует использование [SUM()](/sum/), AVG(), [MIN()](/min/) и [MAX()](/max/) над подмножеством строк в таблице:
```
SELECT SUM (BUDGET), AVG (BUDGET), MIN (BUDGET), MAX (BUDGET)
  FROM DEPARTMENT
  WHERE HEAD_DEPT = 100;
```

## См. также
[COUNT()](/count/),  [MAX()](/max/),  [MIN()](/min/), [SUM()](/sum/), [COALESCE](/coalesce/), [HAVING](/having/)

## Источник
langref.pdf
