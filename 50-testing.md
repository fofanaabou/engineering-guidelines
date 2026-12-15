# TESTING — RULES

Referenced by `10-agent-workflow.md`.

## Levels

- **Cheapest level that proves the behaviour**: domain rules in plain unit tests (no Spring, no mocks of the domain); adapters against the real thing (temp dirs, Testcontainers); one integration test per end-to-end flow as the safety net. Do not re-test in a use-case test what the aggregate's tests already prove.
- **A use-case unit test over ~300 lines** means rules are in the wrong layer: move them to the aggregate or a domain service, keep the use-case test on orchestration (order of steps, commit before side effects).
- **Hand-written fakes with a call journal** are fine (and clearer than `InOrder`) when the order of calls is the behaviour under test.

## Shape

- Follow the project's naming convention (e.g. English method names + localized `@DisplayName`) on every test, not only some classes.
- **Parametrize instead of copying**: same assertion with different inputs → `@ParameterizedTest` (`@MethodSource`, `@EnumSource`, `@CsvSource`, `@ValueSource`). Configuration properties: one binding test + one parametrized test of rejected values.
- **Test Data Builders** for aggregates and snapshots; no long positional constructors in tests.
- **One action inside `assertThatThrownBy`/`assertThrows`** (Sonar S5778): build arguments and objects in local variables first.
- **No `Thread.sleep`**: use Awaitility for asynchronous conditions; freeze or step the `Clock`.
- **Assert behaviour, not implementation**: outcomes, persisted state, emitted events, exported metric names; avoid asserting exact log text unless the log line is the contract.
- **Shared test utilities** (log capture extension, adjustable clock) live once in test support code, not copied per class.

## Discipline

- A bug fix starts with a test that reproduces it; record the RED output.
- A test that passes before the implementation exists is a finding about the test.
- Never weaken, skip or delete a failing test to get green; delete a test only when it is redundant with another that asserts the same behaviour, and say which.
