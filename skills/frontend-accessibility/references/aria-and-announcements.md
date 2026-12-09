# ARIA and announcements

## ARIA

Use ARIA for custom widgets that HTML cannot express. Three kinds of information:

- **Role**: what it is, such as `tab`.
- **State**: its current condition, such as `aria-selected`.
- **Property**: its relationships, such as `aria-controls` or `aria-labelledby`.

| Widget | Required parts |
| --- | --- |
| Disclosure | `<button aria-expanded>`, optionally `aria-controls` |
| Toggle button | `<button aria-pressed>`; keep the label the same in both states |
| Tabs | `tablist` contains `tab` with `aria-selected` and `aria-controls`; `tabpanel` with `aria-labelledby` |
| Menu of commands | Button with `aria-haspopup` and `aria-expanded`; `menu` contains `menuitem` |
| Combobox | Input with `role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`; `listbox` contains `option` |
| Icon-only button | `aria-label`, with `aria-hidden="true"` on the icon |

- Update the state in the same render as the visual change. Derive both from one value.
- Include required parent and child roles. A `tab` outside a `tablist` is broken.
- Site navigation is a list of links, not `role="menu"`. That role promises application menu keys.
- Do not repeat native semantics, as in `<button role="button">`.
- Never put `aria-hidden="true"` on an element that contains something focusable.
- Prefer visible text and `aria-labelledby` to `aria-label`. Visible text is seen by everyone and is translated reliably.

## Live regions

Use a live region when something changes away from the user's focus and they need to know.

| Content | Use |
| --- | --- |
| Saved, added to cart, result count | `role="status"` (polite) |
| Session expiring, failed payment | `role="alert"` (assertive) |
| Token streams, tickers, progress percentages | Announce start, milestones and end only |

```html
<div id="status" role="status" class="visually-hidden"></div>
```

```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
```

- Render the empty region when the page loads, then change its text. A region inserted together with its message is often missed.
- Use one shared region per page with a small `announce(message)` helper.
- The same text twice in a row is not announced again. Clear the region first, then set the text a moment later.
- Debounce counts that change while the user types.
- Do not hide the region with `display: none` or `hidden`, because that also silences it.
- Keep visible toasts on screen long enough to read, pause them on hover and focus, and make their actions available elsewhere too.

## Motion

```css
@media (prefers-reduced-motion: reduce) {
  .panel { animation: none; transition: none; }
}
```

Replace large movement with a fade or an instant change, and keep the information that the motion conveyed. Provide a pause control for anything that moves automatically for more than five seconds.
