# Deveji Flutter Coding Standards

The engineering standard for every Flutter application built at Deveji. It is
distilled from our production codebases (`Joby-City-App/joby_app`,
`PTT-App/ptit_app`), the `deveji_flutter_app_pro` Mason brick that scaffolds
new apps, and the `deveji_linter` package that enforces the design-system
rules — plus established industry practice (SOLID, Clean Code, the ISO/IEC
25010 quality model, Keep a Changelog, SemVer, Conventional Commits, WCAG
contrast requirements).

**Scope.** These standards are binding for all new Deveji Flutter code. Apps
generated from the Mason brick comply from day one. Existing codebases that
predate a rule adopt it through the ratchet mechanism (see
[Linting](14-linting.md) and [Testing](15-testing.md)) and the per-feature
migration playbook (see [Architecture](03-architecture.md)) — never by
half-migrating a feature.

## The non-negotiables

Every other rule in this document elaborates on one of these.

1. **`main` is always green and always at zero.** `flutter analyze` reports
   zero findings — not zero errors, zero *findings*; warnings and infos count.
   `dart run custom_lint` reports zero findings. `dart format` changes
   nothing. Every test passes with no skips.
2. **Code and its tests are one change.** A PR that adds behaviour without the
   tests that pin it is incomplete, not "to be tested later". New
   functionality ships with full test coverage of that functionality at every
   layer it touches.
3. **Everything reaches `main` through a pull request** — reviewed, with green
   CI, and with the changed functionality actually exercised (automated tests
   plus a manual check of the touched flows where UI is involved). No direct
   pushes, no red merges, one issue → one branch → one PR, squash-merged.
4. **The dependency direction is law.** Domain compiles on the Dart SDK alone;
   backend SDKs live only in the data layer; UI never touches a backend SDK.
   If you need to break this, the design is wrong — stop and reconsider.
5. **No magic values.** Every colour, dimension, text style, and user-facing
   string goes through the design-token systems and `context.l10n`. The
   custom linter makes violations visible; the standard makes them rejectable.
6. **English everywhere in code** — identifiers, comments, doc comments, logs,
   commit messages. Only user-facing strings are localized.
7. **No secrets in the repository.** Keys, keystores, and service configs come
   from Google Secret Manager via the download scripts.

## Chapters

| # | Chapter | What it covers |
|---|---------|----------------|
| 01 | [Principles](01-principles.md) | SOLID with concrete triggers, quality model (ISO/IEC 25010), the ratchet, reuse before creation |
| 02 | [Project structure](02-project-structure.md) | The Mason brick, `lib/` layout, flavors, FVM, code generation |
| 03 | [Architecture](03-architecture.md) | Layers, dependency direction, DI, ports, use cases, policies, contract tests |
| 04 | [State management](04-state-management.md) | Cubit vs Bloc, sealed freezed states, `isClosed`, cubit tiers and lifecycles |
| 05 | [Error handling](05-error-handling.md) | Sealed exceptions, boundary mapping, the two-class display rule, logging severities |
| 06 | [Models](06-models.md) | freezed 3, json_serializable, converters, Hive, pure data |
| 07 | [UI structure](07-ui-structure.md) | Screen/Page/Body, widget extraction, component library, forms |
| 08 | [Styling & design tokens](08-styling.md) | The four token systems, icons, typography, theming |
| 09 | [Routing](09-routing.md) | auto_route, typed routes, guards and policies, deep links |
| 10 | [Localization](10-localization.md) | The `.arb` workflow, key naming, the zero-untranslated invariant |
| 11 | [Extensions](11-extensions.md) | When to write one, where it lives, how it is named |
| 12 | [Naming conventions](12-naming-conventions.md) | The complete vocabulary, layer by layer |
| 13 | [Code style](13-code-style.md) | Imports, doc comments, dead code, async hygiene, accessibility |
| 14 | [Linting](14-linting.md) | very_good_analysis, `deveji_linter`, zero findings, the ratchet, ignore policy |
| 15 | [Testing](15-testing.md) | Coverage requirements, per-layer expectations, test doubles, contract tests |
| 16 | [Git & PR workflow](16-git-workflow.md) | Branches, Conventional Commits, PR lifecycle, review, worklog |
| 17 | [CI/CD](17-ci-cd.md) | Required PR gates, reference workflow, releases, versioning |
| 18 | [Documentation](18-documentation.md) | `docs/` by reader intent, ADRs, worklogs, changelog |
| 19 | [Security & secrets](19-security.md) | Secret management, dependency pinning, App Check, log hygiene |

## Definition of Done

A change is done when **all** of the following hold:

- [ ] Every acceptance criterion of the issue is genuinely satisfied — not
      approximated.
- [ ] `fvm flutter analyze` — zero findings (infos included) in touched files,
      and the repository finding count did not rise.
- [ ] `dart run custom_lint` — zero findings.
- [ ] `dart format` — no diff.
- [ ] Every test passes; new behaviour is covered at every layer it touches;
      no new skips.
- [ ] Coverage did not fall below the repository floor.
- [ ] Docs describing the touched code are updated in the same PR
      ([freshness rule](18-documentation.md)).
- [ ] A native build ran if `android/`, `ios/`, `pubspec.yaml`, or the Flutter
      pin was touched.
- [ ] `CHANGELOG.md` has its entry (user-visible changes only).
- [ ] Nothing unrelated changed — no drive-by reformatting, no opportunistic
      refactors in files the issue does not name.
- [ ] Anything left outstanding is listed explicitly in the PR's **"Not
      done"** section. Leaving it blank when something is outstanding is how a
      half-finished issue gets closed.

## Changing these standards

The standards follow the production codebases; they do not invent conventions.
A change here is a PR to this repository, reviewed like any other code, and it
names the codebase evidence (or the external practice) it is based on. When a
project needs to diverge, raise it — do not quietly invent a third convention.
