# worker

Processes background jobs from the Redis-backed queues defined in
[`@hackhelp/queue`](../../packages/queue/README.md). It currently handles one
queue, `emails`, which sends magic-link and one-time-code login emails.

## Run it locally

Start the dev services with `bun run db:start`, then from the repo root:

```sh
bun --env-file=.env run --filter worker dev
```

`--env-file` is needed because Bun only loads `.env` from the directory a script
runs in, and the variables live in the repo-root `.env`.

## Environment variables

| Variable       | Description                                  |
| -------------- | -------------------------------------------- |
| `DATABASE_URL` | Postgres connection string                   |
| `REDIS_URL`    | Redis connection string, same as the web app |
| `SMTP_URL`     | SMTP server used to send emails              |
| `SMTP_FROM`    | Address emails are sent from                 |

Tracing is configured with the standard `OTEL_*` variables; see
`src/telemetry.ts`.

## Adding a job

See [Adding a new job type](../../packages/queue/README.md#adding-a-new-job-type).
