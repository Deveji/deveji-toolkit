# 13 — Code style

## Imports

- **Absolute `package:<app>/...` imports everywhere in `lib/`.** No relative
  imports. (Both production codebases are at 100% absolute / 0 relative; this
  resolves the older "relative within a feature" guidance in favour of what
  the code actually does.) Tests may use relative imports only for their own
  `support/` fixtures.
- Group: dart core → flutter/packages → project. Directives sorted
  (enforced by the lint set).
- Barrel files are the **exception**, not the rule: one per domain bounded
  context (`chat_domain.dart` with a `library;` directive) — UI and data
  layers import files directly.

## Documentation comments

- Every public class, method, and non-obvious property gets a `///` doc
  comment explaining **what and why** — never restating the name.
  - Bad: `/// The booking manager.`
  - Good: `/// Coordinates booking creation, cancellation, and rescheduling
    between the customer UI and Firebase. Handles payment validation before
    persisting.`
- Document parameters, edge cases, return values, and thrown exceptions.
- Load-bearing design decisions get long docs: a class doc may run 15–25
  lines, name the decision, and reference the issue (`#521`) or ADR.
  Non-obvious mappings get `NOTE —` blocks.
- **Rewrite name-restating docs in any file you touch.** Do not leave bad
  docs behind.
- Inline comments state constraints the code cannot show ("Order matters:
  X subscribes to Y's stream") — not what the next line does.

## No TODOs, no dead code

- `TODO`, `FIXME`, `HACK` comments are banned. File a GitHub issue instead and
  reference it (`// See #123`) only when context is genuinely needed. A
  dangling TODO never gets done — it rots.
- Delete code; never comment it out (git has the history). Remove unused
  imports, variables, methods, classes.
- No old implementations kept behind a boolean "just in case". (Deliberate
  migration flags — `const bool kUseAutoRoute` with a documented flip
  condition — are the exception, and they die with the migration.)

## Type safety

- **Explicit return types on all public APIs** — never rely on inference.
- `dynamic` only at true JSON boundaries.
- Exhaustive `switch` expressions / pattern matching over `is`-chains; sealed
  types for variant data.
- Sound null safety: no `!` unless the value is provably non-null on every
  path — prefer restructuring so the promotion is the compiler's, not yours.

## Functions & control flow

- Functions short and single-purpose; a name containing "and" splits.
- Early returns / guard clauses over deep nesting.
- `final` for every local and field that is not reassigned.
- `=>` for single-expression functions.
- Composition over inheritance.

## Async hygiene

- `await` every `Future`, or mark it `unawaited(...)` **with a reason** —
  never silently fire-and-forget.
- Prefer `async`/`await` over `.then()` chains.
- `Future` for one-shot async, `Stream` for event sequences.
- Re-check `isClosed`/`mounted` after every `await` before touching a cubit
  or `BuildContext`.

## Flutter performance

- `const` constructors everywhere possible; trailing commas on all multi-line
  argument/child lists (both enforced by the lint set).
- `ListView.builder` / `SliverList` for long or dynamic lists — never a
  `Column` with many children.
- No expensive work (network, heavy compute) in `build()`; use `compute()` /
  `Isolate.run()` for CPU-heavy work.
- Compose small widget classes; never `_buildXxx()` helper methods
  ([UI structure](07-ui-structure.md)).

## `pubspec.yaml` discipline

- Every pinned or constrained dependency carries an **inline comment with the
  reason** (CVE, broken version, analyzer compatibility trade). Version bumps
  explain themselves in-file.
- Replacement decisions are recorded where they happen (e.g. "`skeletonizer`
  replaced `shimmer` — unmaintained since 2022").
- Remove dependencies nothing imports; a test-only package never sits in
  `dependencies`.

## Language

All code, identifiers, comments, logs, and commit messages in **English**.
Spelling is maintained via the committed `cSpell.words` list in
`.vscode/settings.json` (domain terms included).
