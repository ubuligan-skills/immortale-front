---
name: frontend-testing-strategy
description: Plans and writes frontend tests, choosing between logic, component, integration, visual and accessibility tests and covering what to mock, test data builders, flaky test repair and CI placement. Use when adding tests to UI code, deciding what to test or at which level, writing component tests with Testing Library, Vitest or Jest, fixing brittle or flaky frontend tests, or defining a frontend test strategy.
license: MIT
metadata:
  version: "1.0.0"
---

# Frontend Testing Strategy

A test is worth its cost if it fails when users would be affected and stays green when they would not.

## Workflow

1. **Learn the setup.** Find the runner, helpers, conventions and a good existing test to follow. Do not add a new test library without asking.
2. **List the behaviors** that matter, in the user's terms. Include failure, empty and loading cases.
3. **Choose the level** for each behavior: the fastest one that can actually catch the failure.
4. **Write the tests.** Read `references/component-testing.md` for component tests, mocks and flaky tests.
5. **Prove that each test can fail.** Break the behavior for a moment and confirm a clear failure message. For a bug fix, see the test fail before the fix.
6. **Run the tests** and report the real result.

## Confidence ladder

| Level | Catches | Use for |
| --- | --- | --- |
| Logic | Wrong calculations and state transitions | Reducers, validation, formatting, hooks without UI |
| Component | Wrong behavior of one component | Shared components, forms, all visual states |
| Integration | Parts that do not work together | Routing, data loading, shared state in a journey |
| End to end | Broken real environment | A few journeys the business depends on |
| Visual | Unintended appearance changes | Design system, layout-sensitive screens |
| Accessibility | Missing names, roles, focus behavior | Every interactive component and main page |

Accessibility checks run beside the other levels, and need manual screen reader testing in addition.

Many fast tests at the base, fewer slow ones at the top. Choose by risk: what breaks, how often and how badly?

## Where behavior belongs

- Pure rule with many input variations: logic tests, not many rendered components.
- "Shows an error if saving fails": component test.
- "Adding to the cart updates the header": integration test.
- "Payment completes with the real provider flow": end-to-end test.
- "Text does not overlap the button": visual test. A simulated DOM has no layout.

## Rules

- Test what users see and do, not internal state, class names or markup structure.
- Mock at the boundary of the system, such as the network and the clock. Do not mock the module under test or its direct children.
- One critical journey gets at least one integration test.
- Judge coverage by critical flows. A percentage shows what is untested, not what is well tested.
- Fix or remove a flaky test immediately. A test that people ignore protects nothing.
- Never weaken an assertion or skip a test just to get a green result. Tell the user instead.

## In CI

| When | Run |
| --- | --- |
| Every commit | Types, lint, logic and component tests |
| Pull request | Integration, automated accessibility, visual tests, main end-to-end journeys |
| Before release | Full end-to-end suite, manual accessibility check |

If analytics events matter for decisions, test that they are sent with the right data.
