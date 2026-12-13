# Anthropic post review — 2026-12-13

First routine run since 2026-05-10 (a seven-month gap; this routine was paused). Scope capped at 15 posts per the routine spec; priorities skew toward the Dec 8–10 Code w/ Claude 2026 batch and the three Opus/Haiku/Fable model releases that span Sep–Nov.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Cite "Unhobbling agent harnesses" (Lance Martin, 2026-12-08) in README's "Why Not Superpowers" evidence list | apply | Fourth first-party source confirming the harness's lean-system-prompt philosophy; "Claude Code removed >80% of its system prompt with no eval loss" is the strongest quotable datapoint yet. |
| 2 | Refresh model pins: move `.harness-profile` + README off `claude-opus-4-7` to current Opus-tier model (Opus 5.5, 2026-09-22), re-evaluate `sonnet-4-6` fallback against Haiku 5.5 (2026-10-07) | spec | Multi-file change touching `.harness-profile`, README, orchestrator agent, every doc that mentions "Opus 4.7"; needs a design pass to decide fallback tier and whether README copy still reads sensibly on a 5.x base. |
| 3 | Cite "The components of agent memory" (2026-11-06) in AGENTS.md §Memory — specifically the first-party confirmation that Claude Code's MEMORY.md loader caps at 200 lines / 25 KB | apply | One-line citation strengthens the existing `AGENTS.md §Memory` + README prompt-caching story with first-party numbers; costs nothing. |

---

## 1. Cite "Unhobbling agent harnesses" in README's "Why Not Superpowers" evidence list

**Source:** [Unhobbling agent harnesses](https://claude.com/blog/unhobbling-agent-harnesses) (Lance Martin, 2026-12-08, Claude Platform / Claude Code tag). Companion commands shipped: `/harness-audit` and `/prompt-audit` live in the Anthropic-maintained `claude-api` skill (visible in this repo's available-skills listing).

**What the post says, in two lines:**
- *"Every component in a harness encodes an assumption about what the model can't do on its own"* — and those assumptions go stale as models improve. The README already quotes this from the 2026 harness-design post; the Dec 8 post operationalizes it with audit tooling.
- First-party datapoint worth stealing: **Claude Code removed >80% of its system prompt (including many fixed rules) with no measurable loss on coding evaluations for Opus 5 and Fable 5**. Per the InfoQ write-up of the post, instruction boosters like `IMPORTANT`/`CRITICAL` raised cost ~11% on a support-desk benchmark, and an unnecessary verification step raised cost ~23% with no accuracy gain.

**Why this helps the harness:** The README's "Why Not Superpowers / Heavy Skill Systems?" section (README.md:21–38) is the harness's methodology manifesto. It currently cites the April 23 postmortem, the harness-design engineering post, Claude Security as vendor-territory absorption, and GitHub issues #23936 / #28158 / #190. Adding the Dec 8 post makes four first-party Anthropic sources confirming the same conclusion — and it's the most recent, so it answers "has this guidance been superseded?" for anyone reading the README in 2027.

**Concrete diff (README.md, inside the existing bulleted evidence list ending at line 32):**
```diff
 - **Vendor primitives keep absorbing harness territory**: Claude Code now ships a built-in `/security-review` slash command, and Anthropic launched [Claude Security in public beta on 2026-04-30](https://claude.com/blog/claude-security-public-beta) with full-codebase vulnerability scanning + patch generation on Opus 4.7. A custom security-review skill would have been a reasonable addition to this harness six months ago; today it's redundant with first-party tooling. The pattern repeats — keep the harness lean so vendor releases don't deprecate it.
+- **Anthropic's own "unhobbling" playbook**: In [Unhobbling agent harnesses (2026-12-08)](https://claude.com/blog/unhobbling-agent-harnesses) Anthropic reports that Claude Code removed more than 80% of its own system prompt — including many fixed rules — with no measurable loss on coding evaluations for Opus 5 and Fable 5. The post ships `/harness-audit` and `/prompt-audit` in the user-level `claude-api` skill so maintainers can find and remove the same stale structure in their own harnesses. Fourth first-party source confirming this harness's philosophy.
```

No companion change to `AGENTS.md §"What to avoid"` is needed (the prompt-caching guardrail already captures the related instruction — don't add instructions). Optional follow-up for the maintainer: when `/harness-audit` matures past preview, run it against this repo's `skills/_shared/`, `skills/run-wave/SKILL.md`, and `.claude/agents/*.md`. The audit grep this file sets up (below) tells you when the harness's own IMPORTANT/CRITICAL/MUST density has drifted.

**Expected payoff:** ~60-word README addition that strengthens the manifesto's evidence trail with the single strongest Anthropic quote yet, dated 7 months newer than the next most recent source.

**Verify before applying:** Re-fetch `https://claude.com/blog/unhobbling-agent-harnesses` and confirm (a) the >80% system-prompt-reduction claim is still in the post body unchanged, (b) `/harness-audit` and `/prompt-audit` are still shipped by the `claude-api` skill (grep this session's `ListSkills` output for the `claude-api` skill or check `platform.claude.com/docs` for the current command names). Also `grep -c 'IMPORTANT\|CRITICAL' skills/**/SKILL.md .claude/agents/*.md` — if the count has drifted up since 2026-12-13 (baseline: 4 in 2 SKILL.md files, zero in agents), that's a cue to apply `/harness-audit` before citing it externally.

**Recommended verdict:** apply — low risk, strengthens an existing section, no file structure change.
**Status:** PENDING — awaiting triage in PR review

---

## 2. Refresh model pins — move harness off `claude-opus-4-7` to the current Opus-tier model, re-evaluate fallback

**Sources:**
- [Introducing Claude Opus 5.5](https://www.anthropic.com/news/claude-opus-5-5) (2026-09-22)
- [Introducing Claude Haiku 5.5](https://www.anthropic.com/news/claude-haiku-5-5) (2026-10-07)
- [Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/news/claude-fable-and-mythos-5-2) (2026-11-09)

**Current state (verified 2026-12-13):**
- `.harness-profile:30` → `primary: claude-opus-4-7`
- `.harness-profile:31` → `fallback: claude-sonnet-4-6`
- README.md:3 → *"designed for Opus 4.7's native capabilities"*
- README.md:10, 25, 852, 891 → all reference `Opus 4.7` specifically
- `.claude/agents/orchestrator.md` → references `Opus 4.7` in its routing rules (see grep output in repo audit below)
- `docs/specs/2026-04-19-harness-model-pin-and-effort-routing.md` → the spec that established the pin in Wave 1

This harness has a documented model pin (Wave 1). Model identity has moved on since: Opus 5.5 is the current tier, Haiku 5.5 exists, and this session itself is configured for `claude-opus-4-7` with declared fallback to `claude-opus-5-5[1m]` and `claude-opus-5[1m]`.

**Why this is `spec`, not `apply`:**
- The copy currently says *"designed for Opus 4.7's native capabilities"*. Opus 5.5 has different strengths and failure modes — the README's methodology claims (*"Opus 4.7 plans carefully, sustains long tasks, debugs effectively, and follows instructions literally at low effort — so terse rubric items work as written"*) are a 4.7-specific empirical claim, not a timeless truth. Re-pinning without re-validating risks publishing stale methodology.
- The fallback choice affects the orchestrator's cost/latency profile. Before Wave 1, fallback was Sonnet 4.6. Haiku 5.5 is cheaper and faster; Sonnet 5.5 (if it exists) is likely a better quality floor. This needs a measured decision, not a guess.
- Grep says ~20 files reference "Opus 4.7" (README, waves, specs, past anthropic-reviews, orchestrator agent). A single find-and-replace is a bad idea in the anthropic-reviews archive (those are historical snapshots) and in the wave docs (same). The spec needs to say what's rewritten vs. what's left alone as history.

**Suggested spec outline** (for `/spec-planner` to expand):
1. Confirm current production Opus-tier model id and marketing name from `https://docs.claude.com/en/docs/about-claude/models/overview` (fetched at spec time, not from memory).
2. Decide fallback: `sonnet-5-5` vs. `haiku-5-5` vs. keep `sonnet-4-6`. Criterion: orchestrator subagent dispatches should degrade quality less than ~1 tier.
3. Decide whether README's "designed for Opus 4.7's native capabilities" claim survives verbatim on 5.5, or whether the whole opening paragraph needs re-phrasing to be tier-agnostic (*"designed for the current frontier Opus tier's native capabilities"*).
4. Scope the edit set:
   - **Must change**: `.harness-profile`, README.md, `.claude/agents/orchestrator.md`, `skills/project-init/SKILL.md`, `skills/apply-anthropic-reviews/SKILL.md`.
   - **Do not touch**: `docs/specs/2026-04-19-harness-model-pin-and-effort-routing.md` (historical), `docs/waves/wave*.md` (historical), `anthropic-reviews/2026-04-*` and `2026-05-*` (historical).
5. Verify the `.harness-profile` `effort_default: xhigh` derivation (stakes.level:medium → xhigh, tied to the April 23 postmortem) still applies on 5.5 — the postmortem was specifically about 4.7 defaults.

**Expected payoff:** The harness stops advertising a two-generation-old model in its tagline, orchestrator routing picks up 5.5's better cost/latency where it matters, and the "Opus 4.7-specific" claims in the README get either re-validated or softened to tier-agnostic. Pure maintenance.

**Verify before applying (before kicking off the spec):**
```
cat .harness-profile | grep -E 'primary:|fallback:'
grep -nE 'Opus 4\.7|opus-4-7' README.md .claude/agents/orchestrator.md
# confirm current model id at fetch time (do not trust memory):
WebFetch https://docs.claude.com/en/docs/about-claude/models/overview
```
If any of those files have already been refreshed (e.g. a previous session already landed the migration), drop this §.

**Recommended verdict:** spec — multi-file, methodology-adjacent, needs a validation pass before edits.
**Status:** PENDING — awaiting triage in PR review

---

## 3. Cite "The components of agent memory" in AGENTS.md §Memory

**Source:** [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (2026-11-06, Research tag; also referenced from the Engineering hub).

**What's reusable for this harness:** Most of the post describes memory primitives available only inside Managed Agents (dreaming, shared-store wikis, memory representations, offline correction). Those remain `deferred` here, same as the 2026-04-19 §2 Managed Agents deferral. **However, one sentence applies verbatim to Claude Code**: Anthropic states that Claude Code's auto-memory keeps its injected layer small by loading only the first **200 lines or 25 KB of `MEMORY.md`**, which acts as an index. The post also notes that longer instruction files reduce how reliably the model follows them.

**Why this helps the harness:** `AGENTS.md §Memory` currently prescribes `~/.claude/memory/USER.md` at ≤1KB and documents per-cwd auto-memory at `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md`, plus the manual promotion rule in `CLAUDE.md` (claude-harness override). The "200 lines / 25 KB index-only" number is a first-party upper bound that validates both the ≤1KB USER.md ceiling and the manual-promotion-to-small-files convention. Documenting the empirical cap in AGENTS.md gives a future reader a reason not to balloon these files.

**Concrete diff (AGENTS.md §Memory, after the existing bullet listing `~/.claude/memory/USER.md`):**
```diff
 - `~/.claude/memory/USER.md` — operator profile, ≤1KB, human-written only.
+
+> Per [The components of agent memory (2026-11-06)](https://www.anthropic.com/research/components-of-agent-memory), Claude Code's auto-memory loads only the first **200 lines or 25 KB** of a `MEMORY.md` file; the rest acts as a linked store. Treat that as the hard upper bound for any file that gets injected at session start. The ≤1KB USER.md cap and the per-cwd manual-promotion convention are the harness's version of the same discipline.
```

**Expected payoff:** One-paragraph citation. Doesn't change any code or hook. Hardens the "small injected layer" rule with a first-party bound the next reader can cite back.

**Verify before applying:**
```
WebFetch https://www.anthropic.com/research/components-of-agent-memory
# Confirm the "200 lines or 25 KB" claim is still in the post body, and that the claim is still attributed to Claude Code (not Managed Agents or Cowork).
grep -nE 'MEMORY\.md|200 lines|25 ?KB' AGENTS.md CLAUDE.md
# If AGENTS.md or CLAUDE.md already cite those numbers, the suggestion is redundant.
```

**Recommended verdict:** apply — one-paragraph citation, low risk, strengthens an existing convention.
**Status:** PENDING — awaiting triage in PR review

---

## Skipped posts (tracker also updated)

The following posts were reviewed and left out of this suggestions file; one-line reasons live in the tracker row:

- **2026-12-08** · *Our PRs doubled every 45 days. Here's how code review kept up.* — solo-harness scope, no reviewer gating workflow. Related to 2026-05-10 §1 (ultrareview positioning), no fresh action.
- **2026-12-09** · *Keep agents working while they wait for tools (async tools GA)* — Messages API / Managed Agents feature requiring Opus 4.8+; no Claude Code CLI surface this harness could invoke.
- **2026-12-08** · *Workload Authorization Grant* — enterprise multi-agent auth standard; solo harness has no multi-agent authz surface.
- **2026-12-09** · *The political economy of multi-agent governance* — research piece on groups-of-agents failure modes; no harness surface.
- **2026-12-10** · *Updates to alignment and AI R&D risk assessments (Aug 2026 Risk Report)* — frontier-safety update; no harness surface.
- **2026-11-25** · *Migrating our Messages API to Rust* — internal infra post; no harness surface.
- **2026-11-13** · *Building strong safety evaluations* — alignment research; no harness surface.
- **2026-11-09** · *Fable 5.2 and Mythos 5.2 release* — Mythos stays gated (same reason as prior skips); Fable's routing role rolls into §2 above rather than standing alone.
- **2026-10-28** · *AI for Science expands to foundations and research institutions* — philanthropic / grant programs; no harness surface.
- **2026-10-13** · *Redesigning source control at Anthropic* — internal VCS migration; no external developer-facing surface.
- **2026-05-25** · *How we contain Claude across products* — already represented by the 2026-05-08 §1 Auto Mode entry (same containment theme, more harness-relevant source).
- **2026-12-08** · *Claude Tag is now generally available in Slack* — Slack-channel agent product; no Claude Code harness surface.

IPO-closing / financial / infrastructure posts (Nov 18, Nov 20, Oct 26, Oct 18, Oct 2, Oct 8, Oct 12 Distillation defenses) are not listed individually — same category as prior skipped Amazon/Google compute-deal rows.

