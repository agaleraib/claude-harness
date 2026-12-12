# 2026-12-12 — Anthropic post review

Covers the gap from the last routine run (2026-05-10) to today. Seven months
elapsed; the routine ingests up to 15 posts per run. The highest-leverage
Anthropic posts in that window either **validate** existing harness patterns
(multi-agent planner/generator/evaluator, lean CLAUDE.md, denylist hook,
six-entity memory system) — captured in the tracker's skipped column — or
suggest **small deltas** that don't require immediate architectural change.
Four §s below, biased toward either `defer` or a single `apply`.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Add a `PreToolUse` hook that blocks `git add -A` / `git add .` to enforce AGENTS.md's prose rule | defer | Validates existing pattern; solo workflow may not want hook noise for a rule that has held in practice. |
| 2 | Cite "allowlists are capability grants" in `/fewer-permission-prompts` caveats | apply | Small, durable addition; one-paragraph edit to the skill header; prevents consumer projects from allowlisting a domain that can exfiltrate. |
| 3 | Offline "dreaming" consolidation pass as a `/memory-prune` v2 | defer | Current `/memory-prune` is manual by design (per 2026-05-13 memory spec); offline agentic consolidation is a sibling pattern worth a design pass later. |
| 4 | Two-reviewer + tiebreaker arbitration for `/run-loop`'s review stage | spec | Architectural change to the frozen-interface engine; needs spec, not `/micro`. |

---

## 1. "Steering Claude Code" validates the lean CLAUDE.md pattern — one concrete add: a `PreToolUse` hook for `git add -A` / `git add .`

**Source:** [Steering Claude Code: when to use CLAUDE.md, skills, hooks, and subagents](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more) (claude.com, 2026-06-18).

**Context.** The post's checklist for a harness includes: CLAUDE.md under ~200 lines, procedures in skills not prose, "never do X" guardrails behind hooks (not prose). Grepping the repo:

- `CLAUDE.md` is 35 lines — well under the 200-line guideline (verified: `wc -l CLAUDE.md` → 35).
- Procedures live in `skills/<name>/SKILL.md` — 24 skills under `skills/`.
- Side tasks that would clutter the main thread run as subagents under `.claude/agents/` (`code-reviewer`, `generator`, `orchestrator`, `project-tracker`, `spec-planner`, `ui-evaluator`).
- Per-cwd auto-memory lives in `~/.claude/projects/<encoded-cwd>/memory/`, promotion to `~/.claude/memory/feedback/` is manual (per CLAUDE.md:11 + AGENTS.md §Memory).

The post's one durable directive that is **not** already enforced in this repo: `AGENTS.md` §"What to avoid" says *"Don't `git add -A` or `git add .` — it sweeps in secrets and unrelated work"* — but this is prose, not a hook. The post's advice is that "never do X" belongs behind a `PreToolUse` hook that exits with code 2.

**Concrete proposal** — add a matcher to `.claude/settings.json` (today an empty `{"hooks": {}}`):

```jsonc
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.command' | grep -Eq '^(git add -A|git add \\.)( |$)' && { echo 'blocked: use explicit file paths (AGENTS.md §What to avoid)' >&2; exit 2; }; exit 0"
          }
        ]
      }
    ]
  }
}
```

**Expected payoff.** Collapses a prose rule into a deterministic guard. Prevents the one failure mode AGENTS.md:40 explicitly calls out (sweeping in secrets). Zero impact when developer stages explicitly.

**Why defer (not apply).** The rule has held in practice — no incident recorded in `.harness-state/` where a run broke it. Adding a hook for a rule nobody currently breaks is premature enforcement for a solo repo, and the pattern "advise via AGENTS.md, add hooks only once drift is observed" is already how this repo scales (per `.harness-profile.methodology.drift_detector: on`, `drift_sensitivity: low`).

**Verify before applying:** `cat .claude/settings.json` should show `"hooks": {}` (unchanged from today's empty block); and `git log --all --grep='git add -A' --since=2026-05-10` should return no commits where a stray `git add -A` caused damage. If either changes, the defer rationale weakens.

**Recommended verdict:** defer until drift is observed — small, reversible, but not justified by current pain.
**Status:** PENDING — awaiting triage in PR review

---

## 2. "How we contain Claude across products" — cite "allowlists are capability grants" in `/fewer-permission-prompts` caveats

**Source:** [How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude) (anthropic.com, 2026-05-25).

**Context.** The post is the first-party write-up of Claude Code's containment model (Seatbelt/bubblewrap sandbox, Auto Mode classifier, devcontainer, proxied tool calls). Three of its six design principles are well-trodden in this repo (defer project-local config; keep credentials out of the sandbox; prefer standard primitives). One is **net-new text** to cite inside the `/fewer-permission-prompts` skill, which this repo ships and which encourages consumer projects to add allowlist entries:

> **"Treat allowlists as capability grants: A permitted domain can still expose dangerous functions. Anthropic's example was an allowed API domain that let an attacker upload files to their own account."**

The `/fewer-permission-prompts` skill today encourages adding read-only Bash/MCP calls to the project allowlist based on transcript analysis. It does not warn about the dual-use failure mode this principle describes — a domain allowlisted as benign-read can still mediate unwanted egress.

**Concrete proposal.** Append a short "Dual-use allowlist" paragraph to `skills/fewer-permission-prompts/SKILL.md`, cross-referencing the post. Keep it to ~6 lines; the skill body stays action-focused.

**Expected payoff.** One paragraph of durable reference. Makes consumer projects pause before auto-approving an overly broad domain (e.g., allowing `curl -s https://api.github.com/**` would also allow `curl -X POST .../gists` to the same host). Zero runtime cost.

**Verify before applying:** `grep -c "capability grant\|capability-grant" skills/fewer-permission-prompts/SKILL.md` should return 0 today. If the skill has been edited to add this warning before applying, drop the suggestion.

**Recommended verdict:** apply — one-paragraph durable note; no runtime cost; the post is authoritative.
**Status:** PENDING — awaiting triage in PR review

---

## 3. "The components of agent memory" — defer an offline "dreaming" consolidation pass as `/memory-prune` v2

**Source:** [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (anthropic.com, 2026-11-06).

**Context.** The post describes a four-layer memory hierarchy (transcripts → notes → representations → injected context) and an **offline "dreaming" process** that reviews notes against the original transcripts, corrects errors, merges duplicates, repoints broken links, and adds index pages. The harness's existing memory system (per `docs/specs/2026-05-13-memory-system-redesign.md` and AGENTS.md §Memory) maps cleanly to three of the four layers:

- **Transcripts:** `.harness-state/*.jsonl` + Claude Code per-cwd session logs.
- **Notes:** `~/.claude/memory/feedback/<slug>.md` (per-pattern detail files).
- **Representations:** `~/.claude/memory/FEEDBACK.md` (the index; 5KB hard cap).
- **Injected context:** `AGENTS.md` (131 lines) + `CLAUDE.md` (35 lines).

What is absent: an **offline agentic pass** that would read the live `FEEDBACK.md` index plus the `feedback/` directory and the per-cwd `MEMORY.md` files, then propose consolidation edits. Today `/memory-prune` is operator-run (manual) — the post's "dreaming" pattern is a sibling that runs on a schedule in the background.

**Concrete proposal (deferred — do not draft yet).** A `/memory-prune --dream` subcommand (or a sibling `/memory-dream` skill) that:
- Reads every `~/.claude/memory/feedback/<slug>.md` and the per-cwd `~/.claude/projects/*/memory/feedback_*.md` files.
- Produces a draft `~/.claude/memory/FEEDBACK.md` with proposed merges/retires/moves, writing to a `.harness-state/memory-dream-<ts>.yml` receipt.
- Never mutates the shared root automatically (per `docs/specs/2026-05-13-memory-system-redesign.md` — "promotion is manual by design").
- Runs as a scheduled task (compatible with the routine pattern this file is written under).

**Expected payoff.** Drift between per-cwd feedback files and the shared `FEEDBACK.md` index is today surfaced only when `/memory-prune` runs manually. A scheduled dream would propose merges/retires without running them, preserving the "promotion is manual" invariant while reducing operator triage cost. The post's evaluations report that dreaming "can fix wrong notes" — a win for a 5KB hard-capped index.

**Why defer (not spec yet).** `/memory-prune` already exists and runs manually; the system does not yet show evidence of the failure mode "dreaming" prevents (wrong notes going undetected for long periods). Spec'ing a `/memory-dream` before that pain is observed risks over-building. The right trigger is a `/memory-prune` run that finds ≥3 obsolete feedback files not previously archived — that's a signal consolidation is behind.

**Verify before applying:** `ls -1 ~/.claude/memory/feedback/*.md 2>/dev/null | wc -l` + `wc -c ~/.claude/memory/FEEDBACK.md` — if the file count has grown past ~30 OR FEEDBACK.md is pushing the 5KB cap, the defer rationale weakens and `spec` becomes right. Also check `.harness-state/memory-prune-*.yml` receipts for the most recent `/memory-prune` run date; if ≥90 days ago, drift risk is real.

**Recommended verdict:** defer until `/memory-prune` surfaces recurring drift — one future-pain trigger documented above.
**Status:** PENDING — awaiting triage in PR review

---

## 4. "How Anthropic runs large-scale code migrations" — spec a two-reviewer + tiebreaker arbitration for `/run-loop`

**Source:** [How Anthropic runs large-scale code migrations with Claude Code](https://claude.com/resources/articles/ai-code-migration) (claude.com, 2026-07-16).

**Context.** The post's migration pattern uses **two adversarial reviewers in separate contexts plus a third agent that resolves disagreements**. Today `/run-loop` runs the per-item mechanical gate with ONE reviewer in a separate context (per `skills/run-loop/SKILL.md` → "code-review → bounded auto-fix → file leftover findings"). The reviewer is a subagent and its context is isolated, but a single reviewer's verdict is final.

**Why this is spec-worthy, not `/micro`.** Three structural reasons:

1. The engine lives behind a frozen interface at `skills/_shared/loop/` (per `docs/specs/2026-06-14-run-loop-engine.md` and `docs/specs/2026-06-14-run-loop-live-wiring.md`); adding a second reviewer plus a tiebreaker changes `EngineDeps` and the review-result contract. That is API surface, not a tactical edit.
2. The post's pattern assumes the two reviewers have **distinct personas/prompts** (adversarial in different directions); the harness today has one adversarial reviewer defined at `.claude/agents/code-reviewer.md`. Second reviewer persona + tiebreaker persona are new agent definitions.
3. Cost: doubling review passes doubles the LLM cost per `/run-loop` item. `.harness-profile.model.effort_default: xhigh` already. A spec must decide whether to tier (cheaper second reviewer, large tiebreaker) or run both at full effort.

**Concrete proposal (for the spec).** `/spec-planner` writes a spec whose scope is roughly:

- New agent definitions: `.claude/agents/code-reviewer-b.md` (different adversarial lens — e.g., security/perf while A focuses on correctness), `.claude/agents/code-review-arbiter.md`.
- Engine change: `EngineDeps.review` returns `{a: Verdict, b: Verdict, final: Verdict}` instead of a single verdict; the arbiter runs only when A and B disagree.
- Routing: `.harness-profile.stakes.level: medium` → both reviewers run at full effort; `level: low` → arbiter path is dead code and B is a cheaper model. (Alternative: a `.harness-profile.loop.reviewers` key gates the second reviewer.)
- Receipt change: `.harness-state/wave<N>-closed.md` includes both verdicts for audit.

**Expected payoff.** The post's reported win from this pattern is catching review misses that a single reviewer would wave through. For a solo harness where `/run-loop` runs unattended, a false-negative review is the most expensive failure mode (bad code merges into the trunk of a frozen-interface engine). Two reviewers + tiebreaker trade LLM cost for review recall — the right tradeoff for `stakes.level: medium` or higher.

**Why not apply now.** The current one-reviewer path has not surfaced a measured false-negative rate problem. A spec should quantify the baseline before building — e.g., manually re-review the last 10 `/run-loop` merges and count how many had defects the solo reviewer missed. If that number is 0–1, the pattern is premature; if ≥3, it's justified.

**Verify before applying:** `grep -c "reviewer-b\|arbiter\|tiebreaker" skills/_shared/loop/**/*.ts` should return 0 today. If nonzero, the architectural change has started outside this routine and the spec needs reframing. Also check `docs/specs/` for any spec filename matching `*run-loop-review*` — if one exists, cross-reference instead of writing a new one.

**Recommended verdict:** spec — an architectural change to the frozen-interface engine, preceded by a baseline measurement of the current reviewer's false-negative rate.
**Status:** PENDING — awaiting triage in PR review

---

## Posts evaluated this run

Fifteen post-cap honored. The following were in-scope and skipped for the reasons noted in `reviewed-posts.md` (see the 2026-12-12 rows): "How Claude Code works in large codebases" (May 14, scope mismatch), "Running an AI-native engineering org" (Jun 3, team-focused), "The AI-native SDLC playbook" (Aug 21, already covered by spec-driven flow + exit gates), "Harness design for long-running agents" (Mar 24, validates existing planner/generator/evaluator pattern), "Loop engineering" (Jun 30, validates `/loop`+`/run-loop`), "Redesigning source control at Anthropic" (Oct 13, infra not harness-facing), "Migrating our Messages API to Rust" (Nov 25, infra), "Async tools" (Dec 9, API feature, no harness surface), "Unhobbling agent harnesses" (Dec 8, body hosted on `claude.dev` which does not resolve in this cloud session — retry next run), "Our PRs doubled every 45 days" (Dec 8, same `claude.dev` issue — retry next run), "Context management" on the Claude Developer Platform (Sep 2025, predates first reviewed-posts entry).
