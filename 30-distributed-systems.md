# DISTRIBUTED SYSTEMS — RULES

Referenced by `10-agent-workflow.md`. Every service is assumed to run as several instances.

## Scheduled processing across instances

- **Reserve, process, apply.** Reserve a batch with `SELECT ... FOR UPDATE SKIP LOCKED`, set a lease (`locked_until`) and a per-batch token; process outside any transaction; apply each item in its own transaction that re-reads the row `FOR UPDATE` and guards the `UPDATE` on the token. A stale instance can then never commit.
- **The lease is the reusable part.** Model it once (a `Lot`/`Batch` value: token + deadline + items) with generic `reread`/`release` operations; a new scheduled process adds only its selection query. Never copy the lease adapter.
- **Stop at the deadline.** Take the deadline before reserving; stop starting new items once it has passed. Only touch shared resources (files, external systems) under proven ownership: right after reserving, or after a token-guarded commit.
- **Lease writes must not fight optimistic locking.** A JDBC lease update in the same transaction as a JPA entity with `@Version` must not bump the version; prove the combination with an integration test.

## Blocking I/O and timeouts

- **Every network or shared-storage call has a bound.** When the OS call itself cannot be interrupted (hard NFS mount), probe with a bounded wait on a dedicated daemon thread, never start a second probe while one is stuck, and skip the pass without consuming retries.
- **Make a frozen worker visible**: a "last completed pass" gauge per instance, alerted on its age (not summed across instances).

## Retries and idempotency

- **Retry only transient failures** (I/O unavailable, timeouts). Validation errors and bugs are not retried as business failures; bugs surface at ERROR with a counter.
- **Every retried operation is idempotent** (atomic temp-file + rename, upsert, token guard, deduplication key).

## Schema changes

- **Expand / contract.** Add nullable columns or new tables first, deploy code that writes both, backfill, then remove the old path in a later release. Never a destructive migration in the same release as the code that stops using the data.
