---
name: frontend-pattern-selector
description: Maps a frontend problem or symptom to the right pattern or decision guide from a catalog of 41 patterns and 11 guides, explains why it fits, when to avoid it and what to do first. Use when the user asks how to handle a UI problem, which pattern or approach fits, or describes a symptom such as a frozen spinner, flickering content, prop drilling, lost focus, duplicate requests or a slow initial load, without having chosen a solution yet.
license: MIT
metadata:
  version: "1.0.0"
---

# Frontend Pattern Selector

Turn "how should I handle this?" into one recommended pattern, with the reason and the first step.

## Workflow

1. **Restate the problem** as what the user of the interface experiences, or what makes the code hard to change. If the request names a solution ("add memoization"), find the problem behind it first.
2. **Check the code** if it is available. The framework or an installed library may already provide the pattern.
3. **Find candidates** in the symptom tables below.
4. **Read the matching entries** in `references/patterns.md`, or in `references/guides.md` for a choice between approaches. Check the "Avoid" line before recommending.
5. **Recommend one pattern**, plus companions only if it is incomplete without them. Ask a question only when the answer would change the recommendation.

## Symptom to pattern

### Users cannot operate or perceive something

| Symptom | Pattern |
| --- | --- |
| Form errors are missed, or inputs have no clear name | Accessible Forms |
| Clickable elements do not work with the keyboard | Semantic HTML, then Keyboard Navigation |
| Custom tabs, menu or combobox is confusing to a screen reader | ARIA Roles and Attributes, Keyboard Navigation |
| Focus disappears after closing, deleting or navigating | Focus Management |
| Tab reaches the page behind a modal | Focus Trap |
| Toasts or status changes are not announced | Live Regions |

### Waiting and failure

| Symptom | Pattern |
| --- | --- |
| The app looks frozen, or users click twice | Loading State |
| Sections pop in one by one | Async Boundary |
| One broken widget blanks the page | Error Boundary |
| Requests fail silently or show one generic message | Error Handling |
| Temporary network failures reach the user | Retry |
| Old results replace newer ones | Component Lifecycle (cancel stale requests), Debounce |

### AI and chat

| Symptom | Pattern |
| --- | --- |
| One failed or stopped reply affects the whole conversation | Message Thread |
| Enter sends too early, or the input does not fit long prompts | Prompt Input |
| Users wait for the complete reply | Streaming Response |
| Users resend because nothing happens before the first token | Thinking Indicator |
| A wrong reply cannot be interrupted | Stop Generation |
| A new attempt erases the previous answer | Response Regeneration |

### Speed

| Symptom | Pattern |
| --- | --- |
| Large initial bundle | Code Splitting |
| Offscreen images, widgets or third-party scripts load early | Lazy Loading |
| A request runs on every keystroke | Debounce |
| An expensive calculation repeats with the same inputs | Memoization, after profiling |

### Code that is hard to change

| Symptom | Pattern |
| --- | --- |
| A component does too many jobs | Single Responsibility |
| A backend change forces edits across the UI | Separation of Concerns |
| The same UI needs different data sources | Presentational vs. Container |
| One component needs to serve several uses | Props and Attributes |
| Output changes with the same inputs | Pure Component |
| Leaks, or updates after unmount | Component Lifecycle |
| Consumers import a module's internals | Barrel Export |
| Class names collide | CSS Modules and Scoped Styles |
| State is lost on each page navigation | Client-Side Routing |
| UI changes break behavior unnoticed | Component Testing |

### Security

| Symptom | Pattern |
| --- | --- |
| User-written HTML must be rendered | Input Sanitization |
| Untrusted data appears in HTML, attributes, scripts or URLs | Output Encoding |
| Many places write HTML to the DOM | Trusted Types |
| Injected or unexpected scripts could run | Content Security Policy |
| Files come from a third-party CDN | Subresource Integrity |
| Cookie-authenticated writes | CSRF Protection, SameSite Cookie |
| Deciding where to keep tokens | Secure Token Storage |
| Personal data reaches logs or analytics | PII Redaction |

## Choosing between approaches

For these, use `references/guides.md`: framework, CSS strategy, state management, realtime networking, component API design, progressive enhancement, async states, AI response states, accessible interactions, securing data flows, testing strategy.

## Answer format

- **Recommendation**: the pattern, in one sentence that ties it to the user's problem.
- **Why it fits**: the deciding facts.
- **Avoid if**: the condition that would change the answer, and what to use then.
- **First step**: the smallest change that proves the approach, in the project's framework.
- **Companions**: only patterns that are needed for it to work.

## Judgment rules

- Choose the simplest option that solves the problem, and escalate only when real friction appears.
- A native element or existing framework feature is better than a custom implementation.
- "No pattern needed" is a valid answer for small, single-use code.
