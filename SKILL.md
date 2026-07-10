---
name: pr-review
description: Poll open non-draft PRs on a configured repo/branch and, for any that are new or newly-updated, post a lean human-friendly summary comment plus a guideline-based AI review comment. Tracks state via marker comments on GitHub itself (no external DB). Use when the user runs /pr-review, asks to review open PRs, or sets up a recurring PR-review loop (e.g. `/loop 30m /pr-review`).
---

# PR Review

Do **one clean poll-and-review pass** each time you are invoked. Looping is the user's job
(they drive cadence with `/loop`); your job is a single, idempotent pass that is safe to run
repeatedly — the marker-comment system guarantees you never double-review the same commit.

## 0. Prerequisites

- `gh` must be authenticated (`gh auth status`). If not, stop and tell the user to run
  `gh auth login`.
- Read the current review criteria from `guidelines.md` (sibling of this file) **fresh every
  run** — the user tunes it there.

## 1. Config & first-run setup

Config lives at `~/.claude/pr-review/config.json` (outside the skill folder, so it survives
and isn't tangled with skill source).

**If the file is missing → first-run setup:**
1. Ask the user which **repo** to monitor (`owner/name`) and confirm it exists:
   `gh repo view <owner/name> --json name,defaultBranchRef`.
2. Ask which **base branch** to monitor (offer the repo's default branch as the suggestion).
3. Write the config:

```json
{
  "repo": "owner/name",
  "baseBranch": "main",
  "markerVersion": "v1",
  "optOutPhrase": "ai: skip"
}
```

Create the `~/.claude/pr-review/` directory if needed. Then continue with the pass.

**If the file exists**, load it and proceed. (If the user says "monitor a different
repo/branch", update the config and confirm.)

## 2. List candidate PRs

```
gh pr list --repo <repo> --base <baseBranch> --state open --draft=false \
  --json number,title,headRefName,headRefOid,author,updatedAt,url
```

Draft PRs are excluded by `--draft=false`. If the list is empty, report "no open PRs to
review" and stop.

## 3. Classify each PR

For each PR, fetch its comments:

```
gh pr view <number> --repo <repo> --json comments,commits
```

Then classify using the comment bodies:

- **OPT-OUT** — any comment whose body matches the opt-out phrase (`ai: skip`,
  case-insensitive, trimmed). → **Skip entirely.** Never post on this PR.
- **UP TO DATE** — the most recent comment carrying our marker has `sha:` equal to the PR's
  current `headRefOid`. → **Skip**, already reviewed at this commit.
- **NEEDS RE-REVIEW** — a marker exists but its `sha:` ≠ current `headRefOid`. → Incremental
  re-review of just the new commits (see §6).
- **NEW** — no comment carries our marker. → Full review (§4–5).

**Marker format** (an invisible HTML comment appended to every comment we post):

```
<!-- ai-pr-review:v1 type:<summary|review> sha:<headRefOid> -->
```

GitHub renders it invisibly; you read it back by scanning comment bodies for
`<!-- ai-pr-review:`. Parse the `sha:` and `type:` fields from it.

## 4. Build the human summary (NEW PRs)

Fetch what you need:
```
gh pr diff <number> --repo <repo>            # the unified diff
gh pr view <number> --repo <repo> --json title,body,files,additions,deletions,commits
```

**Infer the stack from the diff itself** — you don't need a local clone or hardcoded stack:
- Migrations / schema: files under `migrations/`, `*.sql`, `prisma/schema.prisma`, Rails
  `db/migrate`, Django `migrations/`, etc.
- Data shapes: changed TS `interface`/`type`, `.proto`, GraphQL SDL, JSON schema, DTO classes.
- Client surface: `.tsx`/`.jsx`/`.vue`/`.svelte` components, hooks, stores.

**Invasiveness badge** — judge from the diff:
- 🟢 **low** — additive, small surface, no migrations, no public API/type changes.
- 🟡 **moderate** — touches shared code, changes types, non-trivial size.
- 🔴 **high** — destructive migration (drop/rename column), breaking API/type change,
  auth/security-sensitive files, or very large surface.

**Post the summary comment.** Keep the top LEAN (high-signal, always visible); push everything
verbose into collapsed `<details>` so the PR timeline stays clean. Template:

```markdown
## 🤖 Summary for reviewers

<invasiveness badge> · <one-sentence TL;DR of what this PR does>

**⚠️ Watch for**
- <only the genuinely important flags: schema change, data-shape change, breaking change>
- <omit this whole block if there's nothing notable>

<details>
<summary>📊 Diagram</summary>

<!-- Diagrams are the highest-value part of the summary — lean into them whenever the
     PR has real structure. Use Mermaid fenced blocks (```mermaid). Prefer whichever of
     these fit; a substantial PR often warrants BOTH:

     1. ARCHITECTURE — how the pieces relate. New modules/subsystems, how they wire into
        existing surfaces, data/dependency flow between components. Use `flowchart` with
        `subgraph`s to group by layer (surfaces / new subsystem / providers / billing).

     2. EXECUTION FLOW — the control logic. Decision branches, retry/fallback paths, the
        order of calls. Use `flowchart` for branching logic or `sequenceDiagram` for a
        request's lifecycle across components.

     Also available: `erDiagram` for schema/relationship changes, `stateDiagram-v2` for
     state machines.

     Mermaid syntax notes so it renders cleanly on GitHub:
     - Line breaks inside a node label use `<br/>`, not `\n`.
     - Do NOT put raw parentheses inside `[...]` node labels — they break the parser.
       Use `[(text)]` for a cylinder shape, or reword without parens.

     Skip a diagram only when the PR is genuinely structureless (a rename, a copy tweak,
     a dep bump). For anything with new components or non-trivial control flow, draw it. -->

</details>

<details>
<summary>🔁 Before / after</summary>

<!-- For each structural change (schema column, API response shape, important type),
     show the ACTUAL code before and after in fenced code blocks — NOT a table.
     A reader should be able to see the real schema diff at a glance.

     Give each change a NUMBERED heading, separate blocks with `---` dividers, and bold
     the Before/After labels so titles stand out from the code. Format per change:

### N · `path/to/file.ts` — <what changed>

**Before**
```ts
<the real prior code>
```

**After**
```ts
<the real new code>
```

---

     Put any callout (e.g. a breaking API-shape change) in a `> ⚠️` blockquote under the
     heading, not buried in the title. Number the count in the <summary> (e.g. "(5)").
     Omit the whole section if nothing structural changed. -->

</details>

<details>
<summary>📄 File tour</summary>

<!-- Per-file one-liners grouped by area (frontend / backend / db / tests). -->

</details>

<!-- ai-pr-review:v1 type:summary sha:<headRefOid> -->
```

Write the body to a temp file in the scratchpad and post with:
```
gh pr comment <number> --repo <repo> --body-file <tmpfile>
```
(Use `--body-file`, not `--body` — the markdown is long and multi-line.)

## 5. Build the review (NEW PRs)

Review the diff against **all 8 categories in `guidelines.md`**, honoring its severity levels
and its two rules (a clean PR gets a clean verdict; signal over noise). Post as the second
comment:

```markdown
## 🤖 AI review

**Verdict:** <✅ Looks good — no blocking issues | 🔴 N blocker(s) | 🟡 N suggestion(s)>

### 🔴 Blockers
- **`path/to/file.ts:42`** — <what's wrong and why it matters>

### 🟡 Suggestions
- **`path/to/file.ts:88`** — <the improvement>

<details>
<summary>🔵 Nits (N)</summary>

- **`path/to/file.ts:12`** — <style/naming/preference>

</details>

<!-- ai-pr-review:v1 type:review sha:<headRefOid> -->
```

Omit any severity section that has no findings. If the PR is clean, say so plainly and skip
the empty sections.

## 6. Incremental re-review (NEEDS RE-REVIEW)

When a marker exists but the head SHA moved, review **only the new commits** since the last
reviewed SHA (call it `<oldSha>`):

```
gh api repos/<repo>/compare/<oldSha>...<headRefOid> --jq '.files[].filename'
gh pr diff <number> --repo <repo>    # full diff; focus your reading on the changed-since files
```

Post a single follow-up comment (do not edit the old ones — a fresh comment signals to humans
that something changed):

```markdown
## 🔄 Re-reviewed after new commits

<N> new commit(s) since the last review (`<oldSha short>` → `<headRefOid short>`).

**What changed in the update**
- <brief note on the new commits>

<blockers / suggestions / nits for the NEW changes only, same format as §5>

<!-- ai-pr-review:v1 type:review sha:<headRefOid> -->
```

If the new commits are trivial (e.g. only lockfile/formatting) and raise nothing, say so
briefly rather than re-posting a full review.

## 7. Report back to the user

End the pass with a short console summary of what happened this run, e.g.:

```
Repo: owner/name (base: main) — 5 open PRs
  #123 "Add export"      → reviewed (NEW)      🟡 moderate, 1 blocker
  #124 "Fix typo"        → reviewed (NEW)      🟢 low, clean
  #125 "Refactor auth"   → re-reviewed         2 new commits
  #126 "WIP dashboard"   → skipped (ai: skip)
  #127 "Bump deps"       → up to date, skipped
```

## Guardrails

- **Never post twice for the same commit** — the marker/SHA check in §3 is what guarantees
  idempotency. When in doubt, re-read the comments before posting.
- **Honor opt-out absolutely** — a PR with `ai: skip` gets nothing from you, ever.
- **Read-only on code** — you comment on PRs; you never push, merge, close, or edit code.
- **Be honest** — if you couldn't fetch a diff or the PR is too large to review well, say so
  in the comment rather than bluffing a review.
