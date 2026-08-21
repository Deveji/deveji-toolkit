# 15 — Testing

## The rule: code and its test are one change

A pull request that adds behaviour without the tests that pin it is
**incomplete**, not "to be tested later". New functionality ships with **full
test coverage of that functionality** — every layer it touches, happy path,
error cases, and edge cases. Do not skip tests because the code "is simple" —
simple code breaks too. "Hard to test" means "design the seam", not "leave it
out".

## Placement and naming

- `test/` **mirrors `lib/` exactly**: `lib/core/application/auth/x.dart` →
  `test/core/application/auth/x_test.dart`. If you cannot name the test file
  from the source path alone, the placement is wrong. Empty scaffolded mirror
  folders are held with `.git_keep` files so the shape is visible.
- Group by subject, name tests as **behaviour sentences**:

  ```dart
  group('SignInUseCase.call', () {
    test('maps an unknown code to the catch-all, keeping the cause', …);
    test('google cancellation emits Failure.cancelled then idle on ack', …);
  });
  ```

## Per-layer expectations

| Layer | What its tests prove |
|---|---|
| **Domain** | Policies and value types — pure, no doubles at all. Every decision arm. |
| **Data** | Mappers and codecs against fakes: **every error code plus the catch-all**; codec round-trips lossless; unknown input degrades, never throws. |
| **Application** | Use cases: delegation to the right port, outcome mapping, exception pass-through. |
| **Cubits** | Every transition — including every failure reason — via `bloc_test` (`build`/`act`/`expect`). |
| **Widgets** | What the user sees per sealed state; interactions dispatch the right intents. |
| **Contract tests** | Architecture, l10n, router, service locator ([Architecture](03-architecture.md)). |

Router guard tests (needing a Flutter binding) test navigator wiring only —
decision logic is tested on the pure policy. Every `RouteDecision` arm and
every meaningful state-combination for a policy has a test.

**The vendor SDK never appears in a test.** If a class cannot be tested
without Firebase, that is an architecture finding, not a reason for an
integration test.

## Test doubles

Preference order:

1. **Hand-written fakes** for small ports — a private
   `_FakeAuthRepository implements AuthRepository` with call counters and
   recorded arguments. *A fake you can read is worth more than a mock you
   configure.* **Never mock a class you own and could fake in ten lines.**
2. **`mocktail`** when hand-rolling is disproportionate. Private classes:
   `class _MockX extends Mock implements X {}`; `registerFallbackValue(...)`
   in `setUpAll` for non-primitive matchers. (`mockito` is not used.)
3. **`bloc_test`** for cubit transition tests.

Patterns that scale:

- **Recording fakes**: public capture fields (`sendText`, `sendContext`) and
  a settable result — assertions read the fields directly; no `verify` DSL
  needed.
- **Throwing stubs for unexercised dependencies**: a stub cubit built over
  fakes that throw on use, plus an `emitState()` escape hatch — any dependency
  that *is* exercised fails loudly instead of silently misbehaving.
- **Shared fixtures** in `test/<feature>/support/` when several test files
  need the same doubles; named fixture constants (`testConversationId`).
- **Explicit test seams in production code**: optional constructor parameters
  with production defaults (`DateTime Function() now = DateTime.now`,
  `codec = const MessageBlockCodec()`) and `@visibleForTesting` members —
  never reach into GetIt from a test.

Hygiene: `sl.reset()` in `setUp`/`tearDown` when the locator is involved at
all; `Logger.isTestingMode` / silent-logger helpers in `setUpAll`; a shared
`buildTestApp()` widget harness wrapping `MaterialApp` with all localization
delegates (default test locale = the product's primary locale).

## Coverage

- CI runs `fvm flutter test --coverage` on every PR.
- Coverage excludes generated code: `*.g.dart`, `*.freezed.dart`, `*.gr.dart`,
  `lib/l10n/**`.
- **The floor only moves up.** CI keeps a coverage baseline; a PR that drops
  below it fails; when you raise coverage, raise the floor in the same PR.
- The target for non-generated code in new features is **complete coverage of
  the feature's behaviour** — measured per functionality, not gamed per line.
  A line covered by an assertion-free test is not covered.

## Integration & golden tests

- `integration_test/` holds end-to-end flow tests (app launch, auth flow,
  per-module flows), with shared launch helpers. Add a flow test when a
  feature spans multiple screens or platform channels.
- Golden tests are optional; when used, they pin the design-system components
  (the gallery screens are the natural subjects), not whole screens.

## What is deliberately untested

SDK glue dominated by static vendor calls may be exempted — but the exemption
is **written down** in the feature's doc/test file, named class by class, so
"untested" is always a decision, never an accident.
