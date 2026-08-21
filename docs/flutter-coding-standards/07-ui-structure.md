# 07 — UI structure

## Screen / Page / Body

| Suffix | Class | Meaning |
|---|---|---|
| `*_screen.dart` | `<Feature>Screen` | A standalone routable destination. Hosts the `BlocProvider` and dispatches on the sealed state. |
| `*_page.dart` | `<Feature>Page` | A sub-view inside a screen (a tab, a step). |
| `*_body.dart` | `<Feature>Body` | The layout widget for a loaded state. |

Folder shape — every feature looks the same:

```text
ui/screens/<feature>/
  <feature>_screen.dart      # @RoutePage() target: provider + state dispatch
  <feature>_body.dart        # layout for the loaded state
  cubit/
    <feature>_cubit.dart
    <feature>_state.dart
  widgets/                   # extracted section widgets, one per file
  bodies/                    # only for screens with multiple loaded layouts
  pages/<page>/              # only for tabbed/multi-page screens (repeats the shape)
  utils/                     # e.g. <feature>_failure_localizer.dart
```

## Widget extraction

- Extract to a **separate file** when a widget exceeds **~80 lines**, is
  reused, or is a named section of the screen.
- A **private class in the same file** is fine only for one-off helpers under
  **~30 lines**.
- **Never write `_buildXxx()` methods that return widgets.** Methods don't get
  their own `BuildContext`, can't be `const`, and defeat the framework's
  rebuild optimization. Compose small widget **classes**.
- Size limits: file < ~300 lines; `build()` < ~80 lines; a screen file past
  ~400 lines belongs in `widgets/`.
- One widget per file in `widgets/`; the file is named after its single public
  class.

## The component library comes first

Each app maintains a `<Client>*` design-system component set in
`lib/ui/widgets/` (e.g. `JobyButton`, `JobyTextField`, `JobyBottomSheet`,
`JobySnackbar`, `JobyScaffold`), catalogued in a reference doc and showcased
in an in-app gallery (`lib/ui/examples/`).

- **Always use the `<Client>*` component instead of the raw Material
  equivalent** where one exists.
- **Configurable over duplicated**: one scaffold with an `isBottomSheet:` mode
  beats a second scaffold class; mutually exclusive parameters are asserted.
- Follow the **reuse-before-creation** procedure
  ([Principles](01-principles.md)) before adding any new component; record
  "Reuse candidates considered" in the PR.
- A new/changed component is verified against the component checklist before
  merge: light + dark theme, all interactive states, responsive behaviour,
  a11y labels, no hardcoded strings, existing usages still render.

Page content sits in the app's standard scaffold/container so horizontal
margins and `SafeArea` are consistent; full-bleed layouts opt out explicitly
(`useMargins: false`), not by hand-rolling padding.

## Feedback: toasts, snackbars, blocking

- One snackbar/toast API per app (`JobySnackbar().showError/…` or
  `ToastMessage.showError/…`), resolved context-free via the navigator key so
  it is callable from anywhere **in the UI layer**.
- Called from widgets and `BlocListener`s only — never from cubits,
  use cases, or repositories.
- Prefer an `isLoading` state on the tapped button over a full-screen input
  barrier; use blocking overlays only when any interaction would corrupt the
  operation.

## Forms

- Forms live in `StatefulWidget`s. `GlobalKey<FormState>` and every
  `TextEditingController` are `final` fields on the `State`, populated in
  `initState`, **disposed individually** in `dispose()`.
- **Never put a controller in a cubit or state class.**
- **Validation is the widget's responsibility** — cubits validate nothing; a
  repository receiving invalid input is a bug in the form. Every validation
  message is a localized key.
- Gate submission on `_formKey.currentState?.validate()`.
- **Normalize at the field** (`inputFormatters` / `onChanged`) so the cubit
  only ever sees values in the shape the backend expects.
- `AutovalidateMode.onUserInteraction` for short forms; submit-only validation
  for long ones.
- **Submission loading state is cubit state**, not a local bool.

## Accessibility

- Text contrast ≥ 4.5:1 — guaranteed by using semantic `ColorScheme` roles,
  broken by hand-picked colors (which the linter forbids anyway).
- `Semantics` labels on interactive elements without visible text.
- Layouts must survive large system font sizes — fixed-height containers
  around text are the usual casualty. Verify at increased font scale before
  merging UI work.

## Platform & web

Apps target iOS, Android, and (where enabled) web. Platform-specific behaviour
is gated with `kIsWeb` / platform checks; mobile-only services register
conditionally in the locator; confirm the web build still compiles when
touching shared UI. Profile/release modes do not run on emulators/simulators.
