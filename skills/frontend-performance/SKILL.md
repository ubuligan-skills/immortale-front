---
name: frontend-performance
description: Improves web frontend loading and runtime speed through measurement, performance budgets, code splitting, lazy loading, debouncing and memoization. Use when a page loads slowly, the JavaScript bundle is too large, typing or scrolling lags, layout shifts, components re-render too much, or the user asks about Core Web Vitals (LCP, INP, CLS), bundle size, dynamic imports, image loading, useMemo or performance budgets.
license: MIT
metadata:
  version: "1.0.0"
---

# Frontend Performance

Measure, fix the largest cause, then measure again. An optimization without a measurement is only added complexity.

## Workflow

1. **Reproduce and measure.** Use a production build with network and CPU throttling. Development builds give misleading numbers. If you cannot measure, say so, and present suggestions as hypotheses.
2. **Find the bottleneck** with the table below.
3. **Apply the simplest fix.** Removing or replacing something is better than deferring it, and deferring is better than adding a cache.
4. **Measure again** under the same conditions and report both numbers. Revert a change that made no difference.
5. **Protect the result** with a budget in CI.

## From symptom to technique

| Symptom | Check first | Technique |
| --- | --- | --- |
| Slow first content | Server response, render-blocking resources, main image priority | Prioritize critical resources, then split code |
| Large initial JavaScript | Bundle analysis: duplicates, heavy libraries | Remove or replace, then split code |
| Late main image | Is it lazy loaded or found only by script? | Load it eagerly with high priority |
| Content jumps | Elements without reserved space | Set dimensions, match skeletons |
| Typing lags | Work on each key press | Reduce the work; debounce requests |
| Every interaction lags | Long tasks, wide re-renders | Move state closer to its use, split tasks, memoize |
| Long lists are slow | Number of DOM nodes | Paginate, virtualize, or `content-visibility` |
| Many requests while typing | Request per key | Debounce and cancel |

Read `references/loading.md` for code splitting, lazy loading, images and third-party scripts. Read `references/runtime.md` for debouncing, memoization and rendering.

## Budgets

| Metric | Good, at the 75th percentile of visits | Ambitious, on 4G with 4x CPU slowdown |
| --- | --- | --- |
| LCP | 2.5 s or less | under 1 s |
| INP | 200 ms or less | |
| CLS | 0.1 or less | 0 |
| Initial JavaScript | Set per project | under 5 KB |
| Fonts | Set per project | under 100 KB |
| Total transfer | Set per project | under 200 KB |

The ambitious column suits content-first pages. A framework application usually exceeds 5 KB with its runtime alone. In that case, take the current size as the starting budget, prevent growth, and lower it over time.

## Rules

- Never lazy load what is needed for the first view.
- Every deferred part needs a fallback, reserved space and a way to recover from a failed load.
- Do not memoize by default. First remove the unnecessary work or move state down.
- Debouncing reduces requests. It does not keep responses in order, so cancel outdated ones too.
- Do not trade accessibility or correctness for speed.

## Report

State the conditions, the numbers before and after, what changed, and what remains. Separate lab results from real-user data.
