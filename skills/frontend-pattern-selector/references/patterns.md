# Pattern catalog

Forty-one patterns. Each entry lists what it solves (**Use**), when it is the wrong choice (**Avoid**) and the rules that matter most (**Key**).

## Contents

- Accessibility (6)
- Components (6)
- Fundamentals (4)
- Performance (4)
- Resilience (9)
- Routing (1)
- Security (9)
- Styling (1)
- Testing (1)

## Accessibility

### Accessible Forms
- **Use**: any form that collects input.
- **Avoid**: placeholders as labels, color as the only error signal, announcements on every keystroke.
- **Key**: visible label for each input; errors linked with `aria-describedby` and announced; focus the first invalid field after a failed submit.

### ARIA Roles and Attributes
- **Use**: custom widgets with no native equivalent, such as tabs, comboboxes and tree views.
- **Avoid**: when a native element does the job.
- **Key**: ARIA adds meaning, never behavior. You must add keyboard and focus handling, and keep states in sync.

### Focus Management
- **Use**: opening or closing overlays, changing views, deleting items.
- **Avoid**: small changes where the user's place is unchanged; messages that only need to be heard.
- **Key**: save and restore the focused element; move focus after rendering; never leave it on `body`.

### Focus Trap
- **Use**: custom modal overlays.
- **Avoid**: when `<dialog>` with `showModal()`, or `inert` on the background, can do it.
- **Key**: query focusable elements on each Tab; support Escape; return focus to the opener.

### Keyboard Navigation
- **Use**: every interactive element.
- **Avoid**: invented key schemes; custom widgets where a native control is enough.
- **Key**: expected keys, visible `:focus-visible` indicator, keyboard alternative for every mouse action.

### Live Regions
- **Use**: toasts, saved indicators, result counts and other changes that happen away from focus.
- **Avoid**: tickers and token streams; announce milestones instead.
- **Key**: the region exists before its text changes; polite by default, assertive only when urgent.

## Components

### Component Lifecycle
- **Use**: components with listeners, timers, subscriptions or requests tied to props.
- **Avoid**: effects for values that can be computed during render.
- **Key**: every setup has a synchronous cleanup; one effect per concern; abort stale requests.

### Message Thread
- **Use**: multi-turn chat, especially with edit, history or regeneration.
- **Avoid**: a single prompt with a single answer.
- **Key**: ordered messages with stable id, role, content and their own status; one reducer for all changes.

### Presentational vs. Container
- **Use**: the same UI with different data sources; visual work separated from data work.
- **Avoid**: small single-use components. A custom hook is often enough.
- **Key**: the presentational part receives data and callbacks and renders loading, empty and error branches.

### Prompt Input
- **Use**: multi-line chat composers.
- **Avoid**: short single-line input, or documents where Enter must add a line.
- **Key**: ignore Enter during IME composition; Shift+Enter adds a line; send becomes stop during a reply.

### Props and Attributes
- **Use**: one component in several places with different data or variants.
- **Avoid**: data the component itself must change; props added for imagined needs.
- **Key**: one-way flow, read-only props, safe defaults, unions instead of many booleans.

### Pure Component
- **Use**: most UI components.
- **Avoid**: memoizing everything by default.
- **Key**: no time, randomness, globals, requests or mutation during render.

## Fundamentals

### Barrel Export
- **Use**: a stable public surface for a component folder or library.
- **Avoid**: large nested barrels that harm tree shaking or create circular imports.
- **Key**: named exports of public items only.

### Semantic HTML
- **Use**: everywhere.
- **Avoid**: choosing elements by default appearance.
- **Key**: `<button>` for actions, `<a href>` for navigation, landmarks, logical headings.

### Separation of Concerns
- **Use**: larger teams, changing APIs, rules that need tests without UI.
- **Avoid**: prototypes and simple features.
- **Key**: a service layer maps backend data, pure functions hold rules, components render.

### Single Responsibility
- **Use**: units that mix fetching, validation, formatting and rendering.
- **Avoid**: splitting trivial helpers; treating it as a line limit.
- **Key**: describable in one sentence without "and".

## Performance

### Code Splitting
- **Use**: routes, heavy widgets, rarely used features.
- **Avoid**: code needed for first paint; many tiny chunks.
- **Key**: dynamic `import()` with a fallback, failed-chunk handling and preloading of likely targets.

### Debounce
- **Use**: only the final value of a burst matters, as in autocomplete.
- **Avoid**: continuous tracking such as scroll position; throttle instead.
- **Key**: 150 to 200 ms for responsive search, 300 to 500 ms for slow APIs; cancel on unmount. It does not prevent out-of-order responses.

### Lazy Loading
- **Use**: below-the-fold images, heavy features, non-essential third-party widgets.
- **Avoid**: content expected instantly, and the main above-the-fold image.
- **Key**: reserve space and provide a fallback.

### Memoization
- **Use**: profiled slow pure calculations with repeated inputs.
- **Avoid**: cheap work, side effects, unstable inputs.
- **Key**: measure first; bound the cache.

## Resilience

### Async Boundary
- **Use**: related sections that should appear together.
- **Avoid**: when one slow child would hold back the rest.
- **Key**: pair with an error boundary; split slow secondary parts; delay the fallback briefly.

### Error Boundary
- **Use**: third-party widgets, user content, independent features, and the app root.
- **Avoid**: relying on it for event handlers or rejected promises.
- **Key**: the reset must clear the bad data; report the error.

### Error Handling
- **Use**: every async operation.
- **Avoid**: one identical toast for all errors.
- **Key**: classify, show a next step, log with context, never swallow.

### Loading State
- **Use**: saves, fetches, uploads.
- **Avoid**: near-instant work; fast reversible actions suit optimistic updates.
- **Key**: separate loading, loaded, empty and failed; skeletons match the final layout.

### Response Regeneration
- **Use**: users compare several AI answers.
- **Avoid**: when storing variants is too costly.
- **Key**: append a variant instead of overwriting; offer it on the latest turn only.

### Retry
- **Use**: network drops, timeouts, 5xx and 429.
- **Avoid**: permanent errors; writes without server-side deduplication.
- **Key**: cap attempts, exponential backoff with jitter, honor `Retry-After`.

### Stop Generation
- **Use**: long streamed replies.
- **Avoid**: when partial output should be discarded; use plain cancellation.
- **Key**: abort the request and the upstream model call; keep partial text; stopped is not an error.

### Streaming Response
- **Use**: replies that take several seconds.
- **Avoid**: when the full reply must be validated before display.
- **Key**: streaming `TextDecoder`, buffered frames, abort signal, scroll only when near the bottom.

### Thinking Indicator
- **Use**: a noticeable wait before the first token.
- **Avoid**: invented phases or fake progress.
- **Key**: shown in the reply's slot, announced once, static for reduced motion.

## Routing

### Client-Side Routing
- **Use**: app-like navigation where state must survive.
- **Avoid**: content that must work without JavaScript; hosts that cannot serve every URL.
- **Key**: real links, modified clicks left alone, focus and scroll handled, server fallback for deep links.

## Security

### Content Security Policy
- **Use**: pages with third-party assets or sensitive sessions.
- **Avoid**: treating it as a replacement for encoding.
- **Key**: nonces or hashes instead of inline allowances; report-only before enforcing.

### CSRF Protection
- **Use**: state-changing requests authenticated by cookies.
- **Avoid**: APIs that use bearer tokens in headers do not need it.
- **Key**: token bound to the session and verified on the server in constant time.

### Input Sanitization
- **Use**: rendering user-written HTML.
- **Avoid**: plain text; render it as text.
- **Key**: maintained sanitizer with an allow-list, applied just before rendering, plus server validation.

### Output Encoding
- **Use**: untrusted data in HTML, attributes, scripts or URLs.
- **Avoid**: rich HTML, which needs a sanitizer.
- **Key**: encode for the exact context; keep framework escaping on.

### PII Redaction
- **Use**: logs, analytics and error reports.
- **Avoid**: treating it as a substitute for collecting less.
- **Key**: one shared redactor at the exit; allow-list fields.

### SameSite Cookie
- **Use**: session and auth cookies.
- **Avoid**: `None` without a real cross-site need; `Strict` when users arrive from external links.
- **Key**: `Lax` for most apps, with `Secure` and `HttpOnly`; one layer only.

### Secure Token Storage
- **Use**: login flows with session or refresh tokens.
- **Avoid**: `localStorage` and `sessionStorage` for credentials.
- **Key**: long-lived tokens in HttpOnly cookies, short-lived access token in memory.

### Subresource Integrity
- **Use**: pinned third-party files from a CDN.
- **Avoid**: URLs whose content changes.
- **Key**: `integrity` plus `crossorigin="anonymous"`; self-hosted fallback.

### Trusted Types
- **Use**: apps that build HTML dynamically and want one auditable path.
- **Avoid**: relying on it alone where browser support is uneven.
- **Key**: a narrow sanitizing policy, report-only first, no permissive default policy.

## Styling

### CSS Modules and Scoped Styles
- **Use**: component apps where class names clash.
- **Avoid**: no build step; highly dynamic values, which suit custom properties.
- **Key**: it scopes class names only. Descendant selectors still reach child components.

## Testing

### Component Testing
- **Use**: user-visible behavior of one component, including loading, empty and error states.
- **Avoid**: pure logic, multi-page flows, and layout, which a simulated DOM cannot check.
- **Key**: query by role and name, interact as a user, assert visible output.
