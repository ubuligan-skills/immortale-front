---
name: frontend-async-resilience
description: Designs and fixes loading, empty, partial and error states in web interfaces, covering error boundaries, async boundaries and Suspense, error classification, retry with backoff, request cancellation, timeouts, skeletons and optimistic updates with rollback. Use when UI code fetches, saves or uploads data, or when the user reports stuck spinners, blank screens, silent failures, duplicate submissions, flickering loaders, or stale responses overwriting newer data.
license: MIT
metadata:
  version: "1.0.0"
---

# Frontend Async Resilience

Every request can be slow, fail, return nothing or arrive too late. Decide what the user sees in each case before writing the successful path.

## Workflow

1. **Check the existing tools.** A server-state library or framework router may already handle caching, cancellation and retries. Configure it instead of duplicating it.
2. **Map the states** for each operation with the table below.
3. **Place the boundaries**: which parts load together, and which may fail alone.
4. **Implement**. Read `references/loading-and-boundaries.md` for loading, grouping and optimistic updates. Read `references/errors-and-retry.md` for failures, boundaries, retries and cancellation.
5. **Test on a bad network** with the checks below.

## State map

| State | Meaning | Show |
| --- | --- | --- |
| idle | Not started | Prompt or initial content |
| pending | First load | Skeleton or spinner, after a short delay |
| refreshing | New data loading over old | Old content with a subtle indicator |
| success | Data available | Content |
| empty | Succeeded with no data | Explanation and a next action |
| partial | Some parts failed | Available content, and the missing part marked |
| failed | Nothing usable | What happened and what to do next |

Represent these as one value, such as a discriminated union. Separate `isLoading`, `isError` and `data` variables allow impossible combinations.

## Rules

- Never swallow an error. Handle it, show it, or pass it on.
- Error boundaries do not catch everything. In most frameworks, rejected promises and event handler errors need their own handling.
- Cancel or ignore a request when its inputs change. Debouncing alone does not prevent out-of-order responses.
- Retry only temporary failures, with a limit, and only operations that are safe to repeat.
- Every error state offers a way forward: retry, edit, sign in, go back or contact support.
- Keep the user's input after a failed save.
- Put a time limit on requests that could hang.

## Verification

- [ ] Slow network: the indicator appears, and the layout does not jump when content arrives.
- [ ] Fast network: no flash of a loader.
- [ ] Offline, 401, 404, 429 and 500 each lead to a suitable message and action.
- [ ] Empty result.
- [ ] One section fails while the others still work.
- [ ] Inputs changed quickly: the final result matches the final input.
- [ ] Double click on submit creates one record.
- [ ] Leaving the screen during a request causes no errors or late updates.
