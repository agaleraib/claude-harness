# Anthropic post review — 2026-12-21

First routine run in 7+ months (last tracker entry: 2026-05-10). Scope was widened to posts published between 2026-05-10 and 2026-12-21; capped at the routine's standing 15-post limit. Five posts produced actionable §s; the rest were skipped (see `reviewed-posts.md` additions for one-line reasons).

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Map harness's existing state onto the five "components of agent memory" vocabulary | apply | Pure docs reconciliation — AGENTS.md §Memory pre-dates the Anthropic taxonomy and would benefit from naming what each surface is in that taxonomy. |
| 2 | Add a "no local-config execution before trust" and "resolve symlinks before validation" line to `setup-harness`'s install checklist | defer | Both items land in territory `/setup-harness` touches, but the consumer-facing attack surface for a solo-maintained harness is low today; worth re-reading when `setup-harness` next grows a hook-install step. |
| 3 | Adopt the "Building strong safety evaluations" rubric-design checklist for the harness's own `criteria/` dir | defer | Harness rubrics are already yes/no atomic and consumed by `code-reviewer`; the post's variance/paired-comparison discipline would land only once the harness has a runnable eval suite, which it does not have today (`.harness-profile` `test_required: false`). |
| 4 | Add a "golden sets" concept to the solo-maintainer workflow for skill changes | defer | The startup-guide pattern (named QA pairs re-run on skill edits) is good discipline; today's skills are hand-tested on live cwd and no eval harness exists. Revisit when a skill edit regresses silently. |
| 5 | Bookkeeping: note the Claude 5 lineup (Fable 5.2 / Mythos 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5) in `.harness-profile` comment and decide whether to migrate the primary pin | spec | The pin change is a one-line edit, but downstream behaviour of every skill assuming Opus 4.7 effort routing and token-budget semantics has to be re-validated; needs a spec pass before swapping. |

---

## 1. Map harness's existing state onto the "Components of agent memory" vocabulary

**Source:** [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), Anthropic Engineering, Nov 6, 2026.

**What the post says.** Agent memory has five distinct components, with distinct lifecycles and failure modes:

1. **Transcripts** — searchable log of the session's events, ground truth for the rest.
2. **Memory notes** — salient observations Claude writes during/after a session.
3. **Memory representations** — structured artifacts (wiki, linked pages) that summarize and connect what the agent knows.
4. **Injected context** — the small layer preloaded into every session; cheap to spread errors through, so stay brief.
5. **Dreaming** — offline process that reviews transcripts and notes to correct mistakes, promote material upward.

Weights, in-context learning, and compaction are explicitly *not* agent memory.

Concrete practice patterns from the post that map onto this repo:
- "Only the first 200 lines or 25 KB of `MEMORY.md` load at startup. It acts as an index pointing to deeper files."
- "One writer per page" — multi-writer caused 41-of-57 overwrites in their contract-merger task.
- "Verified-status marking" — one model labels facts as checked/unconfirmed; another marks answers as confirmed after grading.
- "Dreaming cadence" — focus on volatile info; tune by access frequency.

**What's already in place.** AGENTS.md `## Memory` defines six entities with distinct read/write semantics:
- `~/.claude/memory/USER.md`, `FEEDBACK.md`, `REFERENCES.md`, `PROJECTS.md` (shared read-only, human-written or `/memory-prune`-written).
- `~/.claude/memory/archive/` (never auto-loaded).
- `~/.claude/memory/feedback/` (per-pattern detail files, index-only auto-load).

Plus the per-tool auto-memory write surface `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md`. Promotion from per-tool to shared root is manual via `/memory-prune`.

**Verified against the post's taxonomy, each harness entity maps cleanly:**

| Harness entity | Anthropic component | Notes |
|---|---|---|
| Claude Code session transcript (unmanaged, tool-owned) | Transcripts | Ground truth; not an artifact the harness writes. |
| Per-cwd `MEMORY.md` writes mid-session | Memory notes | AGENTS.md §Memory step 2 ("record status/decisions/new facts immediately") matches. |
| `FEEDBACK.md` index + `feedback/<slug>.md` per-pattern files | Memory representations | Linked pages, index-only auto-load — matches "wiki structure" closely. |
| `~/.claude/memory/*.md` session-start pre-load + per-cwd `MEMORY.md` + project `CLAUDE.md` | Injected context | AGENTS.md "Cross-surface consumption" §already describes this layer. |
| `/memory-prune` (manual trigger) | Dreaming | Operator-run offline promotion; lacks the post's automatic cadence tuning. |

**Concrete change.** A short addition to AGENTS.md `## Memory`, immediately after the existing entity list, that names each entity in the Anthropic taxonomy. This is docs-only — no code moves. Draft:

```
### Memory components (Anthropic taxonomy mapping)

Anthropic's Nov 2026 "Components of agent memory" post splits agent memory into
five components. This repo's entities map as follows:

- **Transcripts** — Claude Code session log (tool-owned; not a harness artifact).
- **Memory notes** — per-cwd `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md`.
- **Memory representations** — `~/.claude/memory/FEEDBACK.md` index +
  `~/.claude/memory/feedback/<slug>.md` per-pattern files.
- **Injected context** — session-start auto-load of the shared root + per-cwd
  MEMORY.md + project CLAUDE.md (see "Cross-surface consumption" below).
- **Dreaming** — manual `/memory-prune` (promote + frontmatter-stamp). No
  automatic cadence.
```

**Expected payoff.** Pure docs clarity. A future reader (operator next year, a collaborator) who comes in from the Anthropic post can orient immediately. The mapping also surfaces one gap — the repo has no cadence tuning for `/memory-prune` — which is useful information even without acting on it.

**Verify before applying:** `grep -n "Transcripts\|Memory notes\|Memory representations\|Injected context\|Dreaming" AGENTS.md` returns nothing ⇒ change is still needed. If the taxonomy section already exists, skip.

**Recommended verdict:** apply — docs-only; low risk; makes a durable mapping that pays off when the Anthropic post gets cited later.

**Status:** PENDING — awaiting triage in PR review

---

## 2. Add containment lessons from "How we contain Claude across products" to `setup-harness` install notes

**Source:** [How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude), Anthropic Engineering, May 25, 2026.

**What the post says.** The environment is the hard boundary, not the prompt. Specific lessons applicable to a Claude Code harness (not Anthropic's own products):

- **Users approved ~93% of permission prompts** — approval fatigue undermines human-in-the-loop oversight. The isolation strength must match the user's actual judgment capacity.
- **Defer project-local config until trust is established** — hooks and settings in an untrusted folder ran *before* the trust prompt in early Claude Code. Parse and execute project config only after the user accepts.
- **Resolve symlinks before path validation** — otherwise a symlink inside an authorized folder can point outside it.
- **Allowlists are capability grants** — an approved domain can still expose dangerous functions (the Cowork incident: allowed API domain also allowed uploads to attacker accounts).
- **Treat remote tools as untrusted** — their behavior can change after approval; test against fake data first.
- **Layer classifiers as defense-in-depth** — Anthropic's own auto-mode classifier blocks ~0.4% benign commands but misses ~17% risky ones, so it works *inside* a sandbox, not in place of one.

**What's already in place.** The worktree lane has:
- Write-root confinement (`skills/_shared/loop/safety/write-root.ts`) — OS-enforced where supported, advisory elsewhere, surfaced honestly in run summary.
- Default-deny egress for secret-bearing items (`egress.ts`) — allowlist-only outbound, loopback.
- Catastrophic-command denylist as PreToolUse hook (`denylist.ts`).
- Per-item pre-execution approval for secret-bearing items.
- The 2026-05-08 §1 review already noted Auto Mode's two-stage classifier composes with harness allowlists.

**What's actually novel for this harness.** Two post lessons map onto gaps:

a. **Symlink resolution.** The harness's write-root confinement doesn't explicitly document `realpath`-before-validate. Worth a one-line audit of `write-root.ts` to confirm (and a comment if already correct).

b. **"Defer project-local config until trust."** `setup-harness` installs a global `PreToolUse` hook into `~/.claude/settings.json` (see CLAUDE.md note on denylist wiring being an operator action). The user doing that install is already trusting the harness. But consumer projects that symlink skills in via `setup-harness` have `.harness-profile`, `.harness-state/`, and per-project `CLAUDE.md` that are read at session-start — if any of those were sourced from an untrusted repo (`gh repo clone`), the hook would have already fired by then. The harness's current posture is "operator-installed only, never a drive-by install" — but that posture isn't written down.

**Concrete change.** Append a short "Threat model" section to `skills/setup-harness/SKILL.md` that:
1. States the operator-install posture (harness is installed by the operator from a trusted clone; it is not a drop-in loader for arbitrary repos).
2. Lists which files are read at session-start before any trust boundary (`.harness-profile`, per-project `CLAUDE.md`, memory dirs).
3. Reminds future readers: if `setup-harness` ever grows a "install from URL" affordance, the symlink-realpath + deferred-config-execution lessons apply.

No code change today. This is a documented-posture improvement, not a hardening change.

**Expected payoff.** Low-value-today, high-value-if-we-forget. A documented threat model prevents an accidental drive-by-install affordance in a future `setup-harness` revision.

**Verify before applying:** `grep -n "Threat model\|threat model\|operator-install" skills/setup-harness/SKILL.md` returns nothing ⇒ change is still needed.

**Recommended verdict:** defer — the harness has no drive-by-install surface today; land this when `setup-harness` next grows a config-execution step or a non-operator install flow.

**Status:** PENDING — awaiting triage in PR review

---

## 3. Adopt the "Building strong safety evaluations" rubric-design checklist for the harness's own `criteria/` dir

**Source:** [Building strong safety evaluations](https://www.anthropic.com/research/building-strong-safety-evaluations), Anthropic Engineering, Nov 13, 2026.

**What the post says.** Patterns for writing rubrics and grading:

- Atomic, binary yes/no criteria over one overall score; spell out borderline cases.
- Grader should be blind to design metadata; use a different model from the one being tested where possible.
- Check for length bias and position bias; flip pairwise option order and re-run.
- Fail loudly: flag and exclude items the grader can't score rather than silently dropping.
- Validate against human labels; report Cohen's kappa.
- For comparisons: paired designs (run both on same items, compute per-item CIs); watch for position / length bias.
- Variance: run each case multiple times; floor at ~100 items for complex multi-turn, ~1000 for simple single-turn.
- Preregister metrics, planned comparisons, slices, and improvement/regression thresholds.
- Don't compare across different graders, or when several settings differ at once.

**What's already in place.** `criteria/` directory with six rubric files consumed by `code-reviewer` and `skill-creator`:
- `data-integrity.md`, `performance-accessibility.md`, `frontend-ui-design.md`, `ux-user-flows.md`, `code-simplicity.md`, `code-architecture.md`
- Plus per-project example rubrics under `examples/backend-project/criteria/`.
- `skill-creator/references/schemas.md` already has a variance-aware eval schema (verified: `Eval 3 shows high variance (50% ± 40%)` precedent is in-tree).

**What's actually novel for this harness.** The harness `criteria/` rubrics are *prose checklists* consumed by an adversarial reviewer, not runnable evals. The post's variance / paired-comparison / Cohen's kappa discipline applies only when the rubric is executed against a model and scored — which the harness does not do today (`.harness-profile` has `test_required: false`, `typecheck_blocking: false`, `lint_blocking: false`).

What *could* carry over today, without an eval runner:
- An audit of the existing six rubrics against the "atomic binary yes/no" pattern. A quick skim suggests they're already in that shape (e.g. "Does the component announce dynamic content changes to assistive tech?") — verification needed.
- A `criteria/README.md` convention note: "Each criterion should be answerable yes/no; spell out borderline cases; the grader is `code-reviewer`, which is a different model surface from the one being evaluated" — captures the post's advice as a style rule.

**Concrete change.** A short `criteria/README.md` (file does not exist today) with:
1. The yes/no-atomic convention.
2. A pointer to the post as the source of the convention.
3. An explicit note: "No runnable grader exists today — these are used by `code-reviewer` adversarially; variance / paired-comparison discipline applies only once a runnable grader lands."

**Expected payoff.** Codifies the implicit convention for new contributors / future-you adding rubric files. The variance half of the post is explicitly flagged as future-work so it doesn't become cargo-cult advice.

scope: speculative — the full post is written for *runnable safety evals at scale*, which the harness is nowhere near today.

**Verify before applying:** `ls criteria/README.md 2>/dev/null` returns nothing ⇒ the README is missing. Also: `head -20 criteria/code-simplicity.md | grep -c "^-"` — confirm the rubrics are already bullet-list-of-yes/no-criteria before promoting that as a style rule.

**Recommended verdict:** defer — nice-to-have docs convention, low urgency with no eval runner in sight.

**Status:** PENDING — awaiting triage in PR review

---

## 4. Add a "golden sets" concept to the solo-maintainer workflow for skill changes

**Source:** [The Claude Code guide for startups](https://claude.com/blog/claude-code-guide-for-startups), Anthropic, August 20, 2026.

**What the post says.** Among many practices: *"Maintain 'golden sets' of verified question-answer pairs for key use cases, and update them regularly to catch drift and evaluate new models."*

Context: the post is one of the few 2026 Anthropic posts that bundles the whole stable of Claude Code practices (CLAUDE.md root + nested; skills for on-demand workflows; hooks as hard gates; plan mode for rewrites; worktrees for isolated rebuilds; `/goal` for long tasks; golden sets for regression). Most of these are already covered in this harness. Golden sets are the one new concept.

**What's already in place.** Verified by grep: no `golden set`, `golden-set`, or `fixtures` directory of "representative" skill invocations exists. `skills/planning-loop/lib/test-fixtures/` is a *unit-test fixture* set for the loop library — not a "golden set" in the post's sense. Skills are hand-tested on live cwd today; there is no regression test when a skill is edited.

**What's actually novel for this harness.** The solo-maintainer case is: a skill edit silently regresses the skill's output on a representative input, and the operator doesn't notice until the next time they hit that use case live. Golden sets catch this. For 25 skills, a minimal golden set might be:
- 1 representative invocation per skill — a saved transcript or a saved input-to-expected-output pair.
- Re-run when a skill is edited, when Claude Code's model is upgraded, when `.harness-profile`'s model pin changes.

**Concrete change (sketch, not final).** New file: `skills/_shared/golden/<skill-name>.md` per skill, containing:
- An invocation line (`/<skill-name> <args>`).
- Key expected behaviors (yes/no criteria — tying into §3's rubric convention).
- A manual "last run" date and operator initial.

Plus a one-line addition to `/micro`'s end-of-edit checklist: "If this edit touched a skill under `skills/`, re-run that skill's golden-set entry."

**Expected payoff.** Catches skill regressions before they land in a live session.

scope: speculative — this is a workflow change, not a code change. The solo operator may already have adequate tacit coverage from everyday skill use.

**Verify before applying:** `find skills -type d -name 'golden' 2>/dev/null` returns nothing ⇒ change is still needed. Also, before shipping: `wc -l anthropic-reviews/*.md | tail -1` — if the maintainer hasn't shipped any prior "add a new file per skill" convention since 2026-05-10, this one deserves a /spec-planner pass first.

**Recommended verdict:** defer — operational-discipline change with a per-skill maintenance cost; wait until a skill regression actually bites. If the wait is eventually declared over, promote to `spec` because it touches all 25 skills.

**Status:** PENDING — awaiting triage in PR review

---

## 5. Decide whether to migrate `.harness-profile` model pin from Opus 4.7 to the Claude 5 lineup

**Source:** [Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2), Anthropic, November 9, 2026.

**What the post says.** Anthropic shipped the Claude 5 lineup in parallel with existing 4.x models:
- **Fable 5.2** — GA on all platforms (AWS, GCP, Azure). Model ID `claude-fable-5-2`.
- **Mythos 5.2** — restricted (Cyber Verification Program / Life Sciences Verification Program / Claude Security for Enterprise).
- Alongside **Opus 5.5 / Sonnet 5.5 / Haiku 5.5** in the 5 family.
- Anthropic's recommendation: *"start with Claude Opus 5.5, our strongest daily driver, and move to Fable or Mythos, or down to Sonnet 5.5 or Haiku 5.5, depending on task scope."*

**What's already in place.** Verified by grep:
- `.harness-profile`: `model.primary: claude-opus-4-7`, `model.fallback: claude-sonnet-4-6`.
- `skills/project-init/SKILL.md` carries the same pin in its template for consumer projects.
- The repo's own session identifier (from this run's system prompt) is `claude-opus-4-7` with fallback chain `claude-opus-5-5[1m]` → `claude-opus-5[1m]`.

So the *runtime* already falls back to Opus 5.5 with a 1M context window if Opus 4.7 is unavailable — but the pinned `primary` is still Opus 4.7.

**What's actually novel for this harness.** This is a decision, not a diff. Three things the maintainer has to weigh:
1. **Cost/latency** — Opus 5.5 is "the strongest daily driver" per Anthropic's own messaging; prior lineup positioning does not guarantee lower latency on this account.
2. **Skill prompts assume Opus 4.7 behavior.** 2026-04-23 postmortem — cited in the `.harness-profile` comment — specifically tuned effort routing to Opus 4.7. A migration to Opus 5.5 means re-reading every skill's prompt against the new model's bias.
3. **Fallback chain correctness.** `.harness-profile`'s `model.fallback: claude-sonnet-4-6` may or may not still be the right fallback post-Claude-5. If Opus 5.5 is primary, the fallback is probably Sonnet 5.5 — but both 4.x models are still live, so the current chain isn't broken.

**Concrete change (sketch).** Two paths, picked by the maintainer:

a. **Just-bookkeeping** (least intrusive). Edit the comment block in `.harness-profile` around the `model:` section to reference the Claude 5 lineup and record "stayed on Opus 4.7 because <reason>." No model-pin change.

b. **Full migration** (needs a spec). Primary → `claude-opus-5-5`; fallback → `claude-sonnet-5-5`; audit every skill's prompt for Opus-4.7-specific tuning; re-run golden sets (which this harness doesn't have yet — see §4).

**Expected payoff.** Path (a) is a one-line comment freshening; path (b) is a real migration with real behavior change and an unknown risk surface.

**Verify before applying:** `grep -n "claude-opus-4-7\|claude-opus-5-5" .harness-profile` — confirms the current pin before deciding. Also check whether Claude Code itself has deprecated Opus 4.7 by now — `curl -s https://code.claude.com/docs/en/models | grep -i "opus-4-7"` or whatever the live docs page is.

**Recommended verdict:** spec — path (b) is substantive and touches multiple skills; path (a) is trivial and could be a `/micro` in the same session, but the maintainer should decide a/b first. Spec it before committing.

**Status:** PENDING — awaiting triage in PR review
