# 04 — State management

## Cubit is the default. Bloc needs a named justification.

Every screen uses **flutter_bloc Cubits with freezed sealed state unions**.
Reach for an event-driven `Bloc` only when at least one of these genuinely
holds:

1. **Multiple independent event sources feed one state machine** — e.g. camera
   lifecycle + sensor streams + upload progress fanning into one feature, where
   a serialized, ordered event queue is the point.
2. **Event-sequence handling is needed** — ordering, debouncing, or an
   `EventTransformer`.

**If you cannot name the second event source, it is a cubit.** The
justification goes in the class doc comment. (Reference data point: the
north-star codebase has 50 cubits and 0 blocs; the one production Bloc that
exists wraps a camera/sensor/upload pipeline.)

## Three cubit tiers

| Tier | Location | Registration | Lifecycle |
|---|---|---|---|
| Global app state | `lib/core/app_state/<area>/` | `registerLazySingleton` | Provided once at the tree root via `MultiBlocProvider` (`BlocProvider.value`) |
| Feature/screen | `lib/ui/screens/<feature>/cubit/` | `registerFactory` / `registerFactoryParam` | Per screen mount |
| Reusable widget | `lib/ui/widgets/<widget>/cubit/` | `registerFactory` | Per widget instance |

A global cubit subscribes to **exactly one repository stream**, holds the
`StreamSubscription`, and cancels it in `close()`. Router guards read its
sealed state synchronously.

## State definition

```dart
@freezed
sealed class AuthState with _$AuthState {
  const factory AuthState.idle() = AuthStateIdle;
  const factory AuthState.loading(AuthMethod method) = AuthStateLoading;
  const factory AuthState.failure(AuthFailureReason reason) = AuthStateFailure;
}
```

- A strict **1-to-1 `<feature>_cubit.dart` + `<feature>_state.dart` pair** in
  a `cubit/` folder, named after the **feature**, not the screen class
  (`HomeCubit`, never `HomeScreenCubit`). The cubit file `export`s its state
  file so consumers import one path.
- Leaf classes are **public and feature-prefixed** (`AuthStateLoading`,
  `AppAuthAnonymous`) — not freezed's default `_Loading`. Leaf names are
  public API; unprefixed ones collide across features. Name leaves for the
  *meaning*, not the shape (`SignedIn`, `Reauthenticated`).
- Error leaves carry a **typed reason/code enum** — never a sentence, never
  the exception, never anything needing `BuildContext`. Localization happens
  at render time (see [Error handling](05-error-handling.md)).
- freezed 3 has no `when`/`map` — match with Dart `switch` expressions,
  exhaustively, **no `default:`**, so new variants are compile errors.
- An event-like state variant (a one-shot signal such as
  `navigationRequested`) carries an `int stamp` so Bloc's `==`-deduplication
  cannot swallow a repeat emission.

## The `isClosed` rule

**Guard every `emit` after every `await` — and re-check after each
subsequent `await`, not just once:**

```dart
final route = await _resolveDestinationRoute(user);
if (isClosed) return; // the user may have navigated away during the await
emit(AuthState.success(destinationRoute: route));
```

Navigating away closes the cubit mid-flight; an unguarded `emit` after an
`await` is a crash.

## What a cubit may not do

Cubits are **thin**: each user intent forwards to a single application-layer
collaborator and translates the outcome into a sealed state. Cubits never:

- take or use a `BuildContext`;
- read `l10n` or store localized text in state;
- show toasts/snackbars or dialogs;
- **navigate** — a cubit emits a navigation-request state carrying a sealed
  `NavigationTarget`; the widget's `BlocListener` performs the push;
- call `sl<T>()` inside a method or field initializer (constructor injection
  only);
- own `TextEditingController`s or form keys (those live in widget `State`).

Every cubit (and use case, service, manager) defines
`String get logHeader => 'ClassName';` for consistent logging.

When a caller navigates immediately after invoking a cubit method whose state
a router guard will read, the method must **emit eagerly (synchronously)**
before any `await`, so the guard sees the new state.

## Widget-side conventions

The screen provides and dispatches; the body renders:

```dart
return BlocProvider(
  create: (_) => sl<ExampleCubit>()..init(),
  child: BlocConsumer<ExampleCubit, ExampleState>(
    listener: (context, state) { /* toasts, navigation, dialogs — only here */ },
    builder: (context, state) => switch (state) {
      ExampleLoading() => const Center(child: CircularProgressIndicator()),
      ExampleLoaded(:final data) => ExampleBody(data: data),
      ExampleError(:final code) => ErrorBody(code: code),
    },
  ),
);
```

- **`BlocBuilder`/`builder`** — rendering only, via an exhaustive switch.
- **`BlocListener`/`listener`** — side effects only (snackbars, navigation,
  dialogs), usually with a `listenWhen`.
- Anything calling `context.read<XCubit>()` sits **below** the provider,
  never beside it.
- **Per-principal lifecycles are handled by recreation, not subscription.**
  A feature cubit scoped to one user is remounted with
  `BlocProvider(key: ValueKey(uid), create: …)` under a
  `BlocBuilder<AppAuthCubit>` with `buildWhen` on the uid — the cubit itself
  does not subscribe to auth state. Derive the uid with an exhaustive switch
  so a new auth variant is a compile error at every host page.

## Splitting

A cubit past **~300 lines** or **~7 state variants** splits by sub-feature
(the historical 1007-line `AddressCubit` became `AddressListCubit`,
`AddressFormCubit`, and `AddressPickerCubit`). Do not grow the exceptions that
still exist in legacy code.

## Testing hooks

Cubits are constructor-injected and therefore testable without GetIt. Use
`bloc_test` (`build`/`act`/`expect`) for transition coverage — every
transition, including every failure reason. See [Testing](15-testing.md).
