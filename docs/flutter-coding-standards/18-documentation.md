# 18 — Documentation

## `docs/` is organized by reader intent

| Folder | Answers | Naming |
|---|---|---|
| `docs/setup/` | "how do I configure X locally" | `SCREAMING_SNAKE_CASE.md` (runbook-style checklists) |
| `docs/architecture/` | "how does subsystem X work end-to-end" | `SCREAMING_SNAKE_CASE.md`; plans in `kebab-case.md` |
| `docs/reference/` | "what is X's API surface" (e.g. the component catalogue) | `SCREAMING_SNAKE_CASE.md` |
| `docs/runbooks/` | "how do I perform ops task X" | `SCREAMING_SNAKE_CASE.md` |
| `docs/adr/` | cross-cutting decisions | `NNNN-kebab-case-title.md` |
| `docs/worklog/` | per-branch reasoning | `<branch-slug>.md` |

Narrative architecture docs follow a common shape: overview → architecture →
key classes → flows → edge cases. New docs get a line in `docs/README.md`.

**The freshness rule: when you touch code that a doc describes, update the doc
in the same PR.** The PR process scans `docs/**` against the diff.

## ADRs

- Belongs in an ADR: decisions with consequences beyond one feature;
  non-obvious caveats; rejected alternatives recorded well enough that nobody
  re-litigates them. Does not belong: feature docs, routine implementation
  detail.
- Template sections: Context / Decision / Consequences (positive, negative,
  neutral follow-ups) / Alternatives considered (quote stakeholder phrasing
  verbatim) / References (worklog anchor + code links).
- Status lifecycle: `Proposed → Accepted → Superseded/Deprecated`. **ADRs are
  never deleted** — supersede and link. The index table stays sorted.
- The worklog is the raw source; ADRs are the curated distillation. ADR
  promotion happens during PR preparation: scan the branch worklog's
  `[decision]`/`[solution]`/`[edge-case]` entries and promote only the
  genuinely cross-cutting ones.

## Worklogs

Append-only, one file per branch, automatic (not on request) — full contract
in [Git & PR workflow](16-git-workflow.md). Entry shape:

```markdown
## 2026-08-21T14:32+0200 — [decision]
Context: <one line>
<body — the reasoning, the rejected path, the exact stakeholder quote>
```

## Doc comments in code

The `///` contract lives in [Code style](13-code-style.md): what-and-why on
every public member, long design docs on load-bearing classes, issue/ADR
references inline, `NOTE —` blocks on non-obvious mappings, and rewrite of
name-restating docs on contact.

## Changelog

- `CHANGELOG.md` in **Keep a Changelog** format + SemVer, maintained by hand.
- Per PR: one bullet under `[Unreleased]`, classified Added/Changed/Fixed.
- Entries are **plain-language and stakeholder-facing**: lead with the user
  benefit; **no class names, file paths, layer terms, flavor names, or PR
  numbers**. ("Saved addresses load faster" — not "Migrated `AddressCubit`
  to `AddressListCubit`".) The changelog is written in the product's
  stakeholder language — the one sanctioned exception to English-only.
- Pure refactors, tooling, and test-only branches add nothing.
- A release stamps `[Unreleased]` → `## [X.Y.Z] — date`, keyed to
  `pubspec.yaml`; guard against stamping an empty or already-stamped release.

## Generated agent docs

`CLAUDE.md` + `.claude/rules/` are the single source of truth for
machine-readable rules; `AGENTS.md` and `.github/copilot-instructions.md` are
**generated** from them (fixed order, deterministic — running the generator
twice with unchanged sources produces byte-identical output) and are never
hand-edited. Rule files use `paths:` frontmatter to scope themselves to the
code they govern.
