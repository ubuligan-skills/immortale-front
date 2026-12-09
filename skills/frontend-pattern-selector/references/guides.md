# Decision guides

Each guide gives the options, the deciding questions and the usual mistakes.

## Contents

1. Accessible interactions
2. Progressive enhancement
3. CSS strategy
4. Framework
5. Realtime networking
6. State management
7. Component APIs
8. AI response states
9. Async UX states
10. Securing data flows
11. Testing strategy

## 1. Accessible interactions

- **Cover**: one logical tab order, contained focus in modals, skip links, expected keys, announced status changes, reduced motion, and ARIA that updates at the same moment as the UI.
- **Process**: put accessibility in the feature spec, automate what can be automated, and still test by hand with a keyboard and a screen reader.
- **Mistakes**: late audits, mouse-only behavior, announcing too much, shortcuts that collide with screen reader keys.

## 2. Progressive enhancement

- **Options**: JavaScript-first for tools such as collaborative editors; HTML-first for content and checkout; mixed, decided per area.
- **Decide by**: what must still work if scripts fail, and who the audience is.
- **Process**: write down the baseline for each area, start with server-rendered HTML, links and forms, then layer enhancements using feature detection.
- **Mistakes**: user agent sniffing, broken back button, fallbacks that nobody tests.

## 3. CSS strategy

- **BEM**: global structured names. Fits several teams or designer-led blocks, but needs governance.
- **CSS Modules**: automatic scoping. Fits shared component libraries.
- **Utility-first**: fast iteration with only used styles shipped. Needs tokens and linting.
- **CSS-in-JS**: styles driven by props and themes. Runtime variants cost render time.
- **Decide by**: team, tooling, design system maturity, performance. Combining is fine when each has a clear role. Use design tokens in every case.

## 4. Framework

- **Decide by**: rendering model, reactivity model, ecosystem, team familiarity, hiring, expected lifespan.
- **Fit**: React for a wide ecosystem with strong in-house conventions; Vue for official routing and state tools; Svelte for small output and experienced teams; Angular for enterprises that want one opinionated framework; Solid for teams willing to build more themselves; Astro, Qwik or Fresh for content-first sites.
- **Principle**: architectural discipline matters more than the choice. Do not migrate for preference alone.

## 5. Realtime networking

- **Polling**: simplest; start here if some delay is acceptable.
- **Server-Sent Events**: one-way push over HTTP.
- **WebSockets**: two-way and low latency; needs reconnection logic and more infrastructure.
- **CRDT or OT**: simultaneous editing of the same content; use an established library.
- **Decide by**: acceptable delay, direction of data, concurrent editing, offline needs, infrastructure limits.
- **Mistakes**: WebSockets where polling suffices, silently discarded edits, missed events after reconnection.

## 6. State management

- **Classify first**: UI, form, server, client or URL state.
- **Escalate in order**: local state, lifted state, dependency injection for rarely changing values, then a global store for many distant consumers. Use a server-state tool for API data and a form library for complex validation.
- **Mistakes**: heavy tools too early, server data copied into a client store, frequently changing values in injected context.

## 7. Component APIs

- **Options**: props for simple configuration; slots for varying content; render props when the parent controls rendering and the component owns state; compound components for coordinated parts; controlled and uncontrolled modes.
- **Process**: start with props and add flexibility for a real need. Adding to an API is easier than removing from it.
- **Mistakes**: too many props, unclear state ownership, wrappers that only set defaults.

## 8. AI response states

- **Lifecycle**: idle, submitted, thinking, streaming, then complete, stopped or error.
- **Principle**: each ending needs a different next step: follow up, restart or retry.
- **Mistakes**: reducing it to loading and done, losing partial text, continuing generation after the user stops, retrying a context-length error without shortening the history.

## 9. Async UX states

- **Map**: idle, pending, success, empty, partial and failed for each request.
- **Scale the indicator**: spinner in a button, skeleton for content, overlay only for critical blocking work, subtle indicator for refreshes.
- **Also decide**: which actions are optimistic and how they roll back, what is retried, and what is canceled when filters or routes change.
- **Mistakes**: ignoring empty and partial, testing only on fast networks.

## 10. Securing data flows

- **Process**: map every entry point, token location and rendering path, then stack layers so that one failure is caught by another.
- **Layers**: CSP and SRI for scripts; sanitization and encoding for content; Trusted Types for DOM writes; CSRF tokens and SameSite for writes; safe token storage and PII redaction for leaks.
- **Mistakes**: trusting one layer, fixing one instance of a repeated cause, checks that depend on memory instead of CI.

## 11. Testing strategy

- **Layers, fast to slow**: logic, component, integration, visual, accessibility.
- **Decide by**: the cheapest layer that can catch the failure.
- **Process**: one integration test per critical journey, coverage judged by critical flows, fast tests on every commit and slower ones on pull requests.
- **Mistakes**: over-mocking, testing implementation details, tolerating flaky tests.
