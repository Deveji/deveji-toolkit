# 09 — Routing

The standard router is **auto_route** with typed routes, feature route trees,
and guard/policy pairs.

## Typed routes only

- Every screen is reachable by exactly **one typed route**. Screen data is a
  constructor parameter carried by the generated route class — **a missing
  argument is a compile error**. There is no `settings.arguments as Map`
  anywhere.
- Screens carry the `@RoutePage()` annotation only — **never a path string**.
  Route classes are generated via
  `@AutoRouterConfig(replaceInRouteName: 'Screen,Route')`
  (`AuthScreen` ⇒ `AuthRoute`).
- **Routes carry data, not live objects.** A route that carries a cubit
  cannot be typed.
- `app_router.gr.dart` is generated — never edited.

## Route trees

- `AppRouter` (`lib/ui/router/app_router.dart`, a `RootStackRouter`) is a
  **thin aggregator** — never add individual `AutoRoute(...)` entries there.
- Each feature owns `<feature>_route_tree.dart` with
  `abstract final class <Feature>RouteTree`, a **private**
  `static const String _path` (single source of truth, never repeated), and a
  `static List<AutoRoute> build({AuthGuard? authGuard})`.
- Paths: shared roots (`/`, `/auth`, `/error`) plus audience prefixes
  (`/customer/*`, `/vendor/*`) where the app has them; multi-word segments are
  `kebab-case`; the initial route is `'/'` with `initial: true`; unknown paths
  redirect to splash via `RedirectRoute(path: '*')`.
- Path strings needed outside the tree live once in
  `lib/utils/const/route_paths.dart` (`RoutePaths`) — for the only two
  consumers that cannot use a type: notification payloads and the route tree
  itself.

## Guards and policies — one ↔ one, always

- Guards live in `lib/ui/router/guards/`, extend `AutoRouteGuard`, and are
  **pure delegators**: they read the global cubits' sealed states, ask their
  policy, and switch on the decision. When a guard's `onNavigation` grows
  beyond wrapping + switching, logic has leaked — move it to the policy.
- Policies live in `lib/core/application/routing/` —
  `<Name>GuardPolicy`, `const`-constructible, pure, **no
  `package:auto_route/` import** (framework decoupling via a small
  `AppRouteInfo` value).
- Decisions are sealed domain types:
  `RouteAllow | RouteRedirectAuth | RouteRedirectProfileCompletion | …` —
  every arm has at least one test; every meaningful state-combination for the
  policy is tested.
- **One guard ↔ one policy.** Never bolt a second protection level onto an
  existing policy — create a new pair. Guard order (e.g. onboarding → auth →
  permissions) is stated **only** in the router.
- Auth screens carry every guard **except** the auth guard.
- Guard/policy files past ~200 lines move into a subfolder with `_`-prefixed
  private helpers and one public entry point.

## Navigation service

- Navigation happens via the context-free `navigationService` (wrapping the
  navigator key): `push`, `replace`, `replaceAll`, `pop`.
- `pushPath(String)` is the **one** string-based entry point — reserved for
  notification payloads.
- **Cubits never navigate** — they emit navigation-request states; the
  widget's `BlocListener` calls the service
  ([State management](04-state-management.md)).
- A `LoggingRouteObserver` is registered as a navigator observer and feeds
  analytics/telemetry the current route.

## Deep links

- One custom scheme (all flavors) plus universal/app links (production).
- Incoming links go through a dedicated `DeepLinkService` with a
  `DeepLinkValidator` and a `DeepLinkRateLimiter` — never straight into the
  router.
- `scripts/test_deeplinks.sh` exercises the matrix against a device; run it
  when touching link handling.
