# JAVA 25 / SPRING BOOT 4 — IMPLEMENTATION RULES

Checkable rules for Java 25, Spring Framework 7 and Spring Boot 4 code. Each rule says how to check it.
Before relying on a library API or property, verify it in the project's version (Context7, the jar's
`META-INF/spring-configuration-metadata.json`, or `javap`), never from memory.

## Types

- **Records first.** An immutable value class that hand-writes `equals`/`hashCode`/`toString` must justify not being a `record`. An optional component stays a nullable record component exposed through a separately named `Optional` accessor (e.g. `causeEventuelle()`). *Check: grep `public boolean equals` in value types.*
- **Impossible states are unrepresentable.** No `case X _ -> throw new IllegalArgumentException(...)` in a `switch` over a sealed type, and no nullable record component that encodes a variant: introduce a sealed sub-hierarchy instead (`sealed interface NonAccessible extends EtatPartage`). *Check: `git grep -nE "case .* _ -> throw"`.*
- **Pattern matching over `instanceof` chains.** Exhaustive `switch` with record deconstruction; unnamed variables `_` for unused bindings and lambda parameters.
- **No redundant data in a result.** A result type does not carry what the receiver already knows (e.g. the expected count the aggregate holds).
- **Static factories only when they add meaning** (validation, naming a case, caching). A factory that only calls `new` is a second path to the same thing: remove it.
- **Precompile regexes** (`private static final Pattern`); never `String.matches` on a hot path. Constants for stateless helpers (`HexFormat.of()`).
- **SQL in text blocks**, bound parameters only.

## Errors

- **Catch what you expect.** In domain and adapters, catch the expected types (`IOException`, `UncheckedIOException`, `InvalidPathException`, a specific domain exception). `catch (RuntimeException e)` is allowed only at a batch, scheduler or message-listener boundary, where it is logged at ERROR. A bug must never become a business outcome. *Check: `git grep -n "catch (.*RuntimeException" src/main` outside boundaries.*
- **Translate at the adapter boundary.** An adapter's exception carries a safe message (system reason such as `FileSystemException.getReason()`, or fixed text), never a path, file name or payload. The domain never needs a "safe message" marker subtype.
- **Unknown errors stay diagnosable without leaking data**: log the exception type plus the first application stack frame (class, method, line), not the message.

## Spring

- **Properties before beans.** A bean that only sets parameters Spring Boot already exposes (`spring.task.scheduling.*`, `spring.task.execution.*`, pools, timeouts) is refused; configure the auto-configured bean through properties. *Check: compare with the jar's configuration metadata.*
- **Declarative transaction guarantees.** Use `@Transactional(propagation = NEVER)` / `MANDATORY` instead of manual `TransactionSynchronizationManager` checks.
- **No bean to work around the proxy.** When one use case needs several successive transactions, inject a `TransactionTemplate` and make each boundary visible (`tx.execute(_ -> ...)`). A class that exists only so that `@Transactional` goes through the proxy is refused.
- **`@ConfigurationProperties` as validated records** (`@Validated`, Bean Validation on components, `@DefaultValue` when a default is part of the contract). Do not duplicate in a record a value only used by a condition: `@ConditionalOnBooleanProperty(name = ..., matchIfMissing = true)` documents it.
- **`AutoCloseable` beans**: rely on `@Bean` destroy-method inference (`close()`/`shutdown()`); do not restate it.
- **Virtual threads** (`spring.threads.virtual.enabled`): never for work that can block in an uninterruptible system call (hard NFS mount, native I/O); note that fixed-delay `@Scheduled` tasks then run on a single `SimpleAsyncTaskScheduler` thread.
- **Constructor injection only**; parameters ordered ports first, `Clock` last; no `Objects.requireNonNull` on Spring-injected collaborators unless the class is also built by hand.

## Observability

- **Identifiers through MDC, not message arguments.** A per-item loop opens `try (var _ = MDC.putCloseable(...))` with the item's identifiers; messages do not repeat them. *Check: grep identifier accessors inside `LOGGER.*(` calls.*
- **Metrics at the decision point**, in one dedicated component per process, not in the scheduler and not fed by a transport-only "report" type. Closed tag sets, derived from enum codes, pre-registered at zero. Use `Counter.builder(...).withRegistry(registry)` (`MeterProvider`) + `withTags(...)` for dynamic tags; a gauge's state object must be strongly referenced by its owner.
- **Never log** secrets, PII, file names, paths, payloads or exception messages that may contain them.

## Comments

- **WHY, once.** A justification lives in one Javadoc; other places refer to it. Remove comments and Javadoc that paraphrase the code.
- **Open business decisions** keep a greppable uppercase marker (e.g. `// PROVISOIRE : ...`) as the project defines it.
