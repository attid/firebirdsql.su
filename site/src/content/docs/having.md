---
title: "HAVING в Firebird: фильтр групп по результатам агрегации"
old_id: having
section: glossary
type: term
updated: "2026-12-28"
firebird:
  since: 
  until: 
  deprecated: false
---

# HAVING в Firebird

`HAVING` отбирает группы после группировки по условию на агрегат — например,
«строк в группе не меньше пяти». `WHERE` на это не
способен: он фильтрует строки до агрегации.

## Пример с выводом

Восемь заказов трёх сотрудников по двум странам. Ищем пары «сотрудник —
страна», где городов поставки больше двух:

```sql
WITH orders (employee_id, ship_country, ship_city) AS (
  SELECT 1, 'Germany', 'Berlin'  FROM RDB$DATABASE UNION ALL
  SELECT 1, 'Germany', 'München' FROM RDB$DATABASE UNION ALL
  SELECT 1, 'Germany', 'Hamburg' FROM RDB$DATABASE UNION ALL
  SELECT 2, 'Germany', 'Berlin'  FROM RDB$DATABASE UNION ALL
  SELECT 2, 'France',  'Paris'   FROM RDB$DATABASE UNION ALL
  SELECT 3, 'France',  'Paris'   FROM RDB$DATABASE UNION ALL
  SELECT 3, 'France',  'Lyon'    FROM RDB$DATABASE UNION ALL
  SELECT 3, 'France',  'Nice'    FROM RDB$DATABASE
)
SELECT employee_id, ship_country, COUNT(DISTINCT ship_city) AS cities
FROM orders
GROUP BY employee_id, ship_country
HAVING COUNT(DISTINCT ship_city) > 2;
```

| EMPLOYEE_ID | SHIP_COUNTRY | CITIES |
|---|---|---|
| 1 | Germany | 3 |
| 3 | France | 3 |

Без `HAVING` вышло бы четыре группы; условие отсеяло две, где город один.
Агрегат в условии не обязан повторяться в списке `SELECT`: `HAVING
SUM(amount) > 1000` работает и тогда, когда суммы в списке нет.

## Подводные камни

- **Псевдонимы и номера столбцов в `HAVING` не работают.** `HAVING cities >
  2` — ошибка «Column unknown» (SQLCODE -206): агрегат придётся повторить.
- **Обычный столбец в `HAVING`** должен входить в `GROUP BY`. Всё, что можно
  отсеять до агрегации, выгоднее писать в `WHERE` — так группировать придётся
  меньше строк.
- **`HAVING` без `GROUP BY` тоже работает:** вся выборка считается одной
  группой — `SELECT COUNT(*) FROM orders HAVING COUNT(*) > 5` вернёт `8`. В
  руководстве сказано, что `HAVING` используется только вместе с `GROUP BY`;
  движок относится к этому мягче.

## Версии сервера
| 0.9 | 1.0 | 1.5.3 | 1.5.4 | 1.5.5 | 2.0 | 2.0.3 | 2.0.4 | 2.1 | 2.5 | 3.0 |
|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | + | + |

## Доступно в
[DSQL](/raznovidnosti_jazyka_sql/),  [ESQL](/raznovidnosti_jazyka_sql/),  [ISQL](/raznovidnosti_jazyka_sql/),  [PSQL](/raznovidnosti_jazyka_sql/)

## Формат

having

## Описание

Так же, как и предложение WHERE ограничивает строки в наборе данных, теми которые удовлетворяют условию поиска, с той разницей, что предложение HAVING накладывает ограничения на агрегированные строки сгруппированного набора. Предложение HAVING не является обязательным и может быть использовано только в сочетании с предложением GROUP BY

## Пример

Какие продавцы сумели в 1998-м году обслужить больше пяти городов в одной стране?
```sql
SELECT DISTINCT EmployeeID
FROM Orders
WHERE Year (Orderdate) = 1998
GROUP BY EmployeeID, ShipCountry
HAVING	Count (DISTINCT Shipcity) > 5
```

## См. также
[AVG](/avg/), [COUNT()](/count/), [SELECT](/select/)
