# 19 — Security & secrets

## No secrets in the repository

- API keys, keystores, signing certificates, service-account files, and
  Facebook/OAuth credentials live in **Google Secret Manager** and are pulled
  by the committed download scripts (`scripts/download-signing-keys.sh`,
  `download-api-keys.sh`, `download-firebase-configs.sh`, …).
- Native Firebase config files (`google-services.json`,
  `GoogleService-Info.plist`) and `android/key.properties` are gitignored and
  fetched per machine.
- `.mcp.json` and any tool config carrying keys is gitignored.
- CI authenticates to GCP via **Workload Identity Federation** — no long-lived
  JSON keys in GitHub secrets. iOS certs live in a private GCS bucket behind
  Fastlane Match.
- Losing the production Android keystore permanently blocks Play Store
  updates — keystores are backed up in the admin bucket, never only local.

## Log & telemetry hygiene

- **Never log secrets, tokens, or personal data. Treat every log line as
  shareable.** ([Error handling](05-error-handling.md))
- Crash reports carry ids and routes, not payloads.
- Telemetry is collected in all flavors and filtered by the `flavor` custom
  key — never by omitting collection code paths that would then differ
  between environments.

## App Check & platform integrity

- Debug providers in debug builds; **Play Integrity (Android) and App Attest
  with DeviceCheck fallback (iOS) in release**.
- **Never weaken the release providers to make a local build work** —
  register a debug token instead.

## Auth-abuse surface

- Phone/OTP sign-in is enabled only as a deliberate decision: an SMS region
  policy of "allow by default" is the standard SMS-pumping target. Restrict
  SMS regions to the product's actual markets and keep OTP behind an explicit
  opt-in flag at provisioning time.
- Apple sign-in ships alongside Google from day one — App Store review
  requires it the moment another social provider is offered, and retrofitting
  it is a breaking change.
- Destructive account operations surface `requires-recent-login` as an
  explicit re-auth step — never silently re-authenticate
  ([Error handling](05-error-handling.md)).

## Dependency supply chain

- Internal git dependencies (`deveji_linter`, bricks) are **pinned to tags,
  never branches** — an unpinned ref means unreviewed code changes behaviour
  in every consumer with no acceptance step.
- Version pins carry their reason in `pubspec.yaml`, including CVE references
  where a pin exists for security (e.g. a transitive CVE forcing a minimum
  version).
- Dependabot runs weekly; security advisories are not left to sit.
- Unmaintained packages are replaced, and the replacement decision is
  recorded in the pubspec comment.

## Environment separation

- Three Firebase projects — development, staging, production — so no test
  traffic ever touches live data.
- **The production project holds live user data.** Deploys, rules changes,
  and Firestore writes against it get extra scrutiny; always pull the current
  rules/indexes before editing local copies, and never point local tooling at
  production by default.
- Firestore security rules and indexes are versioned per flavor in the repo
  and deployed deliberately (`cd firebase_<flavor> && firebase deploy …`) —
  the repo copy and the deployed state are reconciled before every edit.
