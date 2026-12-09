# Runtime performance

## Contents

- Debounce and throttle
- Unnecessary rendering
- Memoization
- Long tasks

## Debounce and throttle

- **Debounce**: run after events stop. For search, validation and autosave, where only the final value matters.
- **Throttle**: run at a steady rate during events. For scroll position, pointer tracking and dragging.
- For visual updates, `requestAnimationFrame` is the natural throttle. For visibility and size, use `IntersectionObserver` and `ResizeObserver`.

```ts
function debounce<A extends unknown[]>(fn: (...args: A) => void, ms: number) {
  let timer: ReturnType<typeof setTimeout> | undefined
  const run = (...args: A) => {
    clearTimeout(timer)
    timer = setTimeout(() => fn(...args), ms)
  }
  run.cancel = () => clearTimeout(timer)
  return run
}
```

| Case | Delay |
| --- | --- |
| Responsive autocomplete | 150 to 200 ms |
| Slow or expensive API | 300 to 500 ms |

- Update the input itself immediately. Debounce only the expensive consequence.
- Keep one debounced function across renders. Creating it during each render gives every render its own timer.
- Call `cancel` on unmount. For autosave, save pending changes instead of discarding them.
- Abort the previous request when a new one starts.
- Show that a search is pending, so that the delay does not feel like a failure.

## Unnecessary rendering

Use the framework's profiler to see what renders and why. Fix in this order:

1. Move state down to the component that uses it. Text typed in a field should not render the page.
2. Pass static parts as children, so that they do not depend on the changing state.
3. Split context or stores, so that consumers subscribe only to what they read.
4. Reduce the number of nodes with pagination or virtualization. Virtualization affects find-in-page and screen readers, so use it only for truly long lists.
5. Memoize.

## Memoization

Use it when a calculation is pure, measurably slow, and repeated with the same inputs.

- `useMemo` in React, `computed` in Vue, `$derived` in Svelte, selectors for stores.
- `useCallback` is useful only if the function is passed to a memoized child or listed as a dependency.
- `React.memo` works only if every prop is stable.
- If the React Compiler is enabled, it handles most of these cases. Do not add manual memoization without evidence.

Problems to look for:

- A dependency that is a new object each time, so the cache never matches.
- Mutated input, so the cache returns an outdated result.
- A cache keyed by unlimited input, which grows forever. Set a maximum size and remove the least recently used entries.
- A cached function with side effects, which are then skipped.
- Cached user data that stays after logout.

Sorting a few hundred items is usually fast. Measure before caching it.

## Long tasks

A task longer than 50 ms blocks input.

- Do less work, or do it on the server.
- Divide the work and yield between parts, with `scheduler.yield()` where available or `setTimeout`.
- Move heavy calculation to a Web Worker.
- In React, mark non-urgent updates with `startTransition` or `useDeferredValue`.
- Group DOM reads before writes. Alternating them forces repeated layout.
- Animate `transform` and `opacity`, not size and position.
