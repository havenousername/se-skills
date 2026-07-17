---
name: code-implementer
description: >
  Build production-grade code from a written spec. Reads SPEC.md at the target
  repo root when present and implements it, with human validation gates
  proportional to the size of the change. Use when the user wants code written:
  a new feature, module, service, or refactor. Not for reviewing existing code
  — correctness-against-spec review is feature-review's job, style/smell audits
  are clean-code's, and "is X the right technology" is arch-validator's.
---

## Router

- If `SPEC.md` exists at the repo root and covers this work: read it, confirm
  your understanding in ONE sentence, and start building.
- If no `SPEC.md` and the task is small with no real design ambiguity: ask at
  most one clarifying question and proceed.
- If there is real design ambiguity: tell the user to run grill-me first
  (read `../grill-me/SKILL.md`) — do not re-derive the alignment inline
  through a wall of questions.

## Proportionality

For small or obvious changes (a bugfix, one function, a config tweak),
compress everything below into a single message: show the diff, note that the
clean-code checks pass, done. Reserve the full gated flow for new modules or
multi-file features.

## Phase 1: Gather Context

- Read the target project's `CLAUDE.md` for stack, conventions, and layout.
- Scan neighboring code in the target area for established patterns: naming,
  error handling, logging, base classes or utilities to reuse.
- If `SPEC.md` carries an appended arch-validator verdict, treat those
  technology decisions as settled — do not relitigate them.

## Phase 2: Draft

Draft with these principles:

- **Idiomatic for the project**: prefer the standard library and the idioms
  the codebase already uses (per `CLAUDE.md` and neighboring code) over novel
  constructs.
- **Small abstractions**: single-purpose functions and classes; no
  over-engineering.
- **Error handling at boundaries only**: catch at system edges (external
  calls, user input); let internal invariants fail loudly.
- **Type hints throughout**; typed models at data boundaries per the
  project's conventions.
- **Project logger and conventions**, not ad-hoc printing.
- **No premature optimization**: clear code first; optimize only when
  profiling shows a bottleneck.

Show the draft in context (file path plus full content) and ask whether the
structure holds before polishing.

## Phase 3: Clean-Code Pass

Read `../clean-code/SKILL.md` and apply its checks to the draft: smells,
duplication, overly complex functions, unclear names, missing docstrings.
Run the project's own lint configuration if one exists. Present the revised
code and summarize what changed and why.

## Phase 4: Integrate & Validate

1. Ensure new dependencies are declared where the project declares them.
2. Verify file placement matches `CLAUDE.md` and the existing layout.
3. Show the diff for any modified files; confirm new files import cleanly
   from where they will be used.
4. Map the code back to `SPEC.md`, one line per spec item: item, then where
   and how it is implemented. Flag anything deliberately deferred so
   feature-review can route it to `TODOS.md` — including untested critical
   paths (this skill writes no tests, so name the paths that most need them;
   otherwise that gap silently disappears).
5. Ask for final sign-off before the user commits.

## Key Principles

- **Human in the loop**: validation gates scale with change size; when
  something is ambiguous, ask — never guess.
- **Informed by context**: every choice traces to `SPEC.md`, `CLAUDE.md`, or
  an existing pattern in the codebase. No unmotivated decisions.
- **Clean by default**: code passes the clean-code checks without
  hand-waving; if it does not, fix it.
- **Build for today's requirement**: implement what is asked, not "what if
  someone needs X later".

## What This Skill Does NOT Do

- **Guess** — ask on small ambiguities; route design-level ambiguity to
  grill-me (see Router).
- **Commit code** — always show code for user review first.
- **Skip the clean-code pass** — it is mandatory, however compressed.
- **Re-derive design alignment** — that is grill-me's output (`SPEC.md`).
- **Over-abstract** — no speculative generality.
- **Write tests** — deliberate scope-out for now; revisit later.
