# Reports

The bot sends merchandising reports to dispatchers by itself, on a schedule, in Dushanbe time (UTC+5). Nobody has to ask for them.

## Schedule

| Time | Report | Receivers |
|---|---|---|
| 12:30 | «Не отправили Мерч за ДД.ММ к 12:30» and «Опоздание на ДД.ММ» | Диспетчер - Мерчендайзинг |
| 16:00 | «Не отправили Мерч за ДД.ММ к 16:00» and «Итоговый отчет по Мерчу за ДД.ММ» | Диспетчер - Мерчендайзинг |
| 16:00 | «Мерчендайзинг с 01.ММ по ДД.ММ» (merch from the 1st of the month) | Диспетчер - Мерчендайзинг and Диспетчер - Аналитика |

- No reports on **Sunday**. Holidays are not handled yet.
- Each section is its **own Telegram message**. A message longer than ~4000 characters is cut into several, always on whole lines.
- Receivers are all **approved** users with the role. The roles are chosen with their own buttons when the admin approves a user.

## What each section shows

| Section | Lines | Rule |
|---|---|---|
| Не отправили | code, full name, territory | a sales rep holds the code and sent **no photos** that day; vacant codes are not listed; empty list: «Нарушений нет. Все отправили» |
| Опоздание | code, full name, territory, time of the first photo | the first photo of the day came after the territory's late time **plus 10 minutes**; empty list: «Опоздавших нет» |
| Итоговый | every SR code: code, full name or «Вакантно», territory, photos, merch | all 51 codes in the dispatcher's order |
| Мерч за месяц | code, full name or «Вакантно», merch | sum of each day's merch from the 1st |

**Late time** is stored per territory (`territories.late_after`): 10:30 everywhere, 10:00 for «Опт Фаровон». A 10-minute grace covers photos taken on time and sent a little later.

**Order of codes** is stored in `sr_codes.position_in_report`: Розница Мултон (SAM), Эрман (SAE), Махеев (SAMah), then Хорека, СМ, РРП (SADV, SADT, SADR, SADG), ОПТ (SADF, SADFT). A new code must get a position, otherwise the database refuses it.

## Merch

- merch = photos ÷ photos per merch of the code's brand (`brand_categories.photos_per_unit`): Мултон and Махеев 4, Эрман/Кампина 2, «Микс СМ» and «Микс ХорекаДи» 2;
- rounding: below half down, half and above up (7 photos at 2 per merch = 4; 9 at 4 = 2; 10 at 4 = 3);
- a day's merch is rounded per day; the month figure is the **sum of the days**, so it always matches the daily reports (two days with 2 photos at 4 per merch: 1 + 1 = 2, not 4 ÷ 4 = 1);
- totals are not stored: every report is counted from `photos`, so photos that arrive after 16:00 still count for their day and appear in the month figure.

## Missed reports

- Every sent report is recorded in `sent_reports` (report day + kind), so a report goes out **once**, also after a restart.
- At start and then once a minute the bot checks **yesterday and today**. If a report time has passed and the report is not recorded, it is sent. A report for yesterday carries «Пропущенный отчёт за ДД.ММ» on top.
- If the bot starts more than two minutes after a report time, it first waits until the photo queue is empty, so photos received while it was off are counted.
- Reports older than one day are not sent; the data is still there for the month figure.

## No receivers

If nobody has the role, the report goes to the **admin** (`ADMIN_TELEGRAM_ID`) with «Нет получателей с ролью …» and a list of everyone whose role contains «Диспетчер», with status, so the admin can see who still needs approval. The report is then recorded as sent, so the admin gets it once.

A report is recorded as sent only when at least one receiver got every message; otherwise the next check tries again.

## Before the first pilot launch

The database is cleaned so everything starts from zero: old users with the role «Диспетчер» (without «- Мерчендайзинг» / «- Аналитика») get no reports, and `sent_reports` rows from test runs would block that day's real reports.
