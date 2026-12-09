# Purity and lifecycle

## Pure rendering

The same inputs give the same output, and rendering changes nothing outside the component.

Keep out of rendering:

- Current time and random values. Pass them in as props, or create them in an event or on the server. They also cause hydration mismatches.
- Requests, storage writes, analytics, subscriptions.
- Changes to props, state, or objects from outside.

`items.sort()` changes the original array. Use `items.toSorted()` or sort a copy.

Focus control and third-party widgets need imperative code. Keep it in refs and effects, isolated in a small component.

## Is an effect needed?

| Goal | Better than an effect |
| --- | --- |
| Compute a value from props or state | Compute it while rendering |
| React to a user action | Do it in the event handler |
| Reset state when an id changes | Give the component a `key` |
| Load data | The framework's loader or a server-state library |
| Synchronize with something external | An effect is right |

## Setup and cleanup

| Setup | Cleanup |
| --- | --- |
| `addEventListener` | `removeEventListener`, or an `AbortSignal` |
| `setInterval`, `setTimeout` | `clearInterval`, `clearTimeout` |
| Subscription | Its unsubscribe function |
| `WebSocket`, `EventSource` | `close()` |
| `IntersectionObserver`, `ResizeObserver` | `disconnect()` |
| `fetch` | `abort()` |
| Third-party widget | Its destroy method |

```tsx
useEffect(() => {
  const controller = new AbortController()
  loadUser(userId, controller.signal)
    .then(setUser)
    .catch((err) => {
      if (!controller.signal.aborted) setError(err)
    })
  return () => controller.abort()
}, [userId])
```

- When an input changes, the old resource is cleaned up before the new one is set up.
- Use one effect per concern, so that unrelated inputs do not restart each other.
- Cleanup must be synchronous. An effect callback cannot be `async`; define an async function inside it.
- Vue uses `onMounted` and `onUnmounted`, or `watch` with its cleanup callback. Svelte 5 uses a function returned from `$effect`.

## Dependencies

List everything the effect reads that can change. If that makes it run too often, fix the cause:

- An object or function created on each render: move it inside the effect, outside the component, or make it stable.
- A state value needed only for the next state: use the updater form, `setCount((c) => c + 1)`.

Do not silence the lint rule. The result is usually an effect that reads outdated values.

React development mode runs setup, cleanup and setup again. If that breaks something, the cleanup is incomplete.

Use `useLayoutEffect` only to measure and adjust before paint, because it blocks painting.

## Memoizing components

Memoize a component after profiling shows expensive repeated renders. It works only if all props are stable: inline objects and callbacks defeat it, and mutated objects make it miss real changes. If the project uses the React Compiler, remove the need for manual memoization before adding more.

## Finding leaks

Open and close the screen several times, then compare heap snapshots or listener counts. A number that grows with each cycle points to a missing cleanup.
