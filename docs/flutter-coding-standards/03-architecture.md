# 03 — Architecture

The layered architecture is the target for **all** code. Legacy patterns in
older codebases are frozen: never extended with new features, never
half-migrated — a feature moves to the target as a unit or not at all.

## Layers and dependency direction

```text
ui  →  core/app_state  →  core/application  →  core/domain
                                                    ↑
                              core/data  ───────────┘
```

| Layer | Contains | May import | Must never import |
|---|---|---|---|
| `core/domain/<area>/` | Entities, ports (`abstract interface class`), value types, sealed exceptions, pure policies | Dart SDK (+ `equatable`) | Flutter, any backend SDK, any vendor plugin |
| `core/data/<area>/` | Port implementations (`remote/` backend, `local/` device), error mappers, wire DTOs | Domain + **the only place backend SDKs and vendor plugins are imported** | `lib/ui/` |
| `core/application/<area>/` | Use cases, pipelines, orchestration policies, managers | Domain | Flutter, `firebase_*`, **`core/data`** |
| `core/app_state/<area>/` | Global cubits subscribed to a repository stream | Domain, application, `flutter_bloc` | `flutter/material.dart`, backend SDKs |
| `ui/` | Screens, widgets, feature cubits, router | app_state, application (use cases), domain types | `firebase_*`, `cloud_firestore`, `shared_preferences` — any backend SDK |

The only designed exceptions are the bootstrap files — `lib/app.dart` and the
three `lib/main_*.dart` entrypoints — which run before the service locator
exists and therefore cannot sit behind a port. They are enumerated in the
architecture contract test, not waved through informally.

**"If you need to break one of these rules, the design is wrong — pause and
reconsider."** These rules are enforced by a test (see below), not by
convention.

## Where does new logic go

| New piece of logic | Lives in |
|---|---|
| Pure function over domain types (no I/O) | Policy in `domain/<area>/` |
| Backend/platform wrapper (Firebase, prefs, device API) | Port in `domain/<area>/ports/`, implementation in `data/<area>/` |
| Stateless orchestration of repositories / use cases | Use case in `application/<area>/` |
| Long-running background pipeline | Pipeline + steps in `application/<area>/` |
| Global state fed by a repository stream | Cubit in `app_state/<area>/` |
| Per-screen state | Cubit in `ui/screens/<feature>/cubit/` |
| Reusable-widget state | Cubit in `ui/widgets/<widget>/cubit/` |

## Ports (domain interfaces)

- `abstract interface class`, doc-commented per method, with the area's sealed
  exception hierarchy defined alongside (same file or `exceptions/`).
- Split **`<Noun>Reader` / `<Noun>Writer`** and let `<Domain>Repository` be
  nothing more than `implements Reader, Writer`. Consumers depend on the
  **narrowest** port that serves them — a use case that only sends takes the
  `Writer`.
- Ports are granular: auth gates, permission gates, stores, players — each its
  own small interface. Small ports are what make ten-line fakes possible.
- Value types use Dart 3 **extension types** for ids
  (`extension type const ConversationId(String value)`) and enums for
  vocabularies, each enum member doc-commented.

## Data implementations

- Named for the **vendor or mechanism, never `Impl`**:
  `FirebaseAuthRepository`, `HiveChatLocalStore`, `SharedPrefsLocalAddressStore`,
  `PackageInfoInstalledVersionReader`. The class says *how*, the port says
  *what*.
- An adapter that satisfies a port by wrapping legacy code is prefixed
  `Managed*` (`ManagedChatAuthGate`) — the documented bridge during migration.
- Every implementation maps backend exceptions to the sealed domain hierarchy
  at the boundary — see [Error handling](05-error-handling.md).
- Persistence models (Hive classes, wire DTOs) live in `data/`, separate from
  domain entities, with mappers between them. Codecs are `const`, stateless,
  and lossless: decode never throws (degrade to an `Unknown*` variant
  preserving the raw payload); encode is an exhaustive switch so a new variant
  is a compile error.

## Use cases

- `<Verb><Noun>UseCase`, one public `call()` method, invoked as `useCase()`.
- `const` where possible; one or few private final port fields; **under ~200
  lines** — beyond that it is orchestrating multiple intents and must split.
- No Flutter, no `BuildContext`, no `lib/ui/` imports. A use case **answers,
  never acts**: it returns decisions as data (sealed `*Outcome` types), it
  does not show toasts or navigate.
- Managers (`<Domain>Manager`) exist **only for state that must outlive a
  single call**. New behaviour goes in a use case first.

## Services

In the target architecture, "service" means a thin **vendor wrapper** —
`<Vendor><Domain>Service` (`FirebaseRemoteConfigService`,
`SharedPrefsService`) — living in `core/data/` behind a port, or a
cross-cutting infrastructure singleton (`NavigationService`). Services hold no
business logic, never depend on other services, and never surface UI. If you
are about to put a decision in a service, it belongs in a policy or use case.

## Dependency injection — GetIt

One registration site: `lib/core/service_locator/service_locator.dart`, global
`final GetIt sl = GetIt.instance;`, with `setupLocator()` and
`setupFirebaseLocator()` (after `Firebase.initializeApp()`).

- **Register interfaces against implementations:**

  ```dart
  ..registerLazySingleton<AuthRepository>(() => FirebaseAuthRepository(sl<FirebaseAuth>()))
  ```

  Firebase SDK singletons are registered by a dedicated
  `registerFirebaseSdk(sl)` in `core/data/` so the composition root never
  names an SDK type.
- Lifetimes: `registerLazySingleton` for repositories, stores, global cubits
  (prefer lazy over eager — eager makes correctness order-dependent);
  `registerFactory` for use cases and feature cubits;
  `registerFactoryParam` when a per-instance parameter is needed; pure
  policies as `const` singletons. A stateful use case registered as a
  singleton carries a comment saying what the state is.
- One interface can be served by one object playing several narrow roles:

  ```dart
  ..registerSingleton(SharedPrefsService())
  ..registerLazySingleton<LocalUsernameStore>(() => sl<SharedPrefsService>())
  ..registerLazySingleton<PermissionProgressStore>(() => sl<SharedPrefsService>())
  ```

- Where registration **order matters, say so in a comment** at the site.
  Deliberate non-registrations (objects needing runtime parameters) are also
  documented with the reason.
- **Never instantiate a repository, service, or use case directly outside the
  locator.** Inject via `sl<Interface>()` **at construction time only** —
  never in a method body, never in a field initializer
  (`final _x = sl();` is banned; the locator contract test enforces it).
- Classes take dependencies through their **constructor** so they are
  unit-testable without GetIt. The screen-level convenience form is optional
  named parameters defaulting to `sl()`:

  ```dart
  AuthCubit({SignInUseCase? signInUseCase})
      : _signIn = signInUseCase ?? sl<SignInUseCase>(),
        super(const AuthState.idle());
  ```

## Architecture as executable contract

Every app carries four **contract tests** that make this chapter enforceable:

1. **`test/architecture_test.dart`** — walks `lib/` and asserts: domain is
   free of Flutter and backend imports; application is free of Flutter,
   backend, **and `core/data`** imports; backend SDKs and vendor plugins
   appear only in `core/data` (plus the enumerated bootstrap files); UI never
   touches a backend. Known legacy violations live in an allowlist that is a
   **ratchet, not an exemption list**: a new violation fails, and an entry
   that stops violating also fails (it must be removed). Never add an entry to
   make a red test green.
2. **l10n contract test** — key parity across all locales, every key
   described, every key consumed.
3. **Router contract test** — no duplicate paths, every path constant
   reachable, guards asserted per route.
4. **Service-locator contract test** — every registration resolves; no cubit
   or use case resolves a dependency in a field initializer.

## Migration playbook (per feature)

1. **Read first** — the legacy code, the rules, the reference feature, prior
   worklogs.
2. **Domain** — ports + sealed types, pure Dart.
3. **Data** — implement the ports; map exceptions at the boundary.
4. **Application** — one use case per intent.
5. **App state** — global cubits if the feature owns global state.
6. **Presentation** — thin cubits, sealed states, no side effects inside.
7. **Consumer migration** — point every consumer at the new surface in one
   surgical sweep.
8. **Delete legacy** — remove the old manager/service once consumers compile.
9. **Tests** — add tests at each layer; delete tests of deleted classes.

Do not mix patterns within a commit (except the consumer-migration sweep). The
`git log --oneline` of a migration branch should read like a table of
contents.
