---
name: effective-coding
description: >
  Apply practical, efficient coding habits when implementing features, fixing bugs,
  refactoring, reviewing code, or changing configuration. Use this skill for coding
  tasks where the user expects a working change, especially in an existing codebase:
  inspect the relevant context first, make the smallest complete change, validate it,
  and report what changed and what remains uncertain. Avoid unnecessary rewrites,
  speculative abstractions, and unrelated cleanup.
---

# Effective Coding

Apply practical engineering habits that keep changes correct, understandable, and operable in the existing system.

## Working principles

- **Understand the local contract first.** Trace the relevant call path, data shape, configuration, and callers before editing. Check how adjacent code handles nullability, errors, compatibility, and naming; preserve established conventions unless they are part of the problem.
- **Make the smallest complete change.** Preserve working behavior and avoid unrelated cleanup or speculative abstractions. Two similar code blocks are acceptable; do not introduce a helper or framework solely to remove this level of duplication. Remove genuinely unused code or dependencies when that is part of the task.
- **Fix the cause, not just the symptom.** Confirm what condition fails, then update the narrowest correct layer. Be careful with predicates, routing/URL composition, query filters, defaults, and state transitions: small boundary mistakes can cause broad regressions.
- **Make edge cases explicit.** Consider empty and null inputs, unusual but valid values, limits and thresholds, retries, overload, partial failures, and compatibility with existing callers. Keep security-sensitive data protected in logs, APIs, persisted state, and configuration; expose only what is needed.
- **Test the behavior that could regress.** Add or adjust focused tests for the changed logic, including meaningful boundary/failure cases. Keep tests aligned with the contract rather than implementation details. Run the narrow test first, then relevant broader checks when practical; report anything not run.
- **Treat performance as a measured constraint.** For hot paths, large datasets, memory use, scheduling, or concurrency, inspect the actual resource behavior and preserve or document the intended tradeoff. Avoid tuning constants without understanding their impact; test the affected partitioning or scheduling behavior.
- **Keep operations diagnosable.** Where a change crosses service or asynchronous boundaries, preserve useful request/correlation identifiers and actionable logs. Avoid logging credentials or sensitive payloads. For hard-to-reproduce external interactions, consider safe request capture/replay or equivalent diagnostics when appropriate.
- **Keep design and implementation in sync.** Update focused design/API/operational documentation when behavior, configuration, deployment, or an integration contract changes. Prefer concise, concrete docs describing parameters, defaults, failure behavior, and operational assumptions.
- **Validate reversals and simplifications.** Deletions and refactors should remove obsolete complexity without silently dropping behavior. Check remaining call sites and tests; when reverting a prior choice, verify the assumptions that motivated the earlier change rather than treating the revert as proof.

## Finish

- Review the diff for scope, accidental changes, secrets, and consistency with the surrounding code.
- Summarize what changed, the checks performed, and any material uncertainty or follow-up needed.
