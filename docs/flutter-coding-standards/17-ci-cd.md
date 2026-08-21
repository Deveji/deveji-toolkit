# 17 — CI/CD

## Required PR quality gates

Every repository runs these checks on **every pull request**, and branch
protection marks them **required**. This is what makes "zero on `main`"
([Linting](14-linting.md)) and the coverage floor ([Testing](15-testing.md))
facts rather than aspirations.

| # | Gate | Command |
|---|---|---|
| 1 | Formatting | `dart format --set-exit-if-changed .` |
| 2 | Code generation runs clean | `dart run build_runner build -d` |
| 3 | Localization complete | `flutter gen-l10n` then assert `l10n-untranslated.json` == `{}` |
| 4 | Analyzer | `flutter analyze --fatal-infos` (or the baseline-ratchet script while >0) |
| 5 | Design-system lint | `dart run custom_lint --fatal-warnings` |
| 6 | Tests + coverage | `flutter test --coverage` + coverage-floor check |
| 7 | Workflow lint | `actionlint` on the repo's own workflows |

Reference workflow skeleton:

```yaml
name: PR quality gates
on:
  pull_request:

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version-file: .fvmrc   # CI reads the same pin as local FVM
      - run: flutter pub get
      - run: dart run build_runner build --delete-conflicting-outputs
      - run: flutter gen-l10n
      - run: test "$(cat l10n-untranslated.json)" = "{}"
      - run: dart format --set-exit-if-changed .
      - run: flutter analyze --fatal-infos
      - run: dart run custom_lint --fatal-warnings
      - run: flutter test --coverage
      - run: tools/ci/check_coverage_baseline.sh
```

Notes:

- The Flutter version comes from `.fvmrc` — CI can never drift from local.
- The private `deveji_linter` needs a read token in CI; if the token is
  absent, **degrade loudly** (`::warning::`), never silently skip the check.
- Ratchet scripts (analyzer baseline, coverage floor) emit `::error::` on
  regression and `::notice::` telling you to move the baseline when you
  improve it. Baselines: analyzer counts only go **down**, coverage floors
  only go **up**.
- Branch protection: required status checks + at least one approving review +
  linear history (squash) + no force pushes to `main`.

## Deployment pipeline

Deployments are separate, manually-triggered workflows
(`workflow_dispatch`) — never a side effect of merging:

- `main.yml` orchestrates reusable `android.yml` / `ios.yml` with inputs
  `deployment_type` (`staging` | `production`), `target`
  (`firebase`/TestFlight | `store` | `github_artifact`), `platforms`, and an
  optional `version`.
- **Fastlane** does the actual shipping (per-platform `Fastfile` lanes:
  `firebase_*`, `staging`, `production`, `testflight`, `artifact`). iOS code
  signing uses Fastlane Match with certificates in a GCS bucket; Android
  keystores come from Secret Manager.
- Non-secret CI configuration (Firebase project ids, app ids, tester groups,
  Apple team id) lives in a versioned `.github/config.yml`, hydrated by a
  shared `setup-env` composite action that hard-fails on missing keys.
- GCP access uses **Workload Identity Federation**
  (`permissions: id-token: write`) — no long-lived JSON keys in secrets.
- Deploy jobs produce a rich `$GITHUB_STEP_SUMMARY` (config table, per-job
  status) so a deployment is auditable from the run page.

## Versioning & releases

- `pubspec.yaml` `version: X.Y.Z+N` — SemVer for the human-facing part, an
  always-incrementing build number.
- The app-update system keys off it: **MAJOR** bumps force mandatory updates,
  MINOR/PATCH show optional prompts — so a version bump is a product
  decision, not a formality.
- A release is its own commit (`chore(release): bump to X.Y.Z+N …`) that also
  stamps the changelog's `[Unreleased]` section
  ([Documentation](18-documentation.md)) and updates any docs that state the
  current version.
- Internal packages (linter, bricks) are versioned with git tags
  (`vX.Y.Z`) + a changelog entry per release; consumers pin tags.

## Dependency updates

Dependabot: **weekly, Monday, open-PR limit 5**, commit prefix
`chore(deps)`. The cadence is deliberate — daily drowns the team until
updates are closed unread; monthly lets a security advisory sit unseen.
Dependabot PRs pass the same quality gates as any other PR.
