# Skills

A pipeline of Claude Code skills that composes through files, not conversation
memory: an interview writes SPEC.md, an implementer builds from it, a reviewer
checks the diff against it and appends leftovers to TODOS.md, which seeds the
next interview. It is a Qdrant-flavored fork of Matt Pocock's
grill -> spec -> implement -> review flow. Skills are project-agnostic; this
directory is its own git repo, mounted into arbitrary projects.

## Routing table

| Situation | Skill | Reads | Writes |
|---|---|---|---|
| Genuinely large plan, scope unclear | plan-ceo-review | plan, CLAUDE.md, CONTEXT.md, TODOS.md | reframed brief (feeds grill-me), occasional docs/adr/ |
| New feature, design unclear | grill-me | codebase, TODOS.md, CONTEXT.md | SPEC.md, TODOS.md, CONTEXT.md, docs/adr/ |
| Tech/stack decision ("is X the right technology") | arch-validator | CLAUDE.md, web research | verdict appended to SPEC.md |
| Build from spec | code-implementer | SPEC.md, CLAUDE.md, codebase | code |
| Chunk of code done | feature-review | SPEC.md, git diff, CLAUDE.md | TODOS.md |
| Style/smell audit only | clean-code | codebase | findings (transcript) |
| Qdrant DevRel content needs the CTO bar | andrey-review | the content/PR | terse critique |
| Author or eval a skill | skill-creator | skill dirs | skills, eval reports |

## Pipeline

![Pipeline diagram](pipeline.png)

```
plan-ceo-review (stage 0, optional: large plans only)
      |
      v
   grill-me ----> SPEC.md ----> code-implementer ----> diff ----> feature-review
      ^              ^               |                                  |
      |              |               |                                  v
      |         arch-validator   clean-code                         TODOS.md
      |         (tech decisions  (style audit,                          |
      |          from grill-me)   via file pointer)                     |
      +---------------------------------------------------------------+
                    (next grill-me session starts from TODOS.md)

   andrey-review: called from grill-me and feature-review for DevRel-facing work.
```

## Artifacts

All at the TARGET project's repo root, not in this skills repo.

- `SPEC.md` — problem, decisions plus rationale, deferred questions. Written
  by grill-me; read by code-implementer and feature-review.
- `TODOS.md` — deferred/watch items. Appended by feature-review and grill-me
  (deferred questions); read first by grill-me.
- `CONTEXT.md` — glossary ONLY. Maintained inline by grill-me.
- `docs/adr/` — sparse ADRs: hard-to-reverse + surprising + a real trade-off.

## Conventions

Skills reference each other by relative file pointer
(e.g. "read ../clean-code/SKILL.md and apply its checks"), never by
"invoke skill X". No project stack is hardcoded in any skill — the target
project's CLAUDE.md and codebase are the source of truth.
