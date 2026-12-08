# Status and Roadmap

_Last updated: 2026-12-08 · reflects `develop` after PR #83._

Live progress: [Milestones](https://github.com/MahmudovMZ/faizapp/milestones) · [Open issues](https://github.com/MahmudovMZ/faizapp/issues)

---

## Done

| Area | Pull requests |
|---|---|
| PostgreSQL pool, migrations, integration tests | #25, #38 |
| Registration with own contact, admin approval and rejection | #27 – #30, #36 |
| Roles, work groups, territories, SR-code assignment | #31, #33, #35, #42, #50 |
| Callback parsing, Telegram state handling | #40, #41 |
| Photo intake, SHA-256, exact-duplicate rejection | #43, #44, #46, #48, #51, #53 |
| Photos from unregistered senders + registration link | #55 |
| Role names as constants | #56 |
| Photo counting only for sales representatives and supervisors | #57 |
| Configurable photo timeout (`PHOTO_TIMEOUT`) | #58 |
| Parallel photo workers (`PHOTO_WORKERS`), DB pool of 10 | #59 |
| Telegram album id stored as `media_group_id` | #69 |
| Saved photos logged instead of a reply in the chat | #71 |
| Durable photo queue in PostgreSQL with locks, retries and dead jobs | #72 |
| A retried photo of the same message is saved, not reported as a duplicate | #75 |
| Old in-handler photo path removed | #76 |
| Registration link sent exactly once, also after a duplicate first photo (migration 22) | #77 |
| Merch calculation with half-up rounding; «Микс СМ» = 2 photos per merch (migration 23) | #79 |
| Report order of SR codes (migration 24), daily report data with merch | #80 |
| Roles «Диспетчер - Мерчендайзинг» and «Диспетчер - Аналитика»; late time per territory (migration 25) | #81 |
| Report sections: not sent, late, totals, month-to-date merch | #82 |
| Reports sent on a schedule (12:30, 16:00), missed reports, admin fallback (migration 26) | #83 |

Closed milestones: **Foundation and Configuration**, **Dispatcher Assignment**.

---

## Stage 6 — Reliable photo intake (in progress)

Milestone: [Photo Reports](https://github.com/MahmudovMZ/faizapp/milestone/4)

| Issue | What |
|---|---|
| [#65](https://github.com/MahmudovMZ/faizapp/issues/65) | Photos sent as files and other media |

## Stage 7 — Dispatcher review

| Issue | What |
|---|---|
| [#14](https://github.com/MahmudovMZ/faizapp/issues/14) | Accepted / accepted with comment / rejected |

## Stage 8 — Accounting and adjustments

| Issue | What |
|---|---|
| [#16](https://github.com/MahmudovMZ/faizapp/issues/16) | Rejection and «Исправлено» correction notifications |

## Stage 9 — Scheduled operations

| Issue | What |
|---|---|
| [#17](https://github.com/MahmudovMZ/faizapp/issues/17) | Reminders and daily checks |
| [#18](https://github.com/MahmudovMZ/faizapp/issues/18) | Daily reports and month-to-date merch are done (see [[Reports]]); weekly/monthly reports on request remain |

## Stage 10 — Release readiness

| Issue | What |
|---|---|
| [#67](https://github.com/MahmudovMZ/faizapp/issues/67) | VPS deployment with Docker Compose, backups, monitoring |
| [#19](https://github.com/MahmudovMZ/faizapp/issues/19) | Deployment and environment documentation |
| [#20](https://github.com/MahmudovMZ/faizapp/issues/20) | End-to-end acceptance validation |

## Other open items

| Issue | What |
|---|---|
| [#68](https://github.com/MahmudovMZ/faizapp/issues/68) | Keep the registration step across restarts |

---

## Decisions already taken

- Statistics are kept per user role: only **Sales Representative** and **Supervisor** photos are counted. Other roles just send photos.
- Photos sent before a role was assigned are counted once the role is set.
- Unregistered senders are stored as `pending` users in `users` (no separate table).
- Photos are not stored; only the SHA-256 hash and metadata.
- Normal photos get no reply in the chat; the bot replies only on a duplicate, a new sender or an error.
- Photo processing goes through a queue in PostgreSQL, not Redis or Kafka: 5 attempts, 15 seconds between them, lock = `PHOTO_TIMEOUT × 2`.
- The pilot moves to a VPS after the photo-intake work is finished.
- Merch = number of counted photos ÷ coefficient. Albums are not used for counting: on a weak connection some album photos may never upload ([#61](https://github.com/MahmudovMZ/faizapp/issues/61), [#15](https://github.com/MahmudovMZ/faizapp/issues/15)).
- Rejected users cannot re-apply. Rejection is only for strangers who were not invited; the user circle is narrow, so there is no re-application path ([#66](https://github.com/MahmudovMZ/faizapp/issues/66)).

## Known limitations

- Registration state is in memory and lost on restart (#68).
- Finished queue jobs are not cleaned up yet.
- Reports skip Sundays but not holidays.
- Only missed reports of the day before are sent; older days are not.
- Bot replies in `processPhotoJob` are not covered by tests; that needs a fake Telegram sender.
- Telegram strips EXIF from compressed photos, so the shooting date is unavailable (#65).
- SHA-256 detects only identical bytes, not cropped or re-encoded copies.
