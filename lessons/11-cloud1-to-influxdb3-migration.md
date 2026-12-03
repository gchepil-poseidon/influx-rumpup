# Урок 11. Міграція з InfluxDB Cloud 1 на InfluxDB 3

Платформа-джерело: InfluxDB Cloud 1 / Enterprise v1 (TSM + InfluxQL).

Цільовий хмарний продукт ще не обрано. У розділах нижче Cloud Dedicated слугує конкретним прикладом. Для Cloud Serverless окремо перевіряємо API, налаштування зберігання та відповідність пар `database + retention policy` бакетам.

## Початок уроку: останнє значення в PSL

Починаємо після практичного уроку 10. За аудитом `getMostRecentValue` читає `LAST(<field>)` за 7–91 добу. Для першої вправи беремо цей шаблон, `wear.board_temp` із карти та синтетичний `modelId`. На цільовому стенді звіряємо значення і timestamp з Cloud 1 на тих самих тестових точках. Обидва хмарні продукти підтримують InfluxQL, а правила маршрутизації v1-запитів до даних у них різні. [Порівняння Cloud Serverless і Cloud Dedicated](https://docs.influxdata.com/influxdb3/cloud-dedicated/guides/prototype-evaluation/#key-differences-between-influxdb-cloud-serverless-and-cloud-dedicated)

Приклади спираються на [карту production-системи](../notes/system-map.md) та [аудит InfluxQL у бекенді](../notes/influxql-backend-audit.md). Урок не потребує production-доступу і не є планом негайного cutover.

## Результат уроку

Після уроку треба вміти:

- пояснити, чому InfluxDB 3 — не просто новіший сервер із тим самим TSM;
- відокремити те, що переноситься майже без змін, від того, що треба перепроєктувати;
- знайти blockers у нашому бекенді до перенесення даних;
- скласти безпечний migration spike: сумісність запису, читання, схеми, похідних обчислень і історії;
- сформулювати критерії cutover та rollback без припущення «v1-compatible = identical».

Головна теза:

> **Міграція складається з трьох різних задач: перенести дані, перенести поведінку застосунку і заново довести операційну безпеку. Сумісний `/write` вирішує лише частину другої задачі.**

## Підсумок заняття 2026-12-01

- Cloud 1 використовує TSM і shard groups. InfluxDB 3 Cloud використовує Parquet в об’єктному сховищі, а SQL виконує DataFusion. Рушій також підтримує InfluxQL. У стандартному режимі `implicit` нові таблиці й поля можуть з’являтися під час запису. Наявні поля мають визначені типи. [Архітектура 3 Cloud](https://docs.influxdata.com/influxdb3/cloud/) · [Режими схеми](https://docs.influxdata.com/influxdb3/cloud/reference/cli/influxdb3/create/database/#schema-mode)
- Cloud 1 підтримується для чинних клієнтів. Для рішення про перехід порівнюємо рахунок, затримку дашбордів і таймаути під час перерахунків. Serverless має публічні ставки, а для InfluxDB 3 Cloud і Cloud Dedicated потрібна комерційна оцінка. Ціль ще не обрано. [Статус підтримки й варіанти](https://docs.influxdata.com/influxdb3/which-influxdb-3/) · [Ціни](https://www.influxdata.com/influxdb-pricing/)
- На QA перевіряємо повний шлях запису, читання й перерахунку. Окремі сценарії для перевірки включають `SELECT … INTO`, видалення й повторний запис похідних точок, запуск застосунку та поведінку v1-клієнта при помилках. У 3 Cloud конфліктний запис із тією самою ідентичністю точки може залишити будь-яке зі значень. [Аудит бекенду](../notes/influxql-backend-audit.md) · [Дублікати в 3 Cloud](https://docs.influxdata.com/influxdb3/cloud/reference/line-protocol/#duplicate-points)

### Обговорений план PSL

1. Узгодити з підтримкою цільовий продукт, ціну, спосіб експорту з керованого Cloud 1 і допомогу на cutover. [Вісім питань англійською для першого дзвінка](../notes/influxdata-support-questions.md)
2. Провести POC на QA з бекендом і телеметрією приблизно 100 production-пристроїв. Перевірити коректність перерахунків, затримки під навантаженням і сплеск записів після відновлення прийому з буферів гейтвеїв.
3. Відрепетирувати скрипт перенесення. На вході бажаний експорт у line protocol від підтримки. Якщо доступний лише `/query`, читати обмеженими порціями й відновлювати line protocol зі збереженням тегів, типів та наносекунд. Для 3 Cloud перевірити `/api/v3/write_lp` з явною точністю, обробкою помилок і повтором того самого батча після таймауту. Відмічати шматок завершеним після підтвердження запису. На QA звірити точки, відтестувати відновлення після збою й заміряти читання, запис і перевірку окремо. [API запису 3 Cloud](https://docs.influxdata.com/influxdb3/cloud/api/write-data/)
4. Перенести основну історію завчасно. Для фінального перенесення визначити, як знайти всі зміни після експорту, включно з пізніми точками зі старими timestamps, перезаписами й видаленнями. Підхід перевірити на QA.
5. На cutover поставити прийом на паузу, дочекатися завершення прийнятих записів і зупинити фонові задачі, які змінюють історію. Гейтвеї буферизують телеметрію. Перенести фінальний залишок і звірити його до відкриття потоку. Цільове вікно паузи 30–60 хвилин. Тривалість перенесення ще треба виміряти.
6. Переключити весь потік на Cloud 3 і перевірити відвантаження буферів. До відновлення прийому можна повернути потік у Cloud 1. Для відкату після відновлення узгодити спосіб повернення записів, які вже прийняв Cloud 3. Базовий сценарій використовує паузу прийому без паралельного запису.

## 1. Що насправді змінюється

Cloud 1 зберігає дані у TSM, індексує series через TSI, ріже історію на shard groups і керує lifecycle через retention policies. InfluxDB 3 Cloud Dedicated використовує колонковий рушій на Rust, Apache Arrow/DataFusion для запитів та Apache Parquet в object storage. За замовчуванням таблиці партиціюються по днях; query engine шукає потрібні partitions і читає потрібні колонки.

| Cloud 1 / Enterprise v1 | Cloud Dedicated | Практичний наслідок |
|---|---|---|
| database + retention policy | database з власним retention period | `prod.autogen` і `prod.short_lived` треба моделювати як окремі цільові databases або свідомо об'єднати з новим lifecycle |
| measurement | table | Назви можуть зберегтися, але кожна table має column limits і єдину schema |
| TSM + TSI + shard groups | Parquet + catalog + partitions в object storage | Старі правила про shard duration і compaction не переносяться буквально |
| series-cardinality як ризик індексу | tag-value cardinality не є тим самим системним лімітом | Не треба механічно переносити старий cardinality budget, але schema та query shape все одно мають ціну |
| InfluxQL як основна мова | SQL і InfluxQL | InfluxQL допомагає сумісності; SQL відкриває нові query patterns, але не є обов'язковим першим кроком |
| `/query` повертає JSON | InfluxQL через v1 `/query`; SQL/InfluxQL через Flight clients | Поточні reads можна перевіряти окремо від майбутнього переходу на SQL |

У Cloud Dedicated база за замовчуванням має ліміти на кількість tables і columns; у документації наведено дефолти 500 tables і 250 columns на table. Наші типові 20–50 fields на сенсор виглядають нижче column limit, але перевіряти треба **повну множину** field keys + tag keys + `time` для кожного measurement, а не один point.

Офіційні джерела: [архітектура storage engine](https://docs.influxdata.com/influxdb3/cloud-dedicated/reference/internals/storage-engine/), [schema design і restrictions](https://docs.influxdata.com/influxdb3/cloud-dedicated/write-data/best-practices/schema-design/), [керування databases](https://docs.influxdata.com/influxdb3/cloud-dedicated/admin/databases/).

## 2. Що переноситься, але все одно потребує тесту

### Line protocol і write API

Cloud Dedicated приймає line protocol через v1-compatible `POST /write` і v2-compatible `POST /api/v2/write`. Отже, форма наших points — measurement, tags, fields і timestamp — переноситься концептуально.

Це **не** означає, що `node-influx` 5.12 можна просто переключити на новий host:

- auth переходить на database token;
- параметр `db` має вказувати на правильну цільову database;
- `rp` лише сумісний параметр, а не окремий storage lifecycle;
- partial write на v1 endpoint може повертати `201 Created`, тоді як наш код і бібліотека могли очікувати іншу семантику;
- треба перевірити timeout, gzip, batch limits, error parsing і поведінку pool;
- запис за старими timestamp може бути відхилено, якщо він поза retention цільової database.

Тому перший spike — не «перенести всю історію», а відправити малий синтетичний batch через **той самий клієнт і той самий код writer-а** та перевірити 100% success, partial failure і retry.

[v1 API compatibility](https://docs.influxdata.com/influxdb3/cloud-dedicated/guides/api-compatibility/v1/) · [write API і статуси](https://docs.influxdata.com/influxdb3/cloud-dedicated/api/data-api/write-data/)

### Read-only InfluxQL

Cloud Dedicated підтримує read-only InfluxQL через v1 `/query`. Багато наших функцій, зокрема `MOVING_AVERAGE()` і `NON_NEGATIVE_DERIVATIVE()`, є в InfluxQL reference для InfluxDB 3. Але реалізація InfluxQL ще має прогалини: наприклад, `SLIMIT` і `SOFFSET` не підтримуються, а cardinality metaqueries не слід вважати переносними.

Правильний доказ сумісності — replay suite з усіх 21 функції/шаблону з [аудиту](../notes/influxql-backend-audit.md), однаковими synthetic fixtures і порівнянням:

- рядків, timestamps і tag grouping;
- null/fill semantics;
- типів колонок;
- результатів nested functions;
- latency та обсягу відповіді.

[InfluxQL feature support](https://docs.influxdata.com/influxdb3/cloud-dedicated/reference/influxql/feature-support/) · [InfluxQL reference](https://docs.influxdata.com/influxdb3/cloud-dedicated/reference/influxql/)

### Правила безпечного query

Time bounds, вузький sensor scope і вибір лише потрібних columns залишаються правильними. Причина вже інша: Cloud Dedicated читає Parquet partitions із object storage, а колонковий формат дозволяє не обробляти невибрані columns. `SELECT *` і довгий time range усе одно розширюють scan.

[Оптимізація queries у Cloud Dedicated](https://docs.influxdata.com/influxdb3/cloud-dedicated/query-data/troubleshoot-and-optimize/optimize-queries/)

## 3. Що в нашому бекенді не переноситься як є

Cloud Dedicated не підтримує через InfluxQL команди, що керують або змінюють дані та databases, зокрема `SELECT INTO`, `CREATE`, `DELETE`, `DROP`, `ALTER`, `EXPLAIN` і `KILL`.

| Наш код Cloud 1 | Чому це blocker | Напрям заміни |
|---|---|---|
| `setupInflux()` робить `SHOW DATABASES`, `CREATE DATABASE`, `CREATE RETENTION POLICY` | InfluxQL provisioning більше не є дозволеним шляхом; RP не є окремим об'єктом storage model | Створювати databases, retention і tokens через Admin UI, `influxctl`, IaC або Management API до старту app; boot лише валідовує конфіг |
| smoothing: `MOVING_AVERAGE(...) INTO` ту саму measurement | `SELECT INTO` не підтримується; поточний алгоритм ще й масово перезаписує старі timestamps | Окремий job: bounded query → обчислення/перевірка → line protocol write; краще писати в окрему derived table/database |
| oil change/backfill: `DELETE ...` перед перерахунком | InfluxQL row delete не підтримується | Перейти до append-only/versioned results, rebuild окремої derived table/database або погодженого documented admin flow |
| щоденний `DROP SERIES WHERE modelId=...` | `DROP SERIES` не підтримується; operation model інша | Припинити залежати від фізичного видалення series; використовувати lifecycle, version/effective-time semantics або окреме rebuild/cleanup рішення |
| `SHOW QUERIES`, `KILL QUERY`, TSM metrics | TSM/shard/cache метрики й v1 query management не є новою observability model | Новий runbook для querier/ingester/object store/partitions і можливостей Cloud Dedicated Support |
| `SHOW SERIES CARDINALITY` як safety signal | Series cardinality більше не той bottleneck, а metaquery може бути непідтриманим | Контролювати columns/tables, partition pruning, bytes scanned, query latency/concurrency і write rejection |

Для downsampling офіційний приклад Cloud Dedicated використовує клієнт: прочитати bounded результат SQL/InfluxQL, сформувати rows і записати їх у destination database. Це найближчий переносний аналог нашого `SELECT INTO`, але scheduler, idempotency, late data і backpressure лишаються відповідальністю системи навколо database.

[Downsampling через client libraries](https://docs.influxdata.com/influxdb3/cloud-dedicated/process-data/downsample/downsample-client-libraries/)

## 4. Найнебезпечніша різниця для нашого smoothing

У Cloud 1 ми звикли до duplicate point identity `measurement + tag set + timestamp` і злиття field set. Документація Cloud Dedicated попереджає: коли points з однаковим primary key (time + tag set) потрапляють в один flush, не можна покладатися на те, яке значення збережеться.

Отже, наш патерн «перерахувати `MOVING_AVERAGE` і перезаписати ті самі timestamps у тій самій measurement» має **дві** незалежні проблеми:

1. `SELECT INTO` не підтримується.
2. Навіть зовнішній query → write не повинен покладатися на overwrite як на надійну update-семантику.

Безпечніший design candidate:

- raw table залишається append-only;
- derived results пишуться в окрему table;
- кожен результат має однозначну версію або calculation timestamp;
- read path явно вибирає чинну версію;
- backfill створює нову версію, а не видаляє великий діапазон перед перерахунком;
- retention для raw і derived задається на рівні окремих databases.

Це candidate для spike, а не готове production-рішення: треба перевірити query cost останньої версії та обсяг додаткових rows.

[Line protocol і duplicate-point guidance](https://docs.influxdata.com/influxdb3/cloud-dedicated/reference/syntax/line-protocol/)

## 5. Як мапити наші databases та retention

Офіційний migration guide рекомендує створювати окрему Cloud Dedicated database для кожної пари v1 database + RP. Для нашої бази початковий mapping-кандидат:

| Cloud 1 | Cloud Dedicated candidate | Retention |
|---|---|---|
| `prod.autogen` | `prod/autogen` | infinite спочатку, доки business retention не узгоджено |
| `prod.short_lived` | `prod/short_lived` | 5d |

Це зберігає семантику `bad_data` окремо від основної історії. Але назви, permissions і client routing треба перевірити на sandbox cluster.

Retention у Cloud Dedicated застосовується на рівні database. Прострочені points перестають бути queryable; фізичне видалення Parquet може відбутися пізніше. Тому не можна переносити v1-інтуїцію «duration + shard-group duration».

[Migration guide 1.x → Cloud Dedicated](https://docs.influxdata.com/influxdb3/cloud-dedicated/guides/migrate-data/migrate-1x-to-cloud-dedicated/) · [Data retention](https://docs.influxdata.com/influxdb3/cloud-dedicated/reference/internals/data-retention/)

## 6. Перенесення історії: окрема workstream

Офіційний шлях для self-managed InfluxDB 1.x — `influx_inspect export -lponly`, потім write line protocol у Cloud Dedicated. Але Cloud 1 є керованим сервісом, і ми, ймовірно, не маємо доступу до source `data` та `wal` directories.

Тому до оцінки термінів треба отримати від InfluxData Support письмову відповідь:

1. який export/backup вони можуть надати для Cloud 1;
2. чи буде він розділений за database/RP;
3. як поводяться schema conflicts і partial writes;
4. яка рекомендована швидкість/backpressure для import;
5. як переносити writes, що надходять під час backfill;
6. як валідувати completeness і timestamps.

Якщо доступний лише query export, історію треба читати bounded time windows і sensor/measurement scopes. Це повільніше та створює навантаження на Cloud 1, тому вікна, concurrency й schedule погоджуються окремо.

## 7. Безпечний migration plan

### Phase 0 — визначити ціль

- Підтвердити точний продукт: Cloud Dedicated чи інший InfluxDB 3.
- Отримати service limits, region, retention, table/column limits, auth і observability.
- Зафіксувати SLO та rollback window.

### Phase 1 — inventory і blockers

- Зняти schema inventory: measurements, усі tag/field keys, types, max columns.
- Перевірити дублікати tag key / field key і type conflicts.
- Перетворити [аудит 21 query function/template](../notes/influxql-backend-audit.md) на executable compatibility suite.
- Окремо виписати всі state-changing statements: `INTO`, `DELETE`, `DROP`, `CREATE`.

### Phase 2 — sandbox spikes

- Write spike тим самим `node-influx` path: success, partial write, timeout, auth, gzip, old timestamp.
- Read spike: типові dashboard, alarm, `getLatestPriorToTs`, runtime hours і nested derivative queries.
- Derived-data spike без `SELECT INTO` та overwrite assumptions.
- Retention і late-data spike для `autogen`/`short_lived` mapping.

### Phase 3 — shadow traffic

- Dual-write невеликий контрольований subset без зміни production read path.
- Порівнювати point counts, last timestamps, sampled raw values і business aggregates.
- Виміряти write errors, latency, query cost і lag derived results.

### Phase 4 — historical backfill

- Переносити по measurement/RP/time window з checkpoint і rate limit.
- Нові writes не повинні губитися або бути перезаписані старим backfill.
- Після кожного window: count + min/max time + sampled values + aggregate checksum.

### Phase 5 — read cutover і rollback

- Спочатку internal/read-only consumers, потім dashboard/alarm paths.
- Rollback — повернення reads на Cloud 1 без вимкнення підтвердженого write path.
- Cloud 1 не видаляти, доки не пройдений agreed validation window і recovery drill.

## 8. Практика на нашому workload

Розклади кожен компонент у одну з категорій: **carry**, **compatibility test**, **redesign**, **replace operationally**.

1. `POST /write` line protocol із `modelId` tag.
2. Dashboard `SELECT ... WHERE modelId=... AND time >= ...`.
3. `SELECT MOVING_AVERAGE(...) INTO "oil_quality" ...`.
4. `CREATE RETENTION POLICY "short_lived" ...` на boot.
5. `DELETE FROM "oil_quality_daily" WHERE modelId=... AND time...`.
6. `SHOW SERIES CARDINALITY` для оцінки ризику.
7. `SHOW QUERIES` + `KILL QUERY` під час інциденту.
8. Історія `prod.autogen` з 2017 року.

### Еталон напряму

| Компонент | Категорія | Чому |
|---|---|---|
| 1 | compatibility test | Endpoint і line protocol сумісні, але auth/status/error semantics треба довести |
| 2 | compatibility test | Read-only InfluxQL підтримується; звіряємо результат і performance |
| 3 | redesign | `SELECT INTO` unsupported і overwrite semantics ненадійні |
| 4 | replace operationally | Provisioning через admin tooling; RP як окремого storage object немає |
| 5 | redesign | InfluxQL `DELETE` unsupported; потрібна нова correction/version model |
| 6 | replace operationally | Cardinality не головний v3 bottleneck; metaquery не є надійним guardrail |
| 7 | replace operationally | Потрібен Cloud Dedicated runbook та нові signals/controls |
| 8 | окрема migration workstream | Export source access, rate, validation і catch-up не вирішуються client compatibility |

## 9. Коротка перевірка знань

1. Якщо наш `node-influx` успішно записав один batch у Cloud Dedicated, чи доведена готовність до міграції?
2. Чому `prod.autogen` і `prod.short_lived` не можна механічно залишити однією database без рішення про lifecycle?
3. Які дві незалежні причини блокують поточний smoothing?
4. Чи означає «infinite series cardinality», що tags і query shape більше не мають значення?
5. Які чотири перевірки потрібні після кожного historical backfill window?

### Еталон для самоперевірки

1. Ні. Доведено лише один happy path; лишаються auth, partial writes, retries, reads, state-changing queries, schema, retention, history й operations.
2. У Cloud Dedicated retention належить database; змішування зробить неможливими різні строки зберігання без нового design.
3. `SELECT INTO` не підтримується, а повторний запис того самого time + tag set не можна використовувати як надійний update.
4. Ні. Висока tag-value cardinality не тисне на TSI як у v1, але filters, partitions, selected columns, table width і обсяг scan визначають cost.
5. Count, min/max timestamp, sampled raw values і business aggregate/checksum; також фіксуємо write rejections.

## Офіційні джерела

- [Use the InfluxDB v1 API with Cloud Dedicated](https://docs.influxdata.com/influxdb3/cloud-dedicated/guides/api-compatibility/v1/)
- [Migrate InfluxDB 1.x data to Cloud Dedicated](https://docs.influxdata.com/influxdb3/cloud-dedicated/guides/migrate-data/migrate-1x-to-cloud-dedicated/)
- [InfluxQL feature support](https://docs.influxdata.com/influxdb3/cloud-dedicated/reference/influxql/feature-support/)
- [Storage engine architecture](https://docs.influxdata.com/influxdb3/cloud-dedicated/reference/internals/storage-engine/)
- [Schema design and restrictions](https://docs.influxdata.com/influxdb3/cloud-dedicated/write-data/best-practices/schema-design/)
- [Data retention](https://docs.influxdata.com/influxdb3/cloud-dedicated/reference/internals/data-retention/)
- [Query optimization](https://docs.influxdata.com/influxdb3/cloud-dedicated/query-data/troubleshoot-and-optimize/optimize-queries/)
- [Downsample with client libraries](https://docs.influxdata.com/influxdb3/cloud-dedicated/process-data/downsample/downsample-client-libraries/)
