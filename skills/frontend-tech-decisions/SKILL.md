---
name: frontend-tech-decisions
description: Guides frontend technology decisions with criteria, trade-offs and a recorded recommendation, covering framework choice, CSS strategy, state management, realtime networking (polling, SSE, WebSocket, CRDT), client-side routing and progressive enhancement. Use when the user asks which framework, styling approach, state library or realtime transport to use, compares options such as React versus Vue, Tailwind versus CSS Modules or SSE versus WebSocket, or needs an architecture decision record.
license: MIT
metadata:
  version: "1.0.0"
---

# Frontend Technology Decisions

Give one clear recommendation based on the project's constraints. Choose the simplest option that meets real requirements, and name what would justify moving to the next one.

## Workflow

1. **State the decision and its reversibility.** A state library in one feature is easy to change. A framework is not. Spend effort in proportion.
2. **Collect constraints from the project first**: dependencies, existing conventions, deployment target, team size. Ask only for facts that could change the answer.
3. **Read the matching reference**:
   - `references/framework.md`
   - `references/css-strategy.md`
   - `references/state-management.md`
   - `references/realtime.md`
   - `references/routing-and-enhancement.md`
4. **Remove options** that fail a hard constraint. Compare the remaining two or three on what differs.
5. **Recommend one**, with the condition that would change your mind.
6. **Test the riskiest assumption** with a small prototype if the decision is expensive to reverse.

## Principles

- What the team already uses has an advantage. A replacement must solve a problem they actually have, and be worth the migration.
- Two tools for the same job cost more than one imperfect tool.
- Popularity is evidence of available help and libraries, not of fit.
- Discipline in architecture matters more than the tool.
- Versions, support status and feature sets change. Check the installed version and current documentation before making a claim that depends on them, and say when you could not.

## Answer format

For a quick question: the recommendation, the two or three reasons that decided it, and when to choose differently.

For a lasting decision, offer a record:

```markdown
# Decision: [title]

- Status: proposed
- Date: YYYY-MM-DD

## Context
The problem, constraints and requirements.

## Decision
What we will use, and for which part of the system.

## Options considered
Each option with the reason it was not chosen.

## Consequences
What becomes easier, what becomes harder, and how we enforce it.

## Revisit when
A measurable condition.
```

Create a file only if the user wants one, and follow the repository's existing location for such records.
