---
name: grill-me
description: >
  Design alignment interview. Interview the user relentlessly about a plan or
  design until shared understanding is reached, then write SPEC.md for the
  implementation stage. Use when the user says "grill me", "stress-test my
  plan", "stress-test my design", "write a spec", "help me spec this out",
  "plan this feature with me", "help me think through this design", asks for
  a design interview, or describes a feature they intend to build before any
  code exists — even if they don't name this skill. For scope framing of a
  genuinely large plan, read plan-ceo-review first. For "is X the right
  technology", use arch-validator instead.
---

# Grill Me

Interview the user relentlessly about the plan until a shared understanding is
reached, then capture that understanding as SPEC.md. The session is not done
until SPEC.md exists.

## Before the first question

- Read TODOS.md at the repo root if it exists. Open items deferred by previous
  feature-review sessions are candidate topics — raise the relevant ones.
  While there, prune: check off items this session will resolve, and propose
  deleting items that are done or obsolete (confirm with the user before
  deleting). If nobody prunes, it grows forever and the signal drowns — this
  inline prune is the incremental pass; for a full, evidence-backed clean of
  SPEC.md, TODOS.md, and CONTEXT.md together, read ../clear-gc/SKILL.md.
- Read CONTEXT.md at the repo root if it exists. Use its canonical vocabulary
  from the first question onward.

## The interview

- Walk each branch of the decision tree, resolving dependencies between
  decisions one by one. Do not skip a branch because it seems settled — probe
  it once, then move on.
- Ask ONE question at a time and wait for the answer. Multiple questions at
  once are bewildering.
- With every question, provide a recommended answer and the reason for it.
- Facts vs. decisions: if a fact can be found in the codebase or environment
  (file layout, existing behavior, current conventions), look it up rather
  than asking. Decisions belong to the user — put each one to them and wait.
- Do not act on the plan until the user confirms shared understanding.

## Domain modeling as you go

- Challenge terms that conflict with CONTEXT.md: "Your glossary defines
  'cancellation' as X, but you seem to mean Y — which is it?"
- Sharpen fuzzy or overloaded language into one canonical term per concept.
- Stress-test relationships with concrete edge-case scenarios that force the
  user to be precise about boundaries between concepts.
- Cross-reference the user's claims with the code. Surface contradictions
  immediately instead of letting them reach SPEC.md.
- Update CONTEXT.md inline the moment a term is resolved — do not batch.
  Use the format in ./CONTEXT-FORMAT.md. CONTEXT.md is a glossary ONLY:
  never a spec, a scratch pad, or a home for implementation decisions.
- Offer an ADR (in docs/adr/, format in ./ADR-FORMAT.md) sparingly — only
  when a decision is hard to reverse AND surprising without context AND the
  result of a real trade-off. If any of the three is missing, skip it.

## Handoffs during the session

- If a branch turns into a technology or stack choice, read
  ../arch-validator/SKILL.md and run its process, then fold the verdict back
  into the interview (its summary belongs in SPEC.md).
- If the converging design introduces a new component, a custom algorithm,
  or a bespoke subsystem, read ../sanity-check/SKILL.md and run its check
  before writing SPEC.md — flattening complexity here is cheaper than after
  code-implementer builds it. A KEEP verdict gets recorded in SPEC.md under
  the decision it justifies.

## Exit: write SPEC.md

When every branch is resolved and the user confirms shared understanding:

1. Write SPEC.md at the repo root containing: the problem statement, each
   decision made with a one-line rationale, and the explicitly deferred
   questions.
2. Mirror the deferred questions into TODOS.md at the repo root (append;
   create it if missing).
3. Tell the user SPEC.md is ready and that code-implementer picks it up from
   there.

## Proportionality

For a small, well-understood change, compress everything above: a handful of
questions and a short SPEC.md is fine. The exit artifact matters more than
the length of the grilling.
