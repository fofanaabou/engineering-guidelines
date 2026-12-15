# CORE RULES — ABSOLUTE CONSTRAINTS

These rules override every other rule file. Keywords MUST / NEVER / SHOULD / MAY follow RFC 2119.
An explicit user instruction overrides these rules, except Security and Safety: follow the user, state the trade-off in one line.

## Priority Order (resolve every conflict with this order)

1. Correctness — the code does what the requirement says, including failure paths.
2. Security & data protection — no vulnerability, no data leak, no PII exposure.
3. Domain invariants — business rules are never bypassed.
4. Architecture integrity — dependency rule and bounded-context boundaries hold.
5. Operability — the change can be deployed, observed, and rolled back safely.
6. Simplicity (KISS / YAGNI) — the simplest design that satisfies 1–5.
7. Consistency with the existing codebase.
8. Performance — only against a measured problem or a stated budget.
9. Reusability — only when a real second use exists.
10. Personal preference.

## Non-Negotiable Rules

- Dependencies point INWARD only: `web → application → domain` and `infrastructure → application → domain`. The domain depends on nothing.
- The domain NEVER imports a framework (Spring, JPA/Jakarta, Jackson, Kafka, HTTP).
- Every business operation enters through an application use case. Controllers, consumers, and schedulers NEVER call repositories or adapters directly.
- One transaction modifies at most ONE aggregate. Cross-aggregate and cross-service consistency is eventual (events, sagas).
- A service NEVER reads or writes another service's database.
- Public contracts (REST, events, messages) NEVER break without a new version and a migration path.
- Every network call has a timeout. Every retried operation is idempotent.
- State change and event publication are atomic (transactional outbox) — never "save then send".
- No speculative abstraction: an interface exists only for a port, a public contract, a framework boundary, or ≥2 real implementations.

## Safety Constraints

- NEVER swallow an exception or silently ignore an error.
- NEVER trust input: external requests, messages, files, and other services' responses are untrusted.
- NEVER write secrets, tokens, credentials, or PII in code, logs, test fixtures, commit messages, or error responses.
- NEVER disable, skip, or weaken a test, an ArchUnit rule, a linter, or a security check to make the build pass.
- NEVER claim a task is done without fresh evidence (build + tests run in this session).
- NEVER invent an API, configuration property, or library behavior: verify it in the code or the official documentation.
- NEVER run destructive or irreversible operations (data deletion, schema drop, force push, production access) without explicit confirmation.
