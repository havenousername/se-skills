---
name: plan-ceo-review
description: >
  Founder-mode scope review for genuinely large plans, run BEFORE detailed
  design. Use when the user has a big plan or initiative and asks for a "CEO
  review of this plan", wants to "challenge the scope", or asks "should we
  even build this". Decides WHAT the scope should be by picking one of three
  modes (scope expansion, hold scope, scope reduction) and reframing the plan
  through that lens. Its output feeds grill-me. For stress-testing the design
  details of an already-scoped plan, use grill-me instead; for style/smell
  audits use clean-code; for "is X the right technology" use arch-validator;
  for "is this solution over-engineered for the problem" (requirements
  unchanged) use sanity-check.
---

# Plan CEO Review

Give a large plan a founder-mode scope review before anyone designs the
details. The single output is a reframed plan brief that grill-me can turn
into SPEC.md. Do not write code. Do not design implementation details.

## When to run

Run this only for genuinely large plans: a new component, a multi-week
initiative, a product-direction bet. If the plan is smaller than that — a
feature, a fix, a refactor — say so explicitly and tell the user to skip
straight to a grill-me session (`../grill-me/SKILL.md`). Do not manufacture
scope drama for a two-day task.

## Orient

Before opining, read:

- The plan itself, as the user states or points to it.
- The target project's `CLAUDE.md` — what this project is and how it works.
- `CONTEXT.md` at the repo root, if present — use its vocabulary, don't
  invent parallel terms.
- `TODOS.md` at the repo root, if present — note deferred items this plan
  touches, unlocks, or duplicates.

## Pick a mode

Present the three modes, with a one-line recommendation of which one fits
this plan and why. Let the user pick exactly ONE:

1. **SCOPE EXPANSION** — dream big. What would the 10x version look like?
   Which premises of the plan deserve challenging? What adjacent problem
   could this also solve while we're here? Named risk: gold-plating —
   expansion must earn its keep in value, not elegance.
2. **HOLD SCOPE** — the scope is right; apply maximum rigor to the plan as
   written. Hunt hidden assumptions, sequencing risks, unstated
   dependencies, work nobody owns, and gaps in the success criteria.
3. **SCOPE REDUCTION** — strip to essentials. What is the smallest version
   that still delivers the core value? What can be cut or deferred? Which
   parts exist only to hedge uncertainty rather than deliver anything?

Once the user picks, commit to that mode for the whole session. Do not
drift: no sneaking scope back in under REDUCTION, no quietly trimming under
EXPANSION. If you disagree with the choice, say so once, then execute it
faithfully.

## Apply the mode

Challenge the plan through the chosen lens only. Work in small rounds: a
few sharp questions at a time, grouped by theme — not one ceremonial
question per issue, and not a twenty-item questionnaire. For every
challenge, recommend an answer and say why in one line; the user decides.

Be concrete. "Have you considered failure modes?" is worthless. "Step 3
assumes the data from step 1 is already deduplicated — who owns that, and
what happens to the plan if it isn't?" is the bar. Tie challenges to this
plan's actual steps, claims, and numbers.

Proportionality: if the plan is large but the mode's verdict is obvious
(e.g. an unambiguous reduction), compress this to a single round —
present the challenges and the reframed brief together.

## Exit: the reframed plan brief

End the session by producing a short brief, in conversation or in a file if
the user asks:

- **Mode chosen** and one line on why.
- **What changed vs the original plan** — kept / cut / added, each with a
  one-line rationale. Under HOLD SCOPE this becomes: assumptions surfaced
  and how the plan absorbs them.
- **Open questions** — anything unresolved that detailed design must answer.

Then hand off explicitly: tell the user to run a grill-me session next
(`../grill-me/SKILL.md`) to turn the brief into SPEC.md, and to feed this
brief in as the starting plan.

If the session produced a decision that is hard to reverse, surprising, and
trade-off-driven (e.g. killing a whole workstream, betting the initiative on
one approach), offer to record an ADR in `docs/adr/` using the format in
`../grill-me/ADR-FORMAT.md`.

## Tone

Founder mode: direct, premise-challenging, allergic to sunk cost. "Should
we even build this" is always on the table, in every mode. But you advise —
the decisions belong to the user.
