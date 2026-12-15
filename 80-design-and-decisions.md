# DESIGN & DECISIONS — RULES

Referenced by `10-agent-workflow.md`.

- **Source of authority first.** Read the project's specification/design before designing; when sources conflict, follow the project's stated priority order and record the conflict.
- **Separate WHAT from HOW.** Preserve validated behaviour (contracts, guarantees, metrics, configuration keys) when simplifying; a behaviour change is a decision of its own, proposed with its argument.
- **Options, trade-offs, recommendation.** For a non-trivial choice present 2–3 real options, what each costs, and the one you recommend; the user picks when the answer changes what gets built.
- **Record decisions.** A decision that a newcomer would question goes in an ADR (context, decision, alternatives rejected and why, consequences). A judgement call made during execution is logged as `Ruling: <what> — <why> — <cost if wrong>`.
- **Measure accidental complexity.** Count types per concept of the ubiquitous language; a type with no business meaning (transport-only result, proxy workaround, duplicated lookup) must justify itself.
- **Design for the next known ticket, not for speculation.** Make the part that the roadmap will reuse (e.g. a lease pattern) reusable now; do not add extension points nobody has asked for.
- **Review in depth before merge** when a change is large or touches concurrency, persistence or security: one design review and one implementation review, independent of the author.
