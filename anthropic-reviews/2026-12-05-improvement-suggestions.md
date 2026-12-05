# Anthropic post review — 2026-12-05

> **Backlog note.** The tracker's most recent row was dated **2026-05-10** before this run — a ~7-month gap. Many posts were skipped by prior review cadence failure, not by discipline. This run processes **15 posts** chosen for harness-facing signal (the per-run cap); older skipped-by-omission posts (e.g. "The making of Claude Code" June 30, "Introducing Claude Sonnet 5.5" Sep 28, "Introducing Claude Haiku 5.5" Oct 7, "Claude Fable & Mythos 5.2" Nov 9, "Claude Code on the web GA" Sep 23) are entered into the tracker as `skipped — backlog, re-review if routine cadence catches up` so they aren't silently lost. The ones with clearest harness bearing (verification skills, model-family refresh, Agent Skills open standard, memory components, best-practices doc updates, MCP skills distribution, honeytokens) are in the §s below.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Refresh `.harness-profile` model pin to Opus 5.5 / Sonnet 5.5, add Haiku 5.5 for subagents | apply | Current pin (Opus 4.7 / Sonnet 4.6) is two model generations behind, and Opus 5.5 is ~40% cheaper at default settings |
| 2 | Cite agentskills.io open standard in README + AGENTS.md "Skills directory layout" section | apply | SKILL.md is now the formal Agent Skills spec (donated to Agentic AI Foundation Oct 22); the harness already ships SKILL.md but doesn't claim conformance |
| 3 | Seed `autoMode.environment` / `autoMode.allow` draft in `setup-harness` for consumer projects | spec | Needs a design pass — autoMode lives in `~/.claude/settings.json` (not project) so `setup-harness` can't write it directly; must shape as a guided interactive step |
| 4 | Add `--max-budget-usd` + `--max-turns` to `/run-loop` dispatch | defer until unattended run overruns | Budget caps exist in Claude Code; `/run-loop` already enforces a gate, but no $ cap on the dispatched loop itself |
| 5 | Scope rules into `.claude/rules/` with `paths:` filter instead of a single root CLAUDE.md | defer | CLAUDE.md is 35 lines and single-purpose; no fragmentation pressure yet |
| 6 | Cross-reference `/doctor prompt-audit` from `/memory-prune` as the first-pass instruction audit | defer | Useful hygiene command but not catastrophic; `/memory-prune` can mention it without hard-wiring |
| 7 | Categorize harness verification skills by placement pattern (standalone / embedded / chained / PR-wide) | defer | Bookkeeping; current /code-review, /security-review, /simplify already behave as "standalone" — doesn't change behavior, only documents rationale |
| 8 | Reinforce "selective save" + "per-topic writer" + "cap the injected index" memory doctrine in `AGENTS.md ## Memory` | defer | `AGENTS.md` already enforces manual promotion; the Nov 6 agent-memory post corroborates the existing design rather than demands a change |
| 9 | Add an MCP-ships-skills path to `setup-harness` (alternative to symlink distribution) | defer until team > solo | Skills-over-MCP is public beta and Enterprise-tier gated; symlink distribution still fits a solo maintainer |
| 10 | Ship honeytokens by default in `setup-harness` as a containment layer | reject — org-level control | Anthropic explicitly says tokens are per-org, placement-sensitive, and that a shared global token caused DoS; a harness shipping a constant recreates that risk |
| 11 | Re-affirm "deny rules + sandbox > autoMode classifier" ordering (May 25 containment post: classifier catches ~83%, sandbox catches the rest) | defer | Existing 2026-05-08 §1 already documents the auto-mode + hooks composition; this is reinforcement, not a new directive |
| 12 | Opus 4.8's "system entries mid-messages" API change | reject — not a Claude Code CLI surface | The Messages API change doesn't reach `claude --bare` / CLI invocation; relevant only if the harness ever moves to raw Anthropic SDK |
| 13 | `.worktreeinclude` for `/run-wave` and `/run-loop` sandcastle/worktree runners | defer | Harness already has a `/run-wave` orchestrator pattern; no reports of missing gitignored files breaking a wave |
| 14 | Reference Addy Osmani "Verification is the bottleneck" framing in `criteria/code-review.md` | defer | Nov 16 post reinforces existing adversarial-reviewer agent; worth a one-line citation, not a structural change |
| 15 | Note Scion / "Redesigning source control at Anthropic" as out-of-scope for a solo harness | reject — infra scale mismatch | Scion addresses 30,000 commits/day at Anthropic; this repo averages <10/day. Not actionable |

---

## 1. Refresh `.harness-profile` model pin to Opus 5.5 / Sonnet 5.5 / Haiku 5.5

**Source:**
- https://www.anthropic.com/claude-opus-5-5 (Sep 22, 2026 — Opus 5.5 launch)
- https://www.anthropic.com/news/claude-opus-4-8 (May 28, 2026 — Opus 4.8 as interim step)

**Current state:**
```yaml
# .harness-profile
model:
  primary: claude-opus-4-7
  fallback: claude-sonnet-4-6
```

**Facts from the posts:**
- Opus 5.5 (Sep 22, 2026): `claude-opus-5-5`, $4 input / $20 output per 1M (vs Opus 5's $5/$25), cache reads $0.20 (vs $0.50). Default effort `medium`. Fast mode: $8/$40. Anthropic claims ~40% lower typical-workload cost vs Opus 5 at default settings. Thinking cannot be turned off. Cybersecurity requests transparently route back to Opus 4.8.
- Opus 4.8 (May 28, 2026): default effort moved to `high`; `xhigh` and `max` for harder tasks. Still at Opus 4.7's pricing ($5/$25).
- Sonnet 5.5 (Sep 28) and Haiku 5.5 (Oct 7) shipped as companions.

**Proposed diff (literal — adjust model IDs if the installed CLI resolves them differently):**
```diff
 model:
-  primary: claude-opus-4-7
-  fallback: claude-sonnet-4-6
+  primary: claude-opus-5-5
+  fallback: claude-sonnet-5-5
+  subagent: claude-haiku-5-5   # for /orchestrator's low-complexity dispatches + /explore
   effort_default: xhigh   # unchanged — stakes.level: medium ⇒ xhigh (Opus-4.7-era derivation; verify Opus-5.5 still accepts xhigh)
```

Also audit two hand-coded `claude-opus-4-8` references found during this review:
- `skills/_shared/loop/dispatch/review.ts:        model: model ?? 'claude-opus-4-8',`
- `docs/waves/wave21-run-loop-live-wiring.md` (historical receipt — leave as-is; receipts are durable record)

The TypeScript default in `dispatch/review.ts` should be bumped to `claude-opus-5-5` only after confirming `codex exec` / Anthropic API resolver still accepts that model id in this session's provider config.

**Expected payoff:**
- ~40% workload cost reduction per Anthropic's Sep 22 claim (cache-read and output-token rates both dropped more than input rates).
- Fewer silent cybersecurity-topic reroutes on Opus 4.7 (now explicit on 5.5).
- Haiku 5.5 as a dedicated low-complexity subagent tier matches the existing orchestrator complexity-routing already present in `/orchestrator` dispatch.

**Risks:**
- Context-window size for 5.5 is not stated in the launch post. If the harness relies on the 1M-token beta (previously retired for 4.5/4), verify before pinning.
- "Preserved thinking" lock-in (for API accounts ≥ Aug 31, 2026): harnesses that rewrite earlier turns must test. The run-loop dispatches `codex exec` and `anthropic-api:opus-4.8`; the "preserved thinking" behavior is a review-step concern.
- The effort-derivation comment in `.harness-profile` was calibrated to Opus 4.7; Opus 5.5's own default is `medium`, so leaving `effort_default: xhigh` is a deliberate harness policy choice, not a model default.

**Verify before applying:** `grep -rE "claude-opus-4-7|claude-sonnet-4-6|claude-opus-4-8" .harness-profile skills/ docs/ --include="*.ts" --include="*.md" --include=".harness-profile"` — confirm each occurrence is either the pin (to update), a receipt (leave as-is), or an intentional pin to a historical model.

**Recommended verdict:** apply — low-risk pin update; confirm the CLI still resolves `claude-opus-5-5` before merging.

**Status:** PENDING — awaiting triage in PR review

---

## 2. Cite agentskills.io open standard in README + AGENTS.md "Skills directory layout"

**Source:** https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation (Oct 22, 2026)

**Facts:**
- Anthropic donated the Agent Skills standard (originally shipped Dec 2025) to the Agentic AI Foundation (AAIF), under the Linux Foundation. Now stewarded by individual engineers from Anthropic, Google, OpenAI. Lead maintainers: David Soria Parra, Mahesh Murag.
- Canonical URLs: `agentskills.io`, `github.com/agentskills/agentskills`.
- The spec: a skill is a folder with a `SKILL.md`, optional scripts, optional reference material.
- Over 70 agent platforms (ChatGPT, Cursor, Copilot, VS Code) have integrated.

**What this harness already does:** ships 25 skills as `skills/<skill>/SKILL.md` with YAML frontmatter (`name`, `description`, sometimes `argument-hint`). The file-layout matches the open spec.

**Proposed diff — single paragraph added to `CLAUDE.md` `## Skills directory layout`:**
```diff
 ## Skills directory layout

 - Source of truth: `skills/` in this repo.
 - Symlinked OUT to `~/.claude/skills/` (claude-harness ships skills to the user's global Claude Code config).
 - No incoming symlinks expected. If `skills/<x>` is itself a symlink, that's a bug — flag it.
+- The `<skill>/SKILL.md` layout this repo ships matches the open **Agent Skills** standard
+  ([agentskills.io](https://agentskills.io), donated to the Agentic AI Foundation under the Linux Foundation
+  on 2026-10-22). Skills here should remain spec-portable: no Anthropic-only frontmatter fields,
+  no tool names only Claude Code recognizes. Where Claude-Code-specific behavior is needed
+  (hooks, deny rules), keep it in `.claude/settings.json`, not in the SKILL.md frontmatter.
```

**Expected payoff:**
- Discoverability: other agent runtimes can (in principle) load this repo's skills now that the format is a public standard.
- Discipline cue: when adding a frontmatter field, the author pauses and checks whether it's spec-portable.

**Risks:** none material — this is a one-paragraph doc touch.

**Verify before applying:** `curl -sI https://agentskills.io | head -3` — confirms the standard's canonical URL is still live and the Foundation hasn't moved it.

**Recommended verdict:** apply — low effort, high durability.

**Status:** PENDING — awaiting triage in PR review

---

## 3. Seed `autoMode.environment` / `autoMode.allow` in `setup-harness` for consumer projects

**Source:** https://code.claude.com/docs/en/best-practices (ongoing, substantially rewritten post May 2026 per 2026-05-08 §1 lineage) — section "Change the permission mode".

**Facts:**
- Auto mode is now the default for new interactive terminal sessions. It uses a classifier model (not a hard rule) and can block legitimate routine actions.
- `autoMode.environment` is plain-English context about the project's trusted infrastructure; `autoMode.allow` enumerates routine actions the classifier shouldn't block.
- `/auto-mode-setup` can draft the `environment` entries from recent sessions.
- **Critical constraint:** `autoMode` MUST live in `~/.claude/settings.json` (user-global), **not** `.claude/settings.json` (project). "The classifier ignores `autoMode` in project settings."
- Every list must retain `"$defaults"` or built-in rules are replaced, not extended.

**Why this is a `spec`, not `apply`:**
- `setup-harness` currently writes **project-scoped** settings (`.claude/settings.json`). It can't write to `~/.claude/settings.json` without an extra confirmation step, and that file is **personal, not project-ownable** — a harness that overwrites it without consent breaks user trust.
- The clean shape is an interactive step: `setup-harness` **prints** a suggested `autoMode` block and asks the user whether to append it to `~/.claude/settings.json`, respecting any existing `$defaults`-preserving block.

**Example output `setup-harness` could print (pseudocode):**
```
# setup-harness can't edit ~/.claude/settings.json directly.
# Add this block there yourself (keep $defaults in every list):

{
  "autoMode": {
    "environment": [
      "$defaults",
      "This project uses claude-harness (symlinked skills in ~/.claude/skills/).",
      "Source control: <repo URL>. Only this repo's own feature branches are routine."
    ],
    "allow": [
      "$defaults",
      "/run-loop and /run-wave dispatch agents in isolated worktrees; those dispatches are routine."
    ]
  }
}
```

**Expected payoff:**
- Fewer classifier false-positives on routine harness commands (`/run-wave`, `/close-wave`, `/commit`, `/run-loop`).
- Standardizes how consumer projects advertise "trusted infra" per Anthropic's May 25 "How we contain Claude across products" post.

**Verify before applying:** `grep -rE "autoMode|auto-mode-setup|permissionsDefaultMode" skills/setup-harness/ CLAUDE.md` — confirms no existing `setup-harness` step already handles this.

**Recommended verdict:** spec — needs `/spec-planner` pass to shape as an interactive user-consent step without overreaching personal settings.

**Status:** PENDING — awaiting triage in PR review

---

## 4. `--max-budget-usd` + `--max-turns` on `/run-loop` dispatch

**Source:** https://code.claude.com/docs/en/best-practices — section "Run Claude from a script".

**Facts:**
- Claude Code CLI now supports `--max-budget-usd` and `--max-turns` flags for `-p` (headless) invocations.
- The best-practices doc specifically recommends both for unattended runs.
- `/run-loop` is this harness's unattended-run dispatcher (wave mode + issues mode).

**Current state:** `/run-loop` enforces a gate block (`gate: tests/typecheck/verify`) at preflight and refuses to merge a red wave, but doesn't cap the dispatched loop's dollar spend or turn count. A runaway Codex-backed loop could in principle burn through a budget.

**Proposed addition to `skills/run-loop/SKILL.md`:**
Add a `budget:` block to `.harness-profile` alongside the existing `gate:` block:
```yaml
run_loop:
  gate:
    tests: ...
  budget:
    max_usd: 20            # per-wave $ cap
    max_turns: 50          # per-wave turn cap
```

Then `skills/_shared/loop/run-loop-driver.ts` passes `--max-budget-usd ${budget.max_usd} --max-turns ${budget.max_turns}` to the dispatched `claude -p` invocation.

**Expected payoff:**
- Hard cap on runaway Codex dispatches during unattended drains.
- Matches the "Let Claude run without you" question "What stops it?" from the best-practices doc.

**Why defer:** no runaway run has been observed; this is forward-looking belt-and-braces. The gate already refuses merges on red, which caps the blast radius of any single wave.

**Verify before applying:** `grep -rE "max-budget-usd|max-turns|budget:" .harness-profile skills/run-loop/ skills/_shared/loop/ --include="*.md" --include="*.ts"` — confirm no partial implementation exists; also run `claude -p --help 2>&1 | grep -E "max-budget-usd|max-turns"` to confirm the installed CLI accepts these flags.

**Recommended verdict:** defer until a `/run-loop` dispatch overruns observably.

**Status:** PENDING — awaiting triage in PR review

---

## 5. Scope rules into `.claude/rules/` with `paths:` filter

**Source:** https://code.claude.com/docs/en/best-practices — section "Scope rules to one part of the codebase".

**Facts:**
- Claude Code now supports `.claude/rules/<name>.md` with a `paths:` filter in frontmatter. The file only loads when Claude is editing a file matching the glob.
- Example from the doc: `.claude/rules/api.md` with `paths: ["src/api/**/*.ts"]` loads only when editing API files.

**This harness's state:** `CLAUDE.md` is **35 lines** total, and is focused on "Claude-specific overrides vs AGENTS.md". There's no fragmentation pressure — the file passes the "stay under 200 lines" test from the doc.

**Possible future use** (speculative — tag: scope: speculative): if the harness ever grows rules like "when editing `skills/_shared/loop/` use `node:test`, Node ≥24, no build step," that would fit `.claude/rules/_shared-loop.md` cleanly rather than bloating the root CLAUDE.md.

**Expected payoff (speculative):** marginal — CLAUDE.md is already short. Only pays off once there's a per-directory rule set to isolate.

**Verify before applying:** `wc -l CLAUDE.md && ls .claude/rules/ 2>/dev/null` — if CLAUDE.md is < 150 lines and `.claude/rules/` is empty or absent, this suggestion is still speculative.

**Recommended verdict:** defer — no fragmentation pressure today.

**Status:** PENDING — awaiting triage in PR review

---

## 6. Cross-reference `/doctor prompt-audit` from `/memory-prune`

**Source:** https://code.claude.com/docs/en/best-practices — section "Keep CLAUDE.md short".

**Facts:**
- `/doctor prompt-audit` flags instructions that were "written for older models, point at files that no longer exist, or contradict each other."
- `/memory-prune` is this harness's periodic cleanup pass for feedback memory, run manually when per-cwd insights reproduce.

**Proposed addition to `skills/memory-prune/SKILL.md`:** one bullet at the top of the pass:
```markdown
- Before pruning: run `/doctor prompt-audit` on the project's `CLAUDE.md` and
  user-level `~/.claude/CLAUDE.md`. Address every flagged stale-model line or
  contradiction before touching memory — a contradiction in CLAUDE.md masquerading
  as a memory drift is a common false-positive source.
```

**Expected payoff:**
- Resolves stale CLAUDE.md lines before promoting a memory file that might just be noise driven by the stale line.

**Why defer:** `/memory-prune` is already manual-cadence; adding another pre-step costs attention. Worth adopting only once a `/doctor prompt-audit` run on this repo surfaces something real.

**Verify before applying:** `grep -rE "/doctor|prompt-audit" skills/memory-prune/SKILL.md` — if already present, skip; otherwise run `claude /doctor prompt-audit CLAUDE.md` once and inspect the output before wiring the reference.

**Recommended verdict:** defer — adopt once `/doctor prompt-audit` run surfaces a real issue in this repo's instruction files.

**Status:** PENDING — awaiting triage in PR review

---

## 7. Categorize harness verification skills by placement pattern

**Source:** https://claude.com/blog/building-verification-loops-in-claude-code-with-skills (Jul 22, 2026)

**Facts:**
- The post names four placement patterns for verification skills:
  - **Standalone** — invoked deliberately (e.g. `/code-review`)
  - **Embedded** — appended inside a producing skill's steps
  - **Chained** — one skill calls another
  - **PR-wide** — run on every PR via GitHub Action or hook
- Embedding is safe only in skills the author controls. Third-party or auto-updated skills should be *wrapped*, not edited.

**Current harness state:**
- `/code-review`, `/simplify`, `/security-review` behave as **standalone** skills — explicitly invoked.
- `/commit` **embeds** a staged-diff review step and a secret-scan hook.
- `/close-wave` **chains** state-probe → verify-worktree → merge → KB-update → gate.
- There is no **PR-wide** gate wired to GitHub Actions in this repo (no `.github/workflows/anthropic-review.yml` runs `/code-review`).

**Proposed addition — one table in `AGENTS.md ## What to do` or a new `## Verification pattern` section:**

| Harness skill | Pattern | Why |
|---|---|---|
| `/code-review`, `/simplify`, `/security-review` | Standalone | Cross-cutting, invoked deliberately |
| `/commit` (embedded diff review) | Embedded | Side-effect skill; check happens inline with the producing action |
| `/close-wave` | Chained | Compositional pipeline through verify + merge gates |
| (none today) | PR-wide | **Candidate**: wire `/code-review` or `/simplify` as a `pull_request` GitHub Action |

**Expected payoff:**
- Vocabulary alignment with Anthropic's own doc — makes it easier to discuss the harness's verification topology in future reviews.
- Flags a real gap: no PR-wide verification today.

**Why defer:** no behavior change — pure documentation. The gap (no PR-wide gate) is a legitimate missing piece but wiring it via Claude Code's managed code review (already announced 2026-05-10 §1) is the right path, not a bespoke GH Action.

**Verify before applying:** `ls .github/workflows/ 2>/dev/null && grep -rE "code-review|simplify|security-review" .github/workflows/ 2>/dev/null` — if there IS already a PR-wide hook, drop the "candidate" row.

**Recommended verdict:** defer — bookkeeping; adopt the taxonomy when the PR-wide gap is filled.

**Status:** PENDING — awaiting triage in PR review

---

## 8. Reinforce memory doctrine in `AGENTS.md ## Memory` from the Nov 6 agent-memory post

**Source:** https://www.anthropic.com/research/components-of-agent-memory (Nov 6, 2026)

**Facts (abbreviated):**
- Memory is four layers: searchable transcript log, Claude-written notes, memory representations (wikis), injected context.
- Dreaming (offline pass) corrects notes, merges duplicates, prunes stale entries.
- Selective save beats indiscriminate save ("small, targeted memory beat a large, indiscriminate one" — Pokémon comparison).
- Keep the always-loaded layer compact — long injection reduces adherence.
- One writer per topic file (shared tables got overwritten).
- Quote exact terms; don't summarize.
- Steer by purpose, not rigid rules ("record only failures" underperformed).

**How this harness already maps:**
- Transcript log ↔ `.harness-state/orchestrator.{log,jsonl}` and per-session receipts
- Claude-written notes ↔ `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` (auto-memory) + promoted `~/.claude/memory/feedback/`
- Memory representations ↔ `docs/plan.md`, `parking_lot.md`, `docs/waves/<wave>.md`
- Injected context ↔ `CLAUDE.md` (35 lines), `AGENTS.md` (~150 lines)
- Dreaming ↔ manual `/memory-prune` (deliberately not auto — see CLAUDE.md "Promotion to `~/.claude/memory/feedback/` is manual")
- One writer per topic ↔ receipt schema + spec ladder (spec-planner is sole writer of `### Wave N` blocks)

**The post corroborates the existing design.** The two spots where the current doc could add a sentence:

**Proposed diff — `AGENTS.md`:**
```diff
 ## Memory

 - Promotion is manual by design: when an insight reproduces across multiple per-cwd dirs,
   the operator runs `/memory-prune` (Phase 2) or hand-promotes the file.
+- Selective save: only promote a per-cwd note to `~/.claude/memory/feedback/` when the
+  note is a verified fact or a tested rule, not a hunch. See Anthropic's Nov 6, 2026
+  "The components of agent memory" post — indiscriminate memory underperforms targeted.
+- One writer per topic: receipt files, wave summaries, and spec blocks each have exactly
+  one authoring command. Don't let two skills write to the same file.
```

**Expected payoff:** reinforces discipline the harness already follows, with a citation that newcomers can trace.

**Why defer:** pure bookkeeping; the harness already enforces both principles structurally.

**Verify before applying:** `grep -nE "selective save|one writer per topic|components of agent memory" AGENTS.md` — if already present, skip.

**Recommended verdict:** defer — bookkeeping.

**Status:** PENDING — awaiting triage in PR review

---

## 9. Add an MCP-ships-skills distribution path to `setup-harness`

**Source:** https://claude.com/resources/articles/skills-over-mcp-tasks-and-more (Nov 24, 2026)

**Facts:**
- Skills-over-MCP is now **public beta**. MCP servers can publish skills alongside tools. Skills load lazily, update server-side, and are per-user / per-org scoped.
- Enabled by default for Pro/Max/Ultra plans; Team admins must enable; Enterprise support "coming."
- Underlying spec: Model Context Protocol Skills extension.

**Current harness distribution:** `setup-harness` installs skills by symlinking `~/.claude/harness/skills/*` into `~/.claude/skills/`. One machine, local.

**Alternative distribution via MCP (speculative — tag: scope: speculative):**
- Run a local MCP server that publishes this repo's skills.
- Consumer projects `claude mcp add` the server instead of running `setup-harness`.
- Server-side updates mean skills refresh when the repo is pulled, no symlink re-run.

**Why defer:**
- `setup-harness` works for a solo maintainer; symlinks are trivial.
- Running an MCP server adds operational surface (a process to keep alive, auth, skill-resolution rules).
- The feature is public beta — API surface may still shift.

**When this becomes `apply`:** when a second maintainer joins, or when a consumer project reports symlink drift (a user's `~/.claude/skills/` diverged from what they think they installed).

**Verify before applying:** `claude mcp --help 2>&1 | grep -i skill` — confirms the installed CLI supports the skills-over-MCP extension; also check `.harness-profile`'s `team.size` field is still `solo`.

**Recommended verdict:** defer until team > solo OR a symlink-drift report surfaces.

**Status:** PENDING — awaiting triage in PR review

---

## 10. Ship honeytokens by default in `setup-harness` as a containment layer

**Source:** https://www.anthropic.com/research/honeytokens (Dec 3, 2026)

**Facts:**
- Honeytokens are decoy strings placed near sensitive resources. When a model reads one, inference refuses the response — the agent is **stopped**, not just logged.
- Mechanism: Claude Enterprise organizations define refusal strings via **inference hooks**.
- **Per-org, revocable, rotatable.** Tokens are scoped to the org running the hook.
- **A single global refusal string was abused for denial of service and retired.** This is the central caution.
- Replayed tests: 93% of agentic escapes would have been blocked.

**Why this is `reject` for the harness:**
1. **The enforcement mechanism (inference hook) is org-scoped.** A harness installed on a solo maintainer's laptop can't invoke an inference hook. The honeytoken would be written on disk but nothing would refuse on read.
2. **A harness shipping a fixed public token recreates the retired global-string DoS risk.** Any attacker who clones the repo sees the exact token value.
3. **Placement is environment-specific.** The post names Kubernetes secrets, unexposed hosts, disallowed directories — none of which `setup-harness` can know for a generic consumer project.

**Middle-ground opt-in (mentioned in the post itself):**
- `setup-harness` could print a one-paragraph pointer: "If your org has Claude Enterprise, configure inference hooks and place honeytokens in `.harness-state/decoys/`. This harness won't ship tokens, but reserves that path."
- Random per-installation token generation could fit, but the enforcement gap (no inference hook) still applies.

**Verify before applying:** `grep -rE "honeytoken|inference hook|refusal string" setup-harness/ skills/ CLAUDE.md` — confirm no partial implementation; if a future Claude Code CLI ships a user-level inference-hook equivalent, revisit.

**Recommended verdict:** reject — org-level control, not harness-authorable on a solo-maintainer surface.

**Status:** PENDING — awaiting triage in PR review

---

## 11. Re-affirm "deny rules + sandbox > autoMode classifier" ordering from May 25 containment post

**Source:** https://www.anthropic.com/engineering/how-we-contain-claude (May 25, 2026)

**Facts:**
- Users approved **93%** of permission prompts (approval fatigue is the baseline).
- Auto mode's classifier catches **~83%** of overeager actions — can't replace the sandbox.
- Resolve symlinks before path validation.
- Don't parse project-local config until workspace trust is accepted.
- Hardened standard primitives (sandbox runtimes, VMs, syscall filters) outperformed custom proxies.

**How this maps to the harness:**
- The harness already installs a **global `PreToolUse` hook denylist** (per `CLAUDE.md`'s Loop protocol: "the catastrophic-command denylist is a Claude Code `PreToolUse` hook").
- The 2026-05-08 §1 review documented the auto-mode + hooks composition order.
- This post reinforces: when choosing where a rule lives, prefer deny-rule > hook > autoMode entry > CLAUDE.md line.

**Proposed diff — a precedence table in `AGENTS.md ## What to avoid`:**
```diff
 ## What to avoid

 - Don't `git add -A` or `git add .` — it sweeps in secrets and unrelated work.
 - Don't merge feature branches without `--no-ff` — it loses history.
+- When enforcing a rule, pick the strongest mechanism the rule actually needs:
+  1. **`deny` permission rule** — enforced always; use for "never-ever" paths (e.g. `.env`).
+  2. **`PreToolUse`/`Stop` hook** — enforced always but with per-call logic.
+  3. **autoMode.environment / .allow** — classifier guidance; ~83% effective.
+  4. **CLAUDE.md / skill prose** — guideline the model may bend.
+  Dropping a rule one tier down means accepting that it may miss. Source: Anthropic
+  engineering, "How we contain Claude across products" (2026-05-25).
```

**Expected payoff:** future-reviewer discipline — when adding a rule, the default question becomes "which tier does this live at," not "which line in CLAUDE.md."

**Why defer:** the 2026-05-08 §1 already covered part of this; this is reinforcement rather than new directive. Low-risk to add, but equally low-urgency.

**Verify before applying:** `grep -nE "deny rule|PreToolUse|autoMode|strongest mechanism" AGENTS.md CLAUDE.md` — if the precedence is already written out, skip.

**Recommended verdict:** defer — reinforcement of existing 2026-05-08 §1.

**Status:** PENDING — awaiting triage in PR review

---

## 12. Opus 4.8's "system entries mid-messages" API change

**Source:** https://www.anthropic.com/news/claude-opus-4-8 (May 28, 2026)

**Facts:**
- The Messages API now accepts `system` entries inside the `messages[]` array (not only as a top-level field). Developers can "update instructions mid-task, such as permissions, token budgets, or environment context, without breaking the prompt cache or using a user turn."

**Why `reject` for this harness:**
- This harness dispatches Claude Code via `claude` CLI (`-p` headless mode in run-loop, interactive in waves). The Messages API is one abstraction below the CLI. CLI-level dispatch doesn't let a user hand-craft a Messages payload that interleaves `system` entries.
- Any mid-task context change in this harness goes through session-level mechanisms (`/compact`, `/clear`, hook-written notes), not a Messages-array edit.
- If the harness ever grew a raw Anthropic SDK dispatcher (e.g. a non-Claude-Code worker for one of the skills), this pattern would become relevant. Today, no such dispatcher exists.

**Verify before applying:** `grep -rE "@anthropic-ai/sdk|anthropic.Anthropic|Messages\.create" skills/ --include="*.ts" --include="*.py" 2>/dev/null` — if any direct SDK usage appears, re-read this suggestion.

**Recommended verdict:** reject — not a Claude Code CLI surface in this harness today.

**Status:** PENDING — awaiting triage in PR review

---

## 13. `.worktreeinclude` for `/run-wave` and `/run-loop` worktree runners

**Source:** https://code.claude.com/docs/en/best-practices — section "Run sessions in parallel".

**Facts:**
- `.worktreeinclude` at repo root lets Claude Code copy gitignored files (e.g. `.env`, `.env.local`, `config/dev-credentials.json`) into every worktree it creates. Same glob syntax as `.gitignore`.
- Default worktree has no gitignored content and no installed deps.

**Current harness state:** no `.worktreeinclude` in the repo. `/run-wave` uses `.claude/worktrees/agent-<id>/` as the convention; `/run-loop` uses either worktree or sandcastle (container).

**Possible future use:** if a consumer project installs the harness and its `/run-wave`-dispatched agent needs to read an `.env` file that was explicitly left out of git. Today the harness itself has no `.env` requirement.

**Why defer:** no reported blocker. The harness's own runs don't need gitignored config. Consumer projects can add their own `.worktreeinclude` without harness intervention.

**Verify before applying:** `cat .gitignore | head -30 && ls .worktreeinclude 2>/dev/null` — if the harness itself ever lists a gitignored config that a `/run-wave` task would need, this becomes `apply`.

**Recommended verdict:** defer — no blocker today.

**Status:** PENDING — awaiting triage in PR review

---

## 14. Reference Addy Osmani's "verification is the bottleneck" framing in `criteria/code-review.md`

**Source:** Secondary coverage of the Nov 16, 2026 Anthropic engineering post "How the Claude Code team thinks about verification" by Addy Osmani (the primary URL returned 404 at review time — see verify step).

**Facts (from secondary coverage, confirm before applying):**
- Claude writes and reviews ~90% of Claude Code's own codebase.
- The team accumulated a 39-item reliability checklist; Claude runs 3–10 per change.
- After 3 failing rounds, hand off to a human.
- Techniques emphasized: property-based testing, differential testing, a commit gate.
- Claim: merged PRs more than doubled Jun→Sep 2026; reverts fell 40%+.

**How this maps to the harness:**
- `criteria/code-review.md` is this repo's adversarial-reviewer rubric (consulted by the `code-reviewer` agent).
- The "3 failing rounds → human handoff" pattern aligns with the harness's existing `/run-loop` AFK/HITL classifier (shared `skills/_shared/classifier/`).
- Property-based + differential testing are not idioms the harness currently emphasizes.

**Proposed addition (deferred):** one bullet at the top of `criteria/code-review.md`:
> Verification, not generation, is the bottleneck. Prefer **property-based** tests (find edge cases automatically) and **differential** tests (check that a refactor preserves behavior) over handwritten cases when the surface is >3 functions. Source: Addy Osmani, "How the Claude Code team thinks about verification" (Anthropic Engineering, 2026-11-16).

**Why defer:**
- Secondary-source only; cannot cite confidently until the primary URL is fetched.
- The harness's existing code-review rubric is already adversarial; the specific test taxonomy (property/differential) is more a Claude Code team practice than a solo-harness need.

**Verify before applying:** fetch https://www.anthropic.com/engineering/how-the-claude-code-team-thinks-about-verification (or the canonical URL once published); confirm the 39-item checklist number and the "3 rounds" hand-off threshold from primary source before adding the bullet.

**Recommended verdict:** defer — primary source confirmation pending.

**Status:** PENDING — awaiting triage in PR review

---

## 15. Note Scion / "Redesigning source control at Anthropic" as out-of-scope

**Source:** https://www.anthropic.com/research/redesigning-source-control (Oct 13, 2026)

**Facts:**
- Anthropic's monorepo grew from ~2,500 merged changes/day (May 2026) to ~30,000/day (Sep 2026). Git stopped scaling; ~100GB history, 25M checkouts/day.
- They built Scion to replace Git for the monorepo: server-authoritative, content-addressed changesets, refs discouraged.

**Why `reject` for a solo harness:**
- The commit rate is 4+ orders of magnitude off. This repo averages <10 commits/day.
- Scion is Anthropic-internal, not a published tool.
- The architectural lessons (content-addressed receipts, append-only logs) are **already present** in this harness's receipt schema and `.harness-state/` design.

**Nothing to apply here.** Tracker-recording this as a formal `reject` so a future reviewer doesn't re-open it.

**Verify before applying:** N/A — this is a formal rejection.

**Recommended verdict:** reject — infra-scale mismatch; content-addressed receipt pattern already present.

**Status:** PENDING — awaiting triage in PR review
