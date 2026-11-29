# Урок 5. HTTP API InfluxDB v1 і наш Node.js-клієнт

Бекенд працює з InfluxDB Cloud 1 / Enterprise v1 через npm-пакет `influx` (node-influx 5.12). Клієнт формує HTTP-запити, сервер виконує InfluxQL, а TSM зберігає дані. Наш бекенд окремо керує тим, коли відправити накопичені точки і що робити з ними після помилки. [Карта системи](../notes/system-map.md#підключення-з-бекенду-з-коду-2026-11-25)

## HTTP API Cloud 1

| Дія | HTTP | Що отримує сервер |
|---|---|---|
| Записати точки | `POST /write` | Line protocol у тілі запиту. База, retention policy і precision передаються параметрами. |
| Прочитати точки або метадані | `GET /query` | InfluxQL у параметрі `q`, наприклад `SELECT` або `SHOW DATABASES`. |
| Змінити стан або зберегти результат запиту | `POST /query` | InfluxQL, наприклад `CREATE DATABASE`, `ALTER RETENTION POLICY` або `SELECT … INTO`. |
| Перевірити, чи відповідає HTTP-сервіс | `GET /ping` | Типова відповідь `204`. Доступ до конкретної бази і швидкість запитів перевіряються окремо. |

Для діагностики Enterprise v1 також документує `/debug/vars`, `/debug/pprof` і `/shard-status`. Доступ до них на нашому Cloud 1 залежить від версії та конфігурації сервісу. [Write API](https://docs.influxdata.com/enterprise_influxdb/v1/api/write/) · [Query API](https://docs.influxdata.com/enterprise_influxdb/v1/api/query/) · [Каталог API](https://docs.influxdata.com/enterprise_influxdb/v1/api/all-endpoints/)

## Вправа на одному сенсорі

Для `POST /write?db=lab&precision=s` кожен рядок тіла містить один point у порядку `measurement,tags fields timestamp`:

```text
oil_quality,modelId=sensor-a relative_humidity=42.5,temperature=21.3 1704067200
```

Для читання `GET /query` передає запит з точним іменем tag `modelId` і двома межами по `time`. Щоб записати денну агрегацію в окремий measurement тестової бази, передаємо через `POST /query`:

```sql
SELECT MEAN("relative_humidity") AS "mean_humidity"
INTO "lab"."autogen"."oil_quality_daily_lab"
FROM "lab"."autogen"."oil_quality"
WHERE "modelId" = 'sensor-a'
  AND time >= '2024-01-01T00:00:00Z'
  AND time <  '2024-01-02T00:00:00Z'
GROUP BY time(1d), "modelId" fill(none)
```

Якщо за добу є значення вологості, запит запише точку з timestamp на початку доби. Групування за `modelId` зберігає його як tag у результаті. На стенді можна спочатку подивитися результат звичайного `SELECT`, прибравши рядок `INTO`. [Line protocol](https://docs.influxdata.com/enterprise_influxdb/v1/write_protocols/line_protocol_reference/) · [InfluxQL INTO](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/explore-data/#the-into-clause)

## Методи клієнта й поведінка після таймауту

- `writePoints()` серіалізує JS-об’єкти в line protocol і викликає `/write`. Розмір batch, час відправлення й долю batch після помилки визначають буфери бекенду.
- `query()` повертає результат у зручному для застосунку вигляді, а `queryRaw()` повертає розібрану JSON-відповідь зі структурою сервера. `getMeasurements()` виконує `SHOW MEASUREMENTS`, а `ping()` перевіряє відповідь сервісу.
- Під час старту `getDatabaseNames()` надсилає `SHOW DATABASES`, а `createDatabase()` за потреби надсилає `CREATE DATABASE`. Обидві команди проходять через `/query`.
- Після таймауту пул тимчасово виключає хост. У нашій конфігурації хост один, тому `maxRetries: 4` не дає негайної повторної відправки. Основний writer відкидає batch, а bulk writer зберігає його й після тимчасової помилки повторює кожні 5 секунд без ліміту.

[Методи node-influx](https://node-influx.github.io/class/src/index.js~InfluxDB.html) · [Поведінка буферів і пулу в нашому бекенді](../notes/system-map.md#підключення-з-бекенду-з-коду-2026-11-25)

## Практики для нашого навантаження

1. Обмежувати одночасні InfluxQL-запити й координувати cron між інстансами, щоб не дублювати роботу.
2. Обмежувати часовий діапазон, series та поля для графіків. Для довгих діапазонів використовувати daily-агрегат, коли він відповідає на те саме бізнес-питання.
3. Обмежувати batch за points і байтами, флашити також за таймером, а для тимчасових помилок мати контрольовані повтори й межу черги. Зберігати timestamps під час повтору. Для `400 partial write` визначити, які точки відкинуто.
4. Для smoothing перевірити, чи можна перераховувати нові або змінені точки й потрібний відрізок для moving average. Запізнілі дані можуть потребувати окремого перерахунку.

[Керування запитами Enterprise v1](https://docs.influxdata.com/enterprise_influxdb/v1/troubleshooting/query_management/influxql_query_management/) · [Write API і коди відповіді](https://docs.influxdata.com/enterprise_influxdb/v1/guides/write_data/#http-response-summary) · [Урок 7 і робочі сценарії](07-query-cost.md)

## Сумісність із Cloud Dedicated і перенесення історії

У прикладі з InfluxDB 3 Cloud Dedicated існуючий `node-influx` можна перевірити через сумісні `/write` та `/query`. Для цього треба звірити token auth, timestamp precision, мапінг `db/rp`, результати запитів і помилки запису. Новий пакет `@influxdata/influxdb3-client` потрібен, якщо обираємо клієнт v3. Власні функції бекенду для читання й запису дають змогу міняти клієнт поетапно. [Сумісність API v1](https://docs.influxdata.com/influxdb3/cloud-dedicated/guides/api-compatibility/v1/) · [Node.js-клієнт v3](https://github.com/InfluxCommunity/influxdb3-js)

Для Dedicated потрібно окремо перенести налаштування `prod.autogen` і `prod.short_lived`, а також переробити сценарії з `SELECT … INTO`, `DELETE` і `DROP SERIES`. За ввімкнених часткових записів v1 `/write` може повернути `201` і відхилити частину точок. Поточний `writePoints()` може сприйняти його як успіх і відкинути тіло відповіді, тому цей випадок вартий окремої перевірки. [Мапінг баз і retention](https://docs.influxdata.com/influxdb3/cloud-dedicated/admin/databases/create/) · [Write API Dedicated](https://docs.influxdata.com/influxdb3/cloud-dedicated/api/data-api/write-data/) · [Код пулу](https://node-influx.github.io/file/src/pool.js.html)

Історію `prod.autogen` з 2017 року можна переносити через line protocol зі збереженням оригінальних timestamps, tags, fields і типів. Перший варіант для керованого Cloud 1 — з’ясувати в InfluxData Support, чи доступний експорт або backup. Backup можна відновити в окремому середовищі v1 і експортувати звідти. Якщо доступний тільки HTTP API, можна читати `/query` обмеженими часовими вікнами. `chunked` передає частини однієї відповіді, а навантаження на Cloud 1 визначають вибрані series, поля й часовий діапазон. [Гайд міграції](https://docs.influxdata.com/influxdb3/cloud-dedicated/guides/migrate-data/migrate-1x-to-cloud-dedicated/) · [Backup і експорт v1](https://docs.influxdata.com/enterprise_influxdb/v1/administration/backup-and-restore/) · [Query API v1](https://docs.influxdata.com/enterprise_influxdb/v1/api/query/)

Якщо експорт займає 1 ТБ розпакованого line protocol, середній batch 10 МБ дає приблизно 100 000 HTTP-запитів на запис, а 2,5 МБ — 400 000. Це два сценарії, фактичний розмір batch залежить від довжини рядків. InfluxData рекомендує 10 000 рядків або 10 МБ, залежно від того, якої межі досягнемо першою. Стабільне приймання 10 МБ/с дало б близько 28 годин завантаження, а 50 МБ/с — близько 5,6 години. Ці оцінки стосуються завантаження 1 ТБ, а експорт, повтори й звірка додають часу. Якщо 1 ТБ виміряно на диску v1, окремо заміряємо обсяг line protocol на типовому зрізі. [Оптимізація запису в Dedicated](https://docs.influxdata.com/influxdb3/cloud-dedicated/write-data/best-practices/optimize-writes/)

Перший тест міграції варто провести на невеликому історичному зрізі. Звірити кількість значень, оригінальні timestamps і результати кількох запитів. Цільова retention має покрити вік даних, а швидкість експорту з Cloud 1 треба оцінювати разом із затримкою звичайних записів і графіків. Повний розбір міграції продовжимо в уроці 11. [Retention у Dedicated](https://docs.influxdata.com/influxdb3/cloud-dedicated/admin/databases/#retention-periods)
