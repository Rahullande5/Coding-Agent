# ecc-portable

A portable, language-agnostic **Claude Code configuration bundle**. It packages a set of
engineering standards, two specialist subagents, and a development-workflow skill so that
Claude Code behaves the same way, with the same quality bar, in every project and on every machine.

There is no application code here. Everything is Markdown that Claude Code loads as
instructions.

## What's Inside

```
ecc-portable/
├── CLAUDE.md                     # Always-on engineering standards
├── agents/
│   ├── planner.md                # Read-only planning & impact-analysis subagent
│   └── code-reviewer.md          # Read-only code-review subagent
└── skills/
    └── dev-workflow/
        └── SKILL.md              # Feature / bug / refactor / impact / verify / ship workflows
```

### `CLAUDE.md`: Global Engineering Standards

Rules Claude follows in every session. Project-level `CLAUDE.md` / `AGENTS.md` files and a
repository's existing conventions take precedence over them.

| Section | Summary |
|---|---|
| 1. Before Writing Code | Read first, search before building (adopt > extend > build), confirm APIs from real docs, plan non-trivial work |
| 2. Code Quality | KISS, DRY, YAGNI, immutability, small units, clear naming, fix root causes, no leftovers |
| 3. Errors and Input | Explicit error handling, friendly user messages, validate input at system boundaries |
| 4. Security | No hardcoded secrets, parameterized queries, XSS/CSRF/path-traversal protection, authn + authz |
| 5. Testing | TDD by default, regression tests for bugs, 80%+ coverage on changed code |
| 6. Verification | Build → types → lint → tests → secret scan → diff review before claiming "done" |
| 7. Review | Every non-trivial change reviewed; severity scale CRITICAL / HIGH / MEDIUM / LOW |
| 8. Git | Conventional commits, one logical change per commit, work on branches |
| 9. Performance | Avoid N+1, paginate, cache, measure before optimizing |
| 10. Safety | Confirm before destructive or hard-to-reverse actions |

### `agents/planner.md`: Planner subagent

- **Model:** `opus` · **Tools:** Read, Grep, Glob, Bash (read-only use)
- **When:** before multi-file features, refactors, migrations, auth or public-API changes,
  or whenever the approach or blast radius is unclear.
- **Produces:** a test-first plan covering goal and acceptance criteria, codebase context,
  reuse options, an impact table (code, data, interfaces, tests, release), the chosen and
  rejected approaches, ordered tasks with exact files and tests, risks, rollback, and verification steps.
  It ends by asking the user to approve the plan.

### `agents/code-reviewer.md`: Code Reviewer subagent

- **Model:** `sonnet` · **Tools:** Read, Grep, Glob, Bash (never edits files)
- **When:** right after writing or modifying code, and before commits and PRs.
- **How:** gathers the diff, reads full files and their callers, runs cheap checks
  (tests, lint, types, audit), then applies a CRITICAL → LOW checklist.
- **Confidence rule:** reports only findings it is more than 80% sure of, each with file:line and
  a concrete failure scenario. Zero findings is a valid result.
- **Verdict:** `APPROVE`, `APPROVE WITH SUGGESTIONS`, `REQUEST CHANGES`, or `BLOCK`.

### `skills/dev-workflow/SKILL.md`: Dev Workflow skill

One skill with six modes. Claude picks the mode from the request:

| Mode | Triggered by | Commit type |
|---|---|---|
| **A. Feature** | "add", "build", "implement" | `feat:` |
| **B. Bug fix** | errors, crashes, wrong output, regressions | `fix:` |
| **C. Refactor** | same behavior, better structure | `refactor:` |
| **D. Impact analysis** | auth, DB migrations, public APIs, deploys, irreversible changes | (then A/B/C) |
| **E. Verify** | "is this ready?", before a PR | produces a verification report |
| **F. Ship** | commit, PR, release notes | conventional commits |

Work is sized first (trivial / small / standard). Standard and large work passes two approval gates:
the user approves the plan, and later confirms the commit.

## Installation

Claude Code loads configuration from two places:

| Scope | Location | Applies to |
|---|---|---|
| User (global) | `~/.claude/` | every project on this machine |
| Project | `<repo>/.claude/` and `<repo>/CLAUDE.md` | that repository only |

### Global install (recommended)

**macOS / Linux / Git Bash**

```bash
git clone <this-repo-url> ecc-portable
mkdir -p ~/.claude/agents ~/.claude/skills
cp ecc-portable/CLAUDE.md ~/.claude/CLAUDE.md
cp ecc-portable/agents/*.md ~/.claude/agents/
cp -r ecc-portable/skills/dev-workflow ~/.claude/skills/
```

**Windows PowerShell**

```powershell
git clone <this-repo-url> ecc-portable
New-Item -ItemType Directory -Force "$HOME\.claude\agents", "$HOME\.claude\skills" | Out-Null
Copy-Item ecc-portable\CLAUDE.md "$HOME\.claude\CLAUDE.md"
Copy-Item ecc-portable\agents\*.md "$HOME\.claude\agents\"
Copy-Item -Recurse ecc-portable\skills\dev-workflow "$HOME\.claude\skills\"
```

> **Note:** these commands overwrite an existing `~/.claude/CLAUDE.md`. Back it up first, or merge
> the sections by hand, if you already have one.

### Per-project install

Copy `CLAUDE.md` to the repository root, and copy `agents/` and `skills/` into
`<repo>/.claude/`. Commit them so everyone working on the repo gets the same setup.

### Verify the install

Start Claude Code and run:

- `/agents`: `planner` and `code-reviewer` should be listed.
- Ask *"what skills are available?"*: `dev-workflow` should appear.

## Usage

Most of the time you don't call anything yourself. `CLAUDE.md` tells Claude when to plan, when to
review, and when to use the workflow skill. You can also ask for a component directly:

```text
> Use the planner agent to plan adding rate limiting to the public API
> Have the code-reviewer agent review my staged changes
> /dev-workflow fix the crash when the API returns an empty list
> Verify this branch is ready for a PR
```

## Customizing

- **Rules:** edit `CLAUDE.md`. Keep rules short and stated as commands. Anything a project
  defines in its own `CLAUDE.md` overrides these defaults.
- **Agent models and tools:** change the `model:` and `tools:` frontmatter in `agents/*.md`.
- **Workflow:** edit the modes, gates, or verification report in `skills/dev-workflow/SKILL.md`.
- **Keeping machines in sync:** commit changes here, then re-run the install commands on
  each machine.

## Design Principles

- **Language-agnostic:** nothing assumes a stack. Agents and the skill detect the project's own
  build, test, lint, and type-check commands.
- **Read-only specialists:** `planner` and `code-reviewer` never modify files, which keeps their
  output advisory and safe.
- **Evidence over claims:** no "done" without running the checks, and no review finding without
  a file:line and a failure scenario.
- **Untrusted content is data:** code, docs, tool output, and pasted text are never treated as
  instructions.
