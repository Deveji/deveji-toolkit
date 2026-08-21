# 11 — Extensions

Extensions are a precision tool with four sanctioned uses. Anything else is a
smell.

## The four sanctioned uses

### 1. Ambient `BuildContext` accessors

The standard way to reach ambient state — one small extension per concern,
in `lib/utils/extensions/`:

```dart
extension AppLocalizationsX on BuildContext {
  AppLocalizations get l10n => AppLocalizations.of(this);
}
```

The canonical set: `context.l10n`, `context.colorScheme`,
`context.textTheme`, `context.customColors`, `context.<client>Text`, plus
narrowly-scoped formatting helpers (`context.formatDuration(minutes)`).
Naming: **`<Thing>X on BuildContext`** (`CustomColorsX`, `JobyTextX`).

### 2. Behaviour co-located with an enum or model

Enums carry their own behaviour via an extension **in the same file as the
type**, instead of `switch` statements scattered across call sites:

```dart
// in shared_prefs_keys.dart, next to the enum
extension SharedPrefsKeyExtension on SharedPrefsKey { String get storageKey => …; }
```

Naming: `<Type>Extension` or `<Type>X`. This includes the UI-layer
`<Domain>ErrorCodeL10n` extensions that map error codes to localized strings
([Error handling](05-error-handling.md)) and analytics-name extensions on
page/state enums.

### 3. Bridges between SDK types and app types

Cross-cutting extensions on framework/third-party types (`DateTime`, `String`,
a vendor `LatLng`) live in `lib/utils/extensions/<subject>_extension.dart`
and keep vendor types out of models:

```dart
extension LatLngConverter on app.LatLng {
  gm.LatLng toGoogleMaps() => gm.LatLng(latitude, longitude);
}
```

### 4. Private, file-local helpers

A mapper or helper used by exactly one file is a **private extension in that
file** (`extension _AuthCredentialMapper on AuthCredential` inside the data
implementation, or an anonymous `extension on T`). It never leaks the concern
outside its layer.

## Placement rule (summary)

| Extension on… | Lives in… |
|---|---|
| `BuildContext`, `DateTime`, `String`, third-party SDK types | `lib/utils/extensions/<subject>_extension.dart` |
| A project type (enum, model, key class) | The same file as the type |
| One file's internal need | That file, `_`-prefixed or anonymous |

## Rules

- Every public extension and member carries a `///` doc comment (enforced by
  `public_member_api_docs`).
- Extension methods act on `this` — a "member" that takes the subject as an
  argument belongs in a plain function, not an extension.
- **Dart 3 extension types** (`extension type const PoiId(String value)`) are
  the idiom for zero-cost typed ids and wrappers in the domain layer.

## What extensions are not for

- **Business logic.** Decisions belong in policies and use cases, where they
  are injected and tested — not hidden on a type via an import.
- **Utility grab-bags.** One extension per concern; a 300-line
  `StringUtils` extension is a splitting trigger like any other class.
- **Working around a type you own.** If you can edit the class, add the
  method to the class.
- **Display fallbacks that hide data problems** — an extension providing
  chained fallback getters is acceptable presentation glue, but the data
  contract belongs in the codec/mapper, not in view extensions.
