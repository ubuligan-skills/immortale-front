# Errors and retry

## Contents

- Classifying errors
- Error boundaries
- Retry
- Cancellation and timeouts
- Logging

## Classifying errors

`fetch` rejects only on network failure or abort. Check `response.ok` for HTTP errors.

```ts
class HttpError extends Error {
  constructor(readonly status: number, readonly retryAfter: string | null) {
    super(`HTTP ${status}`)
  }
}

async function getJson<T>(url: string, signal?: AbortSignal): Promise<T> {
  const res = await fetch(url, { signal })
  if (!res.ok) throw new HttpError(res.status, res.headers.get('Retry-After'))
  return res.json()
}
```

| Error | User sees | Retry automatically |
| --- | --- | --- |
| Network failure, timeout | Connection problem, with a retry button | Yes |
| 400, 422 | The fields to correct | No |
| 401 | Sign in again, then return to the same place | No, except once after a token refresh |
| 403 | No permission, and who can help | No |
| 404 | Not found, with a link to a useful place | No |
| 409 | The data changed; reload or compare | No |
| 429 | Busy; when to try again | Yes, after `Retry-After` |
| 5xx | Temporary problem, with a retry button | Yes for 502, 503, 504; 500 with care |
| Abort by the application | Nothing | No |

Do not show raw server messages or stack traces. If you fall back to cached data, label it as possibly outdated.

## Error boundaries

A boundary replaces a section that failed to render with a fallback, while the rest of the app continues.

- Place one at the root as a safety net, one per route, and one around each risky or independent section such as third-party widgets and user content.
- In React, boundaries do not catch errors in event handlers, or in async code outside rendering and transitions. Handle those with `try/catch`, or pass them to the boundary, for example with `useErrorBoundary` from `react-error-boundary`.
- Vue has `onErrorCaptured`, and Svelte 5 has `<svelte:boundary>`. Their coverage differs, so check what each catches.
- Retry must remove the cause. Clear the cached data or change the input, and then reset. Remounting with the same bad data fails again.
- Reset the boundary when its inputs change, such as the route or selected record.
- Report the error with the component location.

## Retry

```ts
const isTransient = (e: unknown) =>
  e instanceof TypeError || (e instanceof HttpError && [429, 502, 503, 504].includes(e.status))

async function withRetry<T>(run: () => Promise<T>, attempts = 3, baseMs = 300): Promise<T> {
  for (let i = 1; ; i++) {
    try {
      return await run()
    } catch (e) {
      if (i >= attempts || !isTransient(e)) throw e
      const seconds = e instanceof HttpError ? Number(e.retryAfter) : 0
      const backoff = Math.random() * baseMs * 2 ** i
      await new Promise((r) => setTimeout(r, seconds > 0 ? seconds * 1000 : backoff))
    }
  }
}
```

This wraps only the request; a `TypeError` thrown by other code inside `run` would also be retried. `Retry-After` may also be a date, in which case this falls back to backoff. If the wait is long, show it to the user instead of waiting silently.

- Use exponential backoff with random jitter, so that clients do not all return at the same moment.
- Automatically repeat GET and HEAD. Repeat a write only if it is idempotent or carries an idempotency key that the server honors. Otherwise a lost response can create a second payment.
- Retry in one layer only. Three attempts in the library and three in your wrapper make nine requests.
- Show that a retry is in progress if it takes more than a moment.
- Log retries. Hidden retries conceal an unreliable endpoint.
- For a service that fails continuously, a circuit breaker stops sending for a period. Let the breaker count each attempt, and do not retry while it is open.

## Cancellation and timeouts

```ts
let current: AbortController | undefined

async function search(query: string) {
  current?.abort()
  const controller = (current = new AbortController())
  const signal = AbortSignal.any([controller.signal, AbortSignal.timeout(10_000)])
  try {
    show(await getJson(`/api/search?q=${encodeURIComponent(query)}`, signal))
  } catch (e) {
    if (!controller.signal.aborted) showError(e)
  }
}
```

- Cancel when the query, filter or route changes, and on unmount.
- A timeout rejects with `TimeoutError`, and a user cancellation with `AbortError`. Only the first is a failure.
- Aborting a write does not undo it. The server may have completed it, so check the result before sending it again.

## Logging

- Record endpoint, status or error code, duration, attempt count and outcome.
- Do not include request bodies or personal data.
- Skip expected events such as aborts and validation errors, so that real problems stay visible.
- Add global handlers for `error` and `unhandledrejection` as a safety net, not as the main mechanism.
