# Foundations and budgets

## Contents

- Six foundations with review questions
- Performance budgets

## Six foundations

### 1. Accessibility

Accessibility is designed into the architecture from the first day, because retrofitting it means rewriting components.

- Do shared components provide labels, keyboard support and focus handling, or is each caller expected to add them?
- Can the main flows be completed with a keyboard only?
- Is anything communicated only by color, hover or animation?

### 2. Component-driven architecture

Interfaces are assembled from small reusable components instead of being built as whole pages.

- Can a component be rendered on its own, with props, outside its page?
- Is the same UI implemented more than once with small differences?
- Do shared components know about one specific screen?

### 3. Logical separation of concerns

Code is organized by feature. Files that change together live together, and each layer has a clear job.

- How many distant folders must change to add one field to a feature?
- Do raw backend field names reach the rendering code?
- Can business rules be tested without rendering anything?
- Do features import each other's internals instead of a public entry point?

### 4. Performance

Performance is planned into the architecture and protected by budgets, not addressed after complaints.

- Is code for rare features loaded by everyone?
- Is there a budget, and does anything fail when it is exceeded?
- Do images, fonts and late content reserve their space?

### 5. Resilience

Failure and recovery are designed from the start.

- What does the user see if this request fails, hangs or returns nothing?
- Does one broken widget take down the page?
- Is there a way forward from every error state?

### 6. Progressive enhancement

Core functionality survives when some code fails to load.

- What remains usable before, or without, JavaScript?
- Are native links, forms and controls used as the base?
- Has the team stated which areas truly require JavaScript?

## Performance budgets

Ambitious targets, measured on a 4G connection with the CPU slowed 4x:

| Metric | Target |
| --- | --- |
| Largest Contentful Paint | under 1 s |
| Layout shift | none |
| Initial JavaScript | under 5 KB |
| Fonts | under 100 KB |
| Total transfer | under 200 KB |

These suit content-first pages. Most framework applications exceed the JavaScript figure with the runtime alone, so do not report that as a defect by itself. Use the project's own budget if it has one. Otherwise recommend setting one, with the widely used "good" Core Web Vitals thresholds as the minimum: LCP within 2.5 s, INP within 200 ms, CLS within 0.1, at the 75th percentile of real visits.

In a review, the useful question is usually the difference: how much does this change add, and who pays for it?
