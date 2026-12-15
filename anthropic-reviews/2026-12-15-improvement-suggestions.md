# Anthropic post review — 2026-12-15

Review window: posts published since 2026-05-10 (the previous routine's last tracked date). Cap per spec: 15 posts. A ~7-month window was condensed into a single run, so the suggestions file keeps only sections with a plausible harness-facing change. Everything else is recorded in `reviewed-posts.md` with a skip reason.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Bump `.harness-profile` model pin from Opus 4.7 → Opus 5.5 (and fallback to Sonnet 5.5) | apply | Maintainer is already co-authoring commits as `Claude Opus 5.5 <noreply@anthropic.com>` (Oct 6, 2026); the pin lags observed usage by 7 months. |
| 2 | Verify + document `CLAUDE_CONFIG_DIR` impact on `setup-harness`'s `~/.claude/skills/` distribution | spec | Claude Code 2.1.347 (Dec 14) made `CLAUDE_CONFIG_DIR` stop loading `~/.claude` **instructions**; scope over `~/.claude/skills/` is undocumented. Needs a probe before any user action. |
| 3 | Adopt two memory patterns from "The components of agent memory": *quote source text verbatim* and *mark verification status* | defer | Harness memory protocol already covers one-writer-per-page + line budgets + archive. The two new patterns are additive, not corrective. Wait for a reproduced "memory drift lost detail" incident. |
| 4 | Recommend `permissions.blockWritesOutsideWorkingDirectories` in the default `settings.json` scaffolded by `setup-harness` | defer | Claude Code shipped a per-mode write-blocker in Nov 2026; useful hardening for consumer projects but no observed incident in the harness itself. Park until a consumer project needs a locked-down profile. |

---

## 1. Bump `.harness-profile` model pin from Opus 4.7 → Opus 5.5

**Source**
- Claude Opus 5.5 is the current coding-leader model in the Claude 5 family (surfaced in this session's own environment prompt: "The most recent Claude models are the Claude 5 family. Model IDs — … Opus 5.5: `claude-opus-5-5`, Sonnet 5.5: `claude-sonnet-5-5`, Haiku 5.5: `claude-haiku-5-5`").
- Intermediate posts in the review window: [Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8) (2026-05-28; introduced the `xhigh` effort level + dynamic workflows research preview) and subsequent Opus 5 / Opus 5.5 / Haiku 5.5 releases (indexed by `code.claude.com/docs/en/changelog`).

**Observation**
`.harness-profile` pins:

```yaml
model:
  primary: claude-opus-4-7
  fallback: claude-sonnet-4-6
```

while the maintainer's own commits in this repo already run on Opus 5.5 — e.g. commit `5130b9d` (2026-10-06, `feat(git-hooks): global dispatcher`) and `e0328b8` (2026-10-06 merge) end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. So the pin is 7 months behind observed reality.

**Concrete diff** (one file, trivial):

```diff
 model:
-  primary: claude-opus-4-7
-  fallback: claude-sonnet-4-6
+  primary: claude-opus-5-5
+  fallback: claude-sonnet-5-5
   effort_default: xhigh   # derived from stakes.level: medium
   effort_cost_multiplier: {}
```

Also worth a one-line check in `docs/waves/wave21-run-loop-live-wiring.md` where `claude-opus-4-8` is referenced as the live-run review model — that reference is historical evidence of a specific drain, not a current pin, so leave as-is.

**Expected payoff**
- The orchestrator dispatch (that reads `effort_default` + model) stops lying about which model it routes to.
- Consumer projects that inherit this profile shape via `setup-harness` get the current-generation default instead of a 7-month-old alias.

**Verify before applying**
Run `grep -n "primary:\|fallback:" .harness-profile` and check `git log --since=2026-10-01 --format='%H %s%n%b' | grep -A1 'Co-Authored-By'` — if the primary is still `claude-opus-4-7` and recent commits still co-author to Opus 5.5 or later, the drift is live. If a subsequent routine already bumped it, drop this §.

**Recommended verdict:** apply — one-line change, matches observed usage, no architectural shift.
**Status:** PENDING — awaiting triage in PR review

---

## 2. Verify + document `CLAUDE_CONFIG_DIR` impact on `setup-harness`'s `~/.claude/skills/` distribution

**Source**
- [Claude Code changelog 2.1.347 (2026-12-14)](https://code.claude.com/docs/en/changelog): `Changed (breaking) CLAUDE_CONFIG_DIR: when it's set, ~/.claude instructions stop loading. To keep them, add @~/.claude/CLAUDE.md to its CLAUDE.md and link its rules to ~/.claude/rules`.

**Observation**
`skills/setup-harness/SKILL.md` lines 126–132 symlink skill files into `~/.claude/skills/`:

```bash
mkdir -p ~/.claude/skills
…
cp ~/.claude/harness/skills/$skill/SKILL.md ~/.claude/skills/$skill/
```

The changelog entry names `~/.claude` **instructions** and `~/.claude/rules` explicitly. It does **not** say whether `~/.claude/skills/` and `~/.claude/agents/` auto-loading still works when `CLAUDE_CONFIG_DIR` is set. If skills are treated as "instructions" for this purpose, any consumer project that sets `CLAUDE_CONFIG_DIR` (e.g. for per-project credential isolation, a pattern that will grow now that the knob exists) silently loses every skill the harness installed. That would be a near-invisible correctness bug in `setup-harness`'s distribution assumption.

**Concrete investigation (before any diff)**
1. In a throwaway directory, run:
   ```bash
   CLAUDE_CONFIG_DIR=/tmp/ccfg claude --help   # or start a minimal session
   ```
   with a known skill symlinked under `~/.claude/skills/<name>/SKILL.md`. Check whether `/skills` lists it, or whether an invocation by name resolves.
2. Repeat for `~/.claude/agents/<name>.md` (Explore, Plan, code-reviewer, etc.) which the harness also ships.
3. Read the full 2.1.347 CHANGELOG at https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md for any clarifying note the docs page omitted.

**Decision tree based on the probe**
- **Skills + agents still load** → add a one-sentence "known compatible with `CLAUDE_CONFIG_DIR`" note to `skills/setup-harness/SKILL.md` and close.
- **Skills + agents stop loading** → update `setup-harness` to also write an import stanza (`@~/.claude/skills/*` or equivalent) into the consumer project's `$CLAUDE_CONFIG_DIR/CLAUDE.md` when the env var is observed at install time; document the env-var caveat in `README.md`.
- **Partial** (e.g. `agents/` loads, `skills/` doesn't, or vice versa) → produce a spec with the exact matrix before patching.

**Expected payoff**
Prevents a silent distribution-failure mode for any consumer project that adopts `CLAUDE_CONFIG_DIR` for config isolation. The breaking change shipped two days ago, so the window to catch this before anyone is hit is now.

**Verify before applying**
Grep: `grep -rn "CLAUDE_CONFIG_DIR" skills/setup-harness/ README.md AGENTS.md CLAUDE.md`. If any mention exists, the probe has already been run — read it. Otherwise, run the probe in step 1 above.

**Recommended verdict:** spec — needs a probe to determine whether the fix is a one-line README note or a `setup-harness` code path. Route via `/spec-planner` before any file edit.
**Status:** PENDING — awaiting triage in PR review

---

## 3. Adopt two memory patterns from "The components of agent memory"

**Source**
- [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (Anthropic Research, 2026-11-06).

**What the post recommends** (five patterns summarized):
1. **One writer per page** — several agents overwriting a shared table lost facts; one-writer-per-page raised graded-fact accuracy from 41 of 57 to 57 of 57.
2. **Quote source text verbatim** — copying terms word-for-word preserved detail that summaries dropped.
3. **Mark verification status** — label facts as `checked` / `unconfirmed`, ideally with how the rule was verified.
4. **Shared coordination log** across sessions working on the same wiki.
5. **Repair dangling links** in a second pass.

**What the harness already does** (checked, not assumed):
- `AGENTS.md` §Memory already enforces **one-writer-per-page**: `FEEDBACK.md` is written by `/memory-prune` only; `USER.md`, `REFERENCES.md`, `PROJECTS.md` are human-write only; per-cwd auto-memory is per-session.
- `.harness-state/` acts as the **shared coordination log** across sessions (receipts per command, `triage-log.md`).
- **Line budgets + archive discipline** (150 chars, 5KB cap, `/memory-prune`) satisfy the "keep the top layer lean" guidance.

**What is new vs the harness protocol** — patterns 2 and 3 are not currently encoded:
- *Quote source text* — the harness tends to summarize operator preferences into FEEDBACK.md one-liners. The Nov 6 result suggests a verbatim-quote convention preserves recoverable detail that a paraphrase loses.
- *Mark verification status* — memory entries today carry no status field. A `status: checked` / `status: unconfirmed` sidecar (per FEEDBACK.md row, or as part of each `feedback/<slug>.md` frontmatter) would let `/memory-prune` and future readers distinguish "the operator told me this once" from "I observed this reproduce three times."

**Sketch of a concrete change (not a diff — this is the "why defer")**
Add to `~/.claude/memory/feedback/<slug>.md` frontmatter:

```yaml
---
originCwd: /home/user/some-repo
originSessionId: session_01abc
verification: unconfirmed   # or: observed:N-times, cross-checked:<source>
sourceQuote: >
  The operator's exact words when this preference first surfaced, so a
  future paraphrase can be fact-checked against the original.
---
```

And a one-sentence AGENTS.md §Memory addendum noting the two patterns.

**Expected payoff**
Insurance against a class of subtle drift that is not currently observed in the harness. The post itself is a research write-up; the gains it demonstrated were on a Pokémon wiki-style long-horizon task, not a solo-tooling memory corpus.

**Why defer, not apply**
The harness memory protocol is disciplined and small. Adding a verification/quote field now would be adding a schema field for a class of failure that has not been observed. The right time to adopt is **after** a reproduced incident where a FEEDBACK.md paraphrase lost a detail the operator needed. Park in `parking_lot.md` under "memory-protocol enhancements (research-backed, no incident yet)".

**Verify before applying**
Grep `grep -n "verification\|sourceQuote" ~/.claude/memory/FEEDBACK.md AGENTS.md` and check `.harness-state/triage-log.md` for any entry describing "lost detail" or "paraphrase ambiguity." If none, defer is still right.

**Recommended verdict:** defer until a reproduced "lost detail" incident surfaces in memory-prune triage — park in `parking_lot.md`.
**Status:** PENDING — awaiting triage in PR review

---

## 4. Recommend `permissions.blockWritesOutsideWorkingDirectories` in the default `settings.json` scaffolded by `setup-harness`

**Source**
- Claude Code changelog entries from Nov 2026 (see [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog); indirectly confirmed by the broader search coverage of `permissions.blockReadsOutsideWorkingDirectories` in 2.1.339 and `permissions.blockWritesOutsideWorkingDirectories` in a Nov 2026 release).

**Observation**
The harness's `.claude/settings.json` today is:

```json
{
  "hooks": {
  }
}
```

No `permissions` block. Consumer projects that take `.claude/settings.json` as a starting point inherit the Claude Code defaults, which allow writes outside the project directory tree when the model asks and the user approves.

The new Claude Code setting `permissions.blockWritesOutsideWorkingDirectories: true` makes `Write`, `Edit`, and `NotebookEdit` **refuse** paths outside the current working directories (and any `additionalDirectories`) under every permission mode — not just plan mode. This is a straightforward hardening default that costs nothing for solo work inside one repo.

**Concrete diff (if applied)**

```diff
 {
+  "permissions": {
+    "blockWritesOutsideWorkingDirectories": true
+  },
   "hooks": {
   }
 }
```

And a one-sentence note in `skills/setup-harness/SKILL.md`: when scaffolding a consumer project's `.claude/settings.json`, include the same `permissions` block unless the project explicitly needs sibling-directory writes (monorepo workspaces, shared-tooling repos).

**Expected payoff**
- Zero risk for single-repo solo flows (writes outside the repo are a corner case already).
- Catches a class of mistake where a session wanders out of the working tree (e.g. tries to patch `~/.zshrc`, `~/.claude/memory/FEEDBACK.md` directly rather than via `/memory-prune`).

**Why defer, not apply**
No observed incident in this repo of a mis-targeted write, and the setting composes weirdly with worktree flows (`.claude/worktrees/agent-<id>/`) if those are outside `cwd` at dispatch time. The `/run-wave` dispatch uses worktrees and currently works; changing the blocker before validating worktree compatibility would be a regression risk.

**Verify before applying**
Run `grep -n "blockWritesOutsideWorkingDirectories\|additionalDirectories" .claude/settings.json skills/setup-harness/SKILL.md AGENTS.md`. If present, drop this §. Otherwise, verify that a `/run-wave` dispatch to a `.claude/worktrees/agent-*` path still succeeds with the flag set (likely yes — the worktree is under the repo — but confirm).

**Recommended verdict:** defer — nice-to-have hardening, no incident, worktree-compat probe needed first.
**Status:** PENDING — awaiting triage in PR review

---

## Posts reviewed but not actionable

See `reviewed-posts.md` for per-post skip reasons. High-level: the majority of the 7-month window is capacity / funding / vertical enterprise product news (Opus 5.x model releases, Claude Managed Agents feature adds, Claude Duet / Cowork GA, Microsoft Purview / MIP, phone widgets, finance agents, model router for Enterprise, Workforce Identity sign-in). None of those carry a mechanism a solo coding-harness ingests directly. The four §s above are the harness-facing residue.
