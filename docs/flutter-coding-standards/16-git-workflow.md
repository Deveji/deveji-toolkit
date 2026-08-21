# 16 — Git & PR workflow

## Branches

- Base branch is `main`. **No direct pushes** — everything reaches `main`
  through a PR.
- Naming: `<author>/<issue>-<slug>` — `frank/716-fvm-pin-flutter-version`,
  `gabriel/354-booking-draft-store`. Type-prefixed forms (`feat/531-…`,
  `fix/…`) are acceptable; agent branches use `claude/<issue>-<slug>`.
- **One issue → one branch → one PR.** Do not batch several issues into one
  PR.

## Commits — Conventional Commits with a scope

```text
feat(voice): speak the reply on the nav bar, hands-free (#710)
fix(audio): survive evicted scratch-sound cache instead of crash looping (#741)
chore(release): bump to 1.5.0+39 and catch the changelog up (#750)
```

- `type(scope): subject` — lowercase imperative subject, referencing the issue
  in parentheses. Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `perf`,
  `build`, `config`, `test`.
- **Commit bodies are substantive prose** — two to five lines explaining
  *why*, cross-referencing issues and prior PRs. Not bullet lists.
- Commit messages in English, no trailing punctuation on the subject.
- A migration/feature branch's `git log --oneline` should read like a table of
  contents.

## Issues

- Use the repository issue templates. Epics are `[Epic]:`-prefixed with the
  `epic` label; children are `[Sub-Issue]:`, linked natively (not markdown
  checklists).
- Issue numbers travel everywhere: commit subjects, branch names, changelog
  entries, and inline code comments (`// See #123`) — a line of code is
  traceable back to its issue.

## The pull request

Every PR:

1. **Compiles, is formatted, analyzes clean, and passes all tests locally
   before it opens.** CI re-checks; CI is a net, not a first run.
2. Uses the PR template. It carries the quality-gate checkboxes (analyzer
   count did not rise, custom_lint clean, all tests pass with no new skips,
   touched files clean, native build ran if native surfaces were touched) and
   a mandatory **"Not done"** section — leaving it blank when something is
   outstanding is how a half-finished issue gets closed.
3. Documents **"Reuse candidates considered"** when something new was created.
4. Updates every doc describing touched code, and adds its `CHANGELOG.md`
   entry ([Documentation](18-documentation.md)).
5. Contains nothing unrelated — no drive-by reformatting, no opportunistic
   refactors in files the issue does not name.

### Review & testing of the PR

- At least **one approving review** from someone who is not the author.
  Review is on the standards: architecture boundaries, error-handling
  contract, naming, tests. The anti-patterns lists in chapters 05 and 14 are
  the reviewer's checklist.
- **Green CI is required** — all gates in [CI/CD](17-ci-cd.md). A red check is
  never overridden; fix it or fix the check (as its own reviewed change).
- **The PR's functionality is exercised before merge**: automated tests always;
  for user-visible changes additionally a manual pass of the touched flows on
  a device/emulator (both themes for UI work), recorded in the PR description
  by whoever performed it. "Works on CI" is not "works".
- Review feedback that reveals a standards gap flows back into this document.

### Merging

- **Squash merge**, always — `main` stays linear, one commit per PR, subject
  in Conventional-Commit form ending with the PR number `(#NNN)`.
- The branch is deleted after merge.
- Never merge your own PR without review; never merge red.

## Worklog

Every working branch keeps an **append-only** worklog
(`docs/worklog/<branch-slug>.md`) capturing reasoning the diff cannot:
decisions, rejected paths, edge cases, issues hit — tagged
`[scope] [intent] [decision] [issue] [solution] [edge-case] [note]`. Routine
file edits are not logged. **When a stakeholder states a preference or rejects
an approach, quote their exact words** — the signal is in the phrasing. The
worklog feeds the PR description and ADR promotion
([Documentation](18-documentation.md)); a Stop-hook nudges when a branch has
commits but no worklog.
