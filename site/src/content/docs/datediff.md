---
title: "DATEDIFF в Firebird: разница дат в годах, месяцах, днях, часах"
old_id: datediff
section: glossary
type: term
updated: "2026-12-28"
firebird:
  since: 
  until: 
  deprecated: false
---

# DATEDIFF в Firebird

`DATEDIFF` возвращает, сколько границ заданной единицы времени пройдено от
одной даты до другой — лет, месяцев, недель, дней, часов. Полные единицы она,
кроме недель, не считает, поэтому результат бывает меньше ожидаемого: с 15
января до 2 марта — 2 месяца, хотя прошло 46 дней.

## Пример с выводом

Один запрос — семь сравнений:

```sql
SELECT
  DATEDIFF(YEAR,  DATE '2025-12-31', DATE '2026-01-01')                      AS d_year,
  DATEDIFF(MONTH, DATE '2026-01-15', DATE '2026-03-02')                      AS d_month,
  DATEDIFF(DAY,   DATE '2026-01-15', DATE '2026-03-02')                      AS d_day,
  DATEDIFF(DAY,   TIMESTAMP '2026-03-01 23:30', TIMESTAMP '2026-03-02 00:15') AS d_day_ts,
  DATEDIFF(HOUR,  TIMESTAMP '2026-03-01 12:30', TIMESTAMP '2026-03-02 06:00') AS d_hour,
  DATEDIFF(DAY,   DATE '2026-03-02', DATE '2026-01-15')                      AS d_neg,
  DATEDIFF(WEEK,  DATE '2026-01-01', DATE '2026-02-01')                      AS d_week
FROM RDB$DATABASE;
```

| D_YEAR | D_MONTH | D_DAY | D_DAY_TS | D_HOUR | D_NEG | D_WEEK |
|---|---|---|---|---|---|---|
| 1 | 2 | 46 | 1 | 18 | -46 | 4 |

- `d_year` = 1: между 31 декабря и 1 января пройдена граница года — «год»,
  хотя прошёл один день.
- `d_month` = 2, а `d_day` = 46: с 15 января до 2 марта пересечены две
  границы месяцев; дни при этом не учитываются.
- `d_day_ts` = 1: между 23:30 и 00:15 следующего дня — 45 минут, но граница
  суток пройдена.
- `d_hour` = 18: с 12:30 до 06:00 прошло 17,5 часа, а границ часов — 18.
- `d_neg` = −46: вторая дата раньше первой, результат отрицательный.
- `d_week` = 4: недели — исключение, считаются полные: 31 день делится на 7
  нацело четыре раза.

## Подводные камни

**Границы, а не полные единицы.** 31 января → 1 февраля: `DATEDIFF(DAY, …)`
даёт 1, и `DATEDIFF(MONTH, …)` тоже даёт 1. Для «полных лет» (возраста)
нужна поправка: вычитаем год, если день рождения в этом году ещё не настал.

```sql
WITH b (d1, d2) AS (
  SELECT DATE '2000-06-15', DATE '2026-06-14' FROM RDB$DATABASE UNION ALL
  SELECT DATE '2000-06-15', DATE '2026-06-15' FROM RDB$DATABASE UNION ALL
  SELECT DATE '2000-06-15', DATE '2026-12-28' FROM RDB$DATABASE
)
SELECT d1, d2,
       DATEDIFF(YEAR, d1, d2) AS cal_years,
       DATEDIFF(YEAR, d1, d2)
         - IIF(DATEADD(YEAR, DATEDIFF(YEAR, d1, d2), d1) > d2, 1, 0) AS full_years
FROM b;
```

| D1 | D2 | CAL_YEARS | FULL_YEARS |
|---|---|---|---|
| 2000-06-15 | 2026-06-14 | 26 | 25 |
| 2000-06-15 | 2026-06-15 | 26 | 26 |
| 2000-06-15 | 2026-12-28 | 26 | 26 |

**Допустимые единицы:** `YEAR`, `MONTH`, `WEEK`, `DAY`, `HOUR`, `MINUTE`,
`SECOND`, `MILLISECOND`; `WEEK` появилась в версии 2.5. `WEEKDAY` и `YEARDAY`
движок в `DATEDIFF` не принимает — «Invalid part … to express the difference
between two DATE/TIME/TIMESTAMP values».

**Для времени суток** (`TIME`) разрешены только `HOUR`, `MINUTE`, `SECOND` и
`MILLISECOND`; тип результата — `BIGINT`.

**Обратная операция** — [DATEADD()](/dateadd/): прибавить к дате столько же
лет, месяцев или дней.

## Версии сервера
| 0.9 | 1.0 | 1.5.3 | 1.5.4 | 1.5.5 | 2.0 | 2.0.3 | 2.0.4 | 2.1 | 2.5 | 3.0 |
|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | Да | Да | Да |

## Доступно в
[DSQL](/raznovidnosti_jazyka_sql/),  [ESQL](/raznovidnosti_jazyka_sql/),  [ISQL](/raznovidnosti_jazyka_sql/),  [PSQL](/raznovidnosti_jazyka_sql/)

## Формат
DATEDIFF(<timestamp_part> FROM <date_time1> TO <date_time2>)
или
DATEDIFF(<timestamp_part>, <date_time1>, <date_time2>)

,где timestamp_part ::= { YEAR | MONTH | WEEK | DAY | HOUR | MINUTE | SECOND | MILLISECOND }

## Описание
Возвращает разницу между <date_time1> и <date_time2> в выбранных единицах времени.

Если <date_time2> больше (позднее) <date_time1>, то результат положительный.

Если <date_time2> меньше <date_time1>, то результат отрицательный.

Если <date_time1> равно <date_time2>, то результат нулевой.

## Ещё пример
```sql
  SELECT DATEDIFF(DAY, (CAST('TOMORROW' as date) -10), current_date) AS datediffresult FROM rdb$database;
```

## См. также
[DATEADD()](/dateadd/)

## Источник
http://www.firebirdsql.org/rlsnotesh/rlsnotes210.html
