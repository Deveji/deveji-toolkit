# 05 — Error handling

Errors flow upward through the layers; each layer has exactly one
responsibility. No layer inspects another layer's wire format.

## Three types per failing domain area

1. A **sealed `<Area>Exception`** in `core/domain/<area>/` with `final class`
   leaves — one leaf per failure mode that callers **react differently** to.
   Each leaf carries:
   - a stable English `message` (for logs — never user-facing),
   - a `<Area>ErrorCode get code`,
   - an `Object? cause` — deliberately typed `Object?` so callers cannot
     reach back into the vendor SDK.
   `toString()` prints `code.name`, **not** `$runtimeType` — an obfuscated
   release build mangles runtime type names.
2. An **`<Area>ErrorCode` enum** in `value_types/`, each member doc-commented.
3. A **catch-all `Unexpected<Area>Exception`** keeping the original throwable.

**When to add a leaf:** only when callers react differently. If every caller
would show the same generic error, the catch-all is enough — do not
over-specify. Adding a leaf means adding the enum member, the exception leaf,
the mapper arm, and the l10n keys **in the same change**; the compiler's
exhaustiveness errors point at every switch to update.

## The four-stage flow

### 1. Data layer — map and rethrow

Mapping is a **stateless free function, one per backend**, the only place that
reads that backend's codes:

```dart
// lib/core/data/auth/remote/firebase_auth_error_mapper.dart
AuthException mapFirebaseAuthError(FirebaseAuthException error) =>
    switch (error.code) {
      'invalid-phone-number'    => InvalidPhoneNumberException(cause: error),
      'network-request-failed'  => AuthNetworkException(cause: error),
      _                         => UnexpectedAuthException(cause: error),
    };
```

```dart
} on fb.FirebaseAuthException catch (e) {
  Logger.warn('$logHeader signInWithCredential failed: ${e.code}');
  throw mapFirebaseAuthError(e);
}
```

Null/absent results that violate the contract also throw typed exceptions.
Non-obvious code bucketing gets a `NOTE —` comment justifying it.

### 2. Application layer — answer, never act

Use cases return **sealed `<Verb><Noun>Outcome` types** for structured
results (`SignInOutcome` → `SignedIn | Reauthenticated`), let domain
exceptions bubble unchanged, and wrap unexpected throwables so callers see one
hierarchy. Recoverable conditions return values; unrecoverable ones throw
typed. No `BuildContext`, no toasts, no navigation.

**A failed check must never block the app.** A launch-time check that cannot
be answered returns its "nothing to do" value. Blocking is reserved for cases
where *proceeding* is wrong — never for cases where *checking* failed.

### 3. Cubit — catch, log once, emit a code

```dart
} on AuthException catch (e, stack) {
  Logger.error('startPhoneSignIn failed', error: e, stack: stack, area: logHeader);
  _emitFailure(switch (e) {
    AuthCancelledException()           => AuthFailureReason.cancelled,
    NetworkAuthException()             => AuthFailureReason.network,
    InvalidVerificationCodeException() => AuthFailureReason.invalidSmsCode,
    _                                  => AuthFailureReason.unknown,
  });
}
```

- Load failures → a full-screen error state variant.
- Action/mutation failures → a failure variant carrying the typed reason.
- Always `if (!isClosed)` around post-`await` emits.
- The state carries the **code**, never a sentence.

### 4. UI — present

Code → sentence happens at render time, in a per-feature presentation helper
or extension with an exhaustive switch and **no `default:`**:

```dart
// <feature>/utils/auth_failure_localizer.dart
String localizeAuthFailure(BuildContext context, AuthFailureReason reason) => …;
```

Side effects (toasts, navigation, dialogs) run in a `BlocListener`. A cubit
that stored the sentence would need a `BuildContext` and would freeze the
language at emit time instead of display time.

## The two-class display rule

Errors are shown **only when the user can act on them**:

| Class | Examples | Behaviour |
|---|---|---|
| **Actionable** | wrong OTP code, no network, permission denied | Shown, as the translated message of the typed code |
| **Technical** | unexpected exceptions, parsing failures, backend faults | Crashlytics non-fatal with stack + log tail; UI shows at most a neutral retryable state |

The classification is decided **when the error code is defined**, not at the
call site. Destructive operations surface `requires-recent-login`-style
conditions as an explicit sealed `ReauthRequired` outcome — never a silent
re-auth.

## Logging

One static `Logger` with severities; every service, manager, use case, and
cubit defines `String get logHeader => 'ClassName';` and passes it as `area:`.

| Method | Console + file | Crash breadcrumb | Non-fatal report | Use for |
|---|---|---|---|---|
| `Logger.debug` | ✓ | — | — | verbose tracing |
| `Logger.info` | ✓ | — | — | routine progress, happy path |
| `Logger.warn` | ✓ | ✓ | — | handled conditions: retries, fallbacks, fail-open |
| `Logger.error` | ✓ | ✓ | ✓ | failures the team should investigate |

- **One `Logger.error` per error, at the user-visible boundary** (the cubit
  catch). Inner layers use `Logger.warn` — breadcrumb only, no duplicate
  non-fatal. The only exception is bootstrap code with nobody above it.
- Pass `error: e, stack: stack` as separate arguments — never a pre-formatted
  string, or the recorded non-fatal has no parseable stack.
- Crashlytics goes through the `CrashReporter` port and a
  `CrashReportingManager` that itself never throws; uncaught errors
  (`FlutterError.onError`, `PlatformDispatcher.onError`, isolate listener) are
  recorded as **fatals**, caught-and-handled ones as non-fatals. Never call
  `FirebaseCrashlytics.instance` directly from feature code.
- Crash events carry custom keys (`flavor`, `user.id`, `current_route`) and
  the recent-log ring as breadcrumbs. Telemetry is collected in all flavors
  and filtered by `flavor` in the dashboard.
- Production builds disable console and file logging; crashes go to
  Crashlytics. A device log file, where enabled, is bounded and self-trimming.
- **Never log secrets, tokens, or personal data — treat every line as
  shareable.** New subsystem → new `LogHeader` enum member, never an ad-hoc
  string prefix.

## Anti-patterns — reject in review

- `e.code == 'some-string'` anywhere outside `core/data`.
- Catch-and-swallow: `catch (_) {}` deletes the evidence. Every catch either
  logs-and-rethrows (data) or logs-and-handles (cubit).
- `on Exception catch` where a sealed type exists.
- English text or exception objects stored in state.
- Toasts/`BuildContext`/`l10n` in managers, use cases, or repositories.
- A formatted stack string passed to `Logger.error`.
- A stream's first empty snapshot treated as final — fall back to an
  authoritative (server) read before concluding "absent".
