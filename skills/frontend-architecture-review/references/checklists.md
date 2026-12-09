# Review checklists

Each line describes a defect to look for. Apply only the sections relevant to the code under review.

## Contents

- Accessibility
- Components and structure
- Lifecycle
- Async and resilience
- Performance
- Security
- AI interfaces
- Routing
- Styling
- Testing

## Accessibility

- Clickable `div` or `span` where a `<button>` or `<a href>` belongs.
- Input without a programmatic label, or with a placeholder as its only label.
- Error text not linked with `aria-describedby`, not announced, or pointing at an ID that does not exist.
- Focus not moved to the first invalid field after a failed submit.
- Modal that does not move focus in, contain it, close on Escape and return focus to the opener.
- Focus lost to `body` after an item is deleted or a view changes.
- `outline: none` without a visible replacement.
- Functionality available only by hover or drag.
- ARIA role without the keyboard behavior it promises, or state such as `aria-expanded` that drifts from the UI.
- `aria-hidden` on a container with focusable or meaningful content.
- Live region inserted together with its message, so the message is missed.
- Heading level chosen for its size.

## Components and structure

- Component that fetches, transforms, validates and renders, and so changes for several unrelated reasons.
- Presentational component that fetches data or reads a global store.
- Boolean props that combine into invalid or untested states; a union of variants is clearer.
- Optional prop whose default hides a missing required value.
- Props passed through several layers that do not use them.
- Props copied into state and then left to drift.
- Mutation of props or of state objects.
- Broad `export *` barrels, circular imports between barrels, or imports that bypass a module's public entry point.
- Over-splitting: wrappers and layers that add navigation but no value.

## Lifecycle

- Listener, timer, subscription, observer or socket without cleanup.
- Effect dependencies that are missing or change on every render.
- Async work that updates state after its inputs have changed.
- One effect doing several unrelated jobs.
- Effect that only derives a value that could be computed during render.

## Async and resilience

- Empty `catch`, or an error logged but never shown.
- Missing empty, partial or failed state.
- Responses applied in arrival order instead of being canceled or ignored when stale.
- Spinner with no timeout or exit.
- Same generic message for network, permission, not-found and server errors.
- Error boundary expected to catch event handler errors or rejected promises.
- "Try again" that remounts the same bad data.
- Retry on permanent errors, without a cap, without backoff and jitter, or on non-idempotent writes.
- Optimistic update without rollback.
- Submit control that allows duplicate submissions.

## Performance

- Heavy dependency in the initial bundle for a rarely used feature.
- Lazy boundary with no fallback or no handling for a failed chunk.
- Lazy loading of something users expect instantly, or of the main above-the-fold image.
- Images, embeds or skeletons that do not reserve their final size.
- Request on every keystroke without debouncing.
- Memoization defeated by inline objects or callbacks, or added without a measured problem.
- Cache that grows without limit.

## Security

- Untrusted data reaching `innerHTML`, `dangerouslySetInnerHTML`, `v-html` or `{@html}` without a maintained sanitizer.
- User-supplied URL used in `href` or `src` without a protocol allow-list.
- Validation or authorization done only in the browser.
- Session or refresh token in `localStorage` or `sessionStorage`.
- Cookie-authenticated write without CSRF protection, or state changed by a GET request.
- CSP that allows `'unsafe-inline'` for scripts, broad wildcards, or a nonce that is reused.
- Third-party script from a mutable URL or without an integrity hash.
- Request bodies, headers or form contents sent unfiltered to logs, analytics or error tracking.
- Secret included in client code.

## AI interfaces

- Single global `isStreaming` flag instead of a status per message.
- Messages keyed or updated by array index.
- Stop button that hides text while the request and the model call continue.
- Abort reported as an error, or partial text discarded on failure.
- Every token announced to screen readers.
- Auto-scroll that pulls the user down after they scroll up.
- Enter sends while an input method editor is composing.
- Regeneration that overwrites the previous answer.

## Routing

- Navigation built from click handlers instead of real links.
- Modified clicks, such as open in new tab, intercepted.
- Focus, scroll position or page title not handled on view change.
- `replaceState` where a history entry is expected, or the reverse.
- Deep link that fails on reload because the server does not know the route.

## Styling

- Global selectors that can collide with other features.
- Descendant selectors that reach into child components.
- Hard-coded values where design tokens exist.
- Motion that ignores the reduced-motion preference.

## Testing

- Critical flow or fixed bug without a test.
- Assertions on class names, markup structure or internal state.
- Mocks so broad that the test only verifies the mocks.
- Loading, empty and error states untested.
- Arbitrary waits that will make the test flaky.
