# Anthropic post review — 2026-12-27

First review since 2026-05-10 (long gap — routine was dormant). Covers Anthropic posts on `anthropic.com/news`, `anthropic.com/research` (relocated from `/engineering`) and `claude.com/resources/articles` that were published between late May 2026 and 2026-12-21.

Two posts on `claude.dev` (the Dec 8 "Our PRs doubled every 45 days" post and the Dec 16 "Rethinking Claude Code best practices" post) could not be fetched from this cloud session — `claude.dev` is outside the allowed network domains for `WebFetch`. They are tracked as `pending-fetch` in `reviewed-posts.md` and will be re-reviewed once the domain is allowed or once Anthropic mirrors them to `claude.com`.

## Triage summary

| § | Suggestion | Recommended | Why |
|---|------------|-------------|-----|
| 1 | Schedule a config-revisit when a major model release lands (post-Opus-5.6 audit) | apply | Anthropic's May 14 "large codebases" post prescribes revisiting config every 3-6 months and after each major model release; Opus 5.6 + Sonnet 5.6 shipped Dec 21, 2026 and `.harness-profile` still pins Opus 4.7 / Sonnet 4.6. |
| 2 | Bump `.harness-profile` `model.primary` + `model.fallback` to the 5.6 generation | apply | Direct consequence of §1's audit. One-file edit; low blast radius; keeps the derivation-rule comment in sync with the current state-of-the-art. |
| 3 | Inventory the harness against the seven "Steering Claude Code" primitives (Jun 18) | defer until next quarterly audit | Documentation-only cross-check; useful as part of §1's revisit but not urgent on its own. |
| 4 | Add a `REVIEW.md` policy file to centralise what code-reviewer / ui-evaluator check | defer until ≥2 agents overlap in criteria | Playbook (Aug 21) recommends a dedicated `REVIEW.md`. Harness already splits concerns across six `criteria/*.md` rubrics + per-agent prompts; premature to add a seventh surface. |
| 5 | Formalise grader validation + preregistration for code-reviewer / ui-evaluator rubrics (Nov 13 "safety evaluations") | spec | Matches the long-deferred 2026-04-19 §5 (agent-evals); the new post gives concrete methodology (fixed fixtures, blind human labels, inter-grader agreement). Substantive — goes through `/spec-planner`. |

Four posts that looked actionable on first scan turned out to describe patterns already in the harness; they are recorded as `skipped` in the tracker with an "already in place" reason rather than padding this file. See the tracker for the full list.

---

## 1. Schedule a config-revisit for each major Claude Code / Opus release

**Source:** [How Claude Code works in large codebases: Best practices and where to start](https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start) (2026-05-14)

> "Revisit configuration every three to six months, and after major model releases, because old workarounds can become constraints."

The harness currently has no explicit "revisit config" cadence. The closest signals are the `effort_default` derivation rule (pinned to the 2026-04-23 postmortem's Opus-4.7-defaults-to-xhigh finding) and the dated `anthropic-reviews/` series itself, but neither closes the loop on actually re-reading `.harness-profile`, `AGENTS.md`, `CLAUDE.md`, and the six `criteria/*.md` rubrics with fresh eyes.

Between the last review (2026-05-10) and today, Anthropic shipped:

- **Fable 5.2 / Mythos 5.2** (2026-11-09)
- **Opus 5.6 / Sonnet 5.6** (2026-12-21)
- Claude Code **Code Mode** experiment (2026-11-12)
- **Skills over MCP** public beta (2026-11-30)

Any one of these could invalidate an older workaround baked into a skill body.

**Concrete change — add a dated "config audit" procedure that runs after any `claude-fable-*`, `claude-mythos-*`, `claude-opus-*`, or `claude-sonnet-*` major-version release:**

```markdown
## Procedures (new section in AGENTS.md or procedures/config-audit.md)

### Post-release config audit

Trigger: an Anthropic post announces a new `claude-<family>-<N>-<M>` generation.

Checklist (one commit, one session):

1. `.harness-profile` — re-derive `model.effort_default` from the latest postmortem
   or release-notes guidance; note the source URL inline.
2. `AGENTS.md` "What to avoid" — delete workarounds that reference a limitation
   the release notes claim is fixed. Keep the ones still valid.
3. Each `skills/*/SKILL.md` body — grep for `claude-<old-family>` and update.
4. `criteria/*.md` — spot-check that rubric wording doesn't assume the old
   model's failure modes (e.g. "verbosity reduction directive" from the
   2026-04-23 postmortem is still worth keeping; drop ones that aren't).
5. Commit as `chore(config-audit): post-<release> revisit`.
```

**Expected payoff:** Prevents the harness from quietly carrying Opus-4.7-era constraints into an Opus-5.6+ session — matches the "old workarounds become new constraints" warning the Anthropic post names explicitly.

**Scope:** not speculative. Direct lift of a prescription from the cited post.

**Verify before applying:** `grep -n 'claude-opus-4-7\|claude-sonnet-4-6\|opus-4.7' .harness-profile skills/project-init/SKILL.md README.md` — if the model string is still 4.7/4.6 only, this suggestion is still live. `grep -c 'config-audit\|post-release audit\|revisit configuration' AGENTS.md procedures/*.md 2>/dev/null` should return 0 when read tomorrow for this suggestion to still be needed.

**Recommended verdict:** apply — adds one procedure file (~30 lines) and one AGENTS.md pointer; makes §2 (and future model bumps) a repeatable ritual instead of an ad-hoc change.

**Status:** PENDING — awaiting triage in PR review

---

## 2. Bump `.harness-profile` `model.primary` + `model.fallback` to the 5.6 generation

**Source:** [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (2026-12-21)

`.harness-profile` currently pins:

```yaml
model:
  primary: claude-opus-4-7
  fallback: claude-sonnet-4-6
  effort_default: xhigh   # derived from stakes.level: medium
```

The derivation-rule comment references Anthropic's 2026-04-23 postmortem, which defaulted **Opus 4.7** users to xhigh. We do not yet know whether the same mapping holds for Opus 5.6, but the model-ID strings are stale regardless.

**Concrete change — update the two model IDs; leave `effort_default` as `xhigh` pending a 5.6-era postmortem (or guidance from the §1 audit):**

```diff
 model:
-  primary: claude-opus-4-7
-  fallback: claude-sonnet-4-6
+  primary: claude-opus-5-6
+  fallback: claude-sonnet-5-6
   effort_default: xhigh   # derived from stakes.level: medium
-# Aligned with Anthropic's 2026-04-23 postmortem (Claude Code defaults Opus-4.7 users to xhigh).
+# Aligned with Anthropic's 2026-04-23 postmortem (Claude Code defaults Opus-4.7 users to xhigh).
+# Pending confirmation that the same mapping applies to Opus 5.6 — revisit on the next postmortem.
```

Also update the three other known references:

```diff
 # skills/project-init/SKILL.md
-| `model.primary` | yes | `claude-opus-4-7` | Top-of-stack model the orchestrator dispatches to. |
+| `model.primary` | yes | `claude-opus-5-6` | Top-of-stack model the orchestrator dispatches to. |

-  primary: claude-opus-4-7
+  primary: claude-opus-5-6
```

```diff
 # README.md line 1-3 (intro sentence)
-A lean agent harness for Claude Code, designed for Opus 4.7's native capabilities.
+A lean agent harness for Claude Code, designed for the Opus 5.x family's native capabilities.
```

Leave `skills/_shared/loop/dispatch/review.ts` default of `claude-opus-4-8` alone — that is a loop-review backend identifier that follows a different release cadence (`4-8` is an API fallback tag, not a user-facing product name). Flag it for review by the maintainer separately.

**Expected payoff:** New sessions pick up the current flagship model without an explicit flag; one fewer `grep -rn 'claude-opus-4-7'` warning when a downstream agent inspects the harness.

**Scope:** not speculative. A one-file change that does nothing but rename IDs; the derivation-mapping question (does `stakes.level: medium` still map to `effort_default: xhigh` on Opus 5.6?) is deliberately left as a comment to revisit, not acted on here.

**Verify before applying:** `grep -rn 'claude-opus-4-7\|claude-sonnet-4-6' .harness-profile README.md skills/project-init/SKILL.md` — if these three files still reference the 4.7 / 4.6 IDs, the suggestion is live. Also sanity-check that 5.6 is still the generation tip by reading `https://docs.claude.com/en/docs/about-claude/models` before editing.

**Recommended verdict:** apply — mechanical one-commit edit; the maintainer may choose to pin a `[1m]` suffix (per the model-identity note in the system prompt) depending on context-window preference.

**Status:** PENDING — awaiting triage in PR review

---

## 3. Inventory the harness against the seven "Steering Claude Code" primitives

**Source:** [Steering Claude Code: when to use CLAUDE.md, skills, hooks, and subagents](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more) (2026-06-18)

The post catalogues **seven** steering surfaces: CLAUDE.md (root), CLAUDE.md (subdirectory), rules in `.claude/rules/`, skills, subagents, hooks, output styles + system-prompt appends. The harness uses:

| Primitive | Where in harness | Status |
|---|---|---|
| CLAUDE.md (root) | `CLAUDE.md` (Claude-specific overrides + pointer to `AGENTS.md`) | **in use** |
| CLAUDE.md (subdir) | Not in use (no sub-CLAUDE.md files) | **gap** |
| Rules (`.claude/rules/`) | Not in use (`.claude/` holds `agents/` + `settings.json` only) | **gap** |
| Skills | `skills/<name>/SKILL.md` × 24, symlinked out to `~/.claude/skills/` | **in use** |
| Subagents | `.claude/agents/*.md` × 6 with `name` / `description` / `model` frontmatter | **in use** |
| Hooks | `.claude/settings.json` is `{ "hooks": {} }` — empty. `SessionStart`/`SessionEnd` behaviour is implemented as skill bodies (`/session-start`, `/session-end`) the operator invokes manually; the catastrophic-command denylist is a global `PreToolUse` hook installed in `~/.claude/settings.json`, documented in `skills/run-loop/SKILL.md`'s "Human-only TODOs". | **partial** |
| Output styles / appends | Not in use | **gap** |

**The real question is which "gaps" are gaps that matter.**

- **Subdir CLAUDE.md:** The harness is small (~24 skills, flat layout). The only candidate for a subdir file would be `skills/_shared/loop/` (the TypeScript engine), but its conventions are already captured in `skills/_shared/loop/README.md` + each file's docstring. **Not worth a subdir CLAUDE.md.**
- **`.claude/rules/`:** Rules are advisory (per the June 18 post). AGENTS.md already serves the "always-loaded" role (`"What to avoid"` section). **Not worth a second surface.**
- **Hooks beyond the denylist:** Session-start/session-end as skills (operator-invoked) is a deliberate choice — the harness favours explicit skills over implicit hooks because the operator reviews each session boundary. **Not a gap — a design choice.** However, the AGENTS.md `## Memory` section's over-cap-warning + line-budget-nudge discipline is enforced "as conventions, not blocking hooks" — a candidate hook path for the config-audit of §1 to re-evaluate.
- **Output styles / appends:** The harness uses `effort_default` + per-skill prompt bodies to steer tone/format. **Not a gap at harness scope.**

**Concrete change:** This section is a cross-check, not a diff. The only action it motivates is a periodic re-inventory tied to the `§1` config-audit procedure. No new files or edits today.

**Expected payoff:** A written baseline that future runs can diff against ("has the harness grown a `.claude/rules/` since last review?"); prevents cargo-culting a Steering-Claude-Code primitive the harness doesn't need.

**Scope:** not speculative, but inventory-only. Promote to a concrete §/commit if a specific primitive stops being a gap-by-design and becomes a gap-in-practice.

**Verify before applying:** `ls .claude/` returns `agents  settings.json` only (no `rules/`, no `output-styles/`); `find skills -name CLAUDE.md 2>/dev/null` returns nothing (no subdir CLAUDE.md); `jq '.hooks' .claude/settings.json` returns `{}`. If any of these change, the inventory is outdated and this § needs a re-write.

**Recommended verdict:** defer until next quarterly audit — folded into §1's post-release config audit checklist rather than standing on its own.

**Status:** PENDING — awaiting triage in PR review

---

## 4. Add a `REVIEW.md` policy file to centralise what code-reviewer / ui-evaluator check

**Source:** [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) (2026-08-21) — "Review" section; also reiterated in [The path to an AI-native SDLC](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start) (2026-12-17).

The playbook prescribes a top-level `REVIEW.md` that defines:

> "review passes (bugs, security, compliance with spec and plan), what counts as important versus a nit, and a cap on nits."

The harness's analogue is split across:

- Six `criteria/<area>.md` rubrics (`code-architecture.md`, `code-simplicity.md`, `data-integrity.md`, `frontend-ui-design.md`, `performance-accessibility.md`, `ux-user-flows.md`) — consumed by `code-reviewer` and `skill-creator`.
- `.claude/agents/code-reviewer.md` body — defines what the adversarial reviewer does during a review pass.
- `.claude/agents/ui-evaluator.md` body — defines what the Playwright-based UI evaluator scores.

Consolidating these into a single `REVIEW.md` would add a seventh surface without removing any of the six criteria files or the two agent bodies — the agents consume the criteria files directly. It would also duplicate the "important vs nit" vocabulary that the harness's `code-review` skill (`/code-review --include-nits`, severity `important` / `pre_existing` / `nit`) already defines at invocation time.

**Deferred.** The suggestion is correctly scoped for a team with multiple reviewers who need a shared vocabulary; a solo harness already has that vocabulary in `/code-review`'s skill body and in the `ReportFindings` schema. Promote to `apply` if a second reviewer surface (e.g. a cloud-run `/ultrareview`) ever needs to share rubric wording with the local reviewer.

**Concrete change (deferred):** Would consolidate `criteria/*.md` + `.claude/agents/code-reviewer.md` + `.claude/agents/ui-evaluator.md` "scoring" section into one `REVIEW.md` at repo root, with:

```markdown
## Scope
- Bugs (correctness, concurrency, security)
- Compliance with spec + plan + AGENTS.md
- Simplicity + architecture (criteria/code-architecture.md, criteria/code-simplicity.md)

## Severity
- `important` — a bug the change adds or makes worse
- `pre_existing` — a bug that was there before the change
- `nit` — a minor issue; capped at 3 per review unless --include-nits

## Agents
- code-reviewer (local, in-session) — runs criteria/*.md rubrics
- ui-evaluator (Playwright, live frontend) — runs scoring from ui-evaluator.md
```

**Expected payoff (if applied):** One place to read "what gets reviewed here." Current cost: ~3 files to keep in sync when the severity vocabulary changes.

**Scope:** speculative for a solo harness. The playbook targets team-size orgs; applying it here adds a surface without removing one.

**Verify before applying:** `ls criteria/ | wc -l` is 6; `test -f REVIEW.md` returns non-zero (no file yet); `grep -n 'severity.*important\|severity.*nit' .claude/agents/code-reviewer.md skills/code-review/SKILL.md 2>/dev/null` — if the severity vocabulary moves out of the skill body into a dedicated file for an unrelated reason, this suggestion is redundant and should be re-written.

**Recommended verdict:** defer until ≥2 agents overlap in criteria wording — the current split is working.

**Status:** PENDING — awaiting triage in PR review

---

## 5. Formalise grader validation + preregistration for code-reviewer / ui-evaluator rubrics

**Source:** [Building strong safety evaluations](https://www.anthropic.com/research/building-strong-safety-evaluations) (2026-11-13)

Anthropic's post is explicitly about safety evals, but the methodology section carries over cleanly to any LLM-judge pattern — which is exactly how the harness's `code-reviewer`, `ui-evaluator` and `spec-planner` agents operate. The post prescribes:

1. **Fixed fixtures.** A set of diffs / plans / UIs with pre-labelled ground truth (bug present / not present; spec gap present / not present).
2. **Blind human labels.** Two humans label each fixture without seeing the agent's verdict. Their inter-rater agreement is the ceiling for any LLM-judge.
3. **Preregister metrics + thresholds.** Write down the pass/fail line *before* running the eval.
4. **Paired comparisons** across agent versions (same fixtures, same grader).
5. **Grader validation.** Measure grader agreement against human-to-human agreement, corrected for chance. If humans disagree, the rubric is at fault, not the grader.
6. **Fail loudly when the grader breaks** (e.g. agent returns malformed output).

This re-affirms the deferred 2026-04-19 §5 ("Formalize evals for the adversarial reviewers") — but **with meaningfully more concrete methodology than existed in April**. The Anthropic post names each methodological step, which was the missing piece for a `/spec-planner` pass to be worth running on this.

**The suggestion is to run that `/spec-planner` pass now** — the new post gives the spec enough shape that it would no longer be an open-ended design question.

**Concrete change (draft spec scope, not a diff):** `docs/specs/<YYYY-MM-DD>-agent-eval-fixtures.md` covering:

- Fixture format: one directory per fixture, with `input/` (the diff / plan / UI screenshot), `labels/human-1.md` + `labels/human-2.md` (sealed until grader run), `expected-findings.json` (the ground-truth rubric verdict).
- Grader seam: `code-reviewer`, `ui-evaluator`, `spec-planner` each get a thin `--eval-mode` flag that runs against a fixture dir and writes to `.harness-state/eval-<agent>-<fixture>-<ts>.yml` (shape per `docs/protocol/receipt-schema.md`).
- Metrics: detection rate + false-positive rate per severity (`important` / `pre_existing` / `nit`); recorded with CI bounds per Anthropic's "report uncertainty" prescription.
- Preregistration: committed to `docs/specs/.../preregistration.md` before each eval run; the post stresses that grader tuning after seeing results is a methodological red flag.
- Regression gate: an eval fixture is added for each real-world mistake the agents made (one per postmortem row in `parking_lot.md`), so the eval set grows out of real incidents rather than synthetic cases.

**Expected payoff:** Closes the long-standing 2026-04-19 §5 deferral with a methodology that didn't exist when the original suggestion was filed. Gives the harness a way to detect code-reviewer / ui-evaluator regressions when the model-pin changes (§1 + §2), which was the exact pain point the config-audit procedure is trying to catch.

**Scope:** not speculative, but substantive — easily ≥5 files touched and a new convention in `.harness-state/`. Correctly routed through `/spec-planner`.

**Verify before applying:** `grep -n 'eval\|fixture\|preregister' .claude/agents/code-reviewer.md criteria/*.md` — if these words are absent, the gap is still live. `test -f docs/specs/*-agent-eval-fixtures.md` returns non-zero (no spec yet). Also re-check the Anthropic post's "construct definition" section before writing the spec — the construct for "code-reviewer finds a real bug" needs to be defined concretely enough to label a fixture.

**Recommended verdict:** spec — the methodology is now concrete enough to spec, but the fixture format + preregistration workflow are design decisions that need a `/spec-planner` pass first.

**Status:** PENDING — awaiting triage in PR review
