# Урок 9. Спостережуваність та incident response

Пройдено 2026-11-30 з практикою в Chronograf. [Результати заняття](../progress.md#урок-9-спостережуваність-та-incident-response)

Платформа: InfluxDB Cloud 1 / Enterprise v1 (TSM + InfluxQL). Приклади спираються на [карту production-системи](../notes/system-map.md), але вправи не потребують доступу до production.

## Результат уроку

Після уроку треба вміти:

- відрізнити симптом від підтвердженої причини;
- за 5–10 хвилин розкласти інцидент на чотири основні гіпотези: дорогий запит, write storm/backfill, вибух cardinality або проблема shard/cache/compaction;
- зібрати мінімальний набір доказів, не погіршуючи стан кластера;
- вибрати mitigation, який зменшує blast radius і не знищує діагностичні дані;
- підготувати корисний пакет даних для InfluxData Support.

Головний цикл:

> **симптом → часовий проміжок → гіпотези → докази → безпечне обмеження впливу → перевірка відновлення → root cause**

Incident response не починається зі зміни конфігурації або рестарту. Спочатку фіксуємо, що саме зламалося, коли і для кого.

## Межа безпеки

Під час уроку не виконуємо production-запитів. Наведені нижче команди — заготовки для окремо погодженої read-only діагностики.

- Перед production-запитом оцінити часовий діапазон, series scope, поля, розмір відповіді та очікувану вартість.
- `SHOW QUERIES`, `SHOW STATS` і `SHOW DIAGNOSTICS` є діагностичними командами, але спочатку треба підтвердити, що вони доступні у нашому Cloud 1 та дозволені роллю.
- Не запускати `SHOW STATS FOR 'indexes'` під час інциденту без погодження: документація прямо позначає оцінку пам'яті всіх індексів як потенційно дорогу.
- `KILL QUERY`, пауза job, відключення writer-а, зміна лімітів і рестарт — це зміни стану. Для них потрібні явне погодження, точна ціль і план перевірки.
- Не вмикати `_internal` у production самостійно. Актуальна документація Enterprise v1 рекомендує збирати production-метрики зовнішнім монітором, бо запис `_internal` додає навантаження.
- `SHOW DIAGNOSTICS` може містити hostname, шляхи й конфігурацію. Перед передаванням поза командою результат треба переглянути та редагувати.

## Три шари доказів

| Шар | Що дивимося | Що це доводить |
|---|---|---|
| Користувач і API | latency, 5xx/timeout, які екрани або jobs постраждали, початок і кінець у UTC | Blast radius і точний часовий проміжок, але не root cause |
| Наш бекенд | `No host available`, `Couldn't write N points`, `BULK ERROR`, timeout, cron/job/import ID, instance ID | Який клієнт і кодовий шлях відчув проблему; чи є множник 4–8 інстансів |
| InfluxDB / Cloud 1 | CPU, RAM, disk, query і write rate/error, active queries, cache/compaction, series growth | Який ресурс наситився і яке навантаження з ним корелює |

Для причинного висновку потрібна кореляція в одному часовому вікні. Один графік CPU або один рядок `No host available` недостатній.

## Де відкрити дані в нашому стеку

1. **Логи бекенду.** У Google Cloud Console відкрий **Logging → Logs Explorer**, обери робочий проєкт, час інциденту та ресурс **GAE Application**. У request logs видно, який HTTP-запит гальмував і який статус повернувся. У логах застосунку шукай `No host available`, `Couldn't write`, `BULK ERROR` або `timeout`. Почни з 5–10 хвилин по обидва боки від події. У записах звіряй час, сервіс і, якщо запис містить його, ідентифікатор інстансу. [Логи App Engine Flexible](https://docs.cloud.google.com/appengine/docs/flexible/writing-application-logs)
2. **Історія метрик бази.** У Chronograf відкрий меню користувача, перемкни організацію на **InfluxData Co-Monitor**, потім **Dashboards → InfluxCloud: Cluster Dashboard**. Вистав те саме вікно часу й перевір `Cluster_Id`. Порівняй CPU та RAM по вузлах, `Queries Executed/Sec` і `Per-Host Point Throughput/Sec`. Один важкий запит може майже не змінити кількість запитів за секунду. Якщо організації немає у списку, доступ може надати адміністратор Chronograf. Наявність доступу для нашого облікового запису ще не звірено. [Co-monitoring у Cloud 1](https://help.influxcloud.net/comonitoring/)
3. **Серверний запис конкретного запиту.** В Enterprise v1 `SHOW QUERIES` показує активні запити. Для минулого інциденту шукай `Detected slow query` у серверних логах, якщо був увімкнений `log-queries-after`. У керованому Cloud 1, якщо серверні логи недоступні, передай Support UTC-інтервал, кластер і форму запиту. Chronograf Log Viewer показує імпортовані записи з measurement `syslog`. Для появи серверних логів там потрібне окреме збирання. [Slow-query logging](https://docs.influxdata.com/enterprise_influxdb/v1/troubleshooting/query_management/influxql_query_management/) · [Chronograf Log Viewer](https://docs.influxdata.com/chronograf/v1/guides/analyzing-logs/)

Семиденне порівняння Shell, Nextera і production та план перевірки шляху запису Oil Quality винесено в окрему нотатку. [TODO з перевірки навантаження Oil Quality](../notes/todo-oil-quality-write-load.md)

## Як читати метрики

Спочатку визначити тип значення:

- **Gauge** показує поточний стан: `queriesActive`, `reqActive`, `memBytes`, compaction queue, `numSeries`.
- **Counter** лише накопичується: `queryReq`, `queryDurationNs`, `pointReq`, `writeError`, `seriesCreated`. Для нього важлива різниця або rate між двома моментами, а не абсолютне число.
- `SHOW STATS` повертає counters із пам'яті процесу; вони скидаються при рестарті. Падіння counter до нуля може означати restart, а не одужання.

Корисні родини метрик Enterprise v1:

| Родина | Сигнали | Питання |
|---|---|---|
| `httpd` | `queryReq`, `queryReqDurationNs`, `queryRespBytes`, `writeReq`, `writeReqDurationNs`, `reqActive`, `serverError` | Читання чи запис домінує? Росте latency, concurrency чи обсяг відповіді? |
| `queryExecutor` | `queriesActive`, `queriesExecuted`, `queriesFailed`, `queriesSlow`, `queryDurationNs` | Чи є черга/довгі запити та чи вони завершуються? |
| `write` / `localStore` | `pointReq`, `writeError`, `writeTimeout`, `pointsWrittenOK`, `seriesCreated` | Це штатний write rate, retry storm чи створення нових series? |
| `database` / `runtime` | `numSeries`, heap/GC | Чи росте cardinality разом із пам'яттю? |
| `tsm1_cache` | `memBytes`, `diskBytes`, `snapshotCount`, `writeDropped`, `writeErr` | Чи встигає cache переходити в TSM? |
| `tsm1_engine` | active/queued compactions, duration/error counters | Чи накопичується compaction backlog? |
| `shard` / `tsm1_filestore` | shard disk size, write errors, TSM bytes/files | Чи проблема локалізована в shard/RP або в дисковому шарі? |
| `hh` / `rpc` | hinted-handoff queue/errors, RPC failures/retries | Чи є міжвузлова проблема Enterprise-кластера? |

Наявність і спосіб доступу до цих метрик у нашому керованому Cloud 1 треба перевірити. Відсутність метрики в UI не доводить відсутність події.

## Чотири основні сигнатури

| Гіпотеза | Сильні докази | Що може ввести в оману | Перше безпечне обмеження |
|---|---|---|---|
| Дорогий або завислий query | `queriesActive`/duration ростуть; `SHOW QUERIES` показує довгий конкретний текст; CPU/latency збігаються в часі | Велика відповідь не завжди означає дороге читання; `LIMIT` не обмежує всю роботу | Зупинити повторні refresh/export у джерелі; підготувати точний `qid` і host для погодженого kill |
| Write storm / backfill / retry amplification | `pointReq` або `writeReq` різко зростає; cache/compaction відстають; видно активний import/job; series growth нормальний | HTTP requests не дорівнюють points; 10 000-point batch — один request | Призупинити лише винний bulk/backfill, не весь telemetry path; прибрати агресивний retry |
| Cardinality explosion | `seriesCreated` і `numSeries` мають новий стійкий slope; росте index/RAM; збігається з новим tag value/schema deploy | Більше fields збільшує bytes, але не series cardinality | Зупинити writer із новим tag pattern; зберегти redacted series key; не запускати дорогий exact scan у пік |
| Shard/cache/compaction problem | cache або compaction queue не спадає, є shard/TSM errors, disk pressure; навантаження може бути звичайним | Compaction часто є наслідком write storm або переписування старих points, а не первинною причиною | Прибрати джерело переписувань/backfill; зібрати shard/RP і час; ескалувати Cloud 1 Support |

`No host available` у нашому бекенді — це важливий симптом, але не окрема причина. Один запит, що перевищив 60-секундний timeout, може тимчасово вимкнути єдиний host у pool конкретного інстансу. Після цього одночасно падають queries, writes і `/ping`, а основний writer може втратити batch.

## Перші 10 хвилин інциденту

1. **Зафіксувати UTC-вікно.** Початок, перший користувацький симптом, постраждалі функції, поточний статус. Не округляти «десь біля першої».
2. **Розділити read і write impact.** Графіки повільні? Writes відхиляються? Дані надходять із прогалинами? Jobs накопичуються?
3. **Зберегти app-side докази.** Порахувати `No host available`, `Couldn't write`, `BULK ERROR`, timeout за instance/job у тому самому вікні.
4. **Перевірити активне навантаження.** У доступному Cloud 1 monitor зіставити query rate/duration/concurrency, write points/errors, RAM, CPU, disk, cache/compaction і series growth.
5. **Перевірити конкретні queries.** Якщо окремо погоджено read-only доступ, зняти один snapshot `SHOW QUERIES`; не опитувати його tight loop-ом.
6. **Сформувати 2–3 гіпотези.** Для кожної записати прогноз: «якщо це X, маємо побачити Y».
7. **Зменшити blast radius.** Спочатку кероване джерело навантаження: refresh, export, bulk job або дубльований cron. `KILL QUERY` — після фіксації доказів та явного погодження.
8. **Перевірити відновлення.** Не лише CPU: latency, error rate, active queries, write success, cache/queue і відсутність нових втрат.

## Діагностичні команди: що вони дають

```sql
SHOW QUERIES;
```

Поточний список дає `qid`, node, `tcp_host`, query text, database, duration і status. В Enterprise kill має використовувати ідентифікатор та точний host із цього snapshot:

```sql
-- Не виконувати без окремого погодження.
KILL QUERY 53 ON "data-node:8088";
```

```sql
SHOW STATS;
SHOW STATS FOR 'httpd';
SHOW STATS FOR 'queryExecutor';
SHOW DIAGNOSTICS;
```

`SHOW STATS` — моментальний стан і counters після останнього restart. `SHOW DIAGNOSTICS` — build, uptime, runtime та конфігурація, включно з `query-timeout`, `max-concurrent-queries`, `max-select-*` і `log-queries-after`. Назви доступних компонентів залежать від версії; спочатку дивимося загальний результат, а не перебираємо багато запитів.

### Як прочитати `SHOW STATS FOR 'queryExecutor'`

`queriesActive` показує кількість активних запитів у момент знімка. `queriesExecuted` і `queriesFinished` накопичують запуски й завершення від старту процесу. Перемикач `Past 1h` у Data Explorer застосовується до запитів із часовим діапазоном. `SHOW STATS` повертає поточні значення лічильників.

Для швидкості запуску відніми попереднє `queriesExecuted` від поточного і поділи на секунди між вимірами. Наприклад, приріст на 120 за 60 секунд дає 2 запити/с. Порівнюй той самий вузол і той самий запуск процесу. Якщо запити стартують швидше, ніж завершуються, і `queriesActive` росте, у `SHOW QUERIES` можна пошукати запити, що залишаються активними. Для минулого проміжку потрібні збережені метрики, зокрема панель `Queries Executed/Sec` у Cloud 1 Co-Monitor. [Метрики Query Executor](https://docs.influxdata.com/enterprise_influxdb/v1/administration/monitor/measurements-internal/#queryexecutor)

## Runbook A: runaway query

1. Зберегти UTC, користувацький симптом, caller/route, redacted query shape, `qid`, node/host, duration і database.
2. Перевірити, чи це одиничний запит або refresh/job, який запускає нові копії.
3. Прибрати повторний запуск у джерелі: скасувати export, зупинити refresh або обмежити endpoint.
4. Якщо запит продовжує шкодити, отримати погодження на `KILL QUERY <qid> ON "<tcp_host>"`. Не вбивати лише за високим CPU без відповідності query та часу.
5. Переконатися, що `qid` зник, нові копії не з'являються, latency та errors відновлюються.
6. Після інциденту виправити time bound, series/field scope, resolution або маршрут raw → daily. Окремо оцінити server-side guardrails із Support.

## Runbook B: write storm або backfill

1. Зіставити rate points/requests/bytes із нормальним baseline та знайти producer: telemetry, FTP, bulk, smoothing `INTO`, backfill або дубльований cron.
2. Перевірити `seriesCreated`: нормальний slope схиляє до volume/rewrite; різкий новий slope — до cardinality problem.
3. Перевірити cache/compaction і write errors. У нашому коді окремо шукати повтор `BULK ERROR` кожні 5 секунд та heap інстансу.
4. Погоджено призупинити лише offending job/import. Основний telemetry writer не вимикати, якщо він не є джерелом.
5. Дочекатися, що input rate нормалізувався, cache/queues спадають, а `writeError`/timeouts перестали рости.
6. Перевірити коректність даних: основний writer відкидає batch після помилки, тому «кластер відновився» не означає «дані не втрачені».

## Практика: два tabletop-інциденти

### Кейс 1. Майже погодинний пік

О 13:00 UTC CPU та write latency виросли. `pointReq` став у 12 разів вищим, `seriesCreated` лишився на baseline, `tsm1_cache.memBytes` росте. У логах одного App Engine instance спочатку timeout, далі `BULK ERROR` кожні 5 секунд. `queriesActive` не вище звичного.

Питання:

1. Яка головна гіпотеза і які дві альтернативи?
2. Який факт відрізняє write volume від cardinality explosion?
3. Що зупиняти першим і що не можна вимикати без додаткових доказів?
4. Які чотири сигнали доведуть відновлення?

### Кейс 2. Повільний річний графік

Oil App відкрив raw-графік за рік. Через 60 секунд endpoint повернув timeout. Одразу після цього на тому самому instance з'явилися `No host available` для alarm query і `Couldn't write 1000 points`. Cloud 1 показує високий query duration, але write rate до timeout був нормальний.

Питання:

1. Що тут є первинною гіпотезою, а що — каскадними симптомами?
2. Який snapshot потрібен до mitigation?
3. Чому restart застосунку може приховати доказ, але не прибрати root cause?
4. Який довгостроковий захист уже випливає з уроків 6–8?

## Коротка перевірка знань

1. `queriesExecuted` зменшився з 500 000 до 3 000. Це автоматично означає, що навантаження впало?
2. CPU високий, але `SHOW QUERIES` порожній. Чи доведено, що причина не в queries?
3. `seriesCreated` не змінився, а `valuesWritten` зріс у 20 разів. Це cardinality explosion?
4. Чому `No host available` не можна одразу записати як outage всього Cloud 1 кластера?
5. Які дані треба зберегти перед погодженим `KILL QUERY`?

### Еталон для самоперевірки

1. Ні. Counter міг скинутися після restart; треба перевірити uptime і rate.
2. Ні. Запит міг уже завершитися, бути в іншому node/моменті, або навантаження може походити від compaction/write. Потрібен часовий ряд і кореляція.
3. Не схоже: fields/values і переписування points збільшують write volume без нових series. Треба звірити `numSeries` та tag/schema changes.
4. У node-influx єдиний host може бути тимчасово вимкнений у pool лише одного application instance після timeout.
5. UTC, `qid`, `tcp_host`/node, database, user/caller, duration, redacted query text, симптоми й поточні метрики.

## Що варто зібрати для InfluxData Support

- точний UTC-інтервал, регіон/кластер і версію Enterprise/Cloud 1, якщо відома;
- очікувана та фактична поведінка, blast radius;
- redacted query shape або write workload, обсяг, time range і частота;
- screenshots/exports Cloud 1 monitoring на одному часовому масштабі;
- app logs із request/job/instance ID, без credentials і connection strings;
- доступні результати `SHOW DIAGNOSTICS` і `SHOW STATS`, попередньо переглянуті на чутливі дані;
- що вже змінили або зупинили та коли.

## Офіційні джерела Enterprise v1

- [`SHOW QUERIES`, `KILL QUERY` і query guardrails](https://docs.influxdata.com/enterprise_influxdb/v1/troubleshooting/query_management/influxql_query_management/)
- [`SHOW STATS`](https://docs.influxdata.com/enterprise_influxdb/v1/administration/monitor/show-stats/)
- [`SHOW DIAGNOSTICS`](https://docs.influxdata.com/enterprise_influxdb/v1/administration/monitor/show-diagnostics/)
- [Метрики `_internal`: query, write, series, cache, compaction](https://docs.influxdata.com/enterprise_influxdb/v1/administration/monitor/measurements-internal/)
- [Логи й tracing операцій TSM](https://docs.influxdata.com/enterprise_influxdb/v1/administration/monitor/logs/)
- [Які дані додати до звернення в Support](https://docs.influxdata.com/enterprise_influxdb/v1/troubleshooting/reporting-issues/)
