---
name: clean-code 
description: Analyse a codebase for code smells and structural issues. Use when the user asks for a code review, cleanup suggestions, or quality audit.
---

Review the codebase and flag issues in three categories:

(i) DRY violations — duplicated logic where existing 
patterns or abstractions should be reused or extracted
(ii) poor decomposition — functions/classes that violate single responsibility or ignore paradigm conventions without a justified reason
(iii) reinventing the wheel — custom implementations of problems already solved well by standard libraries or established frameworks


For each finding cite a specific file or line range, explain why it's problematic, and suggest a concrete fix. Prioritize findings by impact - start with issue that affects the most code paths. 