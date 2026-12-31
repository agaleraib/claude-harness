# 2026-12-31 — Anthropic post review

> Catch-up run after an 8-month gap in the tracker (last entry 2026-05-10). 15-post cap applied; 5 posts produced suggestions, 10 skipped with reasons recorded in the tracker. See `anthropic-reviews/README.md` for the triage convention.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Cross-reference "components of agent memory" 4-layer model against the harness's six-entity memory system | defer | Architecture already maps cleanly; "dreaming" is deliberately manual (`/memory-prune`) while harness stays solo. |
| 2 | Add `/compact`-before-break and `@-mention-once` nudges to `skills/session-end/SKILL.md` | apply | Concrete session-hygiene tips from Anthropic's own post; small, low-risk, no architectural shift. |
| 3 | Reconsider subagent-heavy wave dispatching in light of Anthropic's "fold subagents into main loop" guidance | reject | Harness subagent use (verification, parallel waves, context isolation) fits the three cases Anthropic says subagents remain useful for. |
| 4 | Audit "Steering Claude Code" seven-method guidance (CLAUDE.md <200 lines, SKILL.md frontmatter, PreToolUse enforcement) | reject | All three limits + the hook-enforcement pattern are already in place. |
| 5 | Mirror "How we contain Claude" containment layers (OS sandbox, egress allowlist, mount modes) into harness runners | defer | Containment is primarily a Claude Code product surface; harness's hook-denylist + sandcastle runner cover the subset that's harness-level. |

---

## 1. Cross-reference "components of agent memory" four-layer model against the harness's six-entity memory system

**Source:** [The components of agent memory](https://www.anthropic.com/engineering/components-of-agent-memory) — Lance Martin, Anthropic Engineering, 2026-11-06.

**What the post says.** Agent memory decomposes into four layers, bottom-up: (1) **transcripts** (searchable session logs), (2) **memory notes** (knowledge Claude writes from experience), (3) **memory representations** (wiki-style linked pages), (4) **injected context** (loaded at session start). An offline "dreaming" pass revisits transcripts to correct faulty notes, merge duplicates, fix broken links, and promote high-signal notes into injected context — tuned to a goal, measured against transcripts as ground truth. Post cites Claude Code as an example that "loads only the first 200 lines or 25 KB of MEMORY.md" — i.e. the injected layer is deliberately small. Explicit harness-author guidance: "tell Claude what memory is for, but not _how_ to use it"; avoid rigid rules like "record only failures"; budget for dreaming's compute cost; don't store state the agent can read from the environment each turn; avoid concurrent writes to one shared file (assign each agent its own page).

**How this maps onto the current harness.** `AGENTS.md` lines 58–81 document six memory entities. The mapping:

| Anthropic layer | Harness entity | Notes |
|---|---|---|
| Transcripts | `.harness-state/wave*-closed.md`, per-cwd auto-memory session logs, `anthropic-reviews/*` | Durable session records; already ground-truth for triage. |
| Memory notes | `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` (per-cwd) | AI-write surface; AGENTS.md calls it the "per-tool auto-memory dir". |
| Memory representations | `~/.claude/memory/FEEDBACK.md` + `~/.claude/memory/feedback/<pattern>.md` | Wiki-style: index + per-pattern detail; FEEDBACK.md hard-capped at 5 KB. |
| Injected context | `~/.claude/memory/{USER,FEEDBACK,REFERENCES,PROJECTS}.md` | Human-written, loaded at session start by `/session-start`; USER ≤1 KB, REFERENCES ≤2 KB, PROJECTS ≤4 KB. |

**Where "dreaming" fits.** `/memory-prune` plays the dreaming role (promote per-cwd insights → `~/.claude/memory/feedback/`, archive stale entries), but promotion is **operator-driven**, not automatic. The README (`anthropic-reviews/README.md`?) and CLAUDE.md both state this is deliberate ("promotion is manual by design so per-cwd provenance is preserved" — `CLAUDE.md` line 15). Anthropic's post reports dreaming gains (wiki score 13% → 48% over 128 sessions, 72% → 100% with a goal-focused rebuild) — those numbers come from a Stainless corpus, not harness workload, so they don't translate directly.

**Expected payoff if adopted.** Architectural confirmation, not a behavior change. The harness's layering already matches Anthropic's model. Promotion to dreaming-style auto-pruning would only pay off if (a) the maintainer stops wanting to review every promotion, or (b) per-cwd auto-memory dirs accumulate past a threshold that manual `/memory-prune` can't service. Neither trigger is currently firing.

**scope: speculative** — no concrete diff; this is a pattern-check, not an edit.

**Verify before applying:** `wc -c ~/.claude/memory/FEEDBACK.md ~/.claude/memory/USER.md ~/.claude/memory/REFERENCES.md ~/.claude/memory/PROJECTS.md` and `ls ~/.claude/projects/*/memory/MEMORY.md 2>/dev/null | wc -l` — if any cap is breached or per-cwd dir count exceeds ~20, promotion workload may justify a dreaming-style pass; otherwise manual promotion still fits.

**Recommended verdict:** defer until maintainership scales past solo or per-cwd auto-memory dirs accumulate past manual-promotion capacity — the harness already has the structural layering; "dreaming" is specifically about automating the promotion step the harness keeps manual on purpose.

**Status:** PENDING — awaiting triage in PR review

---

## 2. Add `/compact`-before-break and `@-mention-once` nudges to `skills/session-end/SKILL.md`

**Source:** [Maximizing the value of your Claude Code sessions](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions) — Lydia Hallie, Anthropic, 2026-08-14.

**What the post says, verbatim where quoted.**
- **Cache timing:** "summarizing a conversation is much cheaper while it's still cached" — the prompt cache expires after about one hour on a subscription (five minutes on an API key), so `/compact` is cheaper **before** a long break than after one. Compacting rewrites the whole conversation, so it always has a cost; running it early amortizes against a cached prefix.
- **`/clear` between tasks** stops prior, irrelevant context from being sent back to the model. Rename the session first with `/rename` if you want to return to it later.
- **`/rewind`** is free (keeps earlier turns cached) and is the right move when the last few turns drifted; cheaper than `/compact` for that case.
- **`@-mention` discipline:** "mention a file once per conversation. Mentioning it again usually attaches a second copy." Use `@file` instead of naming the file in prose — it skips a Read call.
- **Model/effort/fast-mode changes mid-conversation invalidate the cache.** Set them before starting.

**Current harness state.** `skills/session-end/SKILL.md` covers the end-of-session checklist (receipts, commit nudge, memory flush) but doesn't mention `/compact`, `/clear`, `/rewind`, or the one-hour cache window. `grep -ni "compact\|clear\|rewind\|cache"` across `skills/session-end/SKILL.md` and `skills/session-start/SKILL.md` returned one hit: the `git diff --cached --stat` line in `session-end/SKILL.md:14`. No prior content captures these knobs.

**Concrete diff (one bullet in `skills/session-end/SKILL.md`, approximate anchor — the maintainer should re-verify line placement at apply time):**

```diff
+## Cache hygiene before you walk away
+
+If you're pausing mid-task rather than closing out:
+- `/compact` **before** the break — the prompt cache lasts ~1h on a subscription (5min on API key), and summarizing while the prefix is still cached is much cheaper than after re-prefill. Teach it what to keep by adding a `## Compact instructions` section to `CLAUDE.md` for recurring preferences.
+- `/rewind` instead of `/compact` if the last few turns drifted — rewinding keeps earlier turns cached, so it costs nothing.
+- `/clear` between unrelated tasks — stops irrelevant prior context from being re-sent every turn. `/rename` the session first if you want to come back to it.
+- `@file` beats naming the file in prose (skips a Read). Only `@`-mention each file **once per conversation** — a second mention usually attaches a second copy.
+
+Source: [Anthropic — Maximizing the value of your Claude Code sessions (2026-08-14)](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions).
```

**Expected payoff.** Smaller, cheaper sessions when the operator walks away mid-flow. The cache-timing fact isn't common knowledge; the `@`-mention duplication foot-gun isn't either. Both are concrete and actionable without changing any harness mechanism.

**Verify before applying:** `grep -ni "compact\|rewind\|cache\|@.mention" skills/session-end/SKILL.md skills/session-start/SKILL.md AGENTS.md` — if any of these keywords already surface session-hygiene guidance, re-scope the diff to the gaps rather than appending a fresh section.

**Recommended verdict:** apply — small, concrete, non-architectural. Adds Anthropic-first-party guidance to a session skill that currently doesn't cover cache hygiene. No risk of conflict with existing harness mechanisms.

**Status:** PENDING — awaiting triage in PR review

---

## 3. Reconsider subagent-heavy wave dispatching in light of Anthropic's "fold subagents into main loop" guidance

**Source:** [Building agents: When to fold subagents into your main agent loop](https://claude.com/blog/building-agents-when-to-fold-subagents-into-your-main-agent-loop) — Diane Sarkis, Anthropic, 2026-10-22.

**What the post says.** For enterprise agent deployments, a **single agent loop with progressively disclosed context and tools** often beats an orchestrator with many subagents — higher quality, lower cost, lower latency. Multi-agent designs "often mirror org charts, add lossy handoffs, and create maintenance problems." Subagents remain useful in three cases:
1. Context bloat measurably degrades a single loop.
2. Tasks can run in parallel with fresh context.
3. The agent struggles to select tools, or instructions conflict.

Also notable: Anthropic "reduced Claude Code's system prompt for more advanced models by over 80%," with cuts tied to progressively disclosing skills and tools. Migration recipe: build a small end-to-end eval, fold in one subagent at a time, compare, keep the subagent only if the folded version scores worse. Tool-count guidance: group by user intent, not one-per-API; tool choice degrades past ~30–50 definitions.

**How this applies to the harness.** The harness uses subagents in three places:
- `/run-wave` + `/run-loop`: dispatches isolated per-item agents under a container engine or `.claude/worktrees/agent-<id>/`. **Case 2 (parallel + fresh context)** — Anthropic says this remains valid.
- `/explore`, `/code-reviewer`, `/ui-evaluator`, `/spec-planner`: side-task subagents for search/review/plan. **Case 1 (context bloat) and Case 3 (privilege/tool-set isolation)** — Anthropic says these remain valid.
- Skills: already use SKILL.md frontmatter progressive disclosure (name + description at session start, body on invocation) — this is the mechanism Anthropic cites approvingly.

**Where this could still bite.** If any subagent in the harness is being invoked for pure **sequential** side-work that the main loop could do (no parallelism, no context isolation, no privilege boundary), it's a candidate to fold. Nothing jumped out from a scan of the 24 skills listed under `skills/`, but a rigorous audit would need `grep -rn "Agent(" skills/ docs/specs/` and an inventory of which subagents run concurrently vs. serially.

**Expected payoff if a fold target exists.** Faster, cheaper wave execution; fewer lossy handoffs. Anthropic cites a customer case of ~2× faster runtime moving from multi-agent to single loop (single vendor-reported data point, not an average).

**scope: speculative** — the audit itself has to happen before a diff can be written.

**Verify before applying:** `grep -rn "subagent_type\|Agent(" skills/ 2>/dev/null | grep -v "test" | awk -F: '{print $1}' | sort -u` to list skills that spawn subagents, then for each ask: "does this run in parallel, need fresh context, or need isolated tool permissions?" If the answer is all-no, fold candidate; if any-yes, keep. Expect the answer to be "all keep" — the harness's subagent uses look aligned.

**Recommended verdict:** reject — the harness's subagent uses already fit Anthropic's three retained cases (parallel waves, context-isolated verification, tool-permission isolation). No concrete fold candidate surfaces from the skill inventory. Progressive disclosure for skills is already how Claude Code loads SKILL.md bodies. No action without a specific candidate.

**Status:** PENDING — awaiting triage in PR review

---

## 4. Audit "Steering Claude Code" seven-method guidance against the harness

**Source:** [Steering Claude Code: when to use CLAUDE.md, skills, hooks, and subagents](https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more) — Michael Segner, Anthropic, 2026-06-18.

**What the post says.** Seven methods for steering Claude Code: CLAUDE.md, rules, skills, subagents, hooks, output styles, appending the system prompt. Explicit limits/budgets:
- **CLAUDE.md:** "Keep CLAUDE.md under 200 lines, give it an owner, and review changes to it like code." Monorepos: per-team subdirectory CLAUDE.md.
- **Skills:** SKILL.md with name + description in frontmatter; only name + description load at session start; body loads on invocation. Shared token budget for invoked skills; oldest skills drop first past the budget (figure not specified).
- **Hooks:** Use for "must happen every time, not when the model chooses to act." Specifically: "Instructions in CLAUDE.md are not reliable enough for 'never do this' rules" — use a `PreToolUse` hook with `exit code 2` to deny. Managed settings cannot be overridden by local user config.
- **Subagents:** For side tasks (search, log analysis, dependency audits); nest up to five levels; each runs in isolated context window, only final message returns.

**Harness current state (verified before writing).**

| Guidance | Harness state | Verified |
|---|---|---|
| CLAUDE.md < 200 lines | 35 lines | `wc -l CLAUDE.md` → 35 |
| CLAUDE.md owned + reviewed like code | Solo-maintained + PR-reviewed per `anthropic-reviews/README.md` | `grep -n "owner\|review" CLAUDE.md` |
| SKILL.md frontmatter + body split | All 24 skills under `skills/` use this layout | `ls skills/*/SKILL.md \| wc -l` |
| PreToolUse hook denylist for "never do this" | `~/.claude/settings.json` denylist; logic ships from `skills/_shared/loop/safety/denylist.ts` + `egress.ts` + `guardrails.ts` + `write-root.ts` | `ls skills/_shared/loop/safety/` |
| Subagents for side tasks + context isolation | Used for `/run-wave`, `/explore`, `/code-reviewer`, `/ui-evaluator`, `/spec-planner` | Confirmed from skill directory |

**Where any gap might be.**
- Rule 5 ("managed settings cannot be overridden"): the harness denylist is installed by the operator in `~/.claude/settings.json` (user-level), not as a managed-settings deployment. For a solo-maintained harness on one laptop, that's fine; for a team deployment, managed settings would be stricter. `CLAUDE.md` already flags the installation as an operator action.
- Subagent nesting (up-to-5 levels): not a harness surface; Claude Code product-level.
- Output styles / system-prompt-append: not currently used by the harness.

**Expected payoff.** None — this is a clean-up pass, and the clean-up turns up nothing to change. Documenting the match in the tracker guards against a future review re-raising the same points.

**Verify before applying:** Run the five commands in the table above. If any shows drift (CLAUDE.md > 200 lines, a skill missing frontmatter, denylist absent from `~/.claude/settings.json` or from `skills/_shared/loop/safety/`), the suggestion flips to `apply` for that specific gap.

**Recommended verdict:** reject — all five concrete practices from the post are already in place; no diff produced. The verify-before-applying command is cheap and should be re-run before triage.

**Status:** PENDING — awaiting triage in PR review

---

## 5. Mirror "How we contain Claude" containment layers into harness runners

**Source:** [How we contain Claude across products](https://www.anthropic.com/engineering/how-we-contain-claude) — Anthropic Engineering, 2026-05-25.

**What the post says.** Containment architectures per product:
- **claude.ai:** ephemeral gVisor container per session; no persistent workspace; isolates tenants from each other and Anthropic infra.
- **Claude Code:** OS-level sandbox — **Seatbelt on macOS, bubblewrap on Linux**. Reads allowed, writes allowed inside workspace, network denied by default. "Cut permission prompts by 84%."
- **Claude Cowork:** local VM with its own kernel; selected workspace + `.claude` folder mounted; credentials stay on host. Egress proxy allowlist (hardened after an exfil case through an approved domain). Mount modes: read-only, read-write, read-write-no-delete. Agent loop + MCP server execution later moved back to host; code execution stays sandboxed in VM.
- **Cross-cutting:** egress allowlists, symlink resolution before path validation, standard hypervisors + syscall filters preferred over custom code. Explicit note: "treat project-open, config-load, and localhost listeners the way you'd treat any inbound request from the internet."

**Where the harness sits.** Containment is primarily a **Claude Code product surface** (Seatbelt, bubblewrap) — the harness doesn't re-implement OS sandboxing. What the harness does have at the **harness level**:
- `PreToolUse` denylist in `~/.claude/settings.json`, logic in `skills/_shared/loop/safety/denylist.ts` (13.7 KB), `egress.ts` (7.9 KB), `guardrails.ts` (7.3 KB), `write-root.ts` (5.2 KB).
- `.claude/worktrees/agent-<id>/` worktree isolation for `/run-wave` dispatch.
- Sandcastle runner (container engine) for `/run-loop` (referenced in `CLAUDE.md:28`).

**What the post would change.** Candidate additions:
- **Mount-mode distinction** (read-only / read-write / read-write-no-delete) — `write-root.ts` could grow a `noDelete` mode for third-party-tool invocations the operator wants to let read a tree without ever deleting from it. **Speculative** — no concrete use case has been reported.
- **Egress allowlist hardening** — `egress.ts` already does egress filtering; the Cowork exfil case (approved-domain abuse) suggests tightening per-path rules, not just per-domain. **Speculative** — needs incident evidence before changing.
- **Symlink resolution before path validation** — worth spot-checking in `write-root.ts`: `grep -n "readlink\|resolve" skills/_shared/loop/safety/write-root.ts` before any change.
- **Hook rate / permission-prompt metric** — Anthropic's "84% prompt reduction" suggests tracking prompt frequency would help a harness understand when hook coverage is working. **Speculative** — new metric.

**Expected payoff if adopted.** Marginal for solo use; more meaningful if the sandcastle runner scales out or a third-party adopts the harness in a hostile environment.

**scope: speculative** — each sub-bullet needs an incident or a concrete requirement before a diff is worth writing.

**Verify before applying:** `grep -n "readlink\|resolve\|realpath" skills/_shared/loop/safety/*.ts` to confirm symlink resolution is already in place; `wc -l skills/_shared/loop/safety/egress.ts` to size the egress filter; check `~/.claude/settings.json` for `defaultMode: plan` and `permissions` scopes. If symlink resolution is missing, that one sub-bullet flips to `apply`.

**Recommended verdict:** defer until an incident, a third-party adoption, or a sandcastle-runner scale-out forces the issue — the harness's containment is already layered (hook denylist + worktree isolation + sandcastle runner), and OS-level sandboxing is Claude Code product territory. The one cheap verification (symlink resolution check) is worth running regardless.

**Status:** PENDING — awaiting triage in PR review
