---
title: "COALESCE в Firebird: синтаксис и примеры"
old_id: coalesce
section: glossary
type: term
updated: "2026-12-28"
firebird:
  since: "1.5"
  until: 
  deprecated: false
---

# COALESCE в Firebird

`COALESCE()` возвращает первый из своих аргументов, который не равен `NULL`
(а если не-NULL аргументов нет — сам NULL). Это самый короткий способ
подставить значение по умолчанию вместо NULL в запросе или в PSQL.

## Пример с выводом

Таблица не нужна — четыре строки собраны прямо в запросе. У первого человека
нет прозвища, у третьего нет ничего, кроме фамилии, а у четвёртого прозвище —
пустая строка.

```sql
WITH person (nickname, firstname, lastname) AS (
  SELECT CAST(NULL AS VARCHAR(20)), 'Иван',   'Петров'  FROM RDB$DATABASE UNION ALL
  SELECT 'Стрелка',                  'Ольга',  'Иванова' FROM RDB$DATABASE UNION ALL
  SELECT CAST(NULL AS VARCHAR(20)), CAST(NULL AS VARCHAR(20)), 'Сидоров' FROM RDB$DATABASE UNION ALL
  SELECT '',                         'Пётр',   'Козлов'  FROM RDB$DATABASE
)
SELECT COALESCE(nickname, firstname, 'без имени') AS who,
       lastname,
       COALESCE(nickname, firstname, 'без имени') || ' ' || lastname AS fullname
FROM person;
```

| WHO | LASTNAME | FULLNAME |
|---|---|---|
| Иван | Петров | Иван Петров |
| Стрелка | Иванова | Стрелка Иванова |
| без имени | Сидоров | без имени Сидоров |
| *(пустая строка)* | Козлов | `␣Козлов` — пробел и фамилия |

Функция идёт по аргументам слева направо и останавливается на первом
не-`NULL`. В последней строке таким «первым не-NULL» оказалась пустая строка —
она и подставилась вместо «без имени».

## Когда применять и подводные камни

- **Пустая строка — не `NULL`.** `COALESCE('', 'запасной')` вернёт `''`. Если
  поле может быть и пустым, и `NULL`, сначала превратите пустые в `NULL`:
  `COALESCE(NULLIF(nickname, ''), firstname, 'без имени')` — тогда последняя
  строка примера даст «без имени Козлов».
- **Значение по умолчанию для агрегата.** `SUM` по пустому набору возвращает
  `NULL`; `COALESCE(SUM(q), 0)` даёт ноль, с которым можно дальше считать.
- **Это то же самое, что `CASE`**, только короче: `COALESCE(a, b)` —
  `CASE WHEN a IS NOT NULL THEN a ELSE b END`. Десяток аргументов — не
  проблема, развернётся во вложенный `CASE`.

## Формат

COALESCE ( значение1, значение2[, значение3 [, ...]] )

## Описание

Встроенная функция, появилась в Firebird 1.5. Возвращает первое не-NULL
значение из списка аргументов; типы аргументов должны быть совместимы.

`COALESCE(V1, V2)` — упрощённая форма [CASE](/case/):

```sql
CASE WHEN V1 IS NOT NULL THEN V1 ELSE V2 END
```

`COALESCE(V1, V2, ..., Vn)` разворачивается рекурсивно:

```sql
CASE WHEN V1 IS NOT NULL THEN V1
     ELSE COALESCE(V2, ..., Vn) END
```

## Примеры

Подставить текст вместо отсутствующего адреса:

```sql
select c.customer, coalesce(c.address_line2, 'не задан')
from customer c
```

Склейка строк с NULL-полями — типичный источник «пропавших» значений:

```sql
select coalesce(lastname, '') || ' ' || coalesce(firstname, '')
from people
```

Если все аргументы NULL, результат тоже NULL:

```sql
select coalesce(null, null, null) from rdb$database;
-- NULL
```

## См. также

[IF](/if/), [CASE](/case/), [IIF](/iif/), [NULLIF](/nullif/),
[IS [NOT] DISTINCT FROM](/is_not_distinct_from/), [AVG](/avg/)
