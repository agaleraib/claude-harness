# 2026-12-19 — Improvement suggestions from Anthropic posts

Scope: posts published between 2026-05-11 and 2026-12-19 (the tracker's last review was 2026-05-10; this is the first run after a long pause). Capped at the 15-post limit per run.

Fetched content was concentrated on harness-relevant posts; obviously-out-of-scope posts (IPO filings, partnerships, cryptography statements, governmental and policy pieces, enterprise finance verticals, creative-tool connectors, infra investments) are marked `skipped` in the tracker with a one-line reason and are not re-litigated here.

Notes on access during this run:
- `resources.anthropic.com` did not resolve in this cloud session; that source was inaccessible but all visible resources pages were reachable via `claude.com/resources/articles/`.
- `claude.dev` did not resolve either; the "Rethinking Claude Code Best Practices" talk (Lydia Hallie, AI Engineer SF, 2026-11-16) was third-party–hosted and the companion Claude Code docs page (`code.claude.com/docs/en/best-practices`) is used as the first-party reference for §5 below.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Map existing memory primitives to the "components of agent memory" vocabulary in `AGENTS.md § Memory` | apply | Bookkeeping-only; harness already implements most pieces — one paragraph closes the terminology drift. |
| 2 | Audit the 7 `.claude/agents/*.md` entries against the three subagent keep-criteria from "When to fold subagents into your main agent loop" | spec | A real design question (which agents earn their fresh context) — not a one-shot edit; needs `/spec-planner`. |
| 3 | Review `.harness-profile` model pin against Opus 5.5 / Fable 5.2 / Sonnet 5.5 defaults | defer until next model-migration pass | GA-availability note is real, but `claude-opus-4-7` pin predates these models; a routine model refresh needs operator sign-off, not an automated bump. |
| 4 | Add a `/eval-new-model` convention from the "How to evaluate new models" four-practice checklist | defer until a model migration is actually scheduled | The four practices are sound but the harness has no cross-model eval set yet; building one speculatively is overbuild for solo use. |
| 5 | Audit `code-reviewer` agent rubric against "Building strong safety evaluations" atomic/binary criteria | reject — the Critical/Notable/Minor bucket is deliberate design, not a drift | The post's rubric is for safety evals with human labels; the harness's buckets are already severity-tiered and run against `criteria/*.md` yes/no checklists. Non-defect. |

---

## 1. Map existing memory primitives to the "components of agent memory" vocabulary

**Source:** [The components of agent memory — Anthropic Engineering, 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory)

**Summary of the source.** Anthropic describes a four-layer memory hierarchy exercised in the Pokémon Claude run — **transcripts** (searchable event log), **memory notes** (salient observations written during a session, organized as a folder hierarchy), **memory representations** (wikis — "a collection of pages written and maintained by Claude" with links between them), and **injected context** (loaded at the start of every session; Claude Code auto-memory loads "the first 200 lines or 25 KB of `MEMORY.md`"). A background **dreaming** pass reviews transcripts and existing notes to fix errors, create notes, build or prune wikis, promote key notes into injected context, and fill gaps such as broken links.

**What the harness already has.** The relevant layer-by-layer mapping:

| Anthropic's term | Harness primitive | Status |
|---|---|---|
| Transcripts | Claude Code session transcripts under `~/.claude/projects/<encoded-cwd>/` + `.harness-state/` wave/session logs | ✅ in place |
| Memory notes | `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` (per-cwd auto-memory, AI-write surface) | ✅ in place; AGENTS.md § Memory lines 69–73 |
| Memory representations (wikis) | `~/.claude/memory/feedback/` — per-pattern detail files referenced from the `FEEDBACK.md` index | ✅ shape matches ("index + per-topic pages"), terminology doesn't |
| Injected context | `~/.claude/memory/{USER,FEEDBACK,REFERENCES,PROJECTS}.md` pre-loaded at session-start | ✅ in place; AGENTS.md § Memory lines 58–65 |
| Dreaming (offline reflection) | `session-end` ritual + `/memory-prune` (human-in-the-loop) | ⚠ already deferred — see 2026-05-10 §3, 2026-04-19 §2, 2026-04-25 Managed Agents memory row |

**Concrete change.** Append a short cross-reference block to `AGENTS.md § Memory` so future readers can look up a harness primitive by Anthropic's term. Suggested insertion point: after line 75 (the caps/budgets paragraph), before line 77.

```markdown
### Mapping to the "components of agent memory" vocabulary

Anthropic's 2026-11-06 engineering post splits agent memory into four layers.
The harness's existing primitives map to them as follows — use this when importing
patterns from that post or when discussing memory with contributors who know the
Anthropic framing:

| Anthropic term | Harness primitive |
|---|---|
| Transcripts | `~/.claude/projects/<encoded-cwd>/` session logs + `.harness-state/` wave logs |
| Memory notes | per-cwd `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` (AI-write surface) |
| Memory representations (wikis) | `~/.claude/memory/feedback/` — per-pattern detail pages linked from the `FEEDBACK.md` index |
| Injected context | `~/.claude/memory/{USER,FEEDBACK,REFERENCES,PROJECTS}.md` (pre-loaded at session-start) |
| Dreaming (offline reflection) | `session-end` ritual + `/memory-prune` — human-curated by design, see the deferred Managed Agents rows |

Source: <https://www.anthropic.com/research/components-of-agent-memory>
```

**Why apply.** Pure bookkeeping — no behavior change, no file renames, no schema change. It plugs a terminology gap that is going to show up every time a reader cross-references a new Anthropic post against the harness. Zero risk, low cost.

**Verify before applying:** `grep -n "components of agent memory\|memory notes\|memory representations" AGENTS.md` — if any hits, this mapping is already in place and the suggestion is moot.

**Recommended verdict:** apply — one paragraph, zero risk, closes a vocabulary gap that will recur.
**Status:** PENDING — awaiting triage in PR review

---

## 2. Audit the 7 subagents against the fold-in criteria

**Source:** [Building agents: When to fold subagents into your main agent loop — Claude Resources, 2026-10-22](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)

**Summary of the source.** Anthropic argues for a **single agent loop by default**, and lists three conditions for keeping or adding a subagent: (a) "A single agent loop hits measurable performance degradation from context bloat"; (b) "Multiple tasks need to be tackled in parallel with fresh context windows that can be discarded once the task is done"; (c) "A single agent struggles to select appropriate tools" or the system prompt contains conflicting instructions. Other guidance: hand the conversation to a subagent only when it must talk to the user directly; use skills (not subagents) for team procedure; **"Fold subagents in one at a time, and keep a subagent only if the folded version scores worse on your end-to-end evals."**

**What the harness has.** Seven agent definitions under `.claude/agents/`:

```
.claude/agents/code-reviewer.md
.claude/agents/generator.md
.claude/agents/orchestrator.md
.claude/agents/project-tracker.md
.claude/agents/spec-planner.md
.claude/agents/ui-evaluator.md
```

(and the built-in `Explore` / `Plan` / `claude` / `general-purpose` agents, which aren't ours to audit).

A quick first-pass classification against the three keep-criteria:

| Agent | Keep-criterion(s) | Surface risk |
|---|---|---|
| `orchestrator` | (b) parallel dispatch across subagents, (c) distinct routing responsibility | Almost certainly earns its keep — the whole point is to route to different models. |
| `code-reviewer` | (a) context bloat (reviewer should not see how the code was written), per `code.claude.com/docs/en/best-practices` §"Give Claude a check to run" | Earns its keep. |
| `spec-planner` | (c) conflicting instruction set — "always ask discovery questions" vs. generator's "always build" | Earns its keep. |
| `generator` | Builds from a spec; could arguably be inlined into the main loop when the spec is small | Candidate for folding — the current-task invariant is "build this spec", same as what a non-spawned main loop would do. |
| `ui-evaluator` | (c) tool scope — Playwright-driven, distinct from the coding workflow | Earns its keep. |
| `project-tracker` | (a) one-shot save-to-Second-Brain tool — context bloat of running it inline is small; could be a skill, not an agent | Candidate for folding. |

**Concrete change.** Not an edit — a design pass. Suggested spec seed (for `/spec-planner`):

> Audit `.claude/agents/*.md` against the three keep-criteria from the 2026-10-22 "Building agents: When to fold subagents into your main agent loop" post. For each agent, state the keep-criterion it satisfies (context bloat / parallel work / tool-selection conflict), the evidence for that claim, and whether an end-to-end eval exists that would fail if the agent were folded into the main loop. For `generator` and `project-tracker` specifically, run a folded-into-main-loop variant through the existing `skills/planning-loop/evals/` set and report whether the folded version scores worse.

**Why `spec`.** This is not a one-line edit; it is the "verify subagent keep with end-to-end evals" exercise that the Anthropic post explicitly prescribes, and it needs (a) an eval harness per agent (we don't have one for `generator` or `project-tracker`), (b) a "folded variant" prompt to run as the control, and (c) operator judgment on whether to keep or fold. `/spec-planner` is the right rung on the ladder from `anthropic-reviews/README.md § "How approved suggestions actually get built"`.

**Verify before applying:** `ls .claude/agents/` — if the set differs from the table above, re-score. `grep -rn 'fold.*subagent\|fold-in' docs/specs/ skills/` — if a spec on this topic already exists, link rather than re-spec.

**Recommended verdict:** spec — needs a design pass via `/spec-planner` before touching any agent file.
**Status:** PENDING — awaiting triage in PR review

---

## 3. Review `.harness-profile` model pin against current Opus 5.5 / Fable 5.2 / Sonnet 5.5 defaults

**Source:** [Introducing Claude Fable 5.2 and Claude Mythos 5.2 — Anthropic News, 2026-11-09](https://www.anthropic.com/claude-fable-and-mythos-5-2) · [Best practices for Claude Code — code.claude.com, updated 2026](https://code.claude.com/docs/en/best-practices)

**Summary of the source.** Fable 5.2 (GA, `claude-fable-5-2`) and Mythos 5.2 (restricted, verified orgs only) are "a step above Opus 5.5 in almost all the capabilities we evaluated" — pricing is "$8 per million input tokens and $40 per million output tokens" with Fast mode at "$16 per million input tokens and $80 per million output tokens." The best-practices page documents the current defaults: "Claude Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5 default to `medium`," and `/model fable` is the command to switch. The page also says the terminal default is "Claude Opus 5.5 at medium effort on most plans and providers."

**Current state in the harness.**

```yaml
# .harness-profile (lines 25–30)
model:
  primary: claude-opus-4-7
  fallback: claude-sonnet-4-6
  effort_default: xhigh   # derived from stakes.level: medium
  effort_cost_multiplier: {}
```

The primary pin is Opus 4.7 (released 2026-04-19, now the fallback ID for *this* session per the system prompt). This session itself was configured with `claude-opus-4-7` but notes fallbacks `claude-opus-5-5[1m]` and `claude-opus-5[1m]`, suggesting Opus 5.5 is both available and current.

**What a review would consider.** Four distinct questions, not one:

1. **Primary pin:** `claude-opus-4-7` → `claude-opus-5-5`? The best-practices page treats Opus 5.5 as the current coding workhorse; Fable 5.2 is positioned for "the most ambitious, open-ended technical work" and costs $8/$40 per Mtok vs. (per the 2026-04-19 release notes) Opus 4.7's lower rates.
2. **Fallback pin:** `claude-sonnet-4-6` → `claude-sonnet-5-5`?
3. **Routing policy:** Should the orchestrator be allowed to dispatch to `fable` for high-stakes tasks (the `stakes.level: medium` → `xhigh` derivation rule in the file)? Right now `.claude/agents/orchestrator.md` allows `opus | sonnet | haiku` routing only.
4. **Effort default:** Fable 5.2 ships with `medium` default per the best-practices page; the harness pins `xhigh` for stakes.level: medium, which is the post-April-23-postmortem alignment (see 2026-04-27 §1). Does that still hold on Fable 5.2, which is already a capability step above Opus 5.5?

**Why defer.** Each of the four is an operator decision — model migrations have cost, blast radius, and a verification step (does the orchestrator still pass its planning-loop evals under the new primary?). This is exactly the case for `/eval-new-model` in §4 below, which is itself deferred. Nothing has broken; `claude-opus-4-7` is still a shipping model ID and the session running this review is on it.

**Verify before applying:** `grep -n 'claude-opus-4-7\|claude-sonnet-4-6\|claude-fable' .harness-profile` — if the pins have moved since this doc was written, update the mapping below before acting. Also check `.claude/agents/orchestrator.md` for whether `fable` is in the route set.

**Recommended verdict:** defer until next model-migration pass — valid observation, premature to act on.
**Status:** PENDING — awaiting triage in PR review

---

## 4. Add a `/eval-new-model` convention from the four-practices checklist

**Source:** [How to evaluate new models: four best practices from six teams — Claude Resources, 2026-12-17](https://claude.com/resources/articles/how-teams-evaluate-new-models)

**Summary of the source.** Four headings: "Build your eval from real work", "Re-test every effort level when a new model lands", "Score more than pass or fail", "Check the eval, not just the model". The article's own solo-sized adaptation: "A minimal harness could be a folder of about 10 to 20 past tasks, a short checklist for each, and a notes file where you record results for each new model."

**What the harness has.** Per-skill evals (`skills/planning-loop/evals/`, `skills/skill-creator/` eval tooling) but **no cross-model eval set** — no "re-run these N tasks when a new primary model lands and compare" workflow. The `project-tracker` and `/commit` cadence record per-session outcomes, but there's no durable "model-upgrade log."

**Concrete shape (if built later).** A new `anthropic-reviews`-style folder, say `model-upgrade-log/`:

```
model-upgrade-log/
├── README.md                     # The four-practice recipe, solo-sized
├── tasks/                        # 10–20 past-work tasks, one file each
│   ├── task-01-wave6-generator-run.md
│   ├── task-02-planning-loop-restore.md
│   └── …
└── runs/
    ├── 2026-11-15-claude-opus-5-5-medium.md   # run notes + token/turn/wall-clock counts
    └── 2026-11-15-claude-fable-5-2-medium.md
```

Each task file carries a yes/no checklist derived from `criteria/*.md`. Each run file records time, token count, number of turns, pass/fail per check, and anything surprising. That's exactly the article's "folder of about 10 to 20 past tasks … and a notes file where you record results for each new model."

**Why defer.** The harness has no scheduled model migration right now. Building this speculatively (against a hypothetical future upgrade) is the exact overbuild the harness's `README.md § "Why not superpowers"` argues against. It becomes right-sized the moment the primary model pin is reviewed (§3 above) — at that point the log exists to justify the move, not the other way around.

The four principles are also already present in two places: the per-skill `evals/` pattern (practices 1 and 3 — real-work + score-more-than-pass/fail) and the `anthropic-reviews/README.md § "Anti-patterns to avoid"` discipline (practice 4 — don't re-suggest a known item is a form of "check the eval, not just the model"). The gap is specifically cross-model comparison.

**Verify before applying:** `ls model-upgrade-log/ 2>/dev/null` — if the directory exists, this suggestion is already done. `grep -rn 'model.*upgrade\|re-test.*effort' skills/ docs/specs/` — if an existing spec covers this, link instead of re-spec'ing.

**Recommended verdict:** defer until a model migration is actually scheduled — then build it as the artifact of that migration, not before.
**Status:** PENDING — awaiting triage in PR review

---

## 5. Audit `code-reviewer` rubric against atomic/binary criteria

**Source:** [Building strong safety evaluations — Anthropic Research, 2026-11-13](https://www.anthropic.com/research/building-strong-safety-evaluations)

**Summary of the source.** Six grader-and-rubric practices: "Make criteria atomic and binary" (yes/no over single overall score), "Make grading as simple and objective as possible," "Spell out what should *not* change the verdict," "Avoid grader biases and stress-test it for systematic sensitivities," "Validate against human labels," and "Fail loudly" (flag broken grader items rather than silently scoring or dropping them). The post also says the first step is to ask what question the eval answers, and to "preregister the metrics, comparisons, slices, and improvement thresholds before seeing results."

**What the harness has.** `.claude/agents/code-reviewer.md` with a three-tier rubric: **Critical** (correctness, edge cases, security, data integrity) → **Notable** (error handling, type safety, race conditions, resource leaks) → **Minor** (naming, complexity, consistency, dead code). The agent file also defers to `criteria/*.md` yes/no checklists when the project has them — and this repo does: `criteria/code-architecture.md`, `criteria/code-simplicity.md`, `criteria/data-integrity.md`, `criteria/frontend-ui-design.md`, `criteria/performance-accessibility.md`, `criteria/ux-user-flows.md`.

**Why reject.**

1. **The buckets already *are* severity-tiered, not graded-on-one-overall-score.** The post is arguing against "one overall score" in favor of atomic yes/no — the harness's rubric is already atomic-plus-severity.
2. **`criteria/*.md` already carries the yes/no checklist layer.** The agent file instructs: "If the project has a `criteria/` directory, score against those rubrics with specific evidence." That's the atomic-binary layer the post prescribes.
3. **The post's rubric is aimed at safety evals with human labels, not code review.** The "Validate against human labels" and "paired comparisons on the same items" practices translate poorly to adversarial code review where the model *is* the human proxy and there's no fixed labeled set.
4. **Previous reviews have already covered the relevant adjacent asks.** 2026-04-19 §5 (formalize evals for adversarial reviewers) is still **deferred** — importing a safety-evals rubric wholesale would duplicate what that deferred item is placeholder for.

**Verify before applying:** `grep -n 'Critical\|Notable\|Minor\|criteria/' .claude/agents/code-reviewer.md` — if the three-tier rubric and the `criteria/*.md` routing are still there, this suggestion stays rejected. `cat criteria/code-architecture.md | head -20` — confirm the yes/no checklist shape.

**Recommended verdict:** reject — the harness's rubric is already atomic and already routes to yes/no `criteria/` checklists; the post's prescription is for safety evals and doesn't extend here.
**Status:** PENDING — awaiting triage in PR review

---

## Posts evaluated but not surfaced as suggestions

Entries live in `anthropic-reviews/reviewed-posts.md`. Highlights:

- **`code.claude.com/docs/en/best-practices` (updated 2026)** — the first-party companion to Lydia Hallie's "Rethinking Claude Code best practices" talk. Dense with recommendations but almost all either already present in the harness (hooks, deny rules, `.claude/settings.json`, auto-mode, scheduled tasks, worktrees) or scope-dependent on operator setup (`.worktreeinclude`, managed settings, `/doctor prompt-audit`). The one concrete miss worth flagging in a follow-up is a `/doctor prompt-audit` pass over `AGENTS.md` + `CLAUDE.md` + all `skills/*/SKILL.md` to flag older-model phrasing and dead references; this is itself better run as a session command than captured as a § here.
- **"How we contain Claude across products" (2026-05-25)** — strong on Claude Code's own sandbox design (Seatbelt / bubblewrap / auto mode) and the "treat project-open as untrusted" principle. All harness-facing recommendations (treat allowlisted domains as attack surface, defer parsing project-local config until trust, sandbox tool proxies) are already covered implicitly by the auto-mode-based execution model the harness runs on and by the `.claude/settings.json` deny-rule discipline documented in `AGENTS.md`.
- **"Redesigning source control at Anthropic" (2026-10-13)** — the Scion internal system; review-focuses-on-intent and post-merge testing corroborate the harness's `/commit` + `code-reviewer` pattern but prescribe nothing portable to git.
- **"Donating Agent Skills to the Agentic AI Foundation" (2026-10-22)** — stewardship move to the Linux Foundation; no schema changes to `SKILL.md`. Harness skills already use the `name:` + `description:` frontmatter schema that the open standard specifies. Bookkeeping only.
- **"Introducing Claude Conjectures" (2026-12-17)** — research initiative in biology, developer tooling is a `mgdb` database connector and the `VIA-align` protein-structure tool. No harness-facing surface.
- **"How the Claude Code team uses Artifacts" (2026-12-16)** — triage-by-lifespan is a nice framing but the harness doesn't ship Artifacts; the pattern that *does* translate (dated files + triage status + manual promotion) is exactly what `anthropic-reviews/` already does.
- **"The path to an AI-native SDLC" (2026-12-17)** — names concrete files `CLAUDE.md`, `REVIEW.md`, `intent.md`, `spec.md`. The harness has `CLAUDE.md`, `docs/specs/<date>-<topic>.md` (= spec.md), `.claude/agents/code-reviewer.md` + `criteria/*.md` (= REVIEW.md policy split across two files), and `.harness-state/today_goal.md` / `current_micro.md` (= intent.md for a session). All four roles are filled; filenames differ. Not actionable.
- **"Migrating our Messages API to Rust" (2026-11-25)**, **"Measuring model capabilities for pacing the frontier" (2026-12-04)**, **"Building strong safety evaluations" (2026-11-13)** — all interesting methodology posts; the actionable harness-facing idea from each (rubric atomicity, multi-metric evaluation, nested verification loops) is covered by §5 above and the existing deferred 2026-04-19 §5.
- **"Containing AI agents with honeytokens" (2026-12-03)** — Claude Enterprise feature; a solo harness has no inference hook to intercept, and the article explicitly places the gap at inference-time interception. Not actionable without infrastructure the harness doesn't own.
- **Everything else** (IPO roadshow / pricing / close, Arm model-hardware standard, GSA expansion, Singapore MOU, AI-for-Science foundations, LTBT governance, Christopher Stubbs, cryptography joint statements, post-quantum, Mythos recruitment disruption, risk-report updates, Ebola response, embedded evaluators policy, finance-services add-ins, Morgan Stanley / T-Mobile / Salesforce / KPMG / Uber customer stories, zero-data-retention for resellers, reseller program, AWS integrations, Claude Science, Block/Fable PRs case study, Microsoft 365, talk-instead-of-type, plugin sign-up flows, political economy of multi-agent governance, distillation defenses, Cyber Mission, 2026 midterms) — business/policy/customer-case/vertical content without a harness-facing surface. See the tracker for per-row reasoning.
