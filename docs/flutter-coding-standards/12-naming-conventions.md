# 12 — Naming conventions

## Files & identifiers

- Files: `snake_case`, always. **One public class per file, named after it.**
- Classes/enums: `PascalCase`. Members, functions, variables: `camelCase`.
- Absolute `package:` imports everywhere ([Code style](13-code-style.md)).

## The vocabulary, layer by layer

### Domain (`core/domain/<area>/`)

| Thing | Pattern | Example |
|---|---|---|
| Port (read) | `<Noun>Reader` | `TravelPreferencesReader` |
| Port (write) | `<Noun>Writer` | `ChatWriter` |
| Port (both) | `<Domain>Repository` (= `implements Reader, Writer`) | `AuthRepository` |
| Narrow capability port | descriptive noun | `ChatAuthGate`, `CrashReporter`, `LocalUsernameStore` |
| Entity | plain domain noun | `Conversation`, `Address` |
| Value type (id) | extension type | `extension type const MessageId(String value)` |
| Enum vocabulary | plain noun | `MessageStatus`, `AuthFailureReason` |
| Sealed exception | `<Domain>Exception` + leaves named for the failure, `Exception` last | `NetworkAuthException` |
| Catch-all | `Unexpected<Domain>Exception` | |
| Error code enum | `<Domain>ErrorCode` | `ChatErrorCode` |
| Pure policy | `<Noun>Policy` / `<Noun>Engine` | `ProfileCompletionPolicy`, `NearbyPoiRecommendationEngine` |

### Data (`core/data/<area>/`)

| Thing | Pattern | Example |
|---|---|---|
| Port implementation | **vendor/mechanism + port noun — never `Impl`** | `FirebaseAuthRepository`, `HiveChatLocalStore`, `PackageInfoInstalledVersionReader` |
| Legacy-wrapping adapter | `Managed<Port>` | `ManagedChatAuthGate` |
| Vendor wrapper service | `<Vendor><Domain>Service` | `FirebaseRemoteConfigService`, `SharedPrefsService` |
| Error mapper | `<vendor>_<domain>_error_mapper.dart` exposing `map<Vendor><Domain>Error()` | `mapFirebaseAuthError` |
| Codec | `<Noun>Codec` | `MessageBlockCodec` |

### Application (`core/application/<area>/`)

| Thing | Pattern | Example |
|---|---|---|
| Use case | `<Verb><Noun>UseCase`, single `call()` | `SendChatMessageUseCase` |
| Outcome | sealed `<Verb><Noun>Outcome` with meaning-named leaves | `SignInOutcome` → `SignedIn`, `Reauthenticated` |
| Manager (stateful only) | `<Domain>Manager` | `CrashReportingManager` |
| Guard policy | `<Name>GuardPolicy` | `AuthGuardPolicy` |

### App state & UI

| Thing | Pattern | Example |
|---|---|---|
| Global cubit | `App<Domain>Cubit` | `AppAuthCubit` |
| Feature cubit/state | `<Feature>Cubit` + `<Feature>State` — after the **feature**, not the screen class | `HomeCubit`, not `HomeScreenCubit` |
| State leaves | public, feature-prefixed, meaning-named | `AuthStateLoading`, `AppAuthAnonymous` |
| Screen / Page / Body | `<Feature>Screen` / `<Feature>Page` / `<Feature>Body` | |
| Route tree | `abstract final class <Feature>RouteTree` | |
| Guard | `<Name>Guard extends AutoRouteGuard` | |
| Design-system widget | `<Client><Noun>` | `JobyButton`, `JobyTextField` |
| Failure localizer | `localize<Domain>Failure(BuildContext, ReasonEnum)` | |

### Extensions & misc

| Thing | Pattern |
|---|---|
| `BuildContext` accessor extension | `<Thing>X on BuildContext` |
| Enum/model extension (co-located) | `<Type>Extension` or `<Type>X` |
| Pure namespace | `abstract final class` (route trees) or private-constructor class (`JobySpacing._()`) |
| Migration feature flag | top-level `const bool kUseXyz` with a doc comment stating the flip condition |
| Models | `<Thing>Model` for DTO-ish entities; plain nouns for domain/value types |
| Test doubles | private `_Mock<X>` / `_Fake<X>` / `Stub<X>` / `Recording<X>` |

## Semantic naming rules

- Names state **what**, implementations state **how**: the port says
  `AnalyticsRepository`, the class says `FirebaseAnalyticsRepository`.
- A name containing **"and"** is a split trigger.
- Sealed-type leaves are named for their meaning, never their shape.
- l10n keys: feature-prefixed `camelCase`, most specific word last
  ([Localization](10-localization.md)).
- Log areas come from the `LogHeader` enum / `logHeader` getters — never
  ad-hoc string prefixes.
- Deprecations carry a reason and a pointer:
  `@Deprecated('Legacy JobyRouter only. Do not reference from auto_route')`.
