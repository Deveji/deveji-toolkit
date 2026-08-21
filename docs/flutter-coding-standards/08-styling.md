# 08 — Styling & design tokens

**No magic values.** Every color, dimension, and text style in widget code
comes from a token system, accessed through `BuildContext` extensions. The
`deveji_linter` rules make violations visible ([Linting](14-linting.md)); this
chapter defines the sanctioned routes.

## The four token systems

| System | Source file(s) | Access | Use for |
|---|---|---|---|
| **Spacing scale** | `utils/style/<client>_spacing_tokens.dart` (`<Client>Spacing`) | `<Client>Spacing.s40` | All padding, margins, gaps — **and border radii and border widths** |
| **Component dimensions** | `utils/style/app_dimens.dart` (`AppDimens`) | `AppDimens.iconMedium` | Icon sizes, button/container heights, avatar/image sizes — values with no scale equivalent |
| **Colors** | `utils/style/design_tokens.dart` → `theme.dart` | `context.colorScheme.*`, `context.customColors.*` | Every color |
| **Text styles** | `utils/style/typography.dart` + `<client>_text.dart` | `context.<client>Text.heading.m` (preferred), `context.textTheme.*` | Every text style |

If a needed token does not exist, **add it to the right system** — never
inline a literal.

### Spacing scale

A single documented ladder (e.g. `s0=0, s10=4, s20=8, s30=12, s40=16, s60=24,
s80=48, …`), private constructor, every step doc-commented. The
counter-intuitive but deliberate rule:

> Use the scale for **every** dimension whose numeric value matches a token —
> including corner radii and border widths. An 8px radius is
> `<Client>Spacing.s20`. One catalog stays authoritative; two competing
> systems drift.

`AppDimens` is only for component dimensions with no scale equivalent. Its
tie-break: when a value matches a token but the *semantic* differs, prefer a
second semantically-named `AppDimens` token over reusing the mismatched one.
Every constant carries a doc comment with its px value and usage.

### Colors

- Raw primitives (light/dark pairs) live in `design_tokens.dart`, consumed
  **only** by `theme.dart`. Widgets never import the token file.
- `theme.dart` builds `ThemeData` plus a `CustomColors`
  `ThemeExtension` for semantic colors beyond Material: `contentPrimary/
  Secondary/Disabled/Negative/Positive/Warning`, `surface*`, `border*`,
  `action*`, `special*`.
- Widgets read colors **only** via `context.colorScheme` /
  `context.customColors`. `Theme.of(context).…` and `Colors.*` are linter
  findings.
- Every screen and component works in **light and dark** theme; brand
  gradients that deliberately ignore theme live in their own token file and
  say so.

### Typography

- `typography.dart` fills the Material `TextTheme` role set; the semantic
  overlay `<Client>Text` maps Figma style names (`heading.xl…`,
  `paragraph.m/.mBold…`, `ui.button/.label/.caption`) onto `TextTheme` slots —
  prefer the semantic accessor. Deliberate slot mismatches (semantic role over
  pixel equality) are documented at the mapping.
- Direct `TextStyle(...)` construction is a linter finding outside the style
  layer.
- **The font is a brand decision made exactly once** in the typography files —
  the platform default unless the brand specifies one (e.g. Inter). Never set
  `fontFamily` inline.

### Icons

**TablerIcons (`tabler_icons_plus`) only.** Material `Icons.*` and
`CupertinoIcons.*` are linter findings. Custom brand SVGs live under
`assets/icons/` at 24×24 via `flutter_svg`, or in a generated icon font — but
TablerIcons is preferred.

## Access is via extensions only

`lib/utils/extensions/style_extension.dart` defines the sanctioned accessors —
`context.colorScheme`, `context.textTheme`, `context.customColors` — and
`<client>_text.dart` adds `context.<client>Text`. These files, the style
folder, and `test/**` are the **only** linter whitelists, and the whitelist is
**permanent-only**: never add a file to silence a new finding.

## Assets

Asset paths are referenced through generated/centralized constants, not
string literals scattered across widgets. Images and icons are declared in
`pubspec.yaml` per directory, organized by purpose.
