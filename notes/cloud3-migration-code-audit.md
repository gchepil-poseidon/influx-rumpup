# Аудит бекенду на сумісність з InfluxDB 3

Статичний розбір `pai-backend` (`origin/develop`, `81b563db`, 2026-12-03) без production-запитів. Мета — знайти все, що зламається або змінить поведінку після переходу з Cloud 1 на InfluxDB 3, і грубо оцінити переробку. Базу знахідок узято з [аудиту InfluxQL](influxql-backend-audit.md). Цільовий продукт ще не обрано. Обмеження нижче однакові для Cloud Dedicated, Serverless і Clustered, якщо не сказано інше.

## Що каже документація InfluxDB 3

- Через v1 `/query` **заборонено** `SELECT INTO`, `CREATE`, `DELETE`, `DROP`, `ALTER`, `KILL`, `EXPLAIN`. InfluxQL — лише для читання. [v1 API у Cloud Dedicated](https://docs.influxdata.com/influxdb3/cloud-dedicated/guides/api-compatibility/v1/#database-management-with-influxql-not-supported)
- Retention policies немає. Пара database + RP стає окремою базою з назвою `db/rp`, наприклад `prod/autogen` і `prod/short_lived`. Retention period задається для всієї бази. [DBRP naming](https://docs.influxdata.com/influxdb3/cloud-dedicated/admin/databases/create/#influxql-dbrp-naming-convention)
- Serverless прямо пише, що видалення даних не підтримується. Для Dedicated у документації я знайшов лише видалення баз і таблиць адміністративними засобами, а не точок за tag і часом. **Це питання до підтримки.** [Delete у Serverless](https://docs.influxdata.com/influxdb3/cloud-serverless/reference/cli/influx/delete/)
- InfluxDB 3 Enterprise 3.10+ має row-level delete (`influxdb3 delete rows`) за часовим діапазоном і tag. Обмеження:
  - предикат — лише рівність тегу, з'єднання тільки через `AND`, без `OR`/`IN`/regex;
  - видалення асинхронне, його застосовує compactor, за замовчуванням із затримкою до 24 год (`--row-delete-min-age`);
  - не більше 1000 запитів на видалення в черзі;
  - відома проблема «ghost rows»: частина рядків може лишитися після видалення.

  [Delete data — Enterprise](https://docs.influxdata.com/influxdb3/enterprise/admin/delete-data/)
- **Перезапис точки з тими самими table + tag set + timestamp недетермінований** у Core, Enterprise, InfluxDB 3 Cloud, Dedicated і Clustered, незалежно від затримки між записами. Повернутися й зберегтися може будь-яка версія. Документація рекомендує append-only. [Duplicate points](https://docs.influxdata.com/influxdb3/enterprise/reference/line-protocol/#duplicate-points)
- InfluxQL у v3 не підтримує `SLIMIT`, `SOFFSET` і cardinality-метазапити. Наш код їх не використовує. `ELAPSED()` є в таблиці підтримки Dedicated, але відсутній у списку функцій InfluxDB 3 Cloud. Перевірити на цільовому продукті. [Feature support](https://docs.influxdata.com/influxdb3/cloud-dedicated/reference/influxql/feature-support/)

## Знахідки

Блокер — без зміни коду функція не працює. Ризик — працюватиме, але поведінка може змінитися, потрібен тест.

| # | Що | Де в коді | Тип | Що робити | Оцінка |
|---|---|---|---|---|---:|
| 1 | **Smoothing `MOVING_AVERAGE … INTO`** щохвилини для OL-сенсорів і в перерахунках | `oilQualityFixedMethods.js:1444-1450`, виконання `dataService.js:534-583` | Блокер | Читати вікно, рахувати ковзне середнє в JS і писати через `/write` лише новий хвіст. Це ж прибирає перезапис ~27 год на Cloud 1, тому робити **до міграції** | 5–8 дн |
| 2 | **`DELETE` перед перерахунком** похідних даних: видалити діапазон, потім записати заново | `editDataMethods.js:41-80`. Виклики: `oilQualityFixedMethods.js:1947`, `oilQualityHealthIndicatorMethods.js:1757`, `oilQualityDailyMethods.js:125`, `icmMethods.js:167`, `viscosityMethods.js:564`, `rulMethods.js:224, 453` | Блокер | Перезапис тих самих timestamp у v3 недетермінований, тож «записати поверх» не працює. Асинхронний delete Enterprise теж не підходить напряму: він спрацьовує до 24 год пізніше і невідомо, чи не зачепить щойно записаний перерахунок. Варіанти: версія розрахунку в tag і читання лише актуальної версії, окрема таблиця/база на кожен перерахунок, або підхід, який порадить підтримка. Рішення окремо для кожного типу розрахунку | 10–15 дн |
| 3 | **`DROP SERIES WHERE modelId`** щодня о 01:00 для замінених сенсорів | `deviceReplacement-mongo.js:279-281`, cron `/cron/deleteDeviceReplacementDuplicateData` | Блокер | У v3 cardinality не забиває індекс, тож причина «чистити індекс» зникає. Залишається питання дубля даних під `newDeviceId`: або залишити й не читати, або видаляти, якщо підтримка дасть delete | 1–2 дн + рішення |
| 4 | **Заміна сенсора з `deleteOld`, `moveData`/`mergeData`, ручне `/edit/deleteData`** | `deviceReplacement-mongo.js:115`, `editDataMethods.js:379-415`, `editDataRoutes.js:104, 167` | Блокер | Функції продукту, що реально видаляють дані. Потрібне продуктове рішення: прибрати, приховувати дані на рівні застосунку або delete API | 3–5 дн + рішення |
| 5 | **Щоденне копіювання demo-даних**: `DELETE` у demo і в основній базі, потім `SELECT *` і запис | `demoDataServiceNew.js:98, 148, 375`, cron `/cron/runDemoDataCopyNew` о 02:00 | Блокер | Переписати на «записати поверх» або вимкнути, якщо demo не потрібне | 1–3 дн |
| 6 | **Старт інстансу**: `CREATE DATABASE` і `CREATE RETENTION POLICY "short_lived"` | `src/db/influx.js:11-33` | Ризик: помилку ловить `catch`, лише лог | Прибрати з коду. Бази `prod/autogen` і `prod/short_lived` (5 днів) створити адміністративно | 0,5 дн |
| 7 | **RP у запитах і записах**: читання `"short_lived"."bad_data"`, запис з `retentionPolicy` | `badDataMethods.js:95`, `influxBatchWriterRp.js:57` | Ризик | Перевірити мапінг `db/rp` і що основний writer без RP потрапляє в `prod/autogen` | 1 дн |
| 8 | **Клієнт `node-influx` 5.x через v1-сумісний API**: токен замість пароля, багато statements через `;` у одному GET до ~9 000 символів, формат помилок, частковий запис | `services/influxClient.js`, `dataMethods.js:310-378` | Ризик | Тест на QA. Якщо кілька statements в одному запиті не працюють або повільні, переписати `executeMultiQueries` | 2–4 дн |
| 9 | **Регресія результатів запитів**: 21 функція, ланцюжки subquery до 4 рівнів, `MODE(ELAPSED())`, `FILL`, regex до 270 `modelId` | шаблони R1–R10 з [аудиту](influxql-backend-audit.md#основні-шаблони-читання) | Ризик | Набір порівняльних тестів v1 проти v3 на однакових синтетичних даних: рядки, timestamps, null, типи | 5–8 дн |
| 10 | **Запити без розумної нижньої межі часу**: `FIRST`/`LAST` від 2012 року, runtime hours від останньої заміни масла | R4, R7 в аудиті | Ризик вартості | На Parquet довгий діапазон означає скан багатьох партицій. Зберігати першу й останню точку в Mongo або звузити діапазон | 2–3 дн |
| 11 | **Семантика дублікатів**: smoothing і перерахунки покладаються на те, що повторний запис тієї самої точки перезаписує її | усі шаблони запису | Блокер (підтверджено документацією) | У v3 перезапис недетермінований. Будь-який запис, що повторює вже записану точку, треба прибрати: smoothing — писати лише новий хвіст (п. 1), перерахунки — див. п. 2 ([урок 11](../lessons/11-cloud1-to-influxdb3-migration.md#підсумок-заняття-2026-12-01)) | у п. 1–2 |
| 12 | `withTimeout` не скасовує запит, `KILL QUERY` у v3 недоступний | `helpers/functions.js:855` | Поведінка не змінюється | Нічого не міняти для міграції. Окремо прибрати витратні запити | 0 |
| 13 | Разові скрипти з `SELECT * INTO` через CLI, `dropSeries`, текст CQ | `db_functions/*`, `helpers/influxRPs_CQs.txt` | Не в runtime | Не переносити. За потреби переписати під конкретну задачу | 0 |

## Оцінка

Зміни в коді: **~30–50 людино-днів**, тобто приблизно **1,5–2,5 місяця одного розробника**. Найбільша частина — п. 2 з перерахунками. Сюди не входять POC, перенесення історії та cutover.

| Блок | Дні |
|---|---:|
| Smoothing без `INTO` (п. 1) | 5–8 |
| Перерахунки без `DELETE` (п. 2) | 10–15 |
| Видалення в продуктових функціях: заміна сенсора, move, edit, demo (п. 3–5) | 5–10 |
| Конфігурація, RP, клієнт (п. 6–8) | 3–5 |
| Регресійні тести запитів і довгі діапазони (п. 9–10) | 7–11 |

Оцінка сильно залежить від відповідей підтримки:

1. **Чи можна в цільовому продукті видаляти точки за `modelId` + measurement + час?** В Enterprise це є, але асинхронно, з затримкою до 24 год. Якщо delete доступний, п. 3–5 (заміна сенсора, move, edit, demo) зводяться до API-викликів, бо там затримка не критична. Це економить приблизно 3–6 днів.
2. **Який рекомендований спосіб замінити перерахунок за діапазон**, якщо перезапис недетермінований, а delete асинхронний? Від цього залежить п. 2, найбільша частина оцінки. Попередня надія, що delete API зведе все до **15–25 днів**, тепер виглядає оптимістичною: п. 2 переробляти доведеться в будь-якому разі.

## Що варто зробити незалежно від міграції

- П. 1 (smoothing лише новим хвостом) знижує навантаження вже на Cloud 1. Див. [TODO по Oil Quality](todo-oil-quality-write-load.md#що-робити-кандидати-для-уроку-10).
- П. 10 зменшує вартість читання й на Cloud 1.
- Регресійний набір із п. 9 корисний і як тест перед будь-якими змінами запитів.

## Не перевірено

- Фактичну поведінку на InfluxDB 3: усе вище — з документації та коду.
- Повний перелік місць, де результат перерахунку може мати менше точок, ніж старий. Потрібно для рішення по п. 2.
- `python_functions` і зовнішні сервіси поза цим репозиторієм: у `python_functions` звернень до Influx не знайдено.
