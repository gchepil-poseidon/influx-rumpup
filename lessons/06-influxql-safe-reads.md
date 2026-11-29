# Урок 6. Безпечні читання в InfluxQL

Для графіка `oil_quality` в InfluxDB Cloud 1 / Enterprise v1 спочатку визначаємо часовий діапазон, потрібні сенсори й поля. Потім вибираємо розмір вікна для графіка. Ці рішення визначають, скільки shards, серій і значень може зачепити запит. [Запити дашборда в карті системи](../notes/system-map.md#запити-дашборда-для-oil-quality) · [Як InfluxQL виконує читання](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/internals/)

## Графік одного сенсора

Для вправи використовуємо локальну базу `influx_lesson6` з policy `autogen`. Нижче п’ять синтетичних точок у line protocol. Для HTTP-запису вкажи `precision=s`.

```text
oil_quality,modelId=sensor-a qw_s0mag_raw=10 1795860060
oil_quality,modelId=sensor-a qw_s0mag_raw=14 1795860240
oil_quality,modelId=sensor-a qw_s0mag_raw=20 1795860420
oil_quality,modelId=sensor-a qw_s0mag_raw=30 1795860960
oil_quality,modelId=sensor-b qw_s0mag_raw=36 1795860120
```

```sql
SELECT MEAN("qw_s0mag_raw") AS "window_mean"
FROM "influx_lesson6"."autogen"."oil_quality"
WHERE time >= '2026-11-28T10:00:00Z'
  AND time <  '2026-11-28T10:30:00Z'
  AND "modelId" = 'sensor-a'
GROUP BY time(5m) fill(null)
```

| Початок вікна UTC | `window_mean` |
| --- | ---: |
| `10:00` | 12 |
| `10:05` | 20 |
| `10:10` | `null` |
| `10:15` | 30 |
| `10:20` | `null` |
| `10:25` | `null` |

Мітка `10:00` означає початок вікна з точками `10:01` і `10:04`. Верхня межа через `<` дозволяє стикувати сусідні часові діапазони без повторного включення точки на межі. Якщо почати читання о `10:05`, обидві ранні точки відсіються, а перший рядок буде `10:05 → 20`. [Групування за часом і `fill()`](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/explore-data/#the-group-by-clause)

## Кілька сенсорів і поріг для аларму

Щоб побудувати дві лінії, заміни умову за сенсором на `AND ("modelId" = 'sensor-a' OR "modelId" = 'sensor-b')` та додай `"modelId"` до `GROUP BY time(5m)`. Для першого вікна отримаємо `12` і `36` окремо. Якщо групувати тільки за часом, вийде спільне середнє `20` із трьох сирих точок. Сенсор із більшою кількістю вимірювань має більшу вагу в такому середньому. [Групування за часом і тегом](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/explore-data/#the-group-by-clause)

Для аларму «середнє за 5 хвилин вище `12`» порівнюємо з порогом результат `MEAN()`. На першому вікні `sensor-a` середнє дорівнює `12`, тому аларм не спрацює. Якщо додати `AND "qw_s0mag_raw" > 12` до `WHERE`, точка зі значенням `10` відсіється до агрегації й середнє стане `14`. [Умови `WHERE`](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/explore-data/#the-where-clause)

## Що визначає вартість читання

- Часові межі звужують набір shards, а точні умови за тегом `modelId` звужують відбір серій через індекс. Regex на кшталт `"modelId" =~ /^sensor-/` охопить усі ID з цим префіксом. Для двох відомих сенсорів можна перелічити обидва ID явно. [Regex в InfluxQL](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/explore-data/#regular-expressions) · [Планування читання](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/spec/#explain-analyze)
- У графіку, згрупованому за тегом і часом, `LIMIT` обмежує кількість повернутих вікон на групу. `SLIMIT` обмежує кількість серій у відповіді. `chunked` передає відповідь порціями через HTTP. Ці параметри керують відповіддю. Для оцінки роботи рушія дивимося на часовий діапазон, серії й поля. [LIMIT і SLIMIT](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/explore-data/#the-limit-and-slimit-clauses) · [Параметри `/query`](https://docs.influxdata.com/enterprise_influxdb/v1/api/query/)
- Навіть `SELECT * … LIMIT 1` без часу й селективного tag-фільтра може потребувати планування по багатьох shards і серіях. Спочатку звузь запит, а тоді порівнюй `NUMBER OF SHARDS`, `NUMBER OF SERIES` і `NUMBER OF BLOCKS` у `EXPLAIN`. Оцінка теж витрачає ресурси. `EXPLAIN ANALYZE` виконує читання й вимірює його. [EXPLAIN в Enterprise v1](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/spec/#explain) · [Урок 7 про вартість запитів](07-query-cost.md)

## Денне середнє через `SELECT … INTO`

Для попереднього перегляду прибери рядок `INTO` й виконай читання на синтетичних даних. З `INTO` цей запит записує агрегати в окрему лабораторну measurement.

```sql
SELECT MEAN("qw_s0mag_raw") AS "daily_mean"
INTO "influx_lesson6"."autogen"."oil_quality_daily_lab"
FROM "influx_lesson6"."autogen"."oil_quality"
WHERE time >= '2026-11-28T00:00:00Z'
  AND time <  '2026-11-29T00:00:00Z'
  AND ("modelId" = 'sensor-a' OR "modelId" = 'sensor-b')
GROUP BY time(1d), "modelId" fill(none)
```

Очікуємо дві точки з міткою `2026-11-28T00:00:00Z`. Для `sensor-a` значення `18.5`, для `sensor-b` значення `36`. `SHOW TAG KEYS ON "influx_lesson6" FROM "oil_quality_daily_lab"` має показати `modelId`. Якщо прибрати `"modelId"` тільки з `GROUP BY` і записати в іншу нову measurement, вийде одна точка зі значенням `22` без цього тегу. [Запис результатів і збереження тегів](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/explore-data/#the-into-clause)

Урок пройдено концептуально. Фактичний запис і перевірка тегу на локальному InfluxDB v1 залишаються лабораторною вправою. Урок 8 продовжить цей приклад через retention policy та continuous query.
