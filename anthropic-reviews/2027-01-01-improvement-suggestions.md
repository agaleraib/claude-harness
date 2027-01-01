# Anthropic post review — 2027-01-01

Gap since last tracker run: 2026-05-10 → 2027-01-01 (≈7.5 months). Post volume is very high — the cap of **15 in-scope posts per run** is binding. The filter favored posts with a concrete, repo-facing surface (`.harness-profile`, memory layout, orchestrator, skills) over launch announcements and customer stories.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Bump `.harness-profile` model pin: Opus 4.7 → Opus 5.6, Sonnet 4.6 → Sonnet 5.6 | apply | Opus 5.6/Sonnet 5.6 are the current defaults (Claude Code 2.1.354, Dec 2026); the harness pin is a generation behind. One-line change. Ship alongside §2. |
| 2 | Add a minimal model-upgrade eval bench before flipping the pin | spec | "How teams evaluate new models" gives a 4-step methodology; the harness has no eval-grid infrastructure today. Needs `/spec-planner` before code. |
| 3 | Adopt the `MEMORY.md` index pattern (200-line / 25 KB header) for `~/.claude/memory/` | defer until a memory size breach | Components-of-agent-memory explicitly cites the Claude Code "first 200 lines / 25 KB" injection limit; harness currently auto-loads five separate files with no index. Not broken today. |
| 4 | Add an "effort-grid" dimension to the eval bench (Block-style) | defer until §2 lands | Block benchmarks every task at every effort level of every model; harness carries a single `effort_default: xhigh`. Meaningful only if §2 ships. |
| 5 | Import the "fold-subagent" decision checklist into `orchestrator.md` | defer until orchestrator perf pain | Anthropic's Applied-AI checklist (context bloat, lossy handoffs, org-chart subagents) is sound but the harness orchestrator isn't showing those symptoms yet. |
| 6 | "Path to an AI-native SDLC" gap-check | reject — mostly already in place | Spec-planner, hooks-as-policy, verification-in-CLAUDE.md, spec-drives-build all exist. Only the "held-out eval set" piece is new, and it collapses into §2. |
| 7 | "Artifacts: ephemeral vs living" classification | reject — already present implicitly | `docs/waves/` = living, `.harness-state/*.yml` receipts = ephemeral. The harness already carries the distinction; no renaming needed. |

Actionable: **§1 (apply)** + **§2 (spec)**. Everything else is deferral or bookkeeping.

---

## 1. Bump `.harness-profile` model pin: Opus 4.7 → Opus 5.6, Sonnet 4.6 → Sonnet 5.6

**Sources:**
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 — anthropic.com/news, 2026-12-21](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) — "More intelligent models for coding, analysis, and visual work."
- Claude Code changelog entry [**2.1.354**](https://code.claude.com/docs/en/changelog): "Opus 5.6 (`claude-opus-5-6`) and Sonnet 5.6 (`claude-sonnet-5-6`) are now defaults on most plans. Sessions start at medium effort."

### Why it's relevant

`/home/user/claude-harness/.harness-profile` currently pins:

```yaml
model:
  primary: claude-opus-4-7
  fallback: claude-sonnet-4-6
  effort_default: xhigh
```

Opus 5.6 / Sonnet 5.6 have been GA and default on Claude Code since late December 2026. Anthropic's session-level system prompt for this very run also lists Opus 5.6 as a **fallback** for Opus 4.7, so the infrastructure is already routing through 5.6 when 4.7 is unavailable — the pin is the outlier. Concrete, small-diff change.

The session-level guidance ("When building AI applications, default to the latest and most capable Claude models.") is consistent.

### Concrete diff

```yaml
# .harness-profile
model:
  primary: claude-opus-5-6     # was: claude-opus-4-7 (2026-04-19 wave 1 pin)
  fallback: claude-sonnet-5-6  # was: claude-sonnet-4-6
  effort_default: xhigh        # unchanged; re-validate via §2 eval bench
  effort_cost_multiplier: {}
```

Also search the repo for hard-coded `claude-opus-4-7` / `claude-sonnet-4-6` strings that reference the pin rather than documenting history — any doc or skill that routes to the pin should pick up the new value; any doc pinning a specific past model by design (spec `2026-04-19-harness-model-pin-and-effort-routing.md`, wave-closed summaries) stays.

### Expected payoff

The harness stops defaulting to a year-old model. Coding quality from Opus 5.6 is Anthropic's Dec 2026 headline; not bumping leaves the harness behind without an explicit reason.

### Risks / why couple with §2

The 2.1.354 release notes also say: **"`sonnet` and `opusplan` on Bedrock now use Sonnet 5.6, which turns the to-do list off. Set `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` to keep it."** That's a behavioral regression the harness should detect before shipping the pin bump. §2 is the infrastructure to catch it.

Also: `CLAUDE_CODE_EXTRA_BODY` setting `thinking` to `disabled` or `between_tools` now errors on Sonnet 5.6 — grep for that env var first (none expected in this repo, but confirm).

### Verify before applying

```bash
# Confirm the pin is still 4.7 at the time this is applied
grep -n "claude-opus-4-7\|claude-sonnet-4-6" /home/user/claude-harness/.harness-profile
# Confirm the session-level fallback list still includes 5.6 (i.e. 5.6 is still GA, not retired)
#   — inspect the serving session's system-prompt "fallbacks tried in order" line
# Confirm no references to thinking:disabled/between_tools that would break on Sonnet 5.6
grep -rn "CLAUDE_CODE_EXTRA_BODY\|thinking.*disabled\|thinking.*between_tools" /home/user/claude-harness
```

**Recommended verdict:** apply — one-line config change, directly recommended by Anthropic for new work, backed by the current session's own fallback ordering. Couple with §2 so the bump is eval-gated.
**Status:** PENDING — awaiting triage in PR review

---

## 2. Build a minimal model-upgrade eval bench before flipping §1's pin

**Source:** [How to evaluate new models: four best practices from six teams — claude.com/resources, 2026-12-17](https://claude.com/resources/articles/how-teams-evaluate-new-models).

Four best practices, quoted:
1. **"Build your eval with real-world tasks and grade against the standard your own people are expected to meet."** 20–50 tasks from real sessions, each with starting repo state + short rubric.
2. **"Finding the right default setting for your work is how you balance quality and cost."** Re-test every effort level when a new model lands.
3. **"One run tells you what a model can do, repeated runs tell you what it will do."** 3–5 runs per task; log tokens + wall-clock + turns alongside pass/fail.
4. **"Treat the eval as a product, not a one-time report."** Retire tasks every model now passes; version the set with the harness.

### Why it's relevant

The harness has no eval infrastructure of the shape this post describes:

- `skills/planning-loop/evals/evals.json` — exists, but it's planning-loop-internal, not harness-wide.
- `skills/skill-creator/scripts/run_eval.py` — skill-authoring eval runner; not a model-upgrade grid.
- `.harness-profile.effort_default: xhigh` — single value; no evidence any other setting was benchmarked.

Flipping §1's model pin without an eval is the classic "we'll just bump and see" path — which is exactly what the `path-to-an-ai-native-sdlc` post and the Block post (§4/§5) both warn against.

### Why `spec`, not `apply`

This is not a 10-line diff. It's a new surface:
- Task corpus selection (which waves' receipts become tasks?)
- Golden-repo-state capture (receipts are YAML; code-state snapshots are not)
- Grader definition (rubric per task, or heuristic pass/fail?)
- Runner (how does the harness invoke a session at effort X with model Y against a fixed input?)
- Storage (where do run results live — `evals/model-benchmarks/` under version control?)

That's a `/spec-planner` conversation, not a same-run ship. The scope belongs in `docs/specs/2027-01-XX-model-upgrade-eval-bench.md`. scope: speculative — meaningful work for a single maintainer.

### Smallest first cut (if the maintainer wants a non-spec starting point)

A 5-task eval from receipts in `.harness-state/run-wave-*.yml` — pick recent waves that have both a run receipt and a close receipt. Replay-ability is unclear (state changes between run and close); this might be why it's a spec not a diff.

### Expected payoff

- §1's bump becomes defensible instead of vibes-based.
- Future model releases get a rerun, not a guess.
- "Retire tasks every model now passes" — the eval set becomes the harness's drift detector.

### Verify before applying

```bash
# Confirm no eval bench exists yet
find /home/user/claude-harness -type d -name "evals" -o -name "benchmarks" 2>/dev/null
# Confirm the .harness-profile single-effort-default is still the only knob
grep -n "effort_default\|effort_cost_multiplier" /home/user/claude-harness/.harness-profile
# Confirm no spec for this already exists
ls /home/user/claude-harness/docs/specs/ | grep -i "eval\|bench\|model-upgrade"
```

**Recommended verdict:** spec — non-trivial infrastructure; needs `/spec-planner` before coding. Ship a spec first, then decompose into waves.
**Status:** PENDING — awaiting triage in PR review

---

## 3. Adopt the `MEMORY.md` index pattern (200-line / 25 KB header) for `~/.claude/memory/`

**Source:** [The components of agent memory — anthropic.com/research, 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory).

Key quote: **"Claude Code loads only the first 200 lines or 25 KB of `MEMORY.md`, which acts as an index pointing to deeper files."** The post frames injection as the top of a hierarchy (transcripts → notes → wikis → injected context) and argues injected context should stay small because "an incorrect note gets carried into every session. Longer instruction files also reduce adherence."

### Why it's relevant

The harness's shared-root memory layout (AGENTS.md §Memory) currently loads **five** top-level files into every session:

- `~/.claude/memory/USER.md` — ≤1 KB
- `~/.claude/memory/FEEDBACK.md` — ≤5 KB hard cap
- `~/.claude/memory/REFERENCES.md` — ≤2 KB
- `~/.claude/memory/PROJECTS.md` — ≤4 KB
- `~/.claude/memory/archive/` — never auto-loaded ✓
- `~/.claude/memory/feedback/` — not auto-loaded as a whole ✓

Total auto-loaded budget: ~12 KB hard — **under** Anthropic's 25 KB threshold, so the current layout isn't breaching the injection ceiling. No immediate pain.

But the shape differs from the Claude-Code canonical: Anthropic's pattern is **one `MEMORY.md` index file**, not a four-file fan-out. The practical benefit of the index pattern is that a memory note only enters the injection window when `MEMORY.md` points to it — newer notes don't cost context until they graduate. The harness's four-file layout has every file always loaded, whether or not any current session needs `PROJECTS.md`.

### Why `defer`, not `apply`

1. **Current total is under budget.** ~12 KB ≪ 25 KB. No regression from the current shape.
2. **The four-file layout has clearer ownership.** `USER.md` is operator-written, `FEEDBACK.md` is `/memory-prune`-written, `REFERENCES.md` and `PROJECTS.md` are operator-written. Collapsing into one file blurs write responsibility.
3. **The spec cost is real.** `AGENTS.md` §Memory, `/memory-prune`, and every skill that references the per-file caps would change. That's a memory-system-redesign-sized wave, not a cleanup.
4. **Trigger is a size breach, not a post.** If `FEEDBACK.md` or the four-file total grows past 20 KB (80% of the ceiling), then the index pattern is a real mitigation. Until then — keep the current layout.

### Concrete change (deferred)

None now. When triggered:
1. Create `~/.claude/memory/MEMORY.md` as the injected index; move the current four files under `~/.claude/memory/indexed/` or similar.
2. Update `AGENTS.md` §Memory to document the index-plus-deep-files shape.
3. Update `/memory-prune` to treat `MEMORY.md` as the index manifest and the per-topic files as the detail pages.

### Expected payoff (when applied)

Per-topic memory notes can grow past 5 KB without pushing the injection window; the promotion path from `feedback/` → injected index becomes an index-edit rather than a budget-rebalance.

### Verify before applying

```bash
# Confirm total auto-loaded memory is still under ~20 KB (80% of 25 KB ceiling)
wc -c ~/.claude/memory/USER.md ~/.claude/memory/FEEDBACK.md ~/.claude/memory/REFERENCES.md ~/.claude/memory/PROJECTS.md 2>/dev/null
# Confirm no MEMORY.md index has been created in the meantime
ls ~/.claude/memory/MEMORY.md 2>/dev/null
# Confirm AGENTS.md §Memory still documents the four-file layout
grep -n "USER.md\|FEEDBACK.md\|REFERENCES.md\|PROJECTS.md" /home/user/claude-harness/AGENTS.md
```

**Recommended verdict:** defer until memory size breach — current layout is under budget, the index pattern is a redesign not a cleanup. Revisit when any single file exceeds 80% of its cap or the total crosses 20 KB.
**Status:** PENDING — awaiting triage in PR review

---

## 4. Add an "effort-grid" dimension to the eval bench (Block-style)

**Source:** [How Block orchestrates Claude Fable across thousands of pull requests — claude.com/resources, 2026-10-08](https://claude.com/resources/articles/how-block-orchestrates-claude-fable-across-thousands-of-pull-requests).

Key quote: **"Every single use case we benchmark, we check not just every model but every effort level of every model."** Block's stated rationale: a lower effort on a stronger model can beat a higher effort on a weaker one, so a single default is nearly always leaving value on the table.

### Why it's relevant

The harness has one global knob — `.harness-profile.effort_default` — currently `xhigh` (derived from `stakes.level: medium` back in 2026-04-19, wave 1). There is no evidence any other value was ever benchmarked; the `xhigh` default is a derivation-table output, not an experiment output.

If §2's eval bench ships, adding a `(model × effort)` axis is a natural extension — not a separate workstream.

### Why `defer`

1. Purely dependent on §2. Without the eval bench, an effort grid is a directory of numbers with no comparison axis.
2. scope: speculative. A solo-maintained harness doesn't have the cost pressure Block does (thousands of PRs/day). `xhigh` on every task may genuinely be the right answer for a single maintainer whose throughput bottleneck is review, not inference cost.
3. The 2.1.354 changelog note that "Sessions start at medium effort" on Opus 5.6 is mildly relevant — it suggests Anthropic's own default has dropped, but the harness operator explicitly overrides to `xhigh` because they're not throughput-bound.

### Concrete change (deferred)

When §2 ships, extend the spec to include an `effort` dimension per task. The task corpus stays the same; the eval runner iterates `effort ∈ {low, medium, high, xhigh}` for each task and records per-effort pass rate + token cost. The `effort_cost_multiplier: {}` map in `.harness-profile` (reserved in the current profile) is the target for the learned cost-per-effort data.

### Verify before applying

```bash
# Confirm §2 has shipped; grid has no footing without it
ls /home/user/claude-harness/docs/specs/ | grep -i "eval-bench\|model-upgrade"
# Confirm effort_default still single-valued
grep -n "effort_default:\|effort_cost_multiplier:" /home/user/claude-harness/.harness-profile
# Confirm no existing grid
find /home/user/claude-harness -type f -name "*.yml" -path "*evals*" | head
```

**Recommended verdict:** defer until §2 lands — adding a dimension before the underlying bench exists is wasted work.
**Status:** PENDING — awaiting triage in PR review

---

## 5. Import the "fold-subagent" decision checklist into `orchestrator.md`

**Source:** [Building agents: When to fold subagents into your main agent loop — claude.com/resources, 2026-10-22](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop).

Concrete signals to fold a subagent back into the main loop (direct quotes):
- "Subagents split by team or problem type, making the architecture a copy of their org chart"
- Specialists that "chain on each other's output, touch the same data, or are usually called together"
- "Lossy handoffs, where information degrades across each hop"
- Latency or inconsistent voice from many handoffs
- "Each new model lets you move more of the decision-making out of the harness"

Signals to keep a subagent separate:
- "A single agent loop hits measurable performance degradation from context bloat"
- Parallel work needing "fresh context windows that can be discarded once the task is done"
- A subagent that must talk to the user directly

### Why it's relevant

The harness has an orchestrator agent (`.claude/agents/orchestrator.md`) that dispatches to opus/sonnet/haiku subagents based on task complexity. The decision rule is currently `stakes.level` + task type — there's no explicit "should this be a subagent at all?" review gate. The article's checklist is a useful drop-in.

### Why `defer`

1. The harness orchestrator isn't showing the symptoms. No measured context bloat, no reported lossy handoffs, no duplicate-sub-agents-by-org-chart (there's no org chart — one maintainer).
2. With §1's model bump, "Each new model lets you move more of the decision-making out of the harness" is a **future** re-evaluation trigger, not a present one. Revisit after Opus 5.6 is pinned and a few waves have run.
3. The checklist is 5 bullets; it doesn't need a spec. It's more of a session-start reminder than a persistent doc.

### Concrete change (deferred)

When triggered (after a run where a subagent handoff was visibly lossy, or after 2–3 Opus-5.6 waves), add a 5-bullet "when-to-fold" rubric to `.claude/agents/orchestrator.md` and a companion short §Subagent-hygiene callout in `AGENTS.md`. No code changes needed.

### Verify before applying

```bash
# Confirm orchestrator agent still doesn't have a fold-decision rubric
grep -n "fold\|subagent-hygiene\|context bloat" /home/user/claude-harness/.claude/agents/orchestrator.md
# Confirm no reported handoff-loss incidents in run-loop state journal
grep -rn "handoff\|lossy" /home/user/claude-harness/.harness-state/ 2>/dev/null
```

**Recommended verdict:** defer until orchestrator perf pain — no measured degradation today; the checklist is cheap to add *when* a trigger fires.
**Status:** PENDING — awaiting triage in PR review

---

## 6. "Path to an AI-native SDLC" gap-check — mostly already in place

**Source:** [The path to an AI-native SDLC: where and how to start — claude.com/resources, 2026-12-17](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start).

Article's recommendations vs. harness state (one-line gap check each):

| Recommendation | Harness state | Verdict |
|----------------|---------------|---------|
| "Tests and the build run with one command" | `run-wave` + `close-wave` gate on the repo's configured test/build cmd | ✓ |
| "Pick one number for speed and one for quality" | No formal KPI yet — implicit in wave-summary narrative | △ candidate for §2 output |
| "Sort changes by risk" | `.harness-profile.stakes.level` + `effort_default` | ✓ |
| "Build a small eval set from your own history" | Not yet | → covered by §2 |
| "Let the spec drive the build" | `/spec-planner` → spec → wave → `/run-wave` | ✓ |
| "Put verification in CLAUDE.md" | CLAUDE.md + AGENTS.md carry verification rules | ✓ |
| "Use hooks for non-negotiable rules" | Global PreToolUse hooks (secret-scan, mass-delete, profile-gate) | ✓ |
| "Run new agents or reviewers in shadow mode first" | No formal shadow mode; relies on operator review | △ speculative |

### Verdict

Six of eight items already in place. The two gaps (KPI pair, shadow mode) are either picked up by §2 or are speculative for a solo maintainer. No new § worth writing.

### Verify before applying

```bash
# Confirm global PreToolUse hooks still exist (secret-scan, mass-delete, profile-gate)
ls /home/user/claude-harness/skills/_shared/loop/safety/
# Confirm /spec-planner skill still exists
ls /home/user/claude-harness/skills/ | grep -i "spec\|planning"
# Confirm CLAUDE.md still carries verification guidance
grep -n "verification\|test\|build" /home/user/claude-harness/CLAUDE.md /home/user/claude-harness/AGENTS.md | head
```

**Recommended verdict:** reject — the majority of the article's recommendations are already in place; the remaining gaps either fold into §2 or are speculative for a solo tooling repo. No fresh action.
**Status:** PENDING — awaiting triage in PR review

---

## 7. "Artifacts: ephemeral vs living" classification — already present implicitly

**Source:** [How the Claude Code team uses Artifacts — claude.com/resources, 2026-12-16](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts).

Core test: **"How long will this artifact remain relevant?"** Ephemeral = snapshot, nobody maintains, discarded once used. Living = "one a team depends on, needs an owner and upkeep."

### Gap check

| Artifact class | Harness location | Ephemeral / Living |
|----------------|------------------|---------------------|
| Wave close summaries | `docs/waves/wave*-closed.md` | Living — operator reads these across sessions |
| Run-wave receipts | `.harness-state/run-wave-*.yml` | Ephemeral — one-shot; never edited after write |
| Close-wave receipts | `.harness-state/close-wave-*.yml` | Ephemeral |
| `docs/plan.md` | repo root | Living — the active board |
| `parking_lot.md` | repo root | Living — operator-curated deferred work |
| Spec files | `docs/specs/*.md` | Living — "durable technical specs" per AGENTS.md |
| `last_exit.md` | `.harness-state/` (if it lives here) | Living — session-end → session-start handoff |
| `today_goal.md`, `current_micro.md` | `.harness-state/` | Ephemeral — overwritten each session |

The distinction is **already encoded implicitly** — `docs/` is living, `.harness-state/` is mostly ephemeral. No renaming or reorg needed.

### What the article adds beyond current practice

- **"Show freshness"** via a last-updated timestamp on living artifacts. `docs/plan.md` doesn't carry one today, nor do the wave-summaries. Marginal value for a solo operator — they know when they last touched it.
- **"Harvest before discarding"** — when a throwaway pattern is useful, save it as a skill. The harness does this in practice (every skill in `skills/` started as a one-off pattern) but it's not a formalized habit.

### Verdict

Reject as a §. The distinction exists; formalizing it further is process-for-process's-sake on a solo tool.

### Verify before applying

```bash
# Confirm docs/ vs .harness-state/ still carry the current living/ephemeral split
ls /home/user/claude-harness/docs/
ls /home/user/claude-harness/.harness-state/ | head
```

**Recommended verdict:** reject — already present implicitly via the `docs/` (living) vs `.harness-state/` (ephemeral) split; no renaming proposed.
**Status:** PENDING — awaiting triage in PR review

---

## Summary

Seven §s from a 15-post in-scope selection (the gap was 7.5 months; ~30+ Anthropic posts shipped in the window — cap pruned to the highest-leverage candidates; the rest are tracker `skipped` rows). Two land as concrete next steps:

1. **§1 (apply)** — bump `.harness-profile` to Opus 5.6 / Sonnet 5.6. One-line change, backed by Claude Code 2.1.354 defaults and the session-level fallback ordering.
2. **§2 (spec)** — build a minimal model-upgrade eval bench per the "how teams evaluate new models" 4-step methodology. Ship §1 **without** §2 only if the operator explicitly accepts the "vibes-based bump" risk; otherwise let §2 gate §1.

§3–§5 are deferrals with clear triggers. §6 and §7 are "already done" bookkeeping entries kept for decision-trail durability — if a reader in 2027 asks "did we ever look at path-to-ai-native-sdlc?" the answer is here.

Highest-leverage suggestion to ship first: **§1 + §2 as a pair**. §1 alone is ≤5 min; §2 is a spec + a wave.
