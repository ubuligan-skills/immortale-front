---
name: frontend-component-design
description: Designs and refactors UI components and their public APIs, covering props, variants, slots, render props, compound components, controlled and uncontrolled modes, presentational and container separation, single responsibility, pure rendering, effect cleanup and module exports. Use when creating a reusable component or component library, splitting an oversized component, reducing prop drilling or boolean props, deciding where logic belongs, or fixing effects that leak or run too often.
license: MIT
metadata:
  version: "1.0.0"
---

# Frontend Component Design

A component's API is a contract. Keep it small, make incorrect use difficult, and give each unit one reason to change.

## Workflow

1. **Classify the component**: presentation, data container, layout or behavior. If it is several at once, consider splitting it.
2. **Look at real uses.** Read the current and planned call sites. Two similar uses are a hint and three are evidence. Do not generalize for imagined needs.
3. **Write the call site first.** Draft how it should read when used, then define the API that makes it possible.
4. **Choose the simplest mechanism** from the ladder below.
5. **Implement** with the matching reference:
   - `references/component-apis.md` for props, composition and state ownership.
   - `references/structure.md` for responsibilities, layers and exports.
   - `references/purity-and-lifecycle.md` for rendering, effects and cleanup.
6. **Verify** with the questions at the end.

## API ladder

Move down only when the level above becomes awkward.

| Need | Mechanism |
| --- | --- |
| Simple configuration | Props with defaults |
| Caller supplies content | Children or slots |
| Caller controls how each item looks, component owns the state | Render prop or scoped slot |
| Several parts that coordinate, such as tabs | Compound components |
| Behavior without any markup | Hook or composable |

## Splitting an existing component

Good reasons:

- It cannot be described in one sentence without "and".
- Parts change for different reasons, or are owned by different people.
- A rule cannot be tested without rendering the whole screen.
- The same part is needed elsewhere.

Length alone is not a reason. If a split results in passing ten props between two files that always change together, undo it.

Split in small steps and keep behavior the same: pure functions first, then hooks, then presentational parts. Run the tests after each step.

## Rules

- Data flows down, and requests for change flow up through callbacks.
- Never mutate props or state.
- Each piece of state has one owner. Compute what can be derived.
- Rendering has no side effects.
- Every setup has a cleanup.
- Follow the project's existing component conventions, even if you would choose differently in a new project.

## Final questions

- [ ] Can a colleague use it correctly from its types alone?
- [ ] Do the types prevent invalid combinations?
- [ ] Is it clear who owns each piece of state?
- [ ] Can it be rendered in a test with props only?
- [ ] Is every prop used by at least one caller?
- [ ] Does it keep native behavior, such as ref, `id`, `aria-*` and `disabled`?
