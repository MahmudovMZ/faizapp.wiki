# Configuration

FaizApp reads its settings from environment variables, usually from a local `.env` file. Use `.env.example` in the repository as a template. Never commit `.env`.

```env
TGBOTAPI_TOKEN=<YOUR_TOKEN>
BOT_MODE=polling
ADMIN_TELEGRAM_ID=<YOUR_ADMIN_TELEGRAM_ID>

POSTGRES_HOST=<YOUR_DB_HOST>
POSTGRES_PORT=<YOUR_DB_PORT>
POSTGRES_USER=<YOUR_DB_USER>
POSTGRES_PASSWORD=<YOUR_DB_PASS>
POSTGRES_DB=<YOUR_DB>

PHOTO_TIMEOUT=60s
PHOTO_WORKERS=4
```

## Reference

| Variable | Required | Allowed values | Default | Meaning |
|---|---|---|---|---|
| `TGBOTAPI_TOKEN` | yes | bot token | — | Telegram bot token |
| `BOT_MODE` | yes | `polling` | — | update delivery mode |
| `ADMIN_TELEGRAM_ID` | yes | positive integer | — | receives registration requests; only this user can press admin buttons |
| `POSTGRES_HOST` | yes | host | — | database host |
| `POSTGRES_PORT` | yes | 1–65535 | — | database port |
| `POSTGRES_USER` | yes | — | — | database user |
| `POSTGRES_PASSWORD` | yes | — | — | database password |
| `POSTGRES_DB` | yes | — | — | database name |
| `PHOTO_TIMEOUT` | no | Go duration > 0 (`30s`, `90s`, `2m`) | `60s` | time allowed to process one photo |
| `PHOTO_WORKERS` | no | 1–8 | `4` | number of photos processed at the same time |

Any invalid value stops the bot at startup with an error that names the variable.

## Fixed values (not configurable)

| Value | Setting |
|---|---|
| Timeout for text, commands and buttons | 5 seconds |
| PostgreSQL pool size | 10 connections |
| Queue job lock | `PHOTO_TIMEOUT × 2` |
| Photo attempts before `dead` | 5 |
| Pause before a retry | 15 seconds |
| Worker pause on an empty queue | 3 seconds |
| Long-polling timeout | 30 seconds |

## Common mistakes

- `PHOTO_TIMEOUT=60` without a unit is rejected; write `60s`.
- Do not add `pool_max_conns` to the database settings: the same connection string is used by migrations, which reject it.
- Run only one bot process per token; two long pollers with one token conflict.

## Test database

Integration tests use their own variable, `TEST_DATABASE_URL`, which must point to a **separate** database (for example `faizapp_test`), never production. See [[Local Development]].
