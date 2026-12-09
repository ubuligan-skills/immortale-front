# Loading and boundaries

## Choosing an indicator

| Situation | Indicator |
| --- | --- |
| Button action | Disable repeat submission, change the label, small spinner |
| First load of content | Skeleton with the real layout's dimensions |
| Refresh of visible data | Keep the data, add a subtle indicator |
| Upload with known progress | Real percentage |
| Critical operation that must block | Full overlay, rarely |
| Fast, reversible action | No indicator; update optimistically |

- Wait about 200 ms before showing an indicator, so that fast responses do not flash. If it is shown, keep it for a short minimum time.
- Never show invented progress.
- Set `aria-busy="true"` on the loading region and hide the skeleton shapes from assistive technology. Announce completion of long operations through a `role="status"` region that already exists.

## Async boundaries

A boundary gives related components one shared loading state, so that they appear together.

- Group by meaning: content that makes sense only together shares a boundary.
- Give slow, secondary content its own boundary, so that it does not hold back the main content.
- Too many boundaries produce a page full of spinners. Too few leave a blank page.
- Pair each async boundary with an error boundary.

```tsx
<ErrorBoundary fallback={<OrdersError />}>
  <Suspense fallback={<OrdersSkeleton />}>
    <OrderSummary />
    <OrderList />
  </Suspense>
</ErrorBoundary>
```

In React, a component triggers `Suspense` only when it suspends, through a Suspense-enabled library or `use()` with a cached promise. Fetching in `useEffect` never does. A promise created during a client render is new each time and suspends again and again.

Vue has `<Suspense>` with async `setup`, and Svelte has `{#await}` blocks. Check the status of these features in the project's framework version.

Boundaries wait as long as the promise does, so add a timeout to the request itself.

## Avoiding waterfalls

When a child begins its request only after its parent finishes, delays add up. Start independent requests together, at route level where possible, and let components read the results. Split one large request if its parts have very different speeds.

## Optimistic updates

Suitable for actions that nearly always succeed and are easy to undo, such as a like, a toggle or a reorder. Not suitable for payments or irreversible operations.

1. Cancel running refreshes that could overwrite the change.
2. Save the previous state.
3. Show the expected result at once.
4. On failure, restore the previous state and tell the user.
5. On success, reconcile with the server's response.

If several changes can overlap, reverse only the failed change. Restoring a whole snapshot could remove later ones.
