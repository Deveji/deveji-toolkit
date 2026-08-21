# 06 — Models

## freezed 3 + json_serializable

```dart
// ignore_for_file: invalid_annotation_target, document_ignores
part 'address.freezed.dart';
part 'address.g.dart';

enum AddressStatus {
  @JsonValue('invalid') invalid,
  @JsonValue('active') active,
}

@freezed
sealed class Address with _$Address {
  @JsonSerializable(explicitToJson: true)
  const factory Address({
    required String id,
    required String street,
    @TimestampConverter() required DateTime createdAt,
    @Default('Polska') String country,
    @Default(AddressStatus.invalid) AddressStatus status,
    LatLng? latLng,
  }) = _Address;

  factory Address.fromJson(Map<String, dynamic> json) => _$AddressFromJson(json);
}
```

Rules:

- The class is `abstract` or `sealed`. Use `sealed` for unions and anything
  pattern-matched.
- **freezed 3 has no `when`/`map`** — variants are matched with Dart `switch`,
  which is why union leaves are **public named classes** (see
  [State management](04-state-management.md)).
- `const Model._();` only when custom getters/methods are needed.
- Nested serializing models: `@JsonSerializable(explicitToJson: true)` on the
  factory, with the `invalid_annotation_target` file ignore.
- Enums serialize via `@JsonValue` — snake_case wire values map to camelCase
  Dart names. Unknown incoming values get a documented fallback, never a
  crash.
- **Freezed is a tool, not a uniform.** A domain entity with nothing to
  generate is a plain Dart class — do not add codegen for ceremony.

## Models are pure data

- No backend SDK types, no `BuildContext`, no I/O, no business logic beyond
  cheap derived getters.
- Wire-shape mapping (Firestore documents, gateway frames) lives in
  `core/data/` mappers and codecs — never inside the model.
- Converters are `const` classes implementing
  `JsonConverter<DartType, WireType>` (e.g. `TimestampConverter`,
  `NullableTimestampConverter`) in `utils/converters/`; enum↔wire converters
  with fallbacks are private-constructor static classes with exhaustive
  `switch` expressions.
- Third-party geo/SDK types stay out of models — bridge them with extensions
  in the data/UI layer (`toGoogleMaps()` / `toAppLatLng()`).

## Organization & naming

- Shared models: `lib/core/models/`, grouped by origin — `database/<entity>/`,
  `json_data/<entity>/`, `notification/`, `stripe/`, `search/`.
- Domain entities: `core/domain/<area>/entities/`; value types (extension-type
  ids, enums) in `value_types/`.
- `<Thing>Model` for persistence/DTO-flavored entities; plain domain nouns for
  value and domain types (`Address`, `Conversation`, `TravelPreferences`).
- Enum helpers live **next to the enum/model**, as `<Type>Extension` or
  `<Type>X` — see [Extensions](11-extensions.md).
- Enum members are the app's vocabulary — each carries a `///` doc comment.

## Local persistence (Hive)

Use `hive_ce` only where a real local-store need exists (offline cache,
history). `@HiveType(typeId: n)` / `@HiveField(n)` classes are **data-layer
persistence models**, mapped to/from domain entities — do not persist domain
entities directly. Type ids are unique and never reused. Adapters register at
bootstrap, platform-gated (`if (!kIsWeb)`) where the store is mobile-only.

## Generated files

`*.g.dart` and `*.freezed.dart` are never hand-edited and are regenerated with
`fvm dart run build_runner build --delete-conflicting-outputs` (5–15 minutes —
never cancel).
