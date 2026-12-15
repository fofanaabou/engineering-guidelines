# DDD & HEXAGONAL ARCHITECTURE — DESIGN RULES

Complements `00-core-rules.md` (dependency rule, one aggregate per transaction, no speculative abstraction).

## Aggregates

- **An aggregate is always complete.** Its reconstitution factory loads every field; no accessor throws because a field "is not loaded"; no `null` state in an aggregate constructor. A process that needs only a few columns uses a named read model, not a half-loaded aggregate.
- **One repository per aggregate.** A single `XxxRepository` port loads and saves the aggregate, with a single mapper. A technical port (lease, lock, outbox relay) never persists business state. *Check: no `INSERT`/`UPDATE` of the aggregate's tables outside its repository adapter.*
- **The root decides.** Transitions, follow-up actions (what to clean, what to delete) and failure reasons are answered by the aggregate (`depotAVider()`, `motifEchec()`), never computed in the application layer.
- **Validate once, where the invariant lives.** Do not re-check in an adapter or a use case what the aggregate already enforces; if a guard must exist twice (memory vs database state), a one-line comment says what each protects.

## Ports and adapters

- **A port exists for a real boundary** and every method has a production caller. *Check: each `*Port`/`*Repository` method has a `git grep` hit in `src/main` outside its adapter.* A method kept ahead of its caller must be required by the ticket's acceptance criteria and say so.
- **One domain service owns a port family.** If two layers call the same ports with the same error translation, move the calls behind one domain service whose API does not throw for expected failures.
- **Ports speak the domain.** Parameters are domain types (`IdentifiantDemande`), not raw `String`s that the adapter re-validates; checked infrastructure exceptions do not cross the port unless the domain handles them explicitly.

## Application layer

- **One result type per boundary.** A result crosses a layer boundary as one type. No "bilan"/"report" type created only to carry data to metrics or logs. *Check: a new `record`/`sealed` type in application has a business consumer.*
- **A use case reads as its steps.** The main method shows the flow (probe, reserve, for each item: process, apply in a transaction, act after commit) in roughly a screen; details are private methods or domain services. More than ~6 collaborators or a >300-line unit test signals misplaced rules.
- **Side effects after commit only.** Irreversible effects (deleting files, sending messages) run after the transaction that justifies them has committed, or through an outbox.
- **One naming convention for use cases**, as the project defines it (e.g. `XxxUseCase.execute(...)`).

## Packages

- Direction between domain packages is explicit and acyclic (verified by ArchUnit); a shared kernel holds guards/value objects used by several domain packages instead of copying them.
