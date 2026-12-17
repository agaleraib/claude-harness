# 2026-12-17 — Anthropic post review

**Gap context.** Previous review was 2026-05-10; this run covers the ~7 months since. 15-post cap applied. Two in-scope posts could not be fetched (claude.dev DNS not resolvable from this session's network policy — `Rethinking Claude Code best practices` and `Lessons from building Claude Code: How we use skills`); both are tracked as `skipped — network` so they will surface again on the next run once access is allowed.

The dominant finding is that the **Claude 5 family has fully landed** (Opus 5.5 Sep 22, Haiku 5.5 Oct 7, Fable 5.2 / Mythos 5.2 Nov 9), with Sonnet 5.5 cache-price cuts alongside. Opus 4.7 — the model `.harness-profile` still pins and the model the orchestrator routing table still names — is now two generations stale. §1 is the single highest-leverage item in this review and the only one that is both substantive (multi-file, multi-skill, spec-worthy) and overdue.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Claude 5 family catch-up: model pin + orchestrator routing table + README | spec | Multi-file, defaults changed (Opus 5.5 default effort is medium; thinking can no longer be turned off; Preserved Thinking locks prior context); needs a design pass before any coding |
| 2 | Subagent fold-in audit against "when to fold subagents" rubric | defer | Harness subagents are mostly context-isolation (which the post endorses), not org-chart mirrors (which it warns against); a full audit is worthwhile but no current pain signal |
| 3 | Transcript-first memory layer per "components of agent memory" | defer | Claude Code already stores the transcript per-cwd; the harness's auto-memory + FEEDBACK.md covers notes + wiki; the gap (searchable cross-session transcript surface) is speculative scope |
| 4 | Honeytokens as a `setup-harness` option for consumer-project sandboxes | defer | Speculative — the harness itself is not a sandbox-escape target, but `setup-harness` installs into consumer projects where this could be useful later |
| 5 | Tiered / intent-based review rubric in `code-reviewer` (docs-only vs logic) | defer | Minor efficiency gain for a solo maintainer; no current pain signal that uniform rubric is slowing down review |
| 6 | Donating Agent Skills to AAIF — governance watch | reject | Format unchanged (SKILL.md folder); harness already compliant; action is "watch the versioned spec releases," not ship anything |

---

## 1. Claude 5 family catch-up — `.harness-profile`, orchestrator routing table, README

**Source:**
- [Introducing Claude Opus 5.5 — Anthropic News, 2026-09-22](https://www.anthropic.com/claude-opus-5-5)
- [Introducing Claude Haiku 5.5 — Anthropic News, 2026-10-07](https://www.anthropic.com/claude-haiku-5-5)
- [Introducing Claude Fable 5.2 and Claude Mythos 5.2 — Anthropic News, 2026-11-09](https://www.anthropic.com/claude-fable-and-mythos-5-2)

**Current state (verified 2026-12-17):**

- `.harness-profile` pins `model.primary: claude-opus-4-7`, `model.fallback: claude-sonnet-4-6`, `effort_default: xhigh` — comment traces derivation to the 2026-04-23 postmortem.
- `.claude/agents/orchestrator.md` routing table hard-codes `haiku-4.5`, `sonnet-4.6`, `opus-4.7` (lines 144–152), with escalation ladder `haiku-4.5 → sonnet-4.6 → opus-4.7` (lines 247–264).
- `README.md` opens with "designed for Opus 4.7's native capabilities" (line 3) and cites Opus 4.7 by name in the "Why Not Superpowers" evidence list (line 24).

**What Anthropic shipped:**

- **Opus 5.5** (2026-09-22) — new leading model. **Default effort is medium**, not max. On Terminal-Bench 4.0 default-effort Opus 5.5 beats Opus 5 at max effort for ~1/5 the cost. `$4`/`$20` per M in/out. `claude-opus-5-5` on Platform. **API: thinking can no longer be turned off; Preserved Thinking blocks mid-context edits for accounts created on/after 2026-08-31.**
- **Haiku 5.5** (2026-10-07) — first Haiku-class model with adjustable effort (`low`…`max`). Explicitly positioned as "pairs well with Opus 5.5 / Sonnet 5.5 as a subagent on coding work." `$0.10`/`$0.50` per M in/out (<100k ctx), updated tokenizer produces slightly more tokens per task.
- **Fable 5.2 / Mythos 5.2** (2026-11-09) — same underlying model, Fable has cyber + biology safeguards for general availability, Mythos is gated. **Fable 5.2 at High effort roughly matches Opus 5.5 at Max effort for ~half the cost per task.** The post's explicit guidance: "start with Opus 5.5 for most coding and knowledge tasks; move up to Fable 5.2 or Mythos 5.2 for the most ambitious, open-ended technical work; down to Sonnet 5.5 or Haiku 5.5 when scope is smaller." Fable blocks ~55% fewer cyber queries than 5.1; blocked queries route to Opus 4.8 (cyber) or Opus 5 (biology). **Preserved Thinking now applies to all accounts.**
- **Sonnet 5.5 cache-read price dropped** from $0.20 to $0.10 per M (announced alongside Haiku 5.5).

**Why this is `spec`, not `apply`:**

The old `stakes.level → effort_default` mapping (medium → xhigh) was derived from the 2026-04-23 postmortem, when Opus 4.7's product default was xhigh. Opus 5.5's default is **medium**, and Fable 5.2's is medium. Keeping `effort_default: xhigh` on a Claude 5.5-era model is no longer the "align with Anthropic's recommendation" play it was in April. The derivation rule needs a design pass:

1. Which model becomes `primary`? Opus 5.5 is the Anthropic-recommended default for coding; Fable 5.2 is the "most ambitious work" tier. For a methodology-source repo shipped to other projects, Opus 5.5 is likely right, but this is a policy decision, not a mechanical edit.
2. Does the orchestrator routing table reshape? Haiku 5.5 now has adjustable effort — is "Haiku @ low" still the right boilerplate rung, or does Sonnet 5.5 @ low take that slot now?
3. Does the escalation ladder keep its three rungs, or does it gain a Fable-promote rung at the top?
4. Preserved Thinking is on-by-default: does any skill (orchestrator, planning-loop, run-loop) assume it can edit prior turns? (A quick grep of `skills/_shared/loop/` and `.claude/agents/orchestrator.md` for any "rewrite history" or "drop a turn" assumption is a 15-minute audit; the result shapes the migration plan.)
5. Does `.harness-profile` need a new comment anchor replacing the 2026-04-23 postmortem reference with the 2026-09-22 Opus 5.5 default-effort line?

Each of those is a design decision, not a one-line bump. The routing table touches `.claude/agents/orchestrator.md`, `.harness-profile`, `AGENTS.md` (which quotes slugs in diagnostic/log examples), `README.md`, and the `/project-init` skill's derivation docs. That's >5 files + a new convention around "which 5.x tier maps to which stakes level" — four of the four substantive-promotion signals from `anthropic-reviews/README.md` fire.

**Decomposition sketch (for `/spec-planner`, not this suggestion to apply):**

- **§1a** — Policy: pick primary/fallback/boilerplate slugs for the new lineup. 5-question thought exercise, no code.
- **§1b** — `.harness-profile` schema: should it gain an optional `model.cyber_fallback:` field since Fable routes blocked cyber queries to Opus 4.8, or is that noise for a non-cyber harness?
- **§1c** — Derivation rule rewrite: `stakes.level → effort_default` with Opus 5.5-era defaults.
- **§1d** — Orchestrator routing table + escalation ladder rewrite.
- **§1e** — Preserved Thinking audit: any place the harness assumes it can rewrite prior turns.
- **§1f** — README "Why Not Superpowers" update: Opus 5.5 name + a line citing the default-medium-beats-Opus-5-max datapoint, which strengthens the "model does more; don't scaffold" thesis.

**Payoff.** The harness has been shipping "Opus 4.7-aligned" defaults to consumer projects since April. Two generations later that's drift, not alignment. The spec unblocks the routine drumbeat of future model updates by making the derivation rule parametric.

**Verify before applying:** `yq '.model.primary' .harness-profile` returns `claude-opus-4-7` and `grep -c 'opus-4.7\|sonnet-4.6\|haiku-4.5' .claude/agents/orchestrator.md` returns a non-zero count. If either is already Claude 5-aligned when this is picked up, note which slot was already updated and narrow the spec to the rest.

**Recommended verdict:** spec — needs `/spec-planner` pass before any coding; five decision points, >5 files, new convention, defaults changed

**Status:** PENDING — awaiting triage in PR review

---

## 2. Subagent fold-in audit — apply the "when to fold" rubric to the harness's own subagents

**Source:** [Building agents: When to fold subagents into your main agent loop — Claude resources, 2026-10-22](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)

**The rubric (verbatim from the post):**

- **Keep a subagent when:** a single loop shows measurable quality loss from context bloat; tasks can run in parallel with fresh discardable context; or one agent struggles to pick tools or has conflicting system-prompt instructions.
- **Fold it in when:** subagents mirror an org chart (one per team / problem type), there's subagent sprawl, there are conflicting prompt rules, handoffs are lossy, or latency has grown. One customer saw ~2× faster runtime after moving from a multi-agent harness to a single loop.
- **Decomposition heuristic:** split by *context*, not by *problem type*.

**Current harness subagents (verified 2026-12-17):**

- `orchestrator` — splits by context (per-task sandbox) + parallel-isolation; matches "keep" rule
- `spec-planner` — splits by context (long discovery runs that would bloat main); matches "keep" rule
- `code-reviewer` — splits by context (adversarial stance + fresh verification); matches "keep" rule
- `project-tracker` — splits by context (Second Brain writeback); matches "keep" rule
- `ui-evaluator`, `generator` — project-local, splits by context (Playwright, sustained builds); matches "keep" rule

The harness is already on the right side of the "split by context, not problem type" line — the subagents are all context-isolation plays, none mirror an org chart.

**Why `defer` and not `reject`:** the post also names two latent failure modes that *are* worth checking against the harness:

1. **Handoff loss.** Does any skill round-trip through two subagents where one produces a payload the other cannot read? `/run-wave` → `orchestrator` → `code-reviewer` is a three-hop chain; a quick audit of the Surface B JSONL logs (`.harness-state/orchestrator.jsonl`) for any `status: dispatched` lines whose matching `status: completed` carries a smaller `usage` than the subagent's downstream retry would tell us if the main loop is throwing away context the subagent gathered.
2. **Latency.** The post flags "added latency" as a fold-in trigger. The harness has no latency regression dashboard. There is no current pain signal, but if `/run-wave` wait-times grow, this rubric is where to check.

**Also from the post — progressive disclosure.** "Agent sees only short descriptions of skills and tools at first; full instructions load only when needed." The harness already does this via SKILL.md descriptions + Claude Code's deferred tool loading (visible in this very session's `ToolSearch` prompt). Already in place; no action.

**Verify before applying:** `grep -l '^name:' .claude/agents/*.md ~/.claude/agents/*.md 2>/dev/null | wc -l` (subagent count; if it has grown materially since the 2026-05-07 audit noted 18 skills / 6.1K / 15.5K budget, surface that in the audit); and `jq -r '.status' .harness-state/orchestrator.jsonl | sort | uniq -c` to spot elevated `retried` rates that hint at handoff loss.

**Recommended verdict:** defer — until a concrete handoff-loss or latency pain signal shows up in `/run-wave` or `/run-loop` traces

**Status:** PENDING — awaiting triage in PR review

---

## 3. Transcript-first memory layer per "components of agent memory"

**Source:** [The components of agent memory — Anthropic Research, 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory)

**The post's four-layer architecture:**

1. **Transcripts** — searchable event log; the ground truth.
2. **Memory notes** — salient observations written during a session.
3. **Memory representations** — consolidated wikis with linked pages.
4. **Injected context** — small index loaded every session, pointing at the layers below.

Plus **dreaming** — the offline process that replays transcripts, corrects notes, builds representations, and promotes items upward.

**Harness state (verified 2026-12-17, per `AGENTS.md ## Memory`):**

- **Notes → `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md`** (per-cwd auto-memory, Claude Code-managed). ✅ matches layer 2.
- **Representations → `~/.claude/memory/feedback/<slug>.md`** (per-pattern wiki pages) + **`~/.claude/memory/FEEDBACK.md`** (index, ≤5KB cap). ✅ matches layer 3 ("wikis with cross-references"); already applies the post's "give each entity its own page" rule by using per-slug files.
- **Injected context → session-start pre-load of `~/.claude/memory/*.md`** (read-only, canonical, kept small by the ≤5KB / ≤2KB / ≤4KB caps). ✅ matches layer 4 ("keep the always-loaded layer small; store only an index").
- **Dreaming → `/memory-prune`** (manual, operator-triggered; move+frontmatter-stamp promotion). ✅ matches "dreaming," minus the "offline" automatic part — intentional per AGENTS.md, since promotion preserves per-cwd provenance.
- **Transcripts** — **this layer is not provided by the harness itself.** Claude Code stores session transcripts per-cwd at `~/.claude/projects/<encoded-cwd>/`, which effectively covers the "ground truth searchable log" role at the tool layer. No harness skill exposes transcript search.

**What could be new:** the post's "run a second consolidation pass to fix broken links and add missing index pages" is a check `/memory-prune` doesn't currently run. A quick extension — scan `feedback/*.md` for any links to files not present in `feedback/` or `archive/` — would catch the "dangling links" failure mode the post documents.

**Why `defer`:**

- The transcript layer is already provided by Claude Code; adding a harness-side search skill is speculative scope. The post's own evidence (model wrote 413 files; one wiki grew larger than its source) suggests harness-side transcript tooling attracts over-engineering.
- The dangling-link scan is a one-function add to `/memory-prune` and could be `/micro`-sized if lifted out as its own suggestion. Flag it as a candidate the maintainer may want to pull forward.
- The "mark confidence" rule ("distinguish verified facts from untested hypotheses") is already partly present in the FEEDBACK.md discipline (per-pattern files land with evidence), but could be made explicit in the frontmatter schema. Also `/micro`-sized.

**Scope: speculative** for the transcript-search surface; **modest** for the dangling-link + confidence-tag extensions, if pulled out.

**Verify before applying:** `grep -c "transcript" AGENTS.md` and `grep -A 2 "^## Memory" AGENTS.md | grep -c "transcript"` — if the Memory section grows a transcripts bullet between now and triage, the search-surface suggestion is less speculative; if not, hold the defer.

**Recommended verdict:** defer — until a concrete "I want to search what happened two months ago" pain surfaces, or the next review picks up this post's companion piece; the dangling-link + confidence-tag micro-extensions are triage candidates to pull forward

**Status:** PENDING — awaiting triage in PR review

---

## 4. Honeytokens as a `setup-harness` option for consumer-project sandboxes

**Source:** [Containing AI agents with honeytokens — Anthropic Research, 2026-12-03](https://www.anthropic.com/research/honeytokens)

**The pattern:** place random decoy strings (≥8 chars) outside the agent's intended scope — unshared directories, Kubernetes secrets, fake env entries, unreachable hostnames. Infrastructure recognizes a token and aborts the model's response the moment it reads it. Anthropic reports ~93% of replayed sandbox escapes would have been stopped, zero false positives in in-scope sessions. **Key design detail:** have the tool echo the matched token in its error output so parent agents trip too, which prevents a parent from encoding its subagent's output to work around a failed read.

**Harness surface this could attach to:**

- `skills/setup-harness/` — installs the harness into a consumer project. There is **no current honeytoken or sandbox-escape-detection guidance** in `setup-harness/` (verified 2026-12-17: `grep -r sandbox skills/setup-harness/` returns zero matches). The companion `procedures/api-security-checklist.md` + Claude Code's built-in `/security-review` cover the "scan committed code for CVEs" angle, not the "detect an in-flight agent that escaped scope" angle.
- `.claude/settings.json` hooks — the global `PreToolUse` denylist CLAUDE.md mentions for `/run-loop` safety is the closest existing analogue; a `PreToolUse` scan for honeytoken strings in `tool_input` would compose with it.

**Why `defer` with scope: speculative:**

- The harness itself is a methodology/source repo, not a sandbox-escape target — the honeytoken value is in what `setup-harness` propagates to consumer projects.
- The reference implementation in the post runs at Anthropic Enterprise's inference layer. A harness-side version would be a `PreToolUse` hook that scans tool-call payloads (not the model-side abort). That's a useful mitigation, but not the same guarantee.
- Pulling this forward before a concrete "an agent read something it shouldn't have" incident is speculative scope for a solo-maintained tooling repo.

**If the maintainer pulls it forward:** the smallest shippable unit is a one-paragraph "if you sandbox agents in a consumer project, consider honeytokens — see [Anthropic's post]" note in `procedures/api-security-checklist.md`, plus an optional `setup-harness` step that plants 2-3 tokens in the consumer project's `.claude/.honey/` and registers a `PreToolUse` hook. `/micro`-sized if sliced that way.

**Scope: speculative.**

**Verify before applying:** `grep -rn 'honey\|canary\|decoy' skills/setup-harness/ procedures/` returns zero matches (still relevant); the Anthropic docs still describe the Enterprise inference-layer implementation (meaning no first-party CLI/SDK has shipped that a harness could reuse).

**Recommended verdict:** defer until a consumer-project sandbox-escape pain signal — or until Anthropic ships a first-party `PreToolUse` honeytoken helper

**Status:** PENDING — awaiting triage in PR review

---

## 5. Tiered / intent-based review rubric in `code-reviewer`

**Source:** [Redesigning source control at Anthropic — Research, 2026-10-13](https://www.anthropic.com/research/redesigning-source-control)

**Relevant idea (Scion's intent-based review + tiered approval rules):**

- Humans review *intent*, not every line.
- Review tooling distinguishes comment-only / docs changes from sensitive logic changes.
- Adversarial AI review is used, but engineers steer it so it doesn't over-engineer.

**Current state of `code-reviewer` (verified 2026-12-17):** the agent runs a uniform rubric regardless of diff shape. `grep -c 'docs.*only\|tier\|intent-based\|scoped review\|docs-only' .claude/agents/code-reviewer.md` returns 0. A docs-only change gets the same adversarial "Correctness — does the code actually do what it claims?" pass as a multi-file logic change.

**Possible shape of a fix:** a lightweight classifier at the top of `code-reviewer.md` — if `git diff --name-only` yields only paths matching `**/*.md`, `docs/**`, or `.github/**` *and* no code files touched, skip the mechanical-verification step (there's nothing to run) and narrow the rubric to "does this writing match the spec it's supposed to reflect?" Everything else runs the current full pass.

**Why `defer`:**

- Harness is solo-maintained. Code-reviewer is run on human-sized diffs, not on Anthropic-scale PR volume. The efficiency win is small.
- The scaffolding risks the `README.md`'s own "Why Not Superpowers" caution: adding a classifier and two code paths where a prompt already works is harness bloat in exchange for saving one `tsc` call on a docs PR.
- The Scion post explicitly cautions that "adversarial AI review ... can over-engineer, so engineers steer it." The current `code-reviewer` is adversarial; the counterbalance Scion names is human steering, which the harness already has (the operator decides what to do with findings). The tiered-rubric add may be scratching an itch Scion already resolves at the human-review layer.

**Verify before applying:** `grep -n 'docs-only\|tier\|intent' .claude/agents/code-reviewer.md` still returns nothing *and* the maintainer has recently felt "code-reviewer is overkill for this docs PR" more than twice in triage. Absent the second condition, stay deferred.

**Recommended verdict:** defer — until the maintainer has a concrete overkill-on-docs-PR pain signal

**Status:** PENDING — awaiting triage in PR review

---

## 6. Donating Agent Skills to AAIF — governance watch, no harness change

**Source:** [Donating Agent Skills to the Agentic AI Foundation — Anthropic News, 2026-10-22](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)

**What shipped:** Agent Skills name/logo, GitHub org, and `agentskills.io` donated to the Linux Foundation's Agentic AI Foundation. Maintainership includes engineers from Anthropic, Google, OpenAI serving as individuals. Spec feedback via Discord; versioned releases proposed.

**What's unchanged:** the SKILL.md folder format. "A skill is a folder with a SKILL.md file plus any supporting scripts or reference material" — exactly how `skills/` in this repo is laid out. No format migration.

**Why `reject`:**

- `ls skills/*/SKILL.md | wc -l` (verified 2026-12-17) returns 24 — every skill in the harness already uses the SKILL.md folder convention. No rename or frontmatter migration is required.
- The donation adds no interop surface, no new API, no new registry a skill author must register with. The only forward-looking item is versioned releases of the spec — which the maintainer can track by watching `github.com/agentic-ai-foundation/skills` once it's live, but which doesn't require shipping anything today.
- There is no new instruction that contradicts current harness practice.

**One thing to note for the tracker** (bookkeeping only, not a §): if a future spec release introduces a required frontmatter field or filename rename, that becomes an `apply`-level migration. Until then, no action.

**Verify before applying:** `find skills -maxdepth 2 -name SKILL.md | wc -l` matches `ls -d skills/*/ | wc -l` (i.e., every skill directory has a SKILL.md). If either grows a skill that uses an older format, that's the trigger to revisit — but that would be a harness-authoring bug, not an AAIF-spec change.

**Recommended verdict:** reject — format already compliant; governance watch handled in the tracker

**Status:** PENDING — awaiting triage in PR review

---

## Notes on posts that skipped a § (details in `reviewed-posts.md`)

- `Rethinking Claude Code best practices` (Dec 16) and `Lessons from building Claude Code: How we use skills` (Jun 3) — both hosted on claude.dev, which is not in this session's network policy allowlist (every WebFetch returned `ENOTFOUND claude.dev`). Tracked as **skipped — network** so they re-enter the queue on the next run once the allowlist is updated. Secondary-source summaries (search snippets) suggest the "Rethinking" talk centers on auto mode + sandboxes + hooks shifting from prompt into harness/environment — which the `README.md`'s "Why Not Superpowers" thesis already asserts; probably no new §1 when fetched, but confirm.
- `Our PRs doubled every 45 days. Here's how code review kept up.` (Dec 8) — URL 404'd at fetch time (`https://claude.com/resources/articles/our-prs-doubled-every-45-days`). Harness is solo-maintained; the "scaling code review across teams" angle is out of scope regardless. Tracked as **skipped — not applicable to solo repo**.
- `Migrating our Messages API to Rust` (Nov 25), `Redesigning source control at Anthropic` (Oct 13, cited in §5), `How Block orchestrates Claude Fable` (Oct 8), `How the Claude Code team uses Artifacts` (Dec 16), `Don't let infrastructure slow down your agent build` (Dec 14) — reviewed, patterns largely confirm existing harness design (`/run-wave` ≈ Rust-migration coordinator+workers; `/spec-planner`+orchestrator ≈ Block's plan/execute split; progressive disclosure ≈ already in place). Tracked as **skipped — pattern already in place / out of scope for tooling repo**.
