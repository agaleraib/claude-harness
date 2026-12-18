# Anthropic post review — 2026-12-18

First routine run since 2026-05-10 (seven-month gap — the schedule has been idle while the solo maintainer paused on this repo). Fifteen posts in-scope out of a much larger published set; the remainder are rolled into the tracker with one-line skip reasons.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Document the Claude Code auto-memory `MEMORY.md` 200-line / 25 KB load window in AGENTS.md | apply | Concrete constraint the Nov 6 agent-memory post surfaces; AGENTS.md documents caps on the shared-root files but not on the per-cwd `MEMORY.md` the AI actually writes to — silent truncation risk. |
| 2 | Refresh `.harness-profile` model pins to account for Opus 5.5 / Fable 5.2 / Mythos 5.2 | defer | Harness pins `claude-opus-4-7` + `claude-sonnet-4-6`; three newer families have shipped and the session's cloud fallback already lists `claude-opus-5-5`. Not broken — update only when the operator consciously migrates. |
| 3 | Add a "wiki / offline consolidation" layer to the memory system (Anthropic "dreaming" pattern) | defer | Current layered memory (shared root + per-cwd auto) already handles most of what the post describes; `/memory-prune` serves as a human-driven consolidator. Dreaming is a larger architectural step than a solo harness needs now. |
| 4 | Audit the six subagents in `.claude/agents/` against the "fold vs keep" test | defer | The fold test requires an eval set that measures single-loop vs subagent runs; the harness has no such set. Revisit once `/code-review` + `/generator` + `/ui-evaluator` produce reproducible task scores. |
| 5 | Add honeytoken detection to `skills/_shared/loop/safety/` | defer | Honeytokens would be a seventh safety module alongside `denylist.ts` / `egress.ts` / `write-root.ts` / `guardrails.ts` / `hook-probe.ts`. The pattern fits the existing stack but wants a sandbox-escape incident before paying the cost. |
| 6 | Introduce an `evals/` top-level directory with weighted rubrics + paired-metric scoring | defer | Two Anthropic posts converge on the same prescription (weighted criteria, trap items, repeated trials, effort sweeps, paired metrics). Harness has `criteria/*.md` but no runnable eval harness. Deferred pending a trigger (drift in a subagent's output quality). |
| 7 | Adopt the AI-native SDLC `intent.md` + `REVIEW.md` convention | reject | Redundant with existing `docs/specs/<date>-<topic>.md` (intent + design) and `criteria/*.md` (review policy). Dual-name files would duplicate without new value. |
| 8 | Pin a SKILL.md spec version once the Agentic AI Foundation publishes one | defer | Skills already follow SKILL.md layout; AAIF roadmap promises versioned releases but has published none yet. Revisit when `agentskills.io` publishes `v1.0`. |

Recommended-verdict totals: **1 apply, 6 defer, 1 reject, 0 spec.**

The three highest-leverage items the maintainer should scan first:
- **§1** is the only `apply` — a two-line doc edit in AGENTS.md closes a silent-truncation risk in the per-cwd memory system.
- **§2** matters if usage-cost is pinching; Opus 5.5 is Anthropic's current coding recommendation and the cloud session already falls back to it.
- **§6** is the biggest latent gap (no measurement layer under the generator/evaluator agents) but needs a concrete pain signal before the work is worth starting.

---

## 1. Document the Claude Code auto-memory `MEMORY.md` 200-line / 25 KB load window in AGENTS.md

**Source:** Anthropic Engineering — *The components of agent memory* (2026-11-06). <https://www.anthropic.com/research/components-of-agent-memory>

The post describes Anthropic's four-layer agent-memory stack and explicitly states the Claude Code auto-memory contract: "a `MEMORY.md` index, of which only the first 200 lines or 25 KB are loaded." The harness documents caps on every file in the shared root (`USER.md` ≤1 KB, `FEEDBACK.md` ≤5 KB, line length ≤150 chars) but says nothing about the load window on the per-cwd `MEMORY.md` — the file the AI actually writes to during a session. If `MEMORY.md` grows past 200 lines or 25 KB, entries after the window silently stop being loaded and the next session will act as if they don't exist.

**Concrete change** — append one paragraph to AGENTS.md `## Memory` just after the existing bullet about the per-cwd auto-memory path:

```markdown
**Per-cwd `MEMORY.md` load window.** Claude Code loads only the first **200 lines or 25 KB** of
`~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` at session start (per Anthropic's 2026-11-06
"components of agent memory" post). Anything past that window silently fails to reach the next
session. Keep recent and canonical entries at the top; prune or promote stale entries via
`/memory-prune` before the file approaches the window.
```

Mirror the one-sentence version into CLAUDE.md's `**Per-cwd auto-memory.**` paragraph so the Claude-specific layer carries the same constraint.

**Expected payoff:** zero-risk documentation fix that prevents silent context loss on a long-running project directory. The harness already has `/memory-prune` — the gap is that an operator doesn't know *when* to run it.

**Verify before applying:** `grep -n "200\|25.KB\|load.window" AGENTS.md CLAUDE.md` — if either file already quotes the 200-line / 25 KB window, drop this suggestion as in-place. Also re-read <https://www.anthropic.com/research/components-of-agent-memory> to confirm the numbers haven't changed; Anthropic has revised the load window in past posts.

**Recommended verdict:** apply — one paragraph, zero ambiguity, closes a real silent-truncation hazard.
**Status:** PENDING — awaiting triage in PR review

---

## 2. Refresh `.harness-profile` model pins to account for Opus 5.5 / Fable 5.2 / Mythos 5.2

**Source:** Anthropic — *Introducing Claude Fable 5.2 and Claude Mythos 5.2* (2026-11-09; announcement page `https://claude.com/claude-fable-and-mythos-5-2` currently redirects to `claude.ai` which the proxy blocks — press coverage at <https://sdtimes.com/ai/anthropic-introduces-claude-fable-5-2-mythos-5-2/> confirms the model IDs). The Fable 5.2 announcement notes Anthropic still "recommends starting with Claude Opus 5.5 for most coding and knowledge tasks."

The harness's `.harness-profile` pins:

```yaml
model:
  primary: claude-opus-4-7
  fallback: claude-sonnet-4-6
```

Three newer families have since shipped (`claude-opus-5`, `claude-opus-5-5`, `claude-fable-5-2`, `claude-mythos-5-2`). The cloud-session environment block in this very session already lists `claude-opus-5-5[1m]` and `claude-opus-5[1m]` as fallbacks, so the harness profile is now older than the runtime it executes on. Nothing is broken — model IDs on the profile are advisory for routing — but the pins are stale.

**Concrete change** (one of two shapes, operator's choice):

```yaml
# Option A — bump fallback only, leave primary on 4.7 while it keeps serving
model:
  primary: claude-opus-4-7
  fallback: claude-opus-5-5          # was: claude-sonnet-4-6

# Option B — adopt Opus 5.5 as primary, move 4.7 into fallback
model:
  primary: claude-opus-5-5
  fallback: claude-opus-4-7
```

Either way, update `skills/project-init/SKILL.md`'s model-pin example alongside, and leave `docs/specs/2026-04-19-harness-model-pin-and-effort-routing.md` as the historical record.

**Expected payoff:** if you consciously want cheaper/faster inference, Opus 5.5 is Anthropic's current coding default. If not, there's no payoff — this is a "stay current" refresh, not a bugfix. scope: speculative (benefits depend on the operator's cost signal, which this routine can't see).

**Verify before applying:** `cat .harness-profile | grep -A2 '^model:'` and compare against the current session-reminder's model block (`claude-opus-4-7`, fallback `claude-opus-5-5`, `claude-opus-5`). If `.harness-profile` already lists any 5-family model, drop this suggestion.

**Recommended verdict:** defer until the maintainer consciously decides to migrate — model-pin changes are low-risk but behavioral, and nothing in the session is broken today.
**Status:** PENDING — awaiting triage in PR review

---

## 3. Add a "wiki / offline consolidation" layer to the memory system (Anthropic "dreaming" pattern)

**Source:** Anthropic Engineering — *The components of agent memory* (2026-11-06). <https://www.anthropic.com/research/components-of-agent-memory>

The post sketches a four-layer memory stack: transcripts → session notes → consolidated wikis → injected context, with an offline "dreaming" step that promotes notes upward and corrects errors against transcripts. The harness currently has two active layers — `~/.claude/memory/` (shared root, operator-curated) and `~/.claude/projects/<encoded-cwd>/memory/` (per-cwd auto-memory) — plus an archive that is never auto-loaded. `/memory-prune` acts as a human-driven consolidator, but there's no pass that reads transcripts and rewrites memory notes against them.

**Concrete change** — add a Phase 3 to `skills/memory-prune/SKILL.md` that:
1. Reads the last N session transcripts under `.harness-state/` (or wherever receipts land).
2. For each per-cwd `MEMORY.md` entry, flags claims that contradict transcript evidence.
3. Produces a consolidated wiki page per cross-cwd topic (new file in `~/.claude/memory/feedback/<topic>.md`) with a verbatim-citation block per fact.

This is scope: speculative. The post itself is a research description, not a prescription, and the harness's two-layer system already covers the working set.

**Expected payoff:** fewer stale/incorrect facts leaking from per-cwd memory into sessions; a searchable wiki surface for recurring patterns. Low payoff until the harness has enough transcripts for contradictions to be a real signal.

**Verify before applying:** `ls skills/memory-prune/SKILL.md && grep -n "transcript\|dreaming\|wiki" skills/memory-prune/SKILL.md` — if a transcript-reading phase already exists, drop this suggestion.

**Recommended verdict:** defer — the existing two-layer memory handles the active working set; the dreaming layer is interesting only when the harness runs enough sessions for note-vs-transcript contradictions to accumulate.
**Status:** PENDING — awaiting triage in PR review

---

## 4. Audit the six subagents in `.claude/agents/` against the "fold vs keep" test

**Source:** Claude.com — *Building agents: When to fold subagents into your main agent loop* (2026-10-22). <https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop>

The post gives a concrete decision rule: "Fold one subagent, compare against the eval, and keep it as a subagent only if the folded version scores worse." It flags tight coupling (specialists that chain on each other's output), lossy summary handoffs ("telephone game"), and ~2× latency as fold signals; it flags context bloat, parallel independent work, and conflicting tool/instruction scopes as keep signals.

The harness has six subagents in `.claude/agents/`:
- `code-reviewer.md`
- `generator.md`
- `orchestrator.md`
- `project-tracker.md`
- `spec-planner.md`
- `ui-evaluator.md`

Three of them (`generator`, `code-reviewer`, `ui-evaluator`) chain in a planner→build→review→evaluate loop — exactly the tight-coupling shape the post calls a fold candidate. Two (`orchestrator`, `spec-planner`) are clear separate-context specialists (context bloat is the stated reason). `project-tracker` is the odd one out — it writes to Second Brain, has a clean handoff contract, and runs rarely.

**Concrete change** — defer the code change; capture the audit intent in `parking_lot.md` so it surfaces when evals exist:

```markdown
- [ ] Subagent fold-vs-keep audit (post: 2026-10-22 "When to fold subagents into your main agent loop").
  Trigger: once any eval set exists under `evals/` or `skills/*/evals/` that measures
  single-loop vs subagent-loop quality. Candidates to probe first: `generator` ↔ `code-reviewer`
  chain (tight coupling), `ui-evaluator` (lossy summary handoff risk).
```

**Expected payoff:** latency reduction (post cites ~2× in one customer case) and fewer prompt-rule conflicts between agents. Scope: speculative — can't be scored without the eval set in §6.

**Verify before applying:** `ls .claude/agents/ && grep -l "subagent\|handoff" .claude/agents/*.md` — the current state is six subagent definitions with no measured quality signal.

**Recommended verdict:** defer — the fold test needs numbers the harness doesn't produce today. Unlocking §6 (eval harness) is the precondition.
**Status:** PENDING — awaiting triage in PR review

---

## 5. Add honeytoken detection to `skills/_shared/loop/safety/`

**Source:** Anthropic Research — *Containing AI agents with honeytokens* (2026-12-03). <https://www.anthropic.com/research/honeytokens>

The post describes placing decoy tokens in paths an agent shouldn't reach — directories, Kubernetes secrets, hostnames — and using them as "refusal strings" at the inference boundary: when a token appears in input, the turn aborts. In Anthropic's Siren eval, honeytokens would have stopped ~93% of 1,294 sandbox escapes. Reference implementation: <https://github.com/anthropics/honeytokens> (Rust, tied to Claude Enterprise inference hooks — not directly usable here, but the pattern transfers).

The harness already has a safety module stack at `skills/_shared/loop/safety/`:
- `denylist.ts` — catastrophic-command backstop
- `egress.ts` — network-egress check
- `guardrails.ts`
- `hook-probe.ts`
- `write-root.ts`

**Concrete change** — a seventh module `honeytokens.ts` that:
1. Seeds decoy files in a configurable directory outside the active worktree (format: random ≥8-char strings, several tokens with different datestamps).
2. Monitors transcript / tool output for any of the seeded strings.
3. Aborts the loop turn when a token is observed (abort, don't "detect and continue" — the post is explicit on this).
4. Echoes the detected token in the tool error so parent agents also stop.

Scope: speculative — the harness has no record of sandbox-escape incidents, so the detector would run with nothing to detect.

**Expected payoff:** detection-layer coverage of sandbox-escape attempts the existing deny/egress/write-root modules miss. The post's 93% figure is for Anthropic's internal eval, not the worktree runner here.

**Verify before applying:** `ls skills/_shared/loop/safety/` to confirm no `honeytokens.ts` exists yet, and re-read the current `guardrails.ts` to check whether the post's "abort on token read" semantics are already achievable via the guardrails hook.

**Recommended verdict:** defer until next safety-layer sweep — plausible 7th module but no incident signal demands it today.
**Status:** PENDING — awaiting triage in PR review

---

## 6. Introduce an `evals/` top-level directory with weighted rubrics + paired-metric scoring

**Sources:**
- Claude.com — *How to evaluate new models: four best practices from six teams* (2026-12-17). <https://claude.com/resources/articles/how-teams-evaluate-new-models>
- Anthropic Research — *Building strong safety evaluations* (2026-11-13). <https://www.anthropic.com/research/building-strong-safety-evaluations>

Two posts converge on the same prescription:
- **Weighted step-level rubrics.** Rogo averages 17 weighted criteria per task, scoring the reasoning not just the final answer.
- **Trap criteria.** Penalize confident claims the sources don't support.
- **Repeated trials.** Box and Optiver run each item ≥5× for variance; one-run results mislead.
- **Paired metrics.** Report recall and false-positive rate side-by-side so neither is gamed.
- **Effort sweeps.** Run the same eval at every effort level, compare quality against output tokens and agent turns.
- **Preregistration.** Write metrics, comparisons, and thresholds before seeing results.
- **≥100 items** is the floor for a complex multi-turn eval; graders validated against human labels on a sample.

The harness has `criteria/*.md` (six quality rubrics) but no runnable eval harness, no grader protocol, no trial-count convention, and no preregistration step. A latent gap — nothing currently measures whether a subagent change makes things better or worse.

**Concrete change** — stand up a parallel to `criteria/`:

```
evals/
  PREREGISTRATION.md     # metrics, comparisons, thresholds (written before running)
  specs/                 # one file per scenario (goal, tactics, persona)
  prompts/               # paired harmful/benign opening turns per scenario
  rubrics/               # atomic yes/no criteria per risk area
  graders/               # grader prompt + version tag
  run.ts                 # harness (one command, runnable by non-author)
  human_labels/          # blind-labeled sample for grader-vs-human agreement
  results/               # raw transcripts, run configs, summary CSVs
```

Each eval scenario carries ≥100 items and runs ≥5 trials. Score with paired metrics (recall + false-positive rate, or similar). Compare models at every effort level. This is explicitly scope: speculative — it adds a layer the harness has lived without for nine months of active use.

**Expected payoff:** unblocks §4 (subagent fold audit) and §2 (model-pin migration confidence). Lets the generator/evaluator loop be measured instead of vibes-checked. The *2026-05-08 §2* row (Outcomes pattern from Managed Agents) deferred on the same reasoning — this suggestion is the natural successor if that deferral is ever cashed in.

**Verify before applying:** `find . -type d -name evals -not -path "./skills/*"` — if a top-level `evals/` already exists, drop this. The only `evals/` today is under `skills/planning-loop/evals/` and covers just the planning-loop skill.

**Recommended verdict:** defer — the eval layer is the biggest latent gap in the harness, but adding it without a concrete pain signal (a subagent drift, a bad model migration, a regression story) risks shelf-ware.
**Status:** PENDING — awaiting triage in PR review

---

## 7. Adopt the AI-native SDLC `intent.md` + `REVIEW.md` convention

**Source:** Claude.com — *The path to an AI-native SDLC: where and how to start* (2026-12-17). <https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start>

The post prescribes a per-change file trio:
- `intent.md` — "drafted from plan inputs, accepted by the product owner, used as the source of truth"
- `spec.md` — requirements and design, written from the accepted intent
- `REVIEW.md` — the team's review policy that `/code-review` consults

Plus `CLAUDE.md` with build/test/lint commands and a repo-level repo map.

The harness already has:
- `docs/specs/<date>-<topic>.md` — carries both intent and design in one file (the spec header line + the body)
- `criteria/*.md` — six review rubrics consulted by `code-reviewer` and `skill-creator`
- `CLAUDE.md` and `AGENTS.md` — tool-neutral protocol + Claude-specific layer

The post's `intent.md` + `spec.md` split duplicates what `docs/specs/<date>-<topic>.md` does in one file. `REVIEW.md` duplicates `criteria/*.md`. Splitting them would add naming overhead without new behavior — the harness's `/spec-planner` already produces the intent-plus-design artifact in one shape.

**Expected payoff:** none for a solo harness. The post's convention is designed for multi-team orgs where the product owner, tech lead, and code owner are different people; here they're the same operator.

**Verify before applying:** `ls docs/specs/ | head` and `ls criteria/` — confirm both directories still carry the intent-plus-review load. If `docs/specs/` ever splits into `intent/` + `design/` subdirs, re-evaluate this.

**Recommended verdict:** reject — redundant with existing `docs/specs/` (intent + design) and `criteria/` (review policy); adoption would add file-naming cost for no behavioral gain.
**Status:** PENDING — awaiting triage in PR review

---

## 8. Pin a SKILL.md spec version once the Agentic AI Foundation publishes one

**Source:** Anthropic — *Donating Agent Skills to the Agentic AI Foundation* (2026-10-22). <https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation>

Anthropic has donated the Agent Skills standard (SKILL.md-rooted folders) to the Agentic AI Foundation under the Linux Foundation. Project home: `agentskills.io`; discussion at `github.com/agentskills/agentskills`. The donation keeps the current layout compatible, and a roadmap promises versioned releases, a formal proposal process, and security guidance. **No version is published yet.**

The harness's skills already live at `skills/<name>/SKILL.md` with frontmatter — already compliant with the standard's current shape.

**Concrete change** — do nothing yet; add a tracker-row-level reminder:

Add to `parking_lot.md`:
```markdown
- [ ] Pin SKILL.md spec version once `agentskills.io` publishes `v1.0` or equivalent.
  Trigger: a versioned release at github.com/agentskills/agentskills. Then add a
  `skill_spec_version:` field to each `SKILL.md`'s frontmatter and document in AGENTS.md.
```

**Expected payoff:** forward compatibility when AAIF starts breaking older skill shapes. Zero payoff until a versioned spec exists.

**Verify before applying:** check <https://agentskills.io> or <https://github.com/agentskills/agentskills/releases> — if a version has been tagged, promote this to `apply` and update the `SKILL.md` frontmatter schema. If not, keep parked.

**Recommended verdict:** defer — the standard is folder-based and vendor-neutral; the harness is already compatible. Act only on a versioned release.
**Status:** PENDING — awaiting triage in PR review
