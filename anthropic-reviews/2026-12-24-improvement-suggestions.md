# Anthropic post review — 2026-12-24

> **Context for this run.** Window covered: 2026-05-11 → 2026-12-24 (first run since the prior tracker entry on 2026-05-10 — the schedule paused for ~7 months). Post cap of 15 enforced; the window spans two major Claude model refreshes (Opus/Sonnet 5 line in July, Fable/Mythos 5.2 in November, Opus/Sonnet 5.6 on December 21), Anthropic's IPO (October-November), the Agent Skills donation to the Linux Foundation / AAIF (October 22), two heavyweight engineering posts (`components-of-agent-memory`, `how-we-contain-claude`, and `redesigning-source-control`), a stack of Claude Code changelog entries (notably `/eval-builder` beta, `/code-review --stack`, `Skills from MCP servers` GA), and the usual flood of policy/IPO/funding items that have no harness surface. Six §s produced below; the rest logged `skipped` with a one-line reason in `reviewed-posts.md`.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Refresh `.harness-profile` model pin: Opus 4.7 → Opus 5.6, Sonnet 4.6 → Sonnet 5.6 | apply | Opus 5.6 / Sonnet 5.6 released 2026-12-21 at identical pricing and are the new platform defaults; the pin lags two major versions. Mechanical edit, one file + a sweep of stale doc refs. |
| 2 | Borrow three concrete patterns from "The components of agent memory" into AGENTS.md "Memory" (index-file size budget, task-specific consolidation, context-injection warning) | spec | Substantive — touches the memory protocol spec across sessions, needs a design pass before edits. Direct evidence (Anthropic's own 128-session Pokémon runs) that today's `MEMORY.md` architecture under-uses index files and over-trusts in-context injection. |
| 3 | Add two bullets to AGENTS.md "What to avoid" citing "How we contain Claude" (default-deny network for allowlisted domains; resolve symlinks before path validation) | apply | Both are one-line additions to an existing "What to avoid" list; both are gaps the current list doesn't cover; both map to safety hooks the harness already ships (secret-scan, mass-delete-block, profile-gate). Low risk, clear citation. |
| 4 | Register "Skills from MCP servers" GA (Dec 18 changelog) in `setup-harness` references so operators know harness skills now have a second distribution surface | defer until MCP-skill distribution becomes a real ask | The harness distributes skills via symlink to `~/.claude/skills/`; the new MCP-server-hosted-skill surface is a parallel mechanism, not a replacement. Interesting if the harness ever wants a company-plugin-marketplace shape, but no current forcing function. |
| 5 | Bookkeeping: Agent Skills donated to AAIF (Linux Foundation) on 2026-10-22; expect versioning + a proposal process for SKILL.md spec changes | reject — bookkeeping only | SKILL.md format did not change; the harness's 24 skills are already SKILL.md-shaped. Note it in the tracker; no file edit warranted. |
| 6 | Audit `/eval-builder` (Claude Code 2.1.347 beta, Dec 14) against the harness's `skill-creator` eval tooling | defer until Claude Code's `/eval-builder` exits beta | The harness's `skill-creator` already ships `evals.json` + comparator agent; `/eval-builder` is a competing surface still in beta. Revisit when it GAs or when `skill-creator`'s eval surface hits a limit the new tool solves. |

---

## 1. Refresh `.harness-profile` model pin: Opus 4.7 → Opus 5.6, Sonnet 4.6 → Sonnet 5.6

**Source:** [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 — Anthropic News, 2026-12-21](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [Claude Code 2.1.354 changelog, 2026-12-21](https://code.claude.com/docs/en/changelog) · [Introducing Claude Fable 5.2 and Claude Mythos 5.2 — Anthropic News, 2026-11-09](https://www.anthropic.com/claude-fable-and-mythos-5-2)

**Why this is a change:** Claude Code 2.1.354 (Dec 21) made Opus 5.6 and Sonnet 5.6 the defaults on most plans and providers. Opus 5.6 ships at the same $4/$20 per-million pricing as Opus 4.7 (and 5.5), so the upgrade is cost-neutral. The Fable 5.2 / Mythos 5.2 tier shipped Nov 9; the harness has no routing to Fable today, which is defensible — Fable is the fast tier, not a replacement for the Opus/Sonnet routing the orchestrator uses. The model pin in `.harness-profile:30-31` still reads `primary: claude-opus-4-7` / `fallback: claude-sonnet-4-6`, two major versions behind Anthropic's current defaults.

**Concrete changes:**

```diff
 model:
-  primary: claude-opus-4-7
-  fallback: claude-sonnet-4-6
+  primary: claude-opus-5-6
+  fallback: claude-sonnet-5-6
   effort_default: xhigh   # derived from stakes.level: medium
```

Plus a sweep of stale model-id strings (77 hits in Markdown/YAML as of 2026-12-24; most are in `docs/specs/` and `docs/waves/` historical records and should NOT be rewritten — those are immutable ledgers). The two live references to update:

- `skills/project-init/SKILL.md:153` — `claude-opus-4-7` in the default-values table.
- `skills/project-init/SKILL.md:207` — the example `.harness-profile` YAML block.
- `.harness-profile:26` — the comment `# Aligned with Anthropic's 2026-04-23 postmortem (Claude Code defaults Opus-4.7 users to xhigh).` — rewrite to cite the current Anthropic default for Opus 5.6 if one is published, or drop the version-specific postmortem reference.

**Expected payoff:** The orchestrator stops dispatching to a deprecated-but-still-served model. Consumer projects that copy `.harness-profile` via `/project-init` get a current-default pin on first write.

**Verify before applying:**

```bash
grep -n "claude-opus-4-7\|claude-sonnet-4-6" .harness-profile skills/project-init/SKILL.md
```

If both files still carry the 4.7/4.6 pair on the date this is read, the change is still needed. Also check `https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6` is still live (no further Opus release has superseded it) with a quick `curl -sI | head -1`.

**Recommended verdict:** apply — mechanical edit, cost-neutral, aligns with Claude Code's default
**Status:** PENDING — awaiting triage in PR review

---

## 2. Borrow three concrete patterns from "The components of agent memory" into AGENTS.md "Memory"

**Source:** [The components of agent memory — Anthropic Engineering, 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory)

**Why this matters:** Anthropic's post is the most detailed exposition of agent-memory *structure* to date (128-session Pokémon runs with wiki accuracy curves, task-specific consolidation ablations, a "memory as prediction" reframing). The harness's own memory protocol — documented in `AGENTS.md ## Memory` and `CLAUDE.md ## Claude-specific notes` — already encodes some of the same intuitions (shared root vs per-cwd auto-memory; manual promotion; `/memory-prune` as curator). Three patterns from the Anthropic post are **not yet** in the harness protocol and are directly actionable:

1. **Index-file size budget.** Anthropic recommends a compact index file (their suggestion: "the first 200 lines or 25 KB of `MEMORY.md`") that gets auto-loaded, with everything else below the fold. The harness has caps today (`FEEDBACK.md` ≤5KB, `USER.md` ≤1KB, etc.) but no explicit "index-first N lines" convention — the entire file auto-loads.
2. **Task-specific consolidation.** Anthropic's contracts experiment showed one-agent-per-page quoting verbatim beat a shared writer 57/57 vs 41/57. The harness's `/memory-prune` writes serially from one context — fine for small volumes, worth reconsidering when a prune batch gets large.
3. **Context-injection warning.** Anthropic found long instruction files *lower* adherence and bad notes spread everywhere once injected. The harness's "context injection" surface is `~/.claude/memory/FEEDBACK.md` + the per-tool auto-memory. The ≤5KB cap on FEEDBACK.md aligns with the warning but the rationale is not cited in `AGENTS.md`.

**Why this is `spec`, not `apply`:** touching the memory protocol is architectural — it alters what every session sees at startup. The 5-question portability test from `docs/specs/2026-04-30-universal-harness-protocol-v2.md` §2.3 needs to be run before edits. scope: speculative for the task-specific-consolidation pattern (no current pain point); the index-file budget is the strongest candidate for actual adoption.

**Concrete changes (sketch — a spec would refine):**

- Add a "Memory sizing" subsection to `AGENTS.md ## Memory` citing the 25KB / 200-line index budget and linking the Anthropic post.
- Consider formalizing an "index + archive" split for files that grow (today only `~/.claude/memory/archive/` exists; the live files are flat).
- Document the adherence-lowers-with-length finding as rationale for the existing caps.

**Expected payoff:** Shared vocabulary with Anthropic's own research for the harness's existing conventions. If adopted, a reader of `AGENTS.md` can cite the Pokémon-run data when questioning a size cap.

**Verify before applying:**

```bash
grep -n "components-of-agent-memory\|index.*200.*lines\|25 KB" AGENTS.md CLAUDE.md
```

If this returns zero, no linkage has been added. Then re-fetch the source URL to confirm Anthropic has not published a follow-up that revises the ablation numbers.

**Recommended verdict:** spec — substantive; touches shared-root memory protocol; needs design pass
**Status:** PENDING — awaiting triage in PR review

---

## 3. Add two bullets to AGENTS.md "What to avoid" citing "How we contain Claude"

**Source:** [How we contain Claude across products — Anthropic Engineering, 2026-05-25](https://www.anthropic.com/research/how-we-contain-claude)

**Why this matters:** The post is Anthropic's definitive writeup on containment patterns (ephemeral containers, OS-level sandboxes with default-deny network, local VMs). Most of it is Claude Code / Cowork product surface the harness does not own. Two specific lessons translate directly to the harness's existing safety hooks:

- **"An allowlisted domain is a capability grant, not just a destination."** The harness's global git-hook dispatcher (merged in `5130b9d`, visible at `git log --oneline -5`) does secret-scan + mass-delete-block + profile-gate — none of which cover egress to allowlisted APIs. Worth flagging in `AGENTS.md ## What to avoid` so operators who extend the allowlist know traffic to a trusted API could still exfiltrate.
- **"Symlinks must be resolved before path validation."** The harness ships `skills/` symlinked out to `~/.claude/skills/` (per `CLAUDE.md ## Skills directory layout`). The current "No incoming symlinks expected. If `skills/<x>` is itself a symlink, that's a bug" guidance catches the structural case but not path-validation-before-symlink-resolution in skills that read user paths.

**Concrete changes:**

Append to `AGENTS.md ## What to avoid`:

```markdown
- Don't treat an allowlisted domain as a destination guarantee — [Anthropic's containment postmortem](https://www.anthropic.com/research/how-we-contain-claude) shows traffic to a trusted API can still upload files to an attacker's account. Audit what API *functions* an allowlist exposes, not just the hostname.
- Don't path-validate before resolving symlinks. The same post lists symlink-after-validation as a recurring sandbox-escape pattern. If a harness skill reads a user-supplied path, call `realpath` first.
```

**Expected payoff:** Two durable guardrails that catch what the current secret-scan hook and symlink-is-a-bug line don't. Low-risk, additive, no code change — a documentation edit.

**Verify before applying:**

```bash
grep -n "allowlisted domain\|symlink.*validation\|how-we-contain-claude" AGENTS.md
```

If this returns zero, the bullets have not been added. Also check the citation URL is still live.

**Recommended verdict:** apply — small, additive, cites concrete external evidence for existing hook posture
**Status:** PENDING — awaiting triage in PR review

---

## 4. Register "Skills from MCP servers" GA (2026-12-18) in setup-harness references

**Source:** [Claude Code 2.1.353 changelog, 2026-12-18](https://code.claude.com/docs/en/changelog) — "Skills from MCP servers became generally available."

**Why this matters:** Until Dec 18, skills were distributed via filesystem (the harness's symlink-to-`~/.claude/skills/` path) or via plugin marketplaces. MCP-server-hosted skills are now a GA third surface — an MCP server can advertise skills to a Claude Code session, and they load without filesystem access. The Aug 2026 Claude Code startups guide ([claude-code-guide-for-startups](https://claude.com/blog/claude-code-guide-for-startups)) names a **company plugin marketplace** as the canonical team-wide skill-distribution mechanism, which is the shape this GA now unlocks for MCP shops.

The harness is solo today (`.harness-profile: team.size: solo` per `anthropic-reviews/README.md:10`), so this surface is not an active ask. It is worth registering in `setup-harness` references as a known distribution path should the maintainership expand.

**Why defer, not apply:** Adding an MCP distribution story is a substantive change — it would duplicate the symlink-to-`~/.claude/skills/` installation for every skill and introduce a second shape the setup-harness skill has to reason about. Defer until (a) the maintainership expands past solo, or (b) a specific consumer project wants to install harness skills over MCP rather than filesystem.

**Concrete changes (when applied):** A paragraph in `skills/setup-harness/SKILL.md` noting the three distribution surfaces (filesystem symlink, plugin marketplace, MCP server) with a one-line "harness currently uses filesystem symlink; see <spec> for MCP alternative."

**Verify before applying:**

```bash
grep -n "mcp.*skill\|skills from mcp\|server-hosted skill" skills/setup-harness/SKILL.md
```

If still zero, and the maintainership has expanded, the change is still needed. Also fetch `code.claude.com/docs/en/changelog` and confirm "Skills from MCP servers" is still listed as GA (hasn't been pulled or renamed).

**Recommended verdict:** defer until MCP-skill distribution becomes a real ask
**Status:** PENDING — awaiting triage in PR review

---

## 5. Bookkeeping: Agent Skills donated to the Agentic AI Foundation (2026-10-22)

**Source:** [Donating Agent Skills to the Agentic AI Foundation — Anthropic News, 2026-10-22](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)

**Why not actionable today:** Anthropic transferred the Agent Skills brand (name, logo, GitHub org, agentskills.io domain) to the Linux Foundation's Agentic AI Foundation. The announcement explicitly states **no change to the SKILL.md format** today. Planned future work: versioned releases, a formal proposal process for spec changes, security guidance for skill authors. All 24 harness skills (per `find skills -name 'SKILL.md' | wc -l`) are already SKILL.md-shaped, so no file edits are warranted now.

Worth tracking because: when AAIF ships its first versioned SKILL.md spec release, the harness will need a compatibility pass. The anthropic-reviews tracker is the right durable home for that pointer.

**Why `reject`, not `defer`:** `defer` implies a concrete change waiting on a trigger. Here there is no concrete change — only a governance handoff. The tracker row suffices.

**Verify before applying:**

```bash
find skills -name SKILL.md | wc -l    # expect >20
grep -rn "agentskills.io\|Agentic AI Foundation\|AAIF" skills/ 2>/dev/null
```

Current state: 24 SKILL.md files; zero references to AAIF. When AAIF publishes a spec version, re-evaluate.

**Recommended verdict:** reject — bookkeeping only; no SKILL.md format change
**Status:** PENDING — awaiting triage in PR review

---

## 6. Audit `/eval-builder` (Claude Code 2.1.347 beta, 2026-12-14) against the harness's `skill-creator` eval tooling

**Source:** [Claude Code 2.1.347 changelog, 2026-12-14](https://code.claude.com/docs/en/changelog) — "Added `/eval-builder` (beta)…"

**Why it's interesting but not urgent:** The harness's `skill-creator` skill already ships an eval surface — `skills/skill-creator/references/schemas.md:6` documents `evals.json` with eval prompts + assertions, and `skills/skill-creator/agents/comparator.md` ships a blind-comparator agent for A/B grading. Anthropic's new `/eval-builder` is a Claude-Code-first-party way to build eval suites, likely with better tooling (fixtures, replay, confidence intervals). The two surfaces overlap but are not interchangeable:

- `skill-creator`'s evals are **skill-scoped** — they live inside the skill directory and travel with the skill when it's symlinked out.
- `/eval-builder` is likely a **session-scoped** or workspace-scoped surface (per the beta framing in the changelog).

**Why defer:** Beta, no API stability guarantee, and the harness's existing eval surface is functional. Revisit when `/eval-builder` GAs — at that point, do one concrete comparison: can the harness drop its hand-rolled `comparator.md` agent in favor of `/eval-builder`? If the schemas align (prompts + assertions + grader rubric), yes; if not, document the difference.

scope: speculative — no evidence `skill-creator`'s eval surface is a pain point today; this is "eyes open" scanning for future consolidation.

**Verify before applying:**

```bash
grep -n "eval-builder\|/eval-builder" skills/skill-creator/*.md 2>/dev/null
```

Returns zero today. When `/eval-builder` GAs (track via `code.claude.com/docs/en/changelog` for the "removed beta" entry), re-evaluate.

**Recommended verdict:** defer until Claude Code's `/eval-builder` exits beta
**Status:** PENDING — awaiting triage in PR review

---

## Window summary

Six §s out of ~140+ posts spanning seven months of Anthropic output. **§1 (apply)** is the one concrete change worth shipping this run — a two-line edit to `.harness-profile` plus a handful of stale example-string updates in `skills/project-init/SKILL.md`. **§3 (apply)** is the only other `apply` verdict: two bullets added to `AGENTS.md ## What to avoid`, no code change. **§2 (spec)** is the most-substantive deferral — the agent-memory post's index-file budget and task-specific-consolidation findings deserve a design pass against the current `AGENTS.md ## Memory` protocol but are not drop-in. **§4** and **§6** defer on MCP-skill distribution and `/eval-builder` respectively — both await a real forcing function. **§5** is pure bookkeeping on the AAIF governance handoff.

Highest-leverage suggestion to ship first: **§1** (the model-pin refresh). Followed by **§3** (the two containment bullets). Everything else parks.

The ~140+ posts outside the window summary above are tracked as `skipped` in `reviewed-posts.md` with per-row reasons — most are IPO/funding/policy announcements, enterprise-GTM customer stories, or Claude Code bug-fix-only changelog rows that don't carry a harness-surface change.
