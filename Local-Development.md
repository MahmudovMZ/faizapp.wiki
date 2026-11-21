# Local Development

## Requirements

- Go 1.26 or newer
- PostgreSQL
- a Telegram bot token for a **test** bot

## Run

```bash
cp .env.example .env      # then fill in real values
go mod download
go run ./cmd/bot
```

On start the bot:

1. loads and validates `.env` ([[Configuration]]);
2. applies pending migrations from `migrations/`;
3. opens a PostgreSQL pool and pings it;
4. starts long polling and `PHOTO_WORKERS` photo workers (`[HANDLER] starting worker N` in the log).

Telegram keeps undelivered updates for about 24 hours, so a freshly started bot may immediately process photos that were sent while it was off. Jobs left unfinished in `photo_jobs` are picked up again as well.

## Checks

```bash
make check     # gofmt, git diff --check, go mod verify, go vet, go test -race, go build
make hooks     # run the same checks before every git push
```

CI runs the same checks plus `govulncheck` on every push.

## Integration tests

Tests that need a real database have the `integration` build tag and are skipped unless `TEST_DATABASE_URL` is set.

1. Create a separate database, for example `faizapp_test`.
2. Apply all migrations to it.
3. Keep the URL in a local, ignored file such as `.env.test`:

   ```env
   TEST_DATABASE_URL=postgres://user:pass@host:5432/faizapp_test?sslmode=disable
   ```

4. Run:

   ```bash
   set -a; . ./.env.test; set +a
   go test -tags integration -race -count=1 -v ./internal/repository/postgres/
   ```

The tests create rows with random Telegram IDs and delete them afterwards, so they can be repeated.

## Git workflow

```text
feature branch ──► make check ──► commit ──► push ──► pull request ──► review ──► develop
```

- `main` accepts pull requests only from `develop`.
- Every schema change is a numbered `up`/`down` migration pair.
- Never commit `.env`, `.env.test`, tokens or passwords.
