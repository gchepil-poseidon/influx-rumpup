# Аудит InfluxQL у робочому бекенді

Станом на 2026-11-30. Виконано за [TODO з аудиту](todo-influxql-backend-audit.md) на робочому комп'ютері. Це статичне читання репозиторію бекенду (`pai-backend`, гілка `develop`, приблизно 470 JS-файлів). Production-запити не виконувались, у бекенді нічого не змінено. Хости, назви баз і секрети не копіювались. Посилання `файл:рядок` вказують на шляхи від кореня репозиторію бекенду.

Продукт: InfluxDB Cloud 1 / Enterprise v1, клієнт npm `influx` (node-influx) 5.12. Семантика функцій: [довідник функцій Enterprise v1](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/functions/), [оператори](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/math_operators/), [explore data](https://docs.influxdata.com/enterprise_influxdb/v1/query_language/explore-data/).

> **Безпека (поза навчанням).** `src/helpers/influxRPs_CQs.txt:2-3` містить у коментарях закомічені host, username і password до Influx. Значення сюди не копіювались. Треба передати команді: замінити пароль і прибрати файл з історії git. Скрипти з `influx -execute` (`src/db_functions/copyDemoDataToDemoDb.js`, `copyTestImportData*.js`) теж передають облікові дані в командному рядку.

## 0. Спільні факти для всіх запитів

| Факт | Де | Наслідок |
|---|---|---|
| `query()` завжди йде як **GET /query**; масив statements склеюється через `;` в один запит | `node_modules/influx/lib/src/index.js:992-1004, 1043` | `SELECT … INTO`, `DELETE`, `CREATE RETENTION POLICY` теж ідуть через GET. Документація v1 вимагає для них POST. **Перевірити**, чи Cloud 1 їх приймає, чи тихо відхиляє (помилки smoothing лише логуються) |
| `dropSeries()` і `createDatabase()` ідуть через POST; `dropSeries` ігнорує `start`/`end` | `index.js:399-411` | `DROP SERIES WHERE modelId` завжди за весь час і по всіх measurements |
| Жоден read не вказує RP | усі шаблони | Читання з default RP (`autogen`). Виняток: `short_lived.bad_data` |
| `executeMultiQueries` пакує statements у GET-запити до ~9 000 символів, по 10 паралельно | `src/data/dataMethods.js:310-378` | Багато дрібних запитів одночасно від одного виклику |
| Фільтр за кількома сенсорами: `"modelId" =~ /id1\|id2\|…/`, до 270 id, regex **без якорів** | `dataMethods.js:22, 101-108` | Regex-match по індексу з високою cardinality `modelId` |
| `withTimeout` лише перестає чекати; HTTP-запит і запит на сервері не скасовуються | `src/helpers/functions.js:855` | Після таймауту запит у кластері працює далі |
| Factor, offset, масштабування, інверсія порогу аларму — у JS після запиту | `dataMethods.js:877-946, 1191` | Арифметичних і побітових операторів у `SELECT` немає |
| Імена measurement, field, функції `queryFunction`, вікна — з Mongo, підставляються без екранування | `queryDataMethods.js:943-947, 1135-1158` | Повний перелік статично невідомий (див. §4) |

## 1. Каталог функцій

Один рядок — одна функція. «Динамічно» означає, що назва функції підставляється як `${type}(…)` у `dataMethods.js:187`.

### Агрегати

| Функція | Що повертає | Форми виклику (знеособлено) | Де |
|---|---|---|---|
| `MEAN` | Середнє значень поля | `MEAN("<f>")` з `GROUP BY time(Nd\|Nh) FILL(none)`; динамічно `${type}` = MEAN; fleet «Average» з regex по `modelId` | `dataMethods.js:187, 203, 215`; `queryDataMethods.js:911`; `oilQualityDailyMethods.js:163, 336, 424`; `reportDataMethods.js:1057, 1961, 2057` |
| `mean(*)` | Середнє для всіх полів | `SELECT mean(*) FROM (SELECT count("<f>") … GROUP BY time(1h) FILL(null))` | `src/services/dataAuditService.js:113-117`; також у тексті CQ `influxRPs_CQs.txt:14-20` (не виконується кодом) |
| `MEDIAN` | Медіана | динамічно `${type}` = MEDIAN (boxplot, таблиці) | `queryDataMethods.js:189, 908` |
| `COUNT` | Кількість не-null значень | динамічно; `COUNT("<f>") … AND <f> != <val>` (аларм stateDuration); `count("<f>")` у subquery | `dataMethods.js:1193`; `queryDataMethods.js:920`; `oilQualityDailyMethods.js:165, 344, 425`; `viscosityMethods.js:329`; `rulMethods.js:255`; `reportDataMethods.js:480, 894, …`; `dataAuditService.js:113` |
| `COUNT(DISTINCT())` | Кількість різних значень | `COUNT(DISTINCT("<maxFeatKey>"))` | `reportDataMethods.js:1415` |
| `DISTINCT` | Унікальні значення | лише всередині `COUNT(DISTINCT())` | `reportDataMethods.js:1415` |
| `SPREAD` | max − min за вікно (приріст лічильника) | `SPREAD("<f>")` з `GROUP BY time(Nd)` для cumulative-полів; динамічно з `valueType: PERIODTOTAL` | `dataMethods.js:195`; `queryDataMethods.js:899, 928`; `oilQualityDailyMethods.js:164` |
| `STDDEV` | Стандартне відхилення | динамічно (z-score у звітах) | `oilQualityDailyMethods.js:423` |
| `MODE` | Найчастіше значення | `SELECT MODE(elapsedVal) FROM (SELECT ELAPSED(<f>,1s) …)` | `dataMethods.js:620` |
| `sum` | Сума | `SELECT sum(filteredElap) FROM (… elapsed …)` | `oilQualityHealthIndicatorMethods.js:1620` |

### Selectors

| Функція | Що повертає | Форми виклику | Де |
|---|---|---|---|
| `LAST` | Останнє значення за часом | динамічно `${type}`, **також default** для невідомого `valueType`; `LAST(<f>) from <m>` без лапок; `LAST("<f>") FROM "<m>"`; `LAST(*)` на широкому `wear` | `queryDataMethods.js:923, 931`; `dataMethods.js:524, 570, 1157, 1160`; `wearDebrisMethods.js:266` |
| `FIRST` | Перше значення за часом | `FIRST(<f>) from <m>` без лапок, діапазон від 2012 року | `dataMethods.js:481` |
| `MAX` | Максимум | decimation `MAX("<f>") GROUP BY time(Nh)`; динамічно; `${alarmQueryType}` для порогу аларму; у звітах | `dataMethods.js:228, 1208, 1216`; `queryDataMethods.js:902, 933`; `reportDataMethods.js:1433`; скрипт `src/db_functions/2026-11_detect_WD_cumulative_mass_issues.js:184` |
| `MIN` | Мінімум | динамічно; `${alarmQueryType}` | `queryDataMethods.js:905`; `dataMethods.js:1212, 1216` |
| `PERCENTILE` | N-й перцентиль | `PERCENTILE("<f>", 25)` / `75` з типів `LOWER_QUARTILE` / `UPPER_QUARTILE` | `dataMethods.js:181, 184`; `queryDataMethods.js:186-192, 914-917` |

### Transformations

| Функція | Що повертає | Форми виклику | Де |
|---|---|---|---|
| `NON_NEGATIVE_DIFFERENCE` | Різниця сусідніх значень, від'ємні відкидаються (скидання лічильника) | найглибший рівень subquery-ланцюжка | `queryDataMethods.js:1001, 1029, 1050` |
| `CUMULATIVE_SUM` | Накопичена сума від початку діапазону запиту | `CUMULATIVE_SUM(non_negative_difference)`, `CUMULATIVE_SUM("<f>")` | `queryDataMethods.js:1000, 1016, 1028, 1040, 1048, 1058` |
| `NON_NEGATIVE_DERIVATIVE` | Швидкість зміни за одиницю часу, без від'ємних | `NON_NEGATIVE_DERIVATIVE(cumulative_sum, 60s)` — швидкість **за хвилину** | `queryDataMethods.js:37, 974, 999, 1015, 1026, 1038` |
| `MOVING_AVERAGE` | Середнє за останні N **точок** (не за час) | у читанні: `MOVING_AVERAGE(non_negative_derivative, N)`, `MOVING_AVERAGE("<f>", N)`; у записі: `MOVING_AVERAGE("<raw>", N) AS "<smoothed>" INTO "<m>" FROM "<m>" … GROUP BY *` | `queryDataMethods.js:997, 1013, 1102`; `oilQualityFixedMethods.js:1245, 1446-1448` |
| `ELAPSED` | Час між сусідніми точками в заданих одиницях | `ELAPSED(<f>,1s)` у `MODE` (інтервал сенсора); `elapsed(<tempKey>,1s)` у runtime hours | `dataMethods.js:620`; `oilQualityHealthIndicatorMethods.js:1622` |
| `difference` | Різниця сусідніх значень (може бути від'ємною) | `abs(difference("cum_<bin>"))` | скрипт `src/db_functions/2026-11_detect_WD_cum_bin_jumps.js:199` |
| `abs` | Модуль | навколо `difference` | там само |

Не знайдено: `DERIVATIVE`, `INTEGRAL`, `TOP`/`BOTTOM`, `SAMPLE`, `HOLT_WINTERS`, `ROUND`/`FLOOR`/`CEIL`, `tz()`. Частину логіки «лічильник → приріст» зроблено в JS, а не в InfluxQL: `wearDebrisMethods.js:507-590`, `oilQualityFixedMethods.js:378-470, 529-626`.

**Підсумок:** 21 різна функція в коді, що виконується (`MEAN`, `mean(*)` як окрема форма, `MEDIAN`, `COUNT`, `DISTINCT`, `SPREAD`, `STDDEV`, `MODE`, `sum`, `LAST`, `FIRST`, `MAX`, `MIN`, `PERCENTILE`, `NON_NEGATIVE_DIFFERENCE`, `CUMULATIVE_SUM`, `NON_NEGATIVE_DERIVATIVE`, `MOVING_AVERAGE`, `ELAPSED`, `difference`, `abs`). Останні дві є лише в разових скриптах.

### Конструкції та statements

| Конструкція | Де |
|---|---|
| `GROUP BY time(Nd) FILL(none)` (N з запиту, перевіряється лише `!isNaN`) | `dataMethods.js:196, 204`; `queryDataRoutes.js:284-285` |
| `GROUP BY time(Nh) FILL(none)` (decimation, N ≥ 1 год) | `dataMethods.js:220, 237` |
| `GROUP BY time(1h) FILL(null)` | `dataAuditService.js:116` |
| `GROUP BY *` | `INTO` smoothing (`oilQualityFixedMethods.js:1448`); `oilSampleMethods.js:469` |
| `GROUP BY <tag>` | **не використовується** |
| `INTO` | лише smoothing (та сама measurement, default RP) і разові CLI-скрипти копіювання |
| Subqueries | ланцюжки глибиною до 4 (`queryDataMethods.js:997-1104`); `MODE(ELAPSED)`; runtime hours (2 рівні); data audit |
| `ORDER BY time DESC LIMIT 1` | `getLatestPriorToTs` (`dataMethods.js:649, 658, 667`); `oilQualityHealthIndicatorMethods.js:360`; `oilQualityOilChangeMethods.js:201`; `reportDataMethods.js:138` |
| `ORDER BY time DESC LIMIT 500` | `badDataMethods.js:98` (`short_lived.bad_data`) |
| Фільтри за field у `WHERE` | `=, !=, >, >=, <, <=` (`dataMethods.js:126-147`); підставлений `"<f>" != 0` для ланцюжків з `NON_NEGATIVE_DIFFERENCE` (`queryDataMethods.js:977-989`) |
| `FROM "m1","m2",…` | експорт CSV (`exportDataMethods.js:700`) |
| `SHOW DATABASES`, `SHOW RETENTION POLICIES`, `CREATE DATABASE`, `CREATE RETENTION POLICY` | старт кожного інстансу (`src/db/influx.js:5-48`) |
| `SHOW TAG VALUES WITH KEY = "oilSampleTypeId"` без `FROM` і часу | `dataMethods.js:439`, лише при видаленні типу проби (`oilSampleType.js:14`) |
| `DELETE [FROM "<m>"] WHERE "modelId"=… AND time…` | `editDataMethods.js:74-80, 128-136`; **без `FROM`** з `editDataRoutes.js:104, 167` — видаляє всі measurements сенсора |
| `DROP SERIES WHERE "modelId"=…` | щоденно 01:00 (`deviceReplacement-mongo.js:279-281`) |
| CQ (`mean(*) INTO … GROUP BY time(30m…24h),*`), `DROP CONTINUOUS QUERY` | лише текст у `influxRPs_CQs.txt`, кодом не виконується |

## 2. Індекс шаблонів і точок входу

### Точки входу, що запускають запити

**In-process цикли** (`src/services/cronService.js`, `setInterval` 60 с, лише при `RUN_CRONS=true`). Захисту від накладання немає: довгий прогін і наступний ідуть паралельно. Скільки інстансів має `RUN_CRONS`, з репозиторію не видно (env у секреті). Інстансів: `app.yaml` 4–8, `app.nee.yaml` 2–6, `app.shell.yaml` 2–4, `app.api.yaml` 1–2.

| Цикл | Що читає й пише |
|---|---|
| `runPostImportCalculations` | Вікно now−900…now−120 с, до 60 сенсорів паралельно. Wear cumulatives, oil/engine hours, HI, oil change, потім **smoothing `INTO`** (шаблон S1) |
| `checkAllDevicesForAlarms` | До 120 сенсорів × 5 алармів. `MIN`/`MAX`/`SPREAD` за 2 год або `cumulativeSeconds`, `stateDurationCheck` (шаблон S3) |
| `processOilChangeQueue` | Перерахунок oil hours, daily, HI від події заміни масла |
| `runProcessLargePackets` | Лише запис |

**App Engine cron** (`cron/prod/cron.yaml`): щогодини `runBackfillingDataFix` (перерахунок до 6 міс.) і `calculateVisc100C`; щохвилини `recalculateMergedDeviceData`; щодня 01:00 `DROP SERIES` для замінених сенсорів, 02:00 копіювання demo-даних (`DELETE` за рік + `SELECT *`), 03:00 `calculateQxDailyValues`; раз на 24 год `setSecondsBetweenPts`; 2-го числа 04:00 місячні звіти; понеділок 00:00 RUL.

**HTTP**: `/data/*` (графіки, таблиці, експорт — Oil App, Admin App, i-alert), `/api/*` (захист: ≤2 000 series і ≤500 тис. точок, default 1 доба), `/edit/*` (delete, move, recalc), `/process/*` (перерахунки fire-and-forget, `allTime=true` можливий для VM та ICM), `/dataAudit/*`.

### Основні шаблони читання

| ID | Шаблон | Функції (порядок обчислення) | Час | Хто викликає |
|---|---|---|---|---|
| R1 | `queryData`: `SELECT <sel> FROM "<m>" WHERE modelId <fieldFilters> time [GROUP BY time() FILL(none)]` | одна з: raw / `*`; `${type}`; `PERCENTILE`; `SPREAD` або `MEAN` за `Nd`; `MEAN`/`MAX` decimation за `Nh` | Завжди t1–t2. Без групування — оцінка ≤11 млн точок (припускає 10-хв дані); з групуванням — **без обмеження** | графіки, таблиці, звіти, API, аларми |
| R2 | `queryData` + `queryFunction` (ланцюжок subquery) | див. §3, приклад 1 | t1 зсунуто назад на 2 × вікно для «прогріву» | ті самі, коли атрибут у Mongo має `queryFunction` |
| R3 | `getLatestPriorToTs`: `SELECT "<f>" … time < t ORDER BY time DESC LIMIT 1` | — | послідовно 19 год → 30 діб → 91 доба, `withTimeout(30 s)` | обробка QX, HI, oil change, wear |
| R4 | `FIRST`/`LAST(<f>)` для першої і останньої точки сенсора | `FIRST`, `LAST` | **від 2012 до now** — усі shards | `setFirstAndLastTime`, wear recalc |
| R5 | `getMostRecentValue`: `LAST(<f>)` | `LAST` | 7–91 доба | ISO, HI, RUL, viscosity |
| R6 | Інтервал сенсора: `MODE(ELAPSED(<f>,1s))` | `ELAPSED` → `MODE` | остання доба | `/cron/setSecondsBetweenPts` |
| R7 | Runtime hours | `elapsed(1s)` → фільтр ≤1 200 с → `sum` | **від останньої заміни масла до now**, без розбиття | calculated feature, latest oil-quality |
| R8 | Денні QX-значення | `MEAN`, `SPREAD`, `COUNT` окремим statement на кожну добу, плюс 2 × `LAST` | одна доба | cron 03:00, звіти < 40 діб (+`STDDEV`) |
| R9 | Звіти | `multiSummaryDataQuery` → `${type}` (`SPREAD`, `MAX`, `MIN`, `MEAN`, `COUNT`, …); `COUNT(DISTINCT)`, `MAX` | період звіту + попередній такий самий | місячний cron, PDF |
| R10 | Копіювання / експорт: `SELECT * FROM "<m>"` | — | шматки по 6 міс., 33, 30 або 7 діб; експорт ≤366 діб (super admin — без обмеження) | move/merge, demo, export CSV, ICM recalc |

### Шаблони запису через InfluxQL

| ID | Шаблон | Що робить |
|---|---|---|
| W1 | `MOVING_AVERAGE … INTO "<m>" FROM "<m>" … GROUP BY *` | smoothing у ту саму measurement, default RP (див. §3, приклад 2) |
| W2 | `DELETE [FROM "<m>"] WHERE modelId AND time` | перед перерахунком processed-даних (до 2 років), demo-копіювання (рік), `/edit/*` |
| W3 | `DROP SERIES WHERE modelId` | щоденне прибирання замінених сенсорів, за весь час |
| W4 | `CREATE DATABASE` / `CREATE RETENTION POLICY "short_lived" … 5d REPLICATION 1` | старт інстансу, якщо бракує |

Звичайні дані пишуться через `/write` (line protocol), а не InfluxQL. Див. [карту системи](system-map.md#write-path-три-буфери-в-памяті-процесу).

## 3. Розбір характерних запитів

### Приклад 1. Швидкість лічильника зі згладжуванням (R2, `movAvgNonNegDerivCumSumNonNegDiff`)

```sql
SELECT LAST("value") FROM (
  SELECT MOVING_AVERAGE(non_negative_derivative, 144) AS "value" FROM (
    SELECT NON_NEGATIVE_DERIVATIVE(cumulative_sum, 60s) FROM (
      SELECT CUMULATIVE_SUM(non_negative_difference) FROM (
        SELECT NON_NEGATIVE_DIFFERENCE("<counter>") FROM "<m>"
        WHERE "modelId" = '<id>' AND "<counter>" != 0
          AND time >= <t1 − 2 доби> AND time <= <t2>))))
```

`queryDataMethods.js:993-1008`. Зовнішній `<sel>` може бути будь-яким варіантом із R1.

1. **Що читається:** усі сирі точки одного поля одного сенсора за [t1 − 2 × вікно, t2]. Обсяг = точки за діапазон, бо кожна трансформація потребує всіх точок.
2. **Що обчислюється:** прирости лічильника без скидань → відновлений монотонний лічильник → швидкість **за хвилину** (одиниця `60s` фіксована) → ковзне середнє на N точок. N = ceil(86 400 / secondsBetweenPts), за замовчуванням 144 (≈ 1 доба при 10-хв даних). `secondsBetweenPts` береться з R6.
3. **Куди йде:** у відповідь API або графік. Нічого не зберігається, кожне читання рахує заново.
4. **Коректність:**
   - `MOVING_AVERAGE` рахує вікно в точках. Пропуски в даних розтягують фактичне вікно в часі.
   - `CUMULATIVE_SUM` стартує з нуля на t1, тому абсолютне значення залежить від t1. Для швидкості це неважливо.
   - Фільтр `!= 0` прибирає нулі **до** різниці: справжнє обнулення лічильника пропускається, а не вважається скиданням.
   - Запізніла точка змінює дві різниці, всі наступні значення `CUMULATIVE_SUM`, дві похідні та наступні N значень ковзного середнього. Оскільки результат не зберігається, наступне читання вже коректне.
   - Точки «прогріву» [t1 − 2 доби, t1] теж потрапляють у результат, якщо їх не відрізають далі. Не перевірено.
5. **Обсяг роботи:** точки за 2 доби + діапазон графіка. Для графіка за рік це увесь рік сирих даних, хоча на екрані ~1 000 точок.

### Приклад 2. Smoothing `INTO` щохвилини (W1)

```sql
SELECT MOVING_AVERAGE("<raw>", 144) AS "<smoothed>"
INTO "oil_quality" FROM "oil_quality"
WHERE time >= <t1 − 1,25 доби> AND time <= <t2 + 1 год> AND "modelId" = '<id>'
GROUP BY *
```

`oilQualityFixedMethods.js:1446-1448`, виконується через `dataService.js:535-583`.

1. **Що читається:** сире поле одного сенсора за діапазон щойно імпортованих точок плюс 1,25 доби «прогріву».
2. **Що обчислюється:** ковзне середнє на N точок. Для raw `oil_quality` N = ceil(86 400 / secondsBetweenPts), межі 12–2 880, за замовчуванням 144. Для processed і HI N = 20 фіксовано.
3. **Куди йде:** назад у **ту саму** measurement як окреме поле, default RP. `GROUP BY *` зберігає tags як tags. Кожен прогін перезаписує ~1,25 доби вже наявних згладжених точок. Звідси write amplification з уроку 4.
4. **Частота й паралельність:** кожні 60 с, до 60 сенсорів, statements пакуються в batches по ~9 000 символів і йдуть **по 10 паралельно**, через GET. Помилки лише логуються. При `RUN_CRONS` на кількох інстансах дедуплікацію забезпечує claim у Mongo. Повний перерахунок (`batchRecalculateQX`, `runBackfillingDataFix` щогодини) шле **до 2 років одним statement**.
5. **Коректність:** запізніла точка в момент T змінює N − 1 наступних згладжених значень (≈ доба). Вони виправляться, лише якщо пізніший прогін покриє T. Видалена сира точка лишає свою згладжену. Порівняй з `RESAMPLE FOR` з уроку 8: тут роль «вікна перерахунку» відіграє lead-in 1,25 доби.

### Приклад 3. Аларм за порогом (R1 + S3, щохвилини)

1. **Точка входу:** `cronService.js:36-60` → `notificationService.js:650` → `alertService.checkForAlertConditionExceedances` (`alertService.js:164-216`).
2. **Що читається:** для кожного сенсора з точками за останні 20 хв: `MIN("<f>")` або `MAX("<f>")` (залежить від `comparison`), або `SPREAD` для cumulative, за [t2 − 2 год або `cumulativeSeconds`, t2]. `comparison` 3 або 4 → `MAX`, 0 або 1 → `MIN`, 2 → `COUNT(… != <val>)`. Інше значення дає `undefined(` — схема Mongo не перевіряє діапазон.
3. **stateDuration** (`dataMethods.js:1114-1248`): один GET із двома `LAST("<f>")` (перед t1 і в [t1, t2]), потім `COUNT` або `MAX`/`MIN` за знайденим діапазоном.
4. **Що визначає обсяг:** не один запит, а **кратність**: до 120 сенсорів × 5 алармів × умови, кожну хвилину. Поріг перевіряється в JS після агрегації — правильний порядок з уроку 6.
5. **Коректність:** вибір точок для перевірки не атомарний між інстансами (`findAll`, потім окреме оновлення статусу).

### Приклад 4. Runtime hours (R7)

```sql
SELECT sum(filteredElap) AS runtimeSec FROM (
  SELECT elap AS filteredElap FROM (
    SELECT elapsed(<oilTemp>, 1s) AS elap FROM <m>
    WHERE "modelId" = '<id>' AND "<oilTemp>" >= <minTemp> AND time …)
  WHERE elap <= 1200)
```

`oilQualityHealthIndicatorMethods.js:1597-1636`.

1. **Що читається:** точки температури масла вище порогу від останньої заміни масла до now. Це **місяці чи роки** одним запитом.
2. **Що обчислюється:** проміжки між сусідніми «гарячими» точками, проміжки > 20 хв відкидаються, решта сумується в секунди роботи.
3. **Коректність:** фільтр за температурою стоїть **до** `elapsed`. Холодні періоди стають великими проміжками між гарячими точками і відкидаються лише тому, що > 20 хв. Запізніла точка може розбити відкинутий проміжок на два прийняті й збільшити години. Результат не зберігається.

### Приклад 5. Пошук попередньої точки (R3, `getLatestPriorToTs`)

Розібрано в уроці 7. З аудиту додалось: `withTimeout(30 s)` не скасовує запит, тож після таймауту гілка 30 діб або 91 доба продовжує працювати на сервері, поки код уже шле наступну.

## 4. Знахідки з коду (факти, не гіпотези)

| # | Знахідка | Де | Наслідок |
|---|---|---|---|
| 1 | `valueType: 'SPREAD'` не має `case` у switch → йде `LAST` | `reportDataMethods.js:1040` → `queryDataMethods.js:897-924` | У звіті замість розмаху показується останнє значення. Схоже на баг (перевірено вручну) |
| 2 | Вікна oil change будуються неправильно: тричі `t2 − 4 × 90d` замість кроку 90 діб | `reportDataMethods.js:1324-1326` | Повторні однакові запити, можливі дублікати подій (перевірено вручну) |
| 3 | `DELETE` без `FROM` з HTTP-маршрутів, `modelId` з `req.query` без екранування | `editDataRoutes.js:104, 167`; `editDataMethods.js:74-80` | Видаляються всі measurements сенсора; можлива InfluxQL-ін'єкція |
| 4 | `stateDuration` для атрибута з `queryFunction` дає `FROM "undefined"` | `queryDataMethods.js:991`; `dataMethods.js:1126` | Аларм не працює для таких атрибутів |
| 5 | Fleet summary для атрибута з `queryFunction`: regex за кількома `modelId` всередині ланцюжка без `GROUP BY "modelId"` | `queryDataMethods.js:109-122` | Трансформації рахуються по перемішаних точках різних сенсорів |
| 6 | `queryFunction` `s0Tc`, `s1Tc`, `s4Tc`, `vmTc` потрапляють у `default` і запит не відправляється | `queryDataMethods.js:1110-1115`; `dataMethods.js:68-77` | Лише лог помилки |
| 7 | `moveData` не чекає запису (`await` бракує) і одразу видаляє джерело; `SELECT *` без `GROUP BY *` перетворює зайві tags на fields | `editDataMethods.js:379-415` | Ризик втрати даних при переміщенні |
| 8 | `multiDeleteData` повертається після першого шматка з 10 | `editDataMethods.js:150-153` | Решта видалень іде без очікування |
| 9 | `influxBatchWriter` і `…Rp` поза DEBUG не мають таймера flush | `influxBatchWriter.js:15-34` | Хвіст < 1 000 points чекає наступного запису |
| 10 | `FIRST`/`LAST`/`ELAPSED` у шаблонах без лапок навколо імен | `dataMethods.js:481, 524, 570, 620` | Ключ з дефісом чи зарезервованим словом зламає запит |

## 5. Гіпотези про вартість (не перевірено, звіряти з моніторингом)

- **Найважчі за формою:** smoothing `INTO` до 2 років одним statement; runtime hours від останньої заміни масла; `FIRST`/`LAST` від 2012; `SHOW TAG VALUES` без `FROM`; `DROP SERIES` і `DELETE` по `modelId` за весь час (усі shards і measurements, важко для TSM і TSI); `getAllOilSamples` без фільтра `modelId`.
- **Кратність:** щохвилинні smoothing (до 60 сенсорів × 10 паралельних batches) та аларми (до 120 × 5); денні QX — окремий statement на кожну добу замість `GROUP BY time(1d)`.
- **Без обмеження обсягу:** графіки з `GROUP BY time()` обходять перевірку 11 млн точок; ланцюжки R2 читають усі сирі точки діапазону.
- **Повтори:** `maxRetries: 4` + неперервні `withTimeout` можуть повторно відправити важкий або неідемпотентний statement (`INTO`, `DELETE`). Перевірити семантику retry в node-influx.
- **GET для `INTO`/`DELETE`/`CREATE RP`:** якщо Cloud 1 їх відхиляє, smoothing і видалення тихо не працюють. Перевірити в документації Enterprise v1 [`/query`](https://docs.influxdata.com/enterprise_influxdb/v1/api/query/) і в логах.

## 6. Покриття аудиту

- **Перевірено:** `src/data/*` (усі файли), `src/services/*`, `src/db/influx.js`, `src/routes/*`, `src/models/**` (deviceReplacement, oilSampleType, device, alarm, table), `src/db_functions/*` (разові скрипти, запускаються вручну через babel-node, з точок входу не імпортуються), `src/helpers/*`, `cron/*/cron.yaml`, `app*.yaml`, `*.sh`, `integration/` (лише моки й тести).
- **Не містять Influx:** `python_functions/`, `psl-migrations/`, `vibrationDataMethods`, `templateMethods`, `gemsSensorMethods`, `calculatedFeatureMethods` (лише викликає R7), `importDataNormalizers`, `dataUtils`. Версійованих шаблонів дашбордів Grafana/Chronograf немає: дашборди — моделі в Mongo.
- **Функцій:** 21 різна (19 у робочому коді + 2 у скриптах).
- **Нерозв'язані динамічні виклики:** `attConfig.queryFunction` і `queryParams` (`windowSeconds`, `windowPoints`, `queryAttKey`) у Mongo; імена measurements (`dataType.key`, `getMeasurementKeys`); тип колонки таблиці; `comparison` аларму; на якому сервісі встановлено `RUN_CRONS`; фактичний default RP.
- **Документація:** MCP `influxdb-docs` під час аудиту потребував повторної авторизації (`/mcp`), тому семантику функцій звірено з посиланнями на довідник Enterprise v1 вище, а не через MCP.
