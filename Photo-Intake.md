# Photo Intake

How a photo travels through FaizApp today.

## Path of a photo

```text
Sales rep's phone ──► Telegram servers ──► bot (long polling)
                                              │
                                              ▼
                                   photos channel (buffer 100)
                                              │
                                  one of PHOTO_WORKERS workers
                                              │
                                              ▼
                     download largest size (within PHOTO_TIMEOUT)
                                              │
                                              ▼
                                    SHA-256 of the bytes
                                              │
                                              ▼
                                   save to PostgreSQL
```

- The upload from the phone depends on the sender's internet. The bot only starts when Telegram already has the full photo.
- The download depends on the internet of the machine running the bot. On a slow connection it can take tens of seconds, which is why `PHOTO_TIMEOUT` exists.
- Text, commands and buttons are not queued behind photos; the main loop handles them immediately.

## What is stored

| Field | Source |
|---|---|
| user | the sender (existing or newly created pending user) |
| Telegram user ID, message ID | the Telegram message |
| caption | the Telegram message (not interpreted yet) |
| received at | Telegram message date |
| SHA-256 | calculated from the downloaded bytes, unique |
| media_group_id | Telegram album id, `NULL` for a single photo; metadata only, not used for counting |

The photo itself and the Telegram `file_id` are **not** stored.

## Who is counted

| Sender | Photo stored | Counted | Reply |
|---|---|---|---|
| Sales Representative | ✅ | ✅ | `Received photos: N` (temporary) |
| Supervisor | ✅ | ✅ | `Received photos: N` (temporary) |
| Other roles | ✅ | ❌ | none |
| Pending user without role | ✅ | ❌ (counted after a role is assigned) | none |
| Unknown sender (first photo) | ✅ | ❌ | mention + registration link |
| Any sender, duplicate photo | ❌ | ❌ | «Это фото уже было отправлено ранее…» |

## Unregistered senders

1. A photo arrives from a Telegram ID that is not in the database.
2. The sender is created as a `pending` user with the name from Telegram.
3. The photo is saved.
4. The bot replies to the photo with a mention and a link `t.me/<bot>?start=registration`.
5. Opening the link starts registration right away (full name → own contact).
6. The entered name and phone overwrite the pending record; the administrator gets the usual approval request.

## Known gaps

- If the first photo of a new sender is a duplicate, no link is sent (#64).
- Several photos from a new sender at the same moment may produce more than one mention (#64).
- Photos sent as files, videos and other media are ignored (#65).
