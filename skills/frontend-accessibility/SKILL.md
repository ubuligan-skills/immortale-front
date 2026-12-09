---
name: frontend-accessibility
description: Builds and fixes accessible web interfaces, covering semantic HTML, form labels and errors, focus management, modal focus containment, keyboard navigation, ARIA roles and states, live region announcements and reduced motion. Use when creating or changing forms, dialogs, menus, tabs, comboboxes, toasts or other interactive UI, when handling focus after navigation, or when the user mentions a11y, WCAG, screen readers, keyboard support or an accessibility audit.
license: MIT
metadata:
  version: "1.0.0"
---

# Frontend Accessibility

Every user must be able to find, understand and operate the interface, with or without a mouse or a screen.

## Workflow

1. **Choose the native element first.** It brings role, focus and keyboard behavior without extra code.
2. **Define the interaction** before writing a custom widget: which keys work, where focus goes and what is announced.
3. **Read the relevant reference**:
   - `references/forms.md` for labels, errors and validation.
   - `references/focus-and-keyboard.md` for dialogs, view changes, deletion, tab order and keys.
   - `references/aria-and-announcements.md` for custom widgets, toasts and status messages.
4. **Implement** with existing project components. Fix a defect in the shared component, not in each place it is used.
5. **Verify** with the checks below.

## Native first

| Need | Use |
| --- | --- |
| Action | `<button type="button">` |
| Navigation | `<a href>` |
| Modal | `<dialog>` with `showModal()` |
| Show and hide content | `<details>` and `<summary>`, or a button with `aria-expanded` |
| Choose from a list | `<select>`, or radio buttons for a few options |
| Page regions | `header`, `nav`, `main`, `aside`, `footer` |
| Group of controls | `<fieldset>` and `<legend>` |
| Tabular data | `<table>` with `<th scope>` |

- Choose heading levels by document structure and set their size with CSS.
- Keep DOM order the same as visual order.
- Put a "Skip to content" link first on pages with repeated navigation.

## Rules

- Never remove a focus outline without a visible `:focus-visible` replacement.
- Never communicate by color, hover, position or motion alone.
- Give every control an accessible name that contains its visible text.
- Provide a keyboard and a single-pointer alternative for dragging.
- ARIA changes what is announced, never what happens. No ARIA is better than wrong ARIA.
- Respect `prefers-reduced-motion`.
- If focus should move, move it. If the user only needs to hear something, use a live region. Do not do both for the same change.

## Verification

- [ ] Complete the task with the keyboard only: Tab, Shift+Tab, Enter, Space, arrows, Escape.
- [ ] Focus is always visible and never disappears to the top of the page.
- [ ] Every control has a name, role and state in the browser's accessibility tree.
- [ ] Errors and status messages are announced once.
- [ ] The page works at 200% zoom and at a width of 320 CSS pixels.
- [ ] An automated checker such as axe-core reports no violations.

Automated tools find only part of the problems. Be clear about what was not tested with a real screen reader, and recommend it for new custom widgets. Do not claim WCAG conformance from automated results.
