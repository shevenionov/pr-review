# pr-review

A Claude Code skill that reviews open GitHub PRs. Each pass it finds PRs that are new or
have new commits, then posts two comments: a **human-friendly summary** (invasiveness badge,
architecture/execution diagrams, before/after schema code, file tour) and a **guideline-based
review** grouped by severity. State is tracked with invisible marker comments on GitHub — no
database — so it never double-reviews the same commit.

## Install

The skill must be discoverable from `~/.claude/skills/`. This repo is the source of truth;
symlink it in:

```sh
ln -sfn /Users/olexdsgn/Skills/pr-review ~/.claude/skills/pr-review
```

Requires the GitHub CLI, authenticated:

```sh
gh auth status   # must be logged in; `gh auth login` if not
```

## Usage

```
/pr-review              # one pass — first run asks which repo + base branch, then reviews
/loop 30m /pr-review    # recurring: one pass every 30 min while the session stays open
```

**First run** writes `~/.claude/pr-review/config.json` (repo, base branch, opt-out phrase),
so later runs are unattended. To point it at a different repo/branch, edit that file or just
tell the skill in-session.

## How it decides what to review

Per pass it lists open, **non-draft** PRs on the configured base branch and classifies each:

| State | Meaning | Action |
|---|---|---|
| **New** | No marker comment yet | Full summary + review |
| **Needs re-review** | Marker exists but head SHA moved | Incremental re-review of the new commits |
| **Up to date** | Marker SHA == current head | Skip |
| **Opt-out** | A human comment says `ai: skip` | Never touched |

**To skip a PR:** comment `ai: skip` on it. The skill will never post there.

## Tuning the review

`guidelines.md` is the source of truth for **what** the review checks (8 categories:
correctness, security, data/schema, error handling, tests, clarity, consistency, and
reusability/single-source-of-truth). It also defines the severity levels
(🔴 Blocker / 🟡 Suggestion / 🔵 Nit) and the two standing rules ("no issues found" is valid;
signal over noise). Edit it freely — the skill reads it fresh every run, so changes take
effect on the next pass with no code change.

The summary format (diagrams, before/after code blocks, file tour) lives in the template in
`SKILL.md`.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | Orchestration + the summary/review comment templates |
| `guidelines.md` | Editable review criteria (categories, severities, rules) |
| `README.md` | This file |

Config lives outside the repo at `~/.claude/pr-review/config.json` so it isn't committed.

## Scope & safety

The skill only **comments** on PRs. It never pushes, merges, closes, or edits code.
