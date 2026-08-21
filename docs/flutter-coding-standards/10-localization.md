# 10 — Localization

## The contract

- Apps ship with **three locales** (default en/es/pl; per product it may be
  e.g. pl/en/uk). `app_en.arb` is the template.
- **Every user-facing string** goes through `context.l10n.<key>` (the
  `BuildContext` extension in `utils/extensions/l10n_extension.dart`). Never
  hardcode UI text.
- A key exists in **all locale files or in none** — added and translated **in
  the same commit**. Partial translations break fallback behaviour.
- Every key in the template file has an `@key` block with a **non-empty
  English `description`**.
- **Every key has a consumer under `lib/`** — orphaned keys fail the l10n
  contract test.
- `l10n-untranslated.json` stays **`{}`** — zero untranslated messages is an
  asserted invariant (CI checks it after `gen-l10n`).
- All code, comments, doc comments, logs, and commit messages are **English**.
  Only user-facing strings are localized.

## `l10n.yaml`

```yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
nullable-getter: false
untranslated-messages-file: l10n-untranslated.json
```

Regenerate with `fvm flutter gen-l10n` after every `.arb` edit. On iOS, a new
locale is also added to `CFBundleLocalizations` in `ios/Runner/Info.plist`.

## Key naming

`camelCase`, **prefixed by the consuming feature, most specific word last**:

```text
settingsThemeDark
profileEditUsernameTooltip
authOtpInvalidCode
```

## Language plumbing

- A single `language_constants.dart` holds `defaultLanguageCode` and the
  flag/display metadata; a drift test asserts it covers exactly
  `AppLocalizations.supportedLocales`.
- Typed failure enums are localized in UI-layer helpers/extensions with
  exhaustive switches ([Error handling](05-error-handling.md)) — never inside
  cubits, never stored in state.
- Validation messages in forms are localized keys like any other string.
- The changelog is the one sanctioned exception to English-only: it is a
  stakeholder-facing digest and follows the product's stakeholder language
  ([Documentation](18-documentation.md)).
