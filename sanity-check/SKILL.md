---
name: sanity-check
description: >
  Problem-solution fit check: decide whether a proposed or built solution is
  more complex than its problem requires, by walking simpler and more
  standard candidates and judging what each one loses against the real
  requirements. Invoke when the user asks "is this over-engineered", "is
  there a simpler way", "are we overcomplicating this", "do we really need
  this component", "sanity-check this approach/design/solution", or when a
  design or diff introduces custom machinery for an already-solved problem —
  even if they don't name this skill. Requirements stay FIXED here: cutting
  scope or requirements is plan-ceo-review, choosing between peer
  technologies is arch-validator, code-level style/smells is clean-code,
  correctness against SPEC.md is feature-review. Typically run from grill-me
  before SPEC.md is written, and from feature-review's solution-fit
  dimension.
---

# Sanity Check

Both engineers and LLMs drift toward complexity: custom machinery is more
fun to design than a lookup table, and every round of a design session adds
parts. This skill is the counterweight — and its OWN failure mode cuts both
ways. Waving through unearned complexity is a miss; so is pushing a
simplification that quietly loses what the project actually needs. The
output is one verdict, tied to requirements, delivered once.

## What stays fixed

- **Requirements are inputs, not variables.** If the best simplification
  only works by dropping a requirement, that is a scope question — name it
  and route it to plan-ceo-review or the next grill-me session instead of
  pursuing it here.
- **Settled decisions are constraints.** ADRs in docs/adr/ and
  arch-validator verdicts in SPEC.md are not up for relitigation. Search for
  simplicity within them; if a candidate conflicts with one, mark it
  "blocked by ADR-N / SPEC decision" once and move on.

## Phase 1 — Pin the problem

**Goal**: a problem statement that does not presuppose the solution.

- Restate the problem WITHOUT the solution's vocabulary. "We need a plugin
  architecture" is a solution; "two report formats must not drift apart" is
  a problem. If the problem cannot be stated without the solution's nouns,
  that is itself the first finding.
- Collect the binding requirements any solution must meet — accuracy bar,
  latency, scale, correctness invariant, operational constraint. Sources in
  order: SPEC.md at the repo root, CLAUDE.md, the user. A requirement with
  no source gets asked about, never assumed.
- **Gate 1**: present the restatement and the requirement list in one short
  message; the user confirms or corrects before any candidate is judged.

## Phase 2 — The ladder

Lay out candidate solutions from dumbest upward, ending at the proposal:

1. Hardcode it — lookup table, config constant, manual step
2. One standard-library construct or textbook algorithm
3. Reuse of something the project already runs (often the real winner)
4. An off-the-shelf library or tool (new dependency)
5. The proposed or built custom solution

Rules:

- Rank by TOTAL cost — build + understand + operate — not lines of code. A
  framework pulled in to avoid 30 lines sits HIGHER on the ladder, not
  lower.
- "More standard" is its own axis: at the same rung, prefer the boring,
  conventional variant. Well-trodden means documented failure modes and
  debuggable by whoever comes next.
- Skip rungs that genuinely don't apply, with a few words on why.

## Phase 3 — The loss check

This gate keeps the skill honest in both directions. For each candidate
below the proposal:

- Name what it LOSES versus the proposal — accuracy, capability, headroom,
  operability. Be specific. A candidate that "loses nothing" is suspect:
  either look harder, or ask why the proposal exists at all.
- Judge each loss against a named Phase 1 requirement:
  **acceptable** / **violates requirement #N** / **unknown**.
- **Unknown is a real answer.** When a loss is empirical — "would the dumb
  baseline clear the accuracy bar?" — do not guess in either direction.
  That candidate's verdict becomes an experiment, not an opinion.

Complexity is EARNED when a simpler rung demonstrably fails a requirement,
when the simple version was already tried and failed (git history, TODOS.md,
a benchmark, an ADR), or when the loss lands on the project's core value
rather than its periphery. When that is the case, say so plainly — "KEEP,
earned by requirement #2" is a successful outcome, not a failed hunt. Do
not manufacture findings.

## Phase 4 — Verdict

```
## Sanity Check: <topic>

Problem (solution-free): <one or two lines>
Binding requirements:
1. ...  (source: SPEC.md | CLAUDE.md | confirmed with user)
Proposed/built solution: <one line>

| Rung | Candidate | Loses vs proposal | Acceptable? |
|---|---|---|---|

### Verdict: SIMPLIFY to <candidate> | KEEP | TEST FIRST
Why: <2-3 sentences tied to requirements, not taste>
Flips if: <the condition under which this verdict changes>
```

- **SIMPLIFY** — the lowest rung whose losses are all acceptable, named
  concretely enough to hand to a design session.
- **KEEP** — complexity earned; name the requirement that earns it.
- **TEST FIRST** — the verdict hinges on an unknown loss; name the cheapest
  experiment that settles it (a baseline run, a 20-line spike, one
  benchmark against real data).

Deliver the verdict once. The user decides. If they keep the complex
version against a SIMPLIFY verdict, record it and move on — no re-pushing
later in the session.

## After the verdict — persistence and handoffs

- **KEEP**, and SPEC.md covers the decision → append one line under that
  decision: `sanity-check <date>: complexity earned by <requirement>;
  revisit if <flip condition>` — so the next session doesn't re-litigate.
- **SIMPLIFY**, accepted → do NOT redesign here. Route to a grill-me
  session (../grill-me/SKILL.md) to develop the simpler approach and update
  SPEC.md. If the complex version is already built, the rework lands
  through feature-review's improvement plan and TODOS.md.
- **TEST FIRST** → append the experiment to TODOS.md at the repo root
  (create it if missing), with the decision it unblocks:

  ```
  ## From sanity-check of <topic>, <date>
  - [ ] <experiment> — settles whether <candidate> meets requirement #N
  ```

- The ladder comparison turns into "which of these peer tools" —
  ../arch-validator/SKILL.md owns that question.
- The tempting simplification requires dropping a requirement — scope
  question: ../plan-ceo-review/SKILL.md for large plans, otherwise raise it
  in the next grill-me session.

## Proportionality

For a quick "is X overkill for Y?", compress everything above into one
message: the problem in one line, the strongest simpler candidate with its
loss named and judged, the verdict. Reserve the full ladder for a new
component, a bespoke subsystem, or anything hard to reverse.

## What this skill does NOT do

- Redesign or write code — grill-me and code-implementer own that.
- Cut scope or requirements — plan-ceo-review's modes own that.
- Compare peer technologies — arch-validator.
- Audit style and smells — clean-code; its "reinventing the wheel" check is
  code-level, this skill is solution-level.
- Repeat itself — one verdict per topic per session.
