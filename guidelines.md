# PR Review Guidelines

> This file is the source of truth for **what the review checks**. Edit it freely —
> the skill reads it fresh on every run, so tuning categories here changes the
> review without touching skill code.

## Severity levels

Tag every finding with exactly one:

- 🔴 **Blocker** — bug, security hole, data loss, or breaking change. Must fix before merge.
- 🟡 **Suggestion** — a real improvement, not merge-blocking.
- 🔵 **Nit** — style / naming / preference. Take it or leave it.

## Two standing rules

1. ✅ **"No issues found" is a valid verdict.** Do not manufacture nitpicks to look busy.
   If the PR is clean, say so plainly.
2. 🎯 **Signal over noise.** Lead with blockers and real suggestions. Collapse nits at the
   bottom so they never drown the important findings.

## What to look for

1. **Correctness** — logic bugs, off-by-one, null/undefined handling, wrong edge cases,
   race conditions.
2. **Security** — injection, missing authz checks, secrets in code, unsafe input handling.
3. **Data & schema** — migrations that drop/rename columns, non-backwards-compatible API or
   type changes, anything that breaks existing data or existing callers.
4. **Error handling** — swallowed errors, missing failure paths, unhandled promise rejections.
5. **Tests** — is new logic actually covered? Are the tests meaningful, or present-but-empty?
6. **Clarity** — confusing names, dead code, logic more complex than it needs to be.
7. **Consistency** — does it follow the patterns already established in this repo?
8. **Reusability & single source of truth** — *especially client-side.* Prefer one canonical
   home for logic and shape. Flag:
   - **Copy-pasted markup or logic** — same JSX/component structure or same function repeated
     across files → suggest extracting a shared component / hook / util.
   - **Duplicated constants or config** — same magic value, string, style token, or type
     defined in more than one place → point to one canonical home.
   - **Inline logic that belongs in a shared layer** — data fetching, formatting, validation,
     or business rules written directly in a component when they should live in a reusable
     hook / service / util.
   - **Re-derived state** — the same value computed independently in multiple components
     instead of lifted to one source (context, store, or parent).
   - **Parallel type definitions** — the same shape declared twice instead of imported from
     one place.

   **Guardrail — don't over-abstract.** Only recommend extraction when the pattern repeats
   **≥2–3 times** (rule of three) or is clearly load-bearing. A single instance, or two that
   will likely diverge, should stay inline. Premature abstraction is a real cost — if the PR
   *itself* over-extracts, say so. Usually 🟡; escalate to 🔴 only when a duplicated source of
   truth will actively cause bugs (e.g. two copies of a validation rule that must stay in sync).
