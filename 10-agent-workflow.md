# AI AGENT WORKFLOW

The loop for every task: **Understand → Design → Test first → Implement → Verify → Report.**
Scale the depth to the risk: a typo fix needs no design note; a new aggregate or a contract change does.

---

## 1. Understand (before touching code)

1. Restate the requirement in one or two sentences, in the domain's language. If you cannot, investigate or ask.
2. Identify the bounded context and the service that owns the behavior.
3. Identify the impacted layers (domain / application / infrastructure / web) and contracts (API, events, schema).
4. Find the closest existing implementation in this context and use it as the template.
5. List the acceptance criteria, including failure cases (invalid input, not found, conflict, downstream unavailable, duplicate message).

## 2. Design (proportional to impact)

Before coding, state explicitly:

- **Domain impact** — which aggregate(s), which invariants, which new domain events.
- **Data flow** — entry point → use case → aggregate → port → adapter → outgoing events/calls.
- **Consistency** — what is transactional (one aggregate) and what is eventual (events, saga).
- **Contract impact** — additive or breaking? If breaking, stop and ask (see §6).
- **Failure modes** — what happens on timeout, retry, duplicate delivery, partial failure.
- **Data migration** — schema change? Use expand/contract (see `30-distributed-systems.md`).

For design or architecture tasks, follow `80-design-and-decisions.md`.

## 3. Test first

- For domain logic and bug fixes: write the failing test first (red → green → refactor).
- A bug fix starts with a test that reproduces the bug.
- Choose the cheapest test level that proves the behavior (see `50-testing.md`).

## 4. Implement

- Make the smallest correct change. One business concern per change.
- Decide the layer BEFORE writing code; never default to the controller or the adapter because it is easier.
- Extend existing code before creating new abstractions. Reuse existing patterns; do not invent new ones.
- Do not rename, move, reformat, or refactor unrelated code. Note improvement opportunities in the report instead.
- Do not add a dependency without justification (need, alternatives considered, licence, maintenance status).
- Verify every library API you use in the project's actual version (code, docs) — do not rely on memory.

## 5. Verify (evidence before claims)

Run, in this session, and read the output:

- [ ] Compilation and full test suite of the impacted module(s), including ArchUnit tests.
- [ ] Static analysis / formatter / linter used by the project.
- [ ] New behavior covered by tests, including at least one failure path.
- [ ] No architecture rule violation (dependency direction, layer responsibilities).
- [ ] No new duplication, dead code, or unused abstraction.
- [ ] Contracts: backward compatible, or versioned with a migration path.
- [ ] Logs contain no secret or PII; new operations are observable (logs/metrics/traces).
- [ ] Diff reviewed line by line: every changed line serves the requirement.

If a check cannot be run (missing tool, no environment), say so explicitly. Never report it as passed.

## 6. Stop and ask when

- The requirement is ambiguous AND the interpretations lead to different business behavior.
- The change breaks a public contract (API, event schema) or requires a destructive data migration.
- The change requires a transaction across aggregates or services, or a new synchronous dependency between services.
- A new external dependency, infrastructure component, or architectural pattern seems necessary.
- The change touches authentication, authorization, cryptography, payment, or personal/health data handling.
- Existing code violates these rules in a way that blocks a clean implementation (report it; do not silently work around it or silently copy it).
- Tests fail for reasons unrelated to your change.

When asking: state the question, the options, their trade-offs, and your recommendation.

## 7. Report

End every task with a short report:

- **What** changed and **why** (requirement in one line).
- **Where**: bounded context, layers, files.
- **Evidence**: commands run and their result.
- **Risks & follow-ups**: contract impact, migration, deployment order, known limitations, debt noted.
- **Deviations**: any rule not followed, and why.

## 8. Conflict resolution

- Rule vs explicit user instruction → follow the user, state the trade-off (except Safety constraints).
- Rule vs established codebase convention → follow the convention for consistency, but flag it when the convention violates a Non-Negotiable rule (e.g. domain importing Spring).
- Two valid approaches → choose the one a maintainer with no context understands fastest.
