# Anthropic post review — 2026-12-28

Discovery scope: posts published between 2026-05-11 (day after the last reviewed date, 2026-05-10) and 2026-12-28 on anthropic.com/news, anthropic.com/engineering, anthropic.com/research, claude.com/blog, claude.com/resources, and the Claude Code changelog. Post cap: 15 per run. Seven months of backlog was prioritised by harness relevance (model pins, memory, orchestration, skill conventions, hook semantics); the rest is marked `skipped` with reasons in the tracker.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Bump `.harness-profile` model pins from Opus 4.7 / Sonnet 4.6 to Opus 5.6 / Sonnet 5.6 | apply | Opus 4.7 is now two major generations behind Anthropic's current defaults; profile is concrete + reversible |
| 2 | Note MEMORY.md is no longer strict-instructions in CLAUDE.md + AGENTS.md | apply | Claude Code 2.1.348 changed semantics; the harness's per-cwd auto-memory doc now mis-states behaviour |
| 3 | Audit the six-agent fleet against "fold subagents into your main loop" | spec | The Oct 22 engineering guidance cuts against current topology; can't be answered without an eval sweep |
| 4 | Make Fable 5.2 an optional `orchestrator` tier in `.harness-profile` model block | defer until Fable-as-orchestrator is tried locally | Block's two-tier pattern is promising but needs evidence it helps a solo repo |
| 5 | Adopt "eval as a product" conventions for `/run-wave` + evaluator agent | defer until variance misfires | Interesting rubric/variance guidance; no evidence the current prose-verdict loop has broken |
| 6 | Add a "dreaming" bookkeeping pass to `/memory-prune` Phase 2 | defer until FEEDBACK.md drift bites | Agent-memory engineering post corroborates the pattern; Phase 2 already covers the same ground manually |
| 7 | Verification-bottleneck framing for `/code-review` iteration | defer | Rust-migration post's inner-loop ideas are already partly in /code-review; nothing concrete to ship |
| 8 | Document CLAUDE_CONFIG_DIR breaking change in INSTALL-FOR-COLLEAGUE.md | defer until a user hits it | Claude Code 2.1.347 broke `~/.claude/CLAUDE.md` auto-load when CLAUDE_CONFIG_DIR is set; only affects users who set it |
| 9 | Adopt Scion-style "review intent, not every line" discipline | reject — already enforced by /code-review | Anthropic's internal source-control redesign is monorepo-scale; solo repo already has the adversarial reviewer |
| 10 | Write the AI-native SDLC checklist into README "Why this harness" | reject — already implemented | The Dec 17 article's single-engineer checklist matches what the harness already ships (CLAUDE.md, skills-before-rules, hooks-for-absolute-rules) |
| 11 | Mirror the Claude Code team's "living artifact" pattern for `docs/plan.md` | reject — already is one | `docs/plan.md` + `.harness-state/today_goal.md` + `current_micro.md` already serve as living trackers |

---

## 1. Bump `.harness-profile` model pins from Opus 4.7 / Sonnet 4.6 to Opus 5.6 / Sonnet 5.6

**Source:** [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · Dec 21, 2026

**Why it matters:** The harness pins `model.primary: claude-opus-4-7` and `model.fallback: claude-sonnet-4-6` across `.harness-profile`, README, and several wave docs. Opus 4.7 is now two major revs behind Anthropic's current default (5.6). Sonnet 5.6's "Medium" effort is reported to match Sonnet 5.5's "High" at ~45% fewer output tokens in Anthropic's own customer evidence, which aligns with the `effort_default: xhigh` rationale the harness already encodes. Both 5.6 models always have thinking on (requests that turn it off return an error) — a non-trivial API-shape change the harness's `effort_default` schema already matches.

**Concrete changes:**

- `.harness-profile` →
  ```yaml
  model:
    primary: claude-opus-5-6
    fallback: claude-sonnet-5-6
    effort_default: xhigh   # unchanged; still derived from stakes.level: medium
    effort_cost_multiplier: {}
  ```
- `README.md`, `docs/specs/2026-04-19-harness-model-pin-and-effort-routing.md`, `docs/waves/wave1-harness-model-pin-profile-schema.md`, `docs/waves/wave2-orchestrator-effort-routing.md`: replace literal `claude-opus-4-7` / `claude-sonnet-4-6` with `claude-opus-5-6` / `claude-sonnet-5-6`. Keep historical references in `anthropic-reviews/` immutable.
- `skills/setup-harness/SKILL.md` + `skills/project-init/SKILL.md`: update example model blocks to the 5.6 identifiers (not the orchestrator's runtime resolution — that already reads the profile).
- `skills/apply-anthropic-reviews/SKILL.md`: if any example references the 4.x pins, bump.

**Expected payoff:** Cost-parity-or-better quality bump for `/run-wave`, `/planning-loop`, and `/code-review` on every downstream project that installs the harness. `effort_default: xhigh` stays the same under the new model, so the derivation chain is untouched.

**Risks / open items:**
- Fast mode for Opus 5.6 is Vertex-only at launch and "coming soon" to the native Claude Platform. The harness's cost model doesn't invoke Fast mode anywhere, so no action.
- Safeguards can reroute blocked requests to an earlier model for biology, cryptography, and (for Opus 5.6) LLM pretraining work. Secure-SW development is called out as unaffected — matches the harness's `data_sensitivity: none` profile.

**Verify before applying:** `grep -rn "claude-opus-4-7\|claude-sonnet-4-6" .harness-profile README.md docs/` — if any live-config match remains, the bump hasn't landed. Also verify Opus 5.6 is still Anthropic's current default by re-reading the announcement URL.

**Recommended verdict:** apply — concrete, reversible, matches the maintainer's own effort-routing rationale.
**Status:** PENDING — awaiting triage in PR review

---

## 2. Note MEMORY.md is no longer strict-instructions in CLAUDE.md + AGENTS.md

**Source:** [Claude Code changelog 2.1.348](https://code.claude.com/docs/en/changelog) · Dec 15, 2026 — *"MEMORY.md is no longer presented as strict instructions. Put hard rules in CLAUDE.md."*

**Why it matters:** The harness's per-cwd auto-memory feature writes to `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` and relies on Claude Code's session-start injection to load it. Before 2.1.348, MEMORY.md content was surfaced as an imperative; now it's loose context. The AGENTS.md `## Memory` protocol says "Record status / decisions / new facts to the per-tool auto-memory dir immediately" — that advice still holds, but the **downstream treatment** changes: durable rules that must be followed now belong in `CLAUDE.md`, not in per-cwd `MEMORY.md`. The Nov 6 engineering post [Components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) corroborates this: it treats `MEMORY.md` as a size-capped index (first 200 lines / 25 KB), not a rules file.

**Concrete changes:**

- `CLAUDE.md` → extend the "Per-cwd auto-memory" paragraph (currently lines 10–13) with one sentence:
  > As of Claude Code 2.1.348 (2026-12-15), MEMORY.md is loaded as loose context, not strict instructions. Durable rules that must be followed go in `CLAUDE.md` (project) or `~/.claude/memory/FEEDBACK.md` (shared, curated by `/memory-prune`); `MEMORY.md` stays the AI-write scratch surface for status/decisions/new facts.
- `AGENTS.md` → add one bullet to `## Memory` after bullet 5 (around line 73):
  > 6. Hard rules go in `CLAUDE.md` or the shared-root `FEEDBACK.md`, not in per-tool auto-memory. Claude Code treats per-cwd `MEMORY.md` as loose context (2.1.348, 2026-12-15); other tool adapters may follow suit.
- `skills/memory-prune/SKILL.md` → if it currently classifies anything in per-cwd MEMORY.md as a "rule", re-label as "pattern" and defer promotion to `FEEDBACK.md`.

**Expected payoff:** Prevents the common failure mode where an operator writes a hard rule into MEMORY.md expecting enforcement and silently gets loose context instead. Also future-proofs the memory protocol for Claude Desktop / claude.ai surfaces, which were never auto-imperative anyway.

**Verify before applying:** `gh api repos/anthropics/claude-code/releases --paginate | grep -i "MEMORY.md"` (or re-read https://code.claude.com/docs/en/changelog for 2.1.348) — confirm the semantic change is still in effect. Also `grep -n "MEMORY.md" CLAUDE.md AGENTS.md` — if either file already says "loose" or "not strict", skip.

**Recommended verdict:** apply — one-paragraph docs edit; semantics have measurably changed.
**Status:** PENDING — awaiting triage in PR review

---

## 3. Audit the six-agent fleet against "fold subagents into your main agent loop"

**Source:** [Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) · Oct 22, 2026

**Why it matters:** The harness ships six subagent definitions under `.claude/agents/`: `code-reviewer`, `generator`, `orchestrator`, `project-tracker`, `spec-planner`, `ui-evaluator`. Anthropic's current guidance is that newer models "absorb more of the decision-making" and that harness scaffolding like fixed pipelines and routers can become redundant. They give concrete heuristics (merge tightly-coupled specialists; split by context, not org-chart; migrate in stages by first making subagents callable as tools; fold one at a time and compare evals). This is the first external guidance that cuts against the current 6-agent topology, and it specifically names "black-box verification" (code-reviewer, ui-evaluator) as a good keep-as-subagent case while flagging orchestrators and planners as collapse candidates.

Quote of the key split: *"code-reviewer and ui-evaluator fit the 'black-box verification' case, where a fresh context returns a compact verdict. Keep them as subagents, or expose them as tools that return a shared response schema."* — which is exactly their current shape. Conversely: *"orchestrator: the strongest candidate to collapse. The article's target design has one model that plans and executes, so the loop itself replaces routing."*

**Concrete changes (spec, not diff):**

- A design pass via `/spec-planner` that answers:
  1. Does `orchestrator` still earn its separate context under Opus 5.6, or does the main loop now plan + dispatch adequately?
  2. Should `spec-planner` become a skill invocation on the main loop rather than a separate agent context?
  3. Are `code-reviewer` + `ui-evaluator` better exposed as tool-calls with a shared response schema (findings[]) rather than full subagent handoffs?
  4. What eval would catch a regression from folding? (See §5 for the eval scaffolding question.)
- Deliverable: `docs/specs/2026-XX-XX-subagent-topology-audit.md` with a per-agent keep / fold / tool-ify recommendation + a migration order ("fold one at a time").

**Why spec, not apply:** Four-plus file edits across `.claude/agents/`, the orchestrator's runtime routing, and the generator's task-list consumption. Promotion signals triggered: #1 (shape underspecified), #2 (touches in-flight orchestrator-effort-routing from wave 2), #3 (changes the agent-definition convention used across multiple places).

**Expected payoff:** Either (a) confirms the current topology is right under 5.6 — closes a nagging question with evidence; or (b) identifies a clean fold that reduces subagent sprawl and context-loss between handoffs.

**Verify before applying:** `ls .claude/agents/ | wc -l` — if the agent count has dropped below 4, someone already did a pass; skip. Also re-read the article; if Anthropic has published a follow-up revising the recommendation, re-score.

**Recommended verdict:** spec — the right scope is an audit that produces a reasoned decision per agent, not a hasty collapse.
**Status:** PENDING — awaiting triage in PR review

---

## 4. Make Fable 5.2 an optional `orchestrator` tier in `.harness-profile` model block

**Source:** [Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2) · Nov 9, 2026 and [How Block orchestrates Claude Fable across thousands of pull requests](https://claude.com/resources/articles/how-block-orchestrates-claude-fable-across-thousands-of-pull-requests) · Oct 8, 2026

**Why it matters:** Block's reported pattern is Fable-as-orchestrator + Opus/Sonnet-as-workers for high-fanout PR work, with "no quality drop" in early results. Anthropic's own Fable positioning says *"Fable can also act as an Advisor to smaller models or as an Orchestrator that delegates simpler tasks."* The harness's current `model:` block has only `primary` + `fallback` slots; it doesn't model a tier for a frontier-advisor. For a solo repo that doesn't do mass PR fanout, the direct Block pattern doesn't apply; but if `/run-wave` or `/planning-loop` ever benefits from a frontier-planning-model-plus-cheaper-execution split, the schema needs to permit it. Fable's $8/$40 per-M-token pricing ($16/$80 Fast) is 2–4× Opus 5.6, so this is strictly a speculative-scope addition.

**Concrete changes (schema sketch, apply is scope: speculative):**

```yaml
# .harness-profile — proposed, not current
model:
  primary: claude-opus-5-6              # worker + default
  fallback: claude-sonnet-5-6
  advisor: null                          # OPTIONAL: claude-fable-5-2 for high-stakes planning only
  effort_default: xhigh
  effort_cost_multiplier: {}
```

With a one-line README note: *"Setting `advisor:` to `claude-fable-5-2` routes `/spec-planner` (and only /spec-planner) through Fable. All execution stays on `primary`. Costs are 2–4× Opus 5.6; use only when stakes.level: high and the spec is open-ended."*

**Expected payoff:** Opens the Fable-as-advisor pattern for high-stakes specs without forcing it; preserves the two-field schema for the common case. Scope: speculative — justified only once there's one spec in `docs/specs/` whose planner output would plausibly benefit from Fable-tier reasoning.

**Risks / open items:**
- Fable's cyber safeguards may block some security-focused planning content; the harness's `data_sensitivity: none` and `compliance.frameworks: []` suggest this is a non-issue, but worth noting.
- The orchestrator's runtime currently reads only `primary` and `fallback`; wiring `advisor:` is a code-touching change.

**Verify before applying:** Count specs in `docs/specs/` where the planner output felt under-thought — `ls docs/specs/ | wc -l` + a scan. If zero candidates, defer indefinitely.

**Recommended verdict:** defer until Fable-as-orchestrator is tried locally — speculative at solo scale; the two-tier pattern wants evidence from an actual spec that would benefit.
**Status:** PENDING — awaiting triage in PR review

---

## 5. Adopt "eval as a product" conventions for `/run-wave` + evaluator agent

**Source:** [How to evaluate new models: four best practices from six teams](https://claude.com/resources/articles/how-teams-evaluate-new-models) · Dec 17, 2026

**Why it matters:** The harness already has a generator → evaluator → re-review loop (see `skills/_shared/loop/` + evaluator agent references in generator.md). The four Dec 17 practices are: (1) build eval from real work; (2) re-test every effort level per new model; (3) score more than pass/fail — track latency, cost, variance; (4) treat the eval as a product. The harness's current evaluator writes prose verdicts; it doesn't record variance across repeated runs, doesn't sweep effort levels at model-bump time (see §1 — this is exactly the moment to do so), and has no "retire tasks every model passes" discipline. Rogo's 17-weighted-criteria rubric and Box's "penalize confident hallucinations" trap pattern are cited as production-tested shapes.

**Concrete changes (defer rationale — see below):**

- Per-wave `evaluation-report.md` could gain a structured verdict block:
  ```yaml
  ---
  task: wave-14-X
  model: claude-opus-5-6
  effort: xhigh
  run_1: {verdict: pass, latency_s: 183, cost_usd: 0.42}
  run_2: {verdict: pass, latency_s: 171, cost_usd: 0.39}
  run_3: {verdict: fail, latency_s: 198, cost_usd: 0.48, note: "regex-escape edge case"}
  variance_flag: true   # one run of three flipped
  ---
  ```
- A `docs/evals/retired.md` of tasks that every eval'd model has passed (so the eval saturates predictably).
- Effort-sweep at every model bump: run the next-wave eval set at low/medium/xhigh and record the pareto point. (Would pair nicely with §1 if the Opus 5.6 bump actually lands.)

**Why defer, not apply:** The article's core claim is "variance across repeated runs reveals what one pass hides." The harness currently has no evidence that single-run verdicts have misled it. Adding multi-run variance tracking before that failure mode shows up is premature structure. The 2026-05-08 §2 suggestion (Outcomes-pattern from Managed Agents) also deferred pending the same evidence — this proposal is the same instinct, same deferral.

**Verify before applying:** `grep -rn "variance\|run_1\|run_2" docs/waves/ docs/specs/ 2>/dev/null | wc -l` — if the maintainer has started tracking variance by hand in wave docs, that's the trigger to formalize. Also check 2026-05-08 §2 Status line — if it's APPLIED, re-score this one.

**Recommended verdict:** defer until evidence shows prose-verdict evals have misfired.
**Status:** PENDING — awaiting triage in PR review

---

## 6. Add a "dreaming" bookkeeping pass to `/memory-prune` Phase 2

**Source:** [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) · Nov 6, 2026

**Why it matters:** Anthropic's engineering post describes four memory layers — transcript log, Claude-written notes, wiki/index pages, injected context — and an offline "dreaming" pass that reconciles the first three. Dreaming is specifically for: (a) checking notes against original transcripts (ground truth), (b) rewriting drifted notes, (c) merging duplicates, (d) repointing broken links, (e) pruning. The harness's `/memory-prune` Phase 2 already does promotion + dedupe manually; "dreaming" adds the drift-check-against-transcripts step the current protocol lacks. For a solo repo, this is bookkeeping, not a feature change.

**Concrete changes:**

- Extend `/memory-prune` Phase 2 (in `skills/memory-prune/SKILL.md`) with an optional "drift check" step: for each `~/.claude/memory/feedback/<slug>.md` entry that cites a `originSessionId`, if the referenced session transcript is still on disk, flag entries whose claims no longer match the transcript as `stale-drift` candidates.
- No automation — remain manual-triage-only, same as current promotion rules.

**Why defer:** Transcripts are typically cleared between sessions in cloud mode, so the ground-truth anchor the Anthropic post describes is often unavailable here. Also, FEEDBACK.md is capped at 5KB; the drift mode the post worries about (notes drifting over many sessions) is throttled by that cap alone. Revisit when FEEDBACK.md sees entries that appear to disagree with recent transcripts.

**Verify before applying:** `wc -c ~/.claude/memory/FEEDBACK.md 2>/dev/null` — if it's close to the 5KB cap AND the maintainer has noticed disagreement with recent sessions, the pattern has teeth. Otherwise defer.

**Recommended verdict:** defer until FEEDBACK.md drift bites.
**Status:** PENDING — awaiting triage in PR review

---

## 7. Verification-bottleneck framing for `/code-review` iteration

**Source:** [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust) · Nov 25, 2026

**Why it matters:** The post's thesis — *"Verification is the new bottleneck"* — generalizes beyond the Rust port. For a markdown-and-bash harness, the transferable ideas are: (a) bash checks an agent can run after each change; (b) a fast inner loop (under a second if possible); (c) turn corrections into rules and tests; (d) group repeated failures and alert only on new kinds; (e) audit tests that agents edit (the team found 100+ weakened assertions). (c) and (e) are the ones with directly actionable shape. The harness's `/code-review` already does (a) via skill invocation and (c) somewhat via the `anthropic-reviews/` workflow. The weakened-assertion audit (e) is not present anywhere.

**Concrete changes (if lifted to apply):**

- Add to `/code-review` skill body: a grep-based audit that flags, in the diff under review, any removed/weakened test assertions (e.g. `assert`, `expect`, `toEqual`) without a corresponding new assertion elsewhere in the same file. Report as a dimension in the review.
- Add to `/code-review` body: a one-line "verification pattern" section mentioning the "turn corrections into rules" idea — currently covered by FEEDBACK.md promotion, so this is bookkeeping.

**Why defer:** The weakened-assertion grep is attractive in a runtime-ful repo; this is a tooling repo with no runnable tests (`test_required: false` in `.harness-profile`). The pattern applies downstream to projects that install the harness — would belong in a *project* CLAUDE.md, not the harness itself.

**Verify before applying:** `grep -n "test_required" .harness-profile` — if the harness ever grows real tests (`test_required: true`), the weakened-assertion audit becomes locally relevant. Otherwise defer forever.

**Recommended verdict:** defer — correct framing, wrong repo.
**Status:** PENDING — awaiting triage in PR review

---

## 8. Document CLAUDE_CONFIG_DIR breaking change in INSTALL-FOR-COLLEAGUE.md

**Source:** [Claude Code changelog 2.1.347](https://code.claude.com/docs/en/changelog) · Dec 14, 2026 — *"Breaking, CLAUDE_CONFIG_DIR: when set, ~/.claude instructions no longer load. To keep them, add @~/.claude/CLAUDE.md to the project's CLAUDE.md."*

**Why it matters:** The harness ships skills via symlink into `~/.claude/skills/` and the shared root lives at `~/.claude/memory/`. Any installer who sets `CLAUDE_CONFIG_DIR` (common pattern for multi-profile setups) loses the `~/.claude/CLAUDE.md` auto-load — not the symlinks themselves, but any global rules the harness assumes are loaded. INSTALL-FOR-COLLEAGUE.md currently doesn't mention this; a colleague with a pre-existing multi-profile setup would hit silent partial loads.

**Concrete changes:**

- Add one section to `INSTALL-FOR-COLLEAGUE.md` under a new "If you use CLAUDE_CONFIG_DIR" heading:
  > If you set `CLAUDE_CONFIG_DIR` to a non-default path (e.g., for multi-profile isolation), Claude Code 2.1.347 (2026-12-14) stops auto-loading `~/.claude/CLAUDE.md` and the harness's shared-root memory. Fix: add `@~/.claude/CLAUDE.md` to this project's `CLAUDE.md`, or set `CLAUDE_CONFIG_DIR` only for profiles where that re-import has been done. Symlinks under `~/.claude/skills/` continue to be discovered — this is about CLAUDE.md auto-load only.

**Why defer:** INSTALL-FOR-COLLEAGUE.md is read ~once by any colleague and is maintained only as users surface problems. Add when the first user reports a silent-partial-load; leaving it undocumented costs nothing in a solo repo today.

**Verify before applying:** `grep -n "CLAUDE_CONFIG_DIR" INSTALL-FOR-COLLEAGUE.md` — if someone has already added this note, skip. Also check if a user has filed an issue.

**Recommended verdict:** defer until a user hits it.
**Status:** PENDING — awaiting triage in PR review

---

## 9. Adopt Scion-style "review intent, not every line" discipline

**Source:** [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control) · Oct 13, 2026

**Why it matters:** The engineering post describes Anthropic's internal replacement for git (Scion) and its review tool (Antique). It's explicitly scoped to tens-of-thousands-of-engineers monorepos — *"by no means a suitable replacement for git for general use."* The transferable ideas (keep refs minimal, review intent not every line, second agent as reviewer, lean on tests after merge, constrain agent scope) are either already in place or don't apply. In particular, the harness's `.claude/agents/code-reviewer.md` + the adversarial /code-review skill already enforce "review intent" and "second agent as reviewer."

**Concrete changes:** none — the pattern is already instantiated via `code-reviewer` agent + `/code-review` skill, and the monorepo-scale infrastructure doesn't apply.

**Verify before applying:** `ls .claude/agents/code-reviewer.md skills/_shared/loop/ 2>/dev/null` — if both exist, the pattern is already instantiated, reject is correct.

**Recommended verdict:** reject — already enforced by `/code-review` + code-reviewer agent; the rest is monorepo-scale infrastructure.
**Status:** PENDING — awaiting triage in PR review

---

## 10. Write the AI-native SDLC checklist into README "Why this harness"

**Source:** [The path to an AI-native SDLC: where and how to start](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start) · Dec 17, 2026

**Why it matters:** The Dec 17 article's single-engineer checklist is:
- Short accurate CLAUDE.md + repo map — ✅ already shipped (CLAUDE.md, AGENTS.md, WORKFLOW.md, README.md all do this)
- One-command verification — ✅ `/run-wave`, `/code-review`, `/run-loop` are one command each
- Skills before rules — ✅ 24 skills under `skills/` enforce this
- Hooks for absolute rules only — ✅ the loop protocol's catastrophic-command denylist is exactly this
- Small eval set from own history — ⚠️ partial (see §5)
- Shadow mode for new automation — ✅ `/run-loop` has a dry-run, and the triage-parking spec uses a draft-PR gate for auto-apply
- Fast test runtime — ✅ `test_required: false` for this repo
- Tiered review by risk — ✅ `stakes.level` + `effort_default` + the apply/defer/reject/spec triage vocabulary

**Concrete changes:** none — everything but the eval set is already in place, and the eval set is §5 (deferred). Adding a cross-reference section to README that maps the harness's shipped artefacts to the SDLC checklist could be done, but it's documentation inflation without decision value. If the maintainer wants external legibility (prospective users reading README), the mapping could be a one-paragraph footer; I'm recommending against it unless that audience is named.

**Verify before applying:** `grep -nE "one-command verification|skills before rules|hooks for absolute" README.md` — if the README already cross-references the SDLC checklist, that's a different question (de-dupe). Otherwise reject stands.

**Recommended verdict:** reject — the checklist is a report-card showing the harness is already compliant; nothing to ship.
**Status:** PENDING — awaiting triage in PR review

---

## 11. Mirror the Claude Code team's "living artifact" pattern for `docs/plan.md`

**Source:** [How the Claude Code team uses Artifacts](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts) · Dec 16, 2026

**Why it matters:** The Claude Code team's internal pattern: classify artifacts as ephemeral vs living; living artifacts have an owner, show a last-updated timestamp, serve as the team's source of truth. The harness already has three living trackers: `docs/plan.md` (wave registry), `.harness-state/today_goal.md` (daily goal), `.harness-state/current_micro.md` (active micro-task). All three are maintained by skill invocations (`/project-init`, `/micro`, `/close-wave`), not hand-edited, and function as the harness's source of truth. The Dec 16 article describes exactly this shape.

**Concrete changes:** none — the pattern is already instantiated three times over. A last-updated-timestamp addition to `docs/plan.md` could be a tiny consistency win, but `/close-wave` already appends a dated wave entry, so the timestamp is already present per-wave. Full-plan-last-modified would duplicate git's own metadata.

**Verify before applying:** `ls .harness-state/today_goal.md .harness-state/current_micro.md docs/plan.md 2>/dev/null` — if all three exist, the pattern is in place and reject is correct.

**Recommended verdict:** reject — `docs/plan.md` + `.harness-state/today_goal.md` + `current_micro.md` are already living trackers in the Dec 16 article's sense.
**Status:** PENDING — awaiting triage in PR review
