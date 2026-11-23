# Photo Intake

How a photo travels through FaizApp today.

## Path of a photo

```text
Sales rep's phone ──► Telegram servers ──► bot (long polling)
                                              │
                                              ▼
                          job in the photo_jobs table (status pending)
                                              │
                                  one of PHOTO_WORKERS workers
                                     takes and locks the job
                                              │
                                              ▼
                     download largest size (within PHOTO_TIMEOUT)
                                              │
                                              ▼
                                    SHA-256 of the bytes
                                              │
                                              ▼
                                   save to PostgreSQL
                                              │
                                              ▼
                          job done, or retry later on error
```

- The upload from the phone depends on the sender's internet. The bot only starts when Telegram already has the full photo.
- The download depends on the internet of the machine running the bot. On a slow connection it can take tens of seconds, which is why `PHOTO_TIMEOUT` exists.
- Text, commands and buttons are not queued behind photos; the main loop handles them immediately.
- The main loop only stores the job; it never waits for the download.

## Durable queue

Every photo first becomes a row in `photo_jobs`, so it is not lost when the bot stops.

| Status | Meaning |
|---|---|
| `pending` | waiting for a worker (new, or waiting for a retry) |
| `processing` | a worker has taken it and locked it |
| `done` | saved, or rejected as a duplicate |
| `dead` | failed 5 times; the last error is in `last_error` |

- **Lock.** A worker locks the job for `PHOTO_TIMEOUT × 2` (`locked_until`). Two workers never take the same job.
- **Bot stopped mid-job.** The job stays `processing`. When the lock expires, a worker takes it again after the restart.
- **Error** (for example the download failed). The job goes back to `pending` and can be taken again after 15 seconds (`next_attempt_at`). The error text is kept in `last_error`.
- **Same message twice.** Telegram can resend updates after a restart. There is one job per chat and message, so the repeat is ignored.
- **Empty queue.** A worker waits 3 seconds and checks again.
- Finished jobs stay in the table; cleanup is not implemented yet.

## What is stored

| Field | Source |
|---|---|
| user | the sender (existing or newly created pending user) |
| Telegram user ID, message ID | the Telegram message |
| caption | the Telegram message (not interpreted yet) |
| received at | Telegram message date |
| SHA-256 | calculated from the downloaded bytes, unique |
| media_group_id | Telegram album id, `NULL` for a single photo; metadata only, not used for counting |

The photo itself is **not** stored. The Telegram `file_id` is kept only in the queue job (`photo_jobs`), not in `photos`.

## Who is counted

| Sender | Photo stored | Counted | Reply |
|---|---|---|---|
| Sales Representative | ✅ | ✅ | none (log only) |
| Supervisor | ✅ | ✅ | none (log only) |
| Other roles | ✅ | ❌ | none |
| Pending user without role | ✅ | ❌ (counted after a role is assigned) | none |
| Unknown sender (first photo) | ✅ | ❌ | mention + registration link |
| Any sender, duplicate photo | ❌ | ❌ | «Это фото уже было отправлено ранее…» |
| Unknown sender, first photo is a duplicate | ❌ | ❌ | «Это фото уже было отправлено ранее…» + registration link |
| Job could not be stored | ❌ | ❌ | «Не удалось обработать фотографию…» |

## Unregistered senders

1. A photo arrives from a Telegram ID that is not in the database.
2. The sender is created as a `pending` user with the name from Telegram.
3. The photo is saved.
4. The bot replies to the photo with a mention and a link `t.me/<bot>?start=registration`. This also happens when the photo is a duplicate.
5. Opening the link starts registration right away (full name → own contact).
6. The entered name and phone overwrite the pending record; the administrator gets the usual approval request.

The link is sent **exactly once** per person. `users.registration_link_sent_at` (migration 22) is set by one `UPDATE` that matches only a pending user without a phone whose mark is still empty. Only the worker whose `UPDATE` changed the row sends the link, so a retry or several photos processed at the same time do not produce a second mention. If Telegram fails to deliver that one message, the link is not sent again.

## Known gaps

- Photos sent as files, videos and other media are ignored (#65).
