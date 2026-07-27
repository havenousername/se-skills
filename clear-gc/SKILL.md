---
name: clear-gc
description: >
  Garbage-collect the pipeline's LLM-fed artifacts ("clear garbage-context"):
  propose deleting or compressing stale content in SPEC.md, TODOS.md, and
  CONTEXT.md at the target repo root — every removal backed by evidence,
  everything behind one approval gate. Invoke when the user says "clear-gc",
  "clean up the spec/todos/context", "prune the artifacts", "these files are
  bloated", or when a session notices SPEC.md or TODOS.md carrying shipped,
  answered, or superseded content — even if they don't name this skill.
  Deletion and meaning-preserving compression ONLY: changing or adding
  decisions is grill-me, code-level cleanup is clean-code, docs/adr/ is
  never touched.
---

# Clear GC

Every line of SPEC.md, TODOS.md, and CONTEXT.md is paid for on every
pipeline session that reads them — stale lines cost tokens and, worse,
mislead: an outdated decision steers later sessions wrong. This skill is
the garbage collector: one pass, one kill list, one gate. It deletes and
compresses; it never redesigns.

## The pass

Read the three files at the target repo root (skip any that don't exist;
if the user names one file, scope to it). Sort every item into DELETE,
COMPRESS, or KEEP.

**DELETE needs evidence, never judgment.** Verify against the codebase and
git history — evidence is grep output and commits, not recollection:

- SPEC.md — the decision shipped (point to code or a commit), was
  superseded by a later decision, or the deferred question got answered.
- TODOS.md — the item is done (point to code or a commit), or its subject
  no longer exists.
- CONTEXT.md — the term has zero occurrences across the codebase, SPEC.md,
  and TODOS.md, or its definition contradicts the current code.

**COMPRESS** is meaning-preserving only: verbose but live content reduced
to fewer lines that say the same thing. If shortening would change what an
item claims, it is KEEP — meaning changes belong to a grill-me session.

**Edge rules:**

- Re-litigation guards — arch-validator and sanity-check verdict lines, ADR
  pointers — stay as long as their decision is live. Deleting them
  resurrects settled debates.
- A shipped decision whose rationale still matters (hard to reverse,
  surprising, a real trade-off) gets offered promotion to docs/adr/ (format
  in ../grill-me/ADR-FORMAT.md) before deletion, so the why survives
  outside the hot context.

## The gate

Present ONE kill list, plus the net line delta per file:

```
| File | Item | Verdict | Evidence |
```

The user approves, trims, or rejects. Apply only what was approved, one
edit per file; say explicitly which items were held back. Never delete
silently.

If nothing qualifies, say so and stop — do not manufacture garbage.

## What this skill does NOT do

- Change or add decisions, terms, or todos — grill-me owns meaning.
- Touch code (clean-code's turf), docs/adr/ contents (the archive is
  deliberately outside the hot context), or anything beyond the three
  files.
- Run unprompted or apply deletions without the gate.
