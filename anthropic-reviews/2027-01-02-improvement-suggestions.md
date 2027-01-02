# Anthropic post review — 2027-01-02

Scope: posts published between the last tracker row (2026-05-10) and today. Cap: 15 posts. Because the tracker has an eight-month gap, this run prioritizes posts with harness-facing surface (model pins, memory semantics, skills/agents spec, agent-design heuristics, Claude Code CLI breaking changes) over industry/policy/finance posts from the same window.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Update `.harness-profile` model pins to Opus 5.6 / Sonnet 5.6 | apply | Model IDs are live, pricing public, `thinking always on` is a semantic shift that changes orchestrator behavior. |
| 2 | Migrate hard rules out of per-cwd `MEMORY.md` into `CLAUDE.md` (Claude Code 2.1.348 breaking) | apply | 2.1.348 reclassifies `MEMORY.md` as non-strict — AGENTS.md currently tells agents to treat per-cwd auto-memory as state they read before acting. |
| 3 | Add `MEMORY.md` cap-warning handling to `/session-start` (2.1.354) | defer until memory-cap nudges actually fire | Harness already warns; the new CLI-side warning is a belt-and-braces duplicate until we see the CLI banner in a transcript. |
| 4 | Adopt "dreaming" offline-sweep pattern for `~/.claude/memory/` | spec | Existing `/memory-prune` is a human-triggered equivalent; building an offline sweep is a new pattern with cross-file implications. |
| 5 | Add honeytoken canary files outside repo root | defer until we run an agent with broader-than-repo filesystem scope | Harness runs inside project roots today; honeytoken payoff is low until agents get parent-directory reads. |
| 6 | Cap rule accumulation in `~/.claude/memory/FEEDBACK.md` with an age/decay field | defer until FEEDBACK.md approaches its 5KB cap | Hard cap + `/memory-prune` already enforce pruning; add decay only if cap-churn becomes a real pain point. |
| 7 | Fold `/code-review` and `/simplify` — test Anthropic's "fold subagents" heuristic on the harness's own reviewers | reject — existing split is by context (bugs vs. quality), matching the article's own heuristic | The skills already divide by context, which is what the article recommends; folding would collapse that split. |
| 8 | Raise orchestrator subagent concurrency ceiling to 64 (from CLI default 20→64 in 2.1.349) | reject — harness orchestrator is per-wave, not bounded by CLI default | `run-wave` dispatches waves sequentially by design; the default bump doesn't change anything downstream. |
| 9 | Note `Bash(rm *)` no longer covers `xargs` (2.1.347 breaking) in global-hooks denylist | apply | The harness ships a `PreToolUse` mass-delete block; the underlying allow-rule shape changed and the denylist comment references the old semantics. |
| 10 | Track Agent Skills spec donation to AAIF — add a `spec:` field to SKILL.md frontmatter once AAIF publishes v1 | defer until AAIF publishes a versioned spec | Donation announcement confirms SKILL.md frontmatter is unchanged today; action triggers on AAIF's first versioned release. |
| 11 | Import "fingerprint failures / shadow-run" pattern into `/code-review` or a new `/skill-regression` flow | spec | Regression-fingerprinting is a new pattern; needs a design pass to fit the existing reviewer shape. |
| 12 | Import "typed binary rubric + separate-context grader" pattern into `evaluator` agents (if/when evaluator gains grader role) | defer until evaluator reports show prose-verdict regression — same trigger as 2026-05-08 §2 | Dup of 2026-05-08 §2's deferred trigger; no fresh reason to promote. |

---

## 1. Update `.harness-profile` model pins to Opus 5.6 / Sonnet 5.6

**Source:** [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 — 2026-12-21](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (companion: Claude Code v2.1.354 release notes set Opus 5.6 / Sonnet 5.6 as default on most plans).

**Facts from the post:**
- Model IDs: `claude-opus-5-6`, `claude-sonnet-5-6`.
- Thinking is always on — "requests that turn it off will return an error."
- Sonnet 5.6 is free-plan default; both models available on all paid tiers.
- Effort starts at `medium` on 5.6 models (2.1.354).
- Safeguards may redirect blocked requests to 5.5 or earlier; redirect target varies by category.
- No deprecation of Opus 4.x announced; Opus 5.5/Sonnet 5.5 remain.

**Why this matters for the harness:** `.harness-profile` pins `model.primary: claude-opus-4-7` and `model.fallback: claude-sonnet-4-6`. Those models still exist, but (a) the orchestrator's effort routing table was calibrated for Opus 4.x's pre-thinking-always-on behavior — on 5.6 models, turning thinking off is an error, so any code path that sets `thinking: off` will now fail; (b) 5.6's `effort_default: medium` conflicts with the harness's `stakes.level: medium → effort_default: xhigh` derivation rule, which was itself aligned with Anthropic's 2026-04-23 postmortem for Opus 4.7.

**Concrete changes (all three together are one `/micro`):**
- `.harness-profile`: bump `model.primary` to `claude-opus-5-6`, `model.fallback` to `claude-sonnet-5-6`, and re-check the effort-derivation comment (`# Aligned with Anthropic's 2026-04-23 postmortem (Claude Code defaults Opus-4.7 users to xhigh).`) against the new Opus 5.6 `medium`-default. Either raise the derivation floor explicitly or drop the alignment comment.
- Grep `thinking.*off`, `no_thinking`, `disable_thinking` across `skills/` — no hits expected, but confirm. If any exist, remove.
- Update the attribution line in `anthropic-reviews/README.md` if it names Opus 4.7 anywhere (spot-check only).

**Expected payoff:** Prevents silent fallback/error on a session that tries to disable thinking; keeps the harness's model pins current; costs nothing if the orchestrator already routes effort correctly.

**Verify before applying:**
```
grep -n "claude-opus-4-7\|claude-sonnet-4-6" .harness-profile
grep -rn "claude-opus-4-7" skills/ AGENTS.md CLAUDE.md | head
```
If `.harness-profile` still pins 4.7/4.6 and no in-flight spec already changes them, apply.

**Recommended verdict:** apply — model pins are stale, the thinking-always-on change is semantic, the diff is ≤10 lines.
**Status:** PENDING — awaiting triage in PR review

---

## 2. Migrate hard rules out of per-cwd `MEMORY.md` into `CLAUDE.md` (Claude Code 2.1.348 breaking)

**Source:** [Claude Code CHANGELOG 2.1.348 — 2026-12-15](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md). Quote: *"`MEMORY.md` is no longer treated as strict instructions; put hard rules in `CLAUDE.md`."*

**Why this matters for the harness:** `AGENTS.md` §Memory sets per-cwd `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` as the *AI-write surface* and tells sessions: *"record status / decisions / new facts to the per-tool auto-memory dir immediately."* In 2026 semantics those writes were treated as strict instructions on next session-start. In 2.1.348+ that's no longer true — any hard invariant (e.g. "when you start a session, always read `<file>` first") that migrated into per-cwd MEMORY.md as a natural recorded decision will now be advisory, not strict.

The harness's auto-memory protocol intentionally uses MEMORY.md for *decisions and status*, which is the right level for the new semantics. Risk is in the **edge case** where a session encoded a mandatory rule there (e.g. because `/memory-prune` hadn't yet moved it to `FEEDBACK.md`).

**Concrete changes:**
- Append a clarifying paragraph to `AGENTS.md` §Memory (around line 69–73) saying: *"Claude Code 2.1.348+ treats `MEMORY.md` as non-strict context. Hard rules (invariants a future session must obey) belong in `CLAUDE.md`; per-cwd MEMORY.md is for observational state — status, decisions, new facts — that the session may consult but is not required to obey."*
- Mirror the one-sentence version into `CLAUDE.md` §"Per-cwd auto-memory" so Claude-adapter-specific readers see it.
- Spot-check every `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` this operator has locally (manual, not a session action) for imperatives like "always", "must", "never" — those need promotion to `FEEDBACK.md` via `/memory-prune`.

**Expected payoff:** Preserves the harness's memory-semantics intent under the new CLI behavior; prevents a silent regression where an imperative rule that used to bind now drifts.

**Verify before applying:**
```
grep -n "auto-memory\|MEMORY.md" AGENTS.md | head
grep -n "MEMORY.md" CLAUDE.md
```
If AGENTS.md still calls `MEMORY.md` the AI-write surface without noting the new non-strict behavior, apply.

**Recommended verdict:** apply — this is documentation catching up to a CLI semantics change the harness already rides on.
**Status:** PENDING — awaiting triage in PR review

---

## 3. Add `MEMORY.md` cap-warning handling to `/session-start` (Claude Code 2.1.354)

**Source:** [Claude Code CHANGELOG 2.1.354 — 2026-12-21](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md). Quote: *"warnings when `MEMORY.md` exceeds its load limit."*

**Why this matters for the harness:** `AGENTS.md` §75 says: *"Over-cap files are surfaced as warnings by `/session-start` and as nudges by `/session-end`, never as blocks."* That was the harness's own convention; 2.1.354 ships a CLI-side warning with (presumably) a different format. Duplication is harmless, but the harness warning could be suppressed or routed differently once the CLI does it natively.

**Concrete changes (if pursued):**
- After a `/session-start` run on 2.1.354+, capture what the CLI banner looks like (format, where it prints, whether it includes byte count).
- Decide whether to suppress the harness's own warning when the CLI one fires, or keep both for consistency across sessions started outside Claude Code.

**Expected payoff:** Reduces duplicate noise on session-start for operators running recent Claude Code; zero payoff until the operator is on 2.1.354+ *and* the harness warning lands in the same transcript as the CLI warning.

**Verify before applying:**
```
# Look at an actual session-start transcript on a post-2.1.354 Claude Code, check for duplicate MEMORY.md warnings
grep -n "over-cap\|exceeds.*cap\|MEMORY.md.*warning" skills/session-start/SKILL.md
```

**Recommended verdict:** defer until memory-cap nudges actually fire — harness already warns; deduplication is premature.
**Status:** PENDING — awaiting triage in PR review

---

## 4. Adopt "dreaming" offline-sweep pattern for `~/.claude/memory/`

**Source:** [The components of agent memory — 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory).

**The pattern (from the post):**
- A separate offline pass reviews transcripts and reorganizes memory.
- It corrects wrong notes, merges duplicates, fixes broken links, builds indexes, and promotes important notes upward.
- Errors persist otherwise — a wrong note was trusted in later sessions until dreaming checked it.
- Notes should carry verification status; wikis can grow past their source corpus.

**How it maps to the harness:**
- `/memory-prune` already does roughly this but is **operator-triggered**, not offline. The article's insight is that without a periodic sweep, incorrect notes compound.
- The harness has `.harness-state/session-*.yml` archives (one per wave), which are a transcript analogue. A "dreaming" job could replay recent session archives against `~/.claude/memory/FEEDBACK.md` entries to flag stale rules.

**Why this needs `/spec-planner`:**
- Concurrent-write collision matters: the article flags that one shared file loses facts under concurrent writes. The harness's per-cwd MEMORY.md model already solves this, but a dreaming job writing to `FEEDBACK.md` needs a single-writer guarantee.
- Validation loop: the article says dreaming can introduce errors ("wikis grow past sources"). A harness dreaming job needs an eval against a human-labeled baseline before being trusted to write to shared memory.
- Trigger cadence (per article: "tune to how often memories are accessed or how volatile the information is") is a design choice.

**Verify before applying:** 
```
ls .harness-state/ | head
grep -n "dreaming\|offline\|sweep\|prune" skills/memory-prune/SKILL.md
```
If `/memory-prune` is still documented as purely operator-triggered with no scheduled variant, the spec is still needed.

**Recommended verdict:** spec — new offline pattern, cross-file writes, needs design before coding.
**Status:** PENDING — awaiting triage in PR review

---

## 5. Add honeytoken canary files outside repo root

**Source:** [Containing AI agents with honeytokens — 2026-12-03](https://www.anthropic.com/research/honeytokens).

**The pattern:**
- Random 8+ char decoy strings placed in locations the agent should not touch (parent dirs, fake credentials files, dummy Kubernetes secrets).
- A hook scans tool inputs/outputs; any token hit → session aborts.
- Tested on 1,753 sessions: would have stopped 93% of sandbox escapes, no false positives.

**Why this is currently low-payoff for the harness:**
- The harness runs Claude Code in a project root; the existing `PreToolUse` mass-delete hook + `stakes.level: medium` permissions scope already limit blast radius.
- Honeytokens shine when the agent has filesystem scope broader than it needs (parent dirs, home dir, credentials store). The harness scope is narrower by construction.
- The article's enforcement depends on an inference hook Claude Code doesn't ship a user-installable equivalent of. A harness-side `PreToolUse` scan of tool inputs would catch Read calls but not inference-embedded token echoes.

**Concrete changes (if deferred-then-applied later):**
- Drop one decoy file in `~/` with a random 16-char string.
- Add a `PreToolUse` hook matching `Read`/`Bash(cat *)` that scans input args for the token and halts.
- Document the decoy's location somewhere only the operator reads, so they know not to delete it.

**Verify before applying:**
```
ls .claude/hooks/ 2>/dev/null
grep -rn "honeytoken\|canary\|decoy" .claude/ 2>/dev/null
```

**Recommended verdict:** defer until we run an agent with broader-than-repo filesystem scope. Solo harness + project-root scope + existing mass-delete denylist = honeytoken payoff ≈ zero today.
**Status:** PENDING — awaiting triage in PR review

---

## 6. Cap rule accumulation in `~/.claude/memory/FEEDBACK.md` with an age/decay field

**Source:** [The political economy of multi-agent governance — 2026-12-09](https://www.anthropic.com/research/multi-agent-governance). Quote: *"Agents added rules far faster than they removed them, and stale rules kept spreading after being superseded."*

**Why this may matter:** `AGENTS.md` §75 enforces a ≤5KB hard cap on `FEEDBACK.md`, and `/memory-prune` is the single writer. That's already the article's recommended shape — "limit the size of notes or instruction files."

The article adds one item the harness doesn't do: *"give rules an expiry unless renewed, and periodically prune them."* An age/decay field (e.g. `added: 2026-07-02, reviewed: 2026-11-15`) would let `/memory-prune` surface stale entries.

**Concrete changes (if pursued):**
- Extend `FEEDBACK.md` row schema: add `added` and `reviewed` date columns.
- `/memory-prune` surfaces rows where `reviewed` is ≥6 months old, asking the operator to renew, archive, or rewrite.
- Migration: existing rows get `added` backfilled from `git log --follow` and `reviewed` = today.

**Verify before applying:**
```
wc -c ~/.claude/memory/FEEDBACK.md 2>/dev/null
head -20 ~/.claude/memory/FEEDBACK.md 2>/dev/null
```
If FEEDBACK.md is well under 5KB and operator reports no cap-churn pain, defer.

**Recommended verdict:** defer until FEEDBACK.md approaches its 5KB cap or `/memory-prune` reports cap churn on two consecutive runs.
**Status:** PENDING — awaiting triage in PR review

---

## 7. Fold `/code-review` and `/simplify` into one reviewer — test "fold subagents" heuristic

**Source:** [Building agents: When to fold subagents into your main agent loop — 2026-10-22](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop).

**The article's heuristic:** *"Divide by context: give a subagent work that needs little from the rest of the system."* Merge specialists that chain on each other's output or touch the same data.

**Why this looks like a candidate:** Both `/code-review` and `/simplify` review a diff; they overlap in scope.

**Why reject:** The split is already **by context per the article's own definition**. `/code-review` is scoped to correctness bugs; `/simplify` is scoped to reuse/efficiency/altitude cleanups. Reading both skill descriptions back-to-back: *"Quality only — it does not hunt for bugs; use /code-review for that"* (from `/simplify`). That's exactly what "divide by context" means. Folding them would produce one reviewer that's asked to hunt bugs and cleanups simultaneously — the article's own failure mode: *"the agent struggles to pick the right tool, or the system prompt has conflicting instructions."*

**Verify before applying:**
```
grep -l "simplify\|code-review" skills/code-review/SKILL.md skills/simplify/SKILL.md 2>/dev/null
```

**Recommended verdict:** reject — existing split matches the article's own "divide by context" recommendation.
**Status:** PENDING — awaiting triage in PR review

---

## 8. Raise orchestrator subagent concurrency ceiling to 64 (CLI default 20→64)

**Source:** [Claude Code CHANGELOG 2.1.349 — 2026-12-16](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md). Quote: *"The default subagent concurrency limit rose from 20 to 64 (32 with 4 GB of memory or less)."*

**Why this looks actionable:** The harness's `run-wave` orchestrator dispatches subagents. A higher ceiling means more parallelism is available.

**Why reject:** `run-wave` dispatches waves **sequentially by design** (wave N+1 reads wave N's close report). Within a wave, subagent count is bounded by the wave spec, which historically sits in the 2–8 range. No harness path ever bumped against a 20-subagent cap, so the ceiling rise changes nothing.

**Verify before applying:**
```
grep -rn "max.*subagent\|concurrency\|parallel.*limit" skills/run-wave/ skills/orchestrator/ 2>/dev/null
```

**Recommended verdict:** reject — harness orchestrator is wave-sequential; the CLI ceiling doesn't bind.
**Status:** PENDING — awaiting triage in PR review

---

## 9. Note `Bash(rm *)` no longer covers `xargs` in global-hooks denylist (2.1.347 breaking)

**Source:** [Claude Code CHANGELOG 2.1.347 — 2026-12-14](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md). Quote: *"Bash allow rules such as `Bash(rm *)` no longer cover commands run through `xargs`."*

**Why this matters for the harness:** Commit `5130b9d feat(git-hooks): global dispatcher — secret scan, mass-delete block, profile gate` installs a global mass-delete `PreToolUse` hook. If any of the denylist patterns are written against the old `Bash(rm *)` shape — specifically if they assume `find ... -exec rm` or `find ... | xargs rm` gets caught by one `Bash(rm ...)` allowlist entry — a post-2.1.347 session could now bypass them.

This is **also** relevant to a hypothetical allow-rule reader that reads `.claude/settings.json` patterns; if a harness-generated allowlist uses `Bash(rm *)`, `xargs rm` is now un-allowed-and-re-prompted rather than allowed.

**Concrete changes:**
- Re-read `skills/_shared/loop/safety/denylist.ts` (AGENTS.md §Loop protocol names it) and any `PreToolUse` command patterns; confirm they match `xargs rm` and `find ... -exec rm` literally, not just `rm`.
- Add a comment near any `Bash(rm *)` pattern: `# 2.1.347: does not cover xargs; add explicit xargs rm pattern.`

**Expected payoff:** Closes a post-2.1.347 bypass in the mass-delete hook.

**Verify before applying:**
```
grep -rn "Bash(rm\|rm -rf\|xargs.*rm\|find.*-exec.*rm" skills/_shared/loop/safety/ .claude/ 2>/dev/null
git show 5130b9d --stat | head
```

**Recommended verdict:** apply — small, high-value safety edit; the denylist was written under pre-2.1.347 semantics.
**Status:** PENDING — awaiting triage in PR review

---

## 10. Track Agent Skills spec donation to AAIF — add a `spec:` field to SKILL.md frontmatter once AAIF publishes v1

**Source:** [Donating Agent Skills to the Agentic AI Foundation — 2026-10-22](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation).

**What the post says:** Agent Skills is donated to AAIF under the Linux Foundation. Over 70 agent platforms have integrated it. The proposed roadmap includes versioned releases, a formal proposal process, and security guidance for skill authors. **No file-format or directory-structure change today.**

**Why deferring is the right call now:** The current spec doesn't change. Adding a speculative `spec: v1` frontmatter field before AAIF publishes v1 is premature — pick a version string that may not match the eventual spec name.

**Concrete changes (once AAIF publishes v1):**
- Add `spec: <AAIF-assigned-version>` to SKILL.md frontmatter schema in `skills/skill-creator/references/schemas.md`.
- Update `skills/_shared/` frontmatter validators.

**Verify before applying:**
```
# Has AAIF published a versioned spec? Check agentskills.io or the AAIF GitHub org.
curl -sI https://agentskills.io/spec/v1 | head -1
```
Defer the suggestion while `v1` (or whatever AAIF names it) is unreleased.

**Recommended verdict:** defer until AAIF publishes a versioned spec.
**Status:** PENDING — awaiting triage in PR review

---

## 11. Import "fingerprint failures / shadow-run" pattern into a new `/skill-regression` flow

**Source:** [Migrating our Messages API to Rust — 2026-11-25](https://www.anthropic.com/research/migrating-api-to-rust).

**The pattern:**
- Shadow-run a new version against production traffic alongside the old.
- Group failures by a fingerprint (where a difference starts + length gap) rather than raw text.
- Record the *shape* of a difference, not its content (privacy-preserving).
- Turn each correction into a permanent rule in a shared rules file.
- Keep a human gate — the verifier can be gamed by shortcuts that pass automated checks without solving the underlying problem.

**Why this is spec, not apply:**
- The harness has no shadow-traffic surface today. The closest analogue is re-running a skill on a corpus of recorded transcripts, which doesn't exist.
- Fingerprinting skill-output differences needs a deterministic replay fixture (which model/seed/prompt the "old" version ran against). That's a new spec.
- A /skill-regression flow would overlap with evaluator agents and `/code-review`; drawing the line between them needs design.

**Concrete changes this spec would land (illustrative only, not to apply):**
- `skills/_shared/regression/` with a transcript-replay harness.
- `/skill-regression <skill> <fixture>` as a new skill.
- Fingerprint function + fixture-diff format.

**Verify before applying:**
```
find skills/_shared -type d | head
ls docs/specs/ | grep -i "regression\|shadow\|fingerprint"
```

**Recommended verdict:** spec — new pattern, cross-file surface, needs design before coding.
**Status:** PENDING — awaiting triage in PR review

---

## 12. Import "typed binary rubric + separate-context grader" pattern into evaluator agents

**Source:** [Building strong safety evaluations — 2026-11-13](https://www.anthropic.com/research/building-strong-safety-evaluations).

**The patterns:**
- Atomic binary criteria beat a single overall score.
- Hide design metadata from the grader — it sees only the transcript + rubric.
- Validate the grader against humans before trusting it.
- Flag low-confidence verdicts for human review; fail loudly.
- Randomize details that shouldn't matter; use paired comparisons for small differences.

**Why defer:** This is a dup of 2026-05-08 §2 (the Managed Agents Outcomes pattern). Same trigger, same deferral reason: the harness's current prose-verdict loop hasn't visibly misfired. The new source corroborates 2026-05-08 §2 but adds no fresh action.

**Concrete changes (once triggered):**
- Same as 2026-05-08 §2 — add `outcome` typed field to `evaluator/reports/evaluation-report.md`, separate-context grader agent, rubric validation harness.

**Verify before applying:**
```
grep -n "outcome\|rubric\|binary" evaluator/reports/evaluation-report.md 2>/dev/null
# Also check whether 2026-05-08 §2 status moved from PENDING
grep -A2 "^## 2\." anthropic-reviews/2026-05-08-improvement-suggestions.md | head
```

**Recommended verdict:** defer — trigger bound to 2026-05-08 §2; no new signal.
**Status:** PENDING — awaiting triage in PR review

---

## Posts reviewed but not actionable (in scope, no §)

See tracker rows dated 2027-01-02 for full skip list. Common reasons: IPO / finance news, policy / alignment-research posts, enterprise-product rollouts (Claude Cowork, Claude Security, Finance Agents, Claude Conjectures), customer case studies, event pages.
