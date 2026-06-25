---
name: code-implementer
description: |
  Implement technical requirements into production-grade Python code. Understands high-level concepts and translates them into clean, maintainable abstractions. Always validates scope against requirements, asks clarifying questions, auto-reviews with clean-code standards, scans existing codebase for patterns, and checks code against CLAUDE.md architecture rules. Use this skill whenever the user provides a technical spec or requirement and wants code written — whether adding a new feature, refactoring a module, or building a service. The skill ensures human validation at every stage: requirement understanding, draft code, final integration, and adherence to project patterns.
compatibility: |
  - Requires Read tool (scan CLAUDE.md and existing code)
  - Requires Grep/Glob (find project patterns)
  - Requires Write/Edit tools (persist code)
  - Requires clean-code skill (automated code review)
---

## Workflow

### Phase 1: Requirement Understanding & Scope Clarification

Before writing code, establish shared understanding:

1. **Read project context**
   - Load `CLAUDE.md` to understand architecture, tech stack, naming conventions
   - Scan existing code in the target area (e.g., `app/services/`, `app/models/`) to find established patterns
   - Check user memory for prior decisions and feedback on similar work

2. **Clarify scope** — Ask the user questions to close ambiguity:
   - Where does this code live in the project structure?
   - Does it modify existing modules or create new ones?
   - What existing abstractions should it integrate with (models, services, repositories)?
   - What's the data flow (what goes in, what comes out)?
   - Are there edge cases or error conditions to handle?
   - Does it trigger side effects (database writes, external API calls, Kafka events)?

3. **Validate against architecture** — Confirm the approach aligns with project decisions:
   - Does it follow the tech stack (FastAPI, Pydantic v2, LangGraph, Neo4j, Redpanda, etc.)?
   - Does it respect layer boundaries (controllers, services, repositories)?
   - Does it use existing patterns for similar problems (e.g., if there's a Kafka producer, use the same pattern)?

4. **Get user sign-off** — Present your understanding:
   > Here's what I understand: [1-sentence summary]. Does this match your intent, or should I adjust?

### Phase 2: Draft Code & Pattern Scanning

Once aligned:

1. **Scan for patterns** in existing code:
   - Find similar implementations (e.g., if building a service, look at `app/services/` for class structure, error handling, logging)
   - Note naming conventions (snake_case functions, CamelCase classes, `_private` for internal)
   - Identify reusable utilities or base classes to inherit/use

2. **Draft implementation** with these principles:
   - **Pythonic**: Use standard library, comprehensions, context managers, protocols where appropriate
   - **Abstractions**: Create simple, single-purpose classes/functions — avoid over-engineering
   - **Error handling**: Catch at system boundaries (external APIs, user input); let internal invariants fail loudly
   - **Type hints**: Pydantic v2 models for data, Protocol for duck typing, proper use of `typing` module
   - **Logging**: Use project logger, log at appropriate levels (DEBUG for internal, INFO for important events)
   - **No premature optimization**: Write clear code first; optimize only if profiling shows a bottleneck

3. **Show draft for review** — Present code in context:
   ```python
   # app/services/my_service.py

   [full file content with docstrings]
   ```

   Ask: "Does this approach make sense? Any changes before I review it with clean-code?"

### Phase 3: Automated Code Review

Once user approves the draft direction:

1. **Invoke clean-code skill** to review:
   - Code smells (duplicated logic, overly complex functions, tight coupling)
   - Adherence to Ruff rules (E, W, F, I, N, UP, B, SIM, PIE, RUF)
   - Type safety and Pydantic best practices
   - Missing docstrings or unclear names

2. **Apply feedback** from clean-code review
   - Fix style issues, simplify overly complex logic
   - Add missing error handling
   - Improve variable names for clarity

3. **Present revised code** and explain changes:
   > Clean-code found [issues]. I've fixed: [list]. Here's the revised version:

### Phase 4: Integration & Final Validation

Before finalizing:

1. **Check imports** — Ensure all dependencies are in `pyproject.toml`
2. **Verify file placement** — Correct directory and filename per CLAUDE.md structure
3. **Test integration**:
   - If modifying existing code, show the diff
   - If creating new file, verify it can be imported from where it'll be used
4. **Validate against requirements** — Map code to original spec:
   > Original requirement: "Create a Neo4j repository for Lead entities"
   > ✓ Implements all CRUD methods
   > ✓ Uses Neo4j Cypher abstractions from project
   > ✓ Proper error handling for not-found cases
   > ✓ Type hints and docstrings complete

5. **Get final sign-off** — Ask:
   > Ready to commit this? Any last changes?

---

## Key Principles

**Human in the loop**: The coder is an assistant, not an oracle. Validation happens at every gate — understanding, draft, review, integration. If something is ambiguous, ask; don't guess.

**Informed by context**: Every line of code should trace back to CLAUDE.md, existing patterns, or the technical spec. No magic or unmotivated choices.

**Clean by default**: Code should pass clean-code review without hand-waving. If it doesn't, fix it, don't compromise.

**Abstractions that serve the code, not the ego**: Build what's needed for this requirement. Avoid "what if someone needs X later?" — implement X when it's asked for.

**Pythonic idioms**: Prefer `if x:` over `if x is not None:`, use comprehensions for simple transforms, leverage protocols for polymorphism, trust Pydantic to validate at boundaries.

---

## Example Workflow

**User:** "Add a Neo4j repository for Lead entities with CRUD + a method to find leads by company."

**Skill:**
1. Reads CLAUDE.md (Neo4j schema: LeadOutreach node, relationships to Company, etc.)
2. Scans `app/repositories/` for existing patterns (base class, Cypher helpers)
3. Asks: "Should this repository inherit from a base class? How are leads identified (by ID, by phone)? Should 'find by company' return all leads or paginated?"
4. Gets answers, drafts code
5. Shows draft, gets approval on structure
6. Runs clean-code review, fixes issues
7. Verifies imports, file placement
8. Maps code back to original spec (CRUD ✓, find by company ✓)
9. Asks for final sign-off

---

## What This Skill Does NOT Do

- **Guess** — If spec is ambiguous, ask rather than assume
- **Commit code** — Always show code for user review first
- **Skip clean-code** — Auto-review is mandatory, not optional
- **Ignore architecture** — Check against CLAUDE.md before and after
- **Over-abstract** — Build for today's requirements, not tomorrow's hypotheticals
- **Write tests** — Focus on implementation; tests are a separate concern (for now)
