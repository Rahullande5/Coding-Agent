---
name: dev-workflow
description: End-to-end software development workflows for any language — add a feature, fix a bug, refactor safely, analyze change impact for risky changes, verify work before a PR, and prepare commits/PRs. Use when implementing, fixing, refactoring, reviewing, or verifying code, or when asked about blast radius, test-first development, or readiness to merge.
---

# Dev Workflow

One skill, six modes. Pick the mode from the request, size the work, then follow
the steps. Language-agnostic: always detect and use the project's own build,
test, lint and type-check commands (package.json scripts, Makefile, pyproject,
go.mod, Cargo.toml, pom/gradle, CI config, README).

## When to Use

| Request looks like | Mode |
|---|---|
| "add", "build", "implement", "support …" (capability doesn't exist) | **A. Feature** |
| broken: error, crash, wrong output, regression | **B. Bug fix** |
| same behavior, better structure (extract, dedupe, rename, simplify) | **C. Refactor** |
| auth, DB schema/migration, public API, cross-module, deploy, irreversible | **D. Impact analysis** (then A/B/C) |
| "is this ready?", "verify", before PR | **E. Verify** |
| commit, PR, release notes | **F. Ship** |

## How It Works

### Step 0 — Size the work

- **Trivial** (one file, obvious): implement → test → verify.
- **Small** (a few files, clear approach): short inline plan → TDD → review → verify.
- **Standard / large** (multi-module, new dependency, unclear approach): research →
  plan with the `planner` agent → **Gate 1: user approves plan** → TDD per task →
  review → verify → **Gate 2: user confirms commit**.

### A. Feature

1. **Research** — search the codebase for similar code to reuse; check the standard
   library and established packages before hand-rolling (adopt > extend > build).
   Confirm library APIs from current docs.
2. **Define done** — write 3–7 acceptance criteria as observable behavior,
   including error and edge cases.
3. **Plan** (standard+) — ordered tasks with exact files, dependencies, risks,
   and a test for each task. Get approval.
4. **TDD each task**
   - Write the failing test(s) for the behavior → run → confirm they **fail for
     the right reason**.
   - Write the minimal code to pass → run → green.
   - Refactor while green (naming, duplication, nesting).
5. **Review** — run the `code-reviewer` agent on the diff; fix CRITICAL/HIGH.
6. **Verify** (mode E) → **Ship** (mode F, commit type `feat:`).

### B. Bug fix

1. **Reproduce** — get the exact error, input and environment. If the root cause
   is not obvious, trace the data flow from the symptom back to its origin.
2. **Write a regression test that fails** because of the bug. Proving the bug
   exists first is what separates a fix from a guess.
3. **Fix the root cause**, at the shared source, not in each caller. Check other
   callers of the changed function for the same issue.
4. Run the new test **and** the surrounding suite → green.
5. Review → verify → ship (`fix:`). Explain cause and fix in the commit body.

### C. Refactor (behavior-preserving)

1. Confirm relevant tests exist and are **green before touching code**. If
   coverage is thin, add characterization tests that pin current behavior first.
2. Plan the restructure (standard+) and get approval.
3. Move in **small steps**; run tests after each step; never mix refactor and
   behavior change in one commit.
4. Remove dead code only when proven unused (search all references, including
   dynamic/string usage, config, and public exports).
5. Review → verify → ship (`refactor:`). The diff must be behavior-neutral.

### D. Change impact analysis (before risky changes)

Read-only. Use real evidence (imports, call sites, routes, schemas, config,
`git grep`), never guesses from directory names. Mark unknowns `unverified`.

1. **Code** — entry points, direct callers, downstream consumers, generated code.
2. **Data** — schemas, migrations, existing data, serialization, caches.
3. **Interfaces** — APIs, events/messages, file formats, CLIs; who consumes them.
4. **Tests** — which tests prove correctness; which are missing.
5. **Docs** — README, API docs, ADRs, changelog affected.
6. **Release** — deploy order, backward-compatibility window, rollback steps,
   irreversible effects. Missing rollback for migrations/breaking changes is a blocker.

Database migrations: reversible where possible; expand → migrate → contract for
renames; batch large backfills; never edit an applied migration.

After implementing, compare the actual diff to this analysis and report scope drift.

### E. Verify

Run each phase that the project supports; stop and fix on build failure.

1. Build
2. Type check
3. Lint / format check
4. Tests with coverage (target 80%+ on changed code)
5. Security scan — hardcoded secrets/keys/tokens, debug prints, dependency audit
   (`npm audit`, `pip-audit`, `govulncheck`, `cargo audit`, …)
6. Diff review — `git diff --stat`; check every file for unintended changes,
   missing error handling, edge cases

Report:

```
VERIFICATION REPORT
Build:    PASS/FAIL
Types:    PASS/FAIL (n errors)
Lint:     PASS/FAIL (n warnings)
Tests:    PASS/FAIL (x/y passed, z% coverage)
Security: PASS/FAIL (n issues)
Diff:     n files changed
Overall:  READY / NOT READY for PR
Target env (staging/prod): VERIFIED / NOT PERFORMED / N/A
Issues to fix: ...
```

Never report READY without having run the commands; quote real output for failures.

### F. Ship

- **Commit**: conventional format `<type>(<optional scope>): <imperative summary ≤ 72 chars>`;
  body explains *why*. One logical change per commit. Stage specific files;
  never commit secrets or `.env`.
- **Branch**: never commit directly to the default branch for team projects.
- **PR**: summarize the whole branch (`git diff <base>...HEAD`, full commit list),
  not only the last commit. Include: what & why, how tested, risks/rollback,
  screenshots for UI. CI green and conflicts resolved before asking for review.
- Ask before pushing, force-pushing, merging, or deploying.

## Examples

**Feature** — "Add password reset"
→ research existing auth/email utils → criteria (token expiry, single use, unknown
email gives same response) → plan [Gate 1] → tests per criterion RED→GREEN →
code-reviewer + security focus (auth path) → verify → `feat(auth): add password reset` [Gate 2]

**Bug** — "Crash when API returns empty list"
→ failing test with empty response → fix in the shared parser → suite green →
review → `fix(api): handle empty list response`

**Refactor** — "Split the 1,200-line orders service"
→ tests green first (add characterization tests) → plan modules [Gate 1] → move
one responsibility per step, tests after each → review → `refactor(orders): extract pricing and validation modules`

**Risky change** — "Rename `user.name` column to `full_name`"
→ mode D: find all readers/writers, API fields, reports → expand (add column,
dual-write) → backfill in batches → switch reads → contract later; rollback plan
documented before starting.

## Anti-Patterns

- Writing implementation before a failing test exists.
- Claiming "done" or "tests pass" without running them.
- Weakening or deleting a test to make it pass.
- Fixing symptoms in each caller instead of the shared root cause.
- Mixing refactors with behavior changes.
- Guessing dependencies instead of searching for real call sites.
- Large unreviewed diffs; speculative abstractions; unrelated "while I'm here" edits.
