# 02 — Project structure

## New apps start from the brick

Every new Deveji Flutter app is generated from the `deveji_flutter_app_pro`
Mason brick (`Deveji-Mason-Pro` repository). The brick encodes these standards
— layered architecture, GetIt, auto_route, freezed 3, flutter_bloc, the token
systems, `deveji_linter`, the contract tests, the `.claude/rules/` set, and
the three-flavor Firebase setup. **The standards are scaffolded, not
hand-rolled.** If the brick and this document disagree, one of them has a bug —
raise it; do not invent a third convention.

Baked-in, non-configurable conventions: the `com.deveji.*` app-id namespace,
three flavors, three languages (en/es/pl by default), Firebase (there is no
offline variant), Firestore region `europe-central2`, TablerIcons.

## Canonical `lib/` layout

```text
lib/
├── app.dart                  # bootstrap: Firebase init, App Check, locator setup
├── main_development.dart     # one entrypoint per flavor — there is NO main.dart
├── main_staging.dart
├── main_production.dart
├── core/
│   ├── domain/<area>/        # pure Dart: entities, ports, value_types, exceptions, policies
│   ├── data/<area>/          # port implementations: remote/ (backend), local/ (device)
│   ├── application/<area>/   # use cases, pipelines, orchestration
│   ├── app_state/<area>/     # global cubits subscribed to repository streams
│   ├── models/               # shared freezed models (grouped by origin)
│   └── service_locator/      # GetIt registration for every layer
├── ui/
│   ├── router/               # auto_route tree + guards/
│   ├── screens/              # one folder per screen: screen + cubit/ + widgets/
│   └── widgets/              # reusable components, incl. the <Client>* design system
├── utils/
│   ├── style/                # tokens: design_tokens, theme, typography, spacing, dimens
│   ├── extensions/           # context.l10n, context.customColors, context.<client>Text
│   ├── logs/                 # Logger, LogHeader
│   ├── tools/                # ToastMessage / snackbars, loading overlays
│   ├── converters/ mappers/ formatters/ helpers/
│   ├── const/                # RoutePaths and other cross-cutting constants
│   └── types/                # Flavor enum and shared enums
└── l10n/                     # .arb files + generated localizations
```

Apps with dual audiences (e.g. customer/vendor) split `ui/screens/` and route
trees into `customer/`, `vendor/`, `shared/` — the audience flag is
presentation/preference state, never auth state; domain code stays
audience-agnostic.

Feature-local code stays inside the feature folder. Promote to a shared
location only when it is genuinely shared.

## Flavors

Three flavors, each a **separate Firebase project**, selected by the `Flavor`
enum (`lib/utils/types/flavor_types.dart`) passed into the app's
`initialize(flavor:)`:

| Flavor | App/bundle id | Firebase project | Entrypoint |
|---|---|---|---|
| development | `<id>.dev` | `<fb>-dev` | `lib/main_development.dart` |
| staging | `<id>.stg` | `<fb>-stg` | `lib/main_staging.dart` |
| production | `<id>` | `<fb>` | `lib/main_production.dart` |

- **There is no `lib/main.dart`.** Every run and build specifies `--flavor`
  and `-t`. Android flavor names are lowercase; iOS scheme names are
  capitalized (`--flavor Production`).
- Firebase SDK options ship as three **local path packages**
  (`local_firebase_development` / `_staging` / `_production` in
  `firebase_<flavor>/`); `lib/app.dart` is the only file that imports them.
- Firestore rules, indexes, and Remote Config templates live per flavor under
  `firebase_<flavor>/`. Always pull the latest from Firebase before editing
  the local copies. Firebase CLI work starts with `cd firebase_<flavor>`.
- **The production project holds live user data.** Be extra careful with every
  write, deploy, and rules change.

## Flutter SDK — pinned with FVM

- `.fvmrc` holds the exact Flutter version and is the single source of truth;
  CI reads it too, so runners cannot drift from local machines.
- **Prefix every command with `fvm`** (`fvm flutter …`, `fvm dart …`). A bare
  `flutter` uses whatever is on `PATH` — that is how a project once drifted
  three minor versions from CI.
- `.vscode/settings.json` pins `dart.flutterSdkPath` to the FVM SDK and is
  committed, together with launch configurations for all flavor × mode
  combinations.
- Bumping the SDK is its own PR: `fvm use <version>`, verify with analyze,
  test, **and** an iOS + Android release build — the native toolchain is what
  breaks, not the Dart code.

## Code generation

freezed, json_serializable, auto_route, and l10n output is generated:

```bash
fvm dart run build_runner build --delete-conflicting-outputs   # 5–15 min — NEVER cancel
fvm flutter gen-l10n                                           # after editing lib/l10n/*.arb
```

Full clean rebuild:

```bash
fvm flutter clean && fvm dart run build_runner build -d && fvm flutter gen-l10n && fvm flutter pub get
```

- Generated files (`*.g.dart`, `*.freezed.dart`, `*.gr.dart`, generated
  localizations) are **never hand-edited**, excluded from analysis and
  coverage, and gitignored (the brick default) — a fresh checkout runs codegen
  before it compiles.
- Long operations (`build_runner`, `pub get`, release builds) take 5–45
  minutes. **Never cancel them.**

## Repository furniture every app carries

- `.claude/rules/` — the path-scoped rule files (the machine-readable form of
  these standards); `CLAUDE.md` as the entry point; `AGENTS.md` and
  `.github/copilot-instructions.md` **generated** from them — never
  hand-edited.
- `docs/` organized by reader intent, including `adr/` and `worklog/` — see
  [Documentation](18-documentation.md).
- `scripts/` — `init-project.sh`, the Secret Manager download scripts,
  `check-auth-helper.sh`, `test_deeplinks.sh`.
- `.github/` — issue templates, PR template, dependabot config, CI workflows
  — see [CI/CD](17-ci-cd.md).
- `CHANGELOG.md` — Keep a Changelog format.
- Never run the app automatically from tooling/agents — always ask first.
