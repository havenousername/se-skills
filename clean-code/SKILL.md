---
name: clean-code
description: >
  Audit code for style, smells, and structural issues (DRY violations, poor
  decomposition, reinvented wheels) — style and structure only. Use when the
  user says "audit my code", "check for code smells", "is this DRY", "clean up
  this module", "find duplication", "review code quality", or wants a
  style/structure pass without a correctness review — even if they don't say
  "clean code". For feature correctness against requirements or a spec, use
  feature-review; for whether a technology choice is right, use arch-validator;
  for whether the whole solution is more complex than the problem needs, use
  sanity-check.
---

Review the codebase and flag issues in three categories:

(i) DRY violations — duplicated logic where existing patterns or abstractions should be reused or extracted
(ii) poor decomposition — functions/classes that violate single responsibility or ignore paradigm conventions without a justified reason
(iii) reinventing the wheel — custom implementations of problems already solved well by standard libraries or established frameworks

For each finding cite a specific file or line range, explain why it's problematic, and suggest a concrete fix. Prioritize findings by impact — start with the issue that affects the most code paths.

Note: code-implementer applies these checks during its clean-code pass (its Phase 3).
