# 01 — Principles

Everything else in these standards is an application of this chapter.

## Production quality, always

- No "good enough" shortcuts. Handle network failures, malformed data, race
  conditions, and empty states in the first version, not in a follow-up.
- Fix root causes, not symptoms. Prefer explicit over clever.
- Keep the blast radius minimal: touch only what the task needs. A senior
  engineer should be able to ship the diff without comment.
- Every conditional branch has a reason to exist; dead code and unreachable
  branches are removed, never commented out.

## SOLID, with concrete triggers

Abstract principles do not change behaviour; triggers do. Split when any of
these fire:

| Trigger | Action |
|---|---|
| A class or method name contains **"and"** (`loadAndValidate`) | Split into two (`load` + `validate`) |
| A `.dart` file exceeds **~300 lines** | Split |
| A cubit exceeds **~300 lines** or its state union has **more than ~7 variants** | Split by sub-feature |
| A use case exceeds **~200 lines** | It is orchestrating multiple intents — split |
| A `build()` method exceeds **~80 lines** | Extract widgets |
| A constructor pulls in **many unrelated dependencies** | The class does too much |

The principles behind the triggers:

- **Single responsibility** — one class, one reason to change. Use cases stay
  single-intent even when several touch the same repository:
  `SignInUseCase` and `SignOutUseCase` are separate classes.
- **Open/closed** — prefer extending a configurable class (a parameter, a mode
  flag) over creating a near-duplicate variant.
- **Liskov substitution** — implementations honour their port's documented
  contract completely; a fake that satisfies the interface must be a valid
  stand-in in every test.
- **Interface segregation** — split `Reader`/`Writer` ports and depend on the
  narrowest one. A use case that only writes takes a `Writer`, not the full
  `Repository`.
- **Dependency inversion** — high-level code depends on domain interfaces;
  the data layer implements them. See [Architecture](03-architecture.md).

**No god classes.** Use cases compose repositories; they do not inherit from a
base manager. The cautionary tales are real and named: a 673-line
`FirebaseAuthManager` and a 1007-line `AddressCubit` both had to be split
during migration. Do not grow new ones.

## Pure policies over stateful services

When logic is a function of its inputs ("does this address match?", "is an
update mandatory?", "which route decision applies?"), write a stateless policy
class with a single pure method — `const`-constructible, no DI, no
`BuildContext`, trivially unit-testable. Policies live in `domain/<area>/`
when they operate on domain types only, or `application/<area>/` when they
orchestrate several.

## Sealed types over `enum + flag`

Anything with a finite set of variants that carry per-variant data — states,
results, errors, route decisions — is a `sealed class` with `final class`
leaves, pattern-matched exhaustively (`switch` expression, **no `default:`**)
so that adding a variant becomes a compile error at every call site. Reach for
a plain `enum` only when variants carry no data.

## Reuse before creation

Before implementing any new widget, cubit, service, use case, or utility:

1. **Scan the codebase** for something that already serves the purpose —
   search by behaviour and visual/functional role ("bottom toast", "cached
   image", "typed prefs key"), not just by name.
2. **Prefer extending** a configurable class over adding a variant.
   (`JobyScaffold` handling screen and bottom-sheet modes via a parameter is
   the model — not a separate `JobyBottomSheetScaffold`.)
3. **Ask** when one or more plausible reuse candidates exist — list them with
   file paths and the minimal adaptation; don't silently choose.
4. **Record the decision** in the PR under "Reuse candidates considered".

## The ratchet

Quality metrics move in one direction only:

- Analyzer/custom-lint finding counts **only go down**. A change never adds a
  finding; whatever it touches, it leaves clean.
- Coverage floors **only go up**. "Coverage is a floor you raise, never
  lower."
- Architecture-violation allowlists are **ratchets, not exemption lists**: a
  new violation fails the build, and an entry that no longer violates must be
  removed. Never add an entry to make a red check green.

Existing findings elsewhere are not a blocker for unrelated work — but they
are never an excuse either.

## Quality model (ISO/IEC 25010)

These standards target the ISO/IEC 25010 product-quality characteristics.
Use this mapping when judging whether a rule applies or a trade-off is sound:

| Characteristic | Where these standards address it |
|---|---|
| **Maintainability** (modularity, reusability, analysability, modifiability, testability) | Layered architecture (03), splitting triggers (01), naming (12), linting (14) |
| **Functional suitability** | Definition of Done, acceptance criteria, full functional test coverage (15) |
| **Reliability** (fault tolerance, recoverability) | Error-handling contract, "a failed check never blocks the app" (05) |
| **Security** | Secrets management, dependency pinning, App Check (19) |
| **Usability & accessibility** | Contrast ≥ 4.5:1, `Semantics`, large-font resilience (07, 13) |
| **Performance efficiency** | `const` widgets, builders for lists, no work in `build()`, isolates (13) |
| **Portability** | Flavor system, platform gating (`kIsWeb`), no vendor types above the data layer (02, 03) |
| **Compatibility** | Typed data contracts, lossless codecs, unknown-variant fallbacks (06) |

Testability is not a bonus property — it is a design input. "Hard to test"
means "design the seam", not "leave it out".
