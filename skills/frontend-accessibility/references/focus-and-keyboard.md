# Focus and keyboard

## Contents

- Where focus goes
- Dialogs
- Expected keys
- Roving tabindex
- Common mistakes

## Where focus goes

| Event | Move focus to |
| --- | --- |
| Dialog opens | The first useful control, or the heading if the content must be read first |
| Dialog closes | The element that opened it, or a logical neighbor if that element is gone |
| Client-side view change | The new view's main heading |
| Item deleted | The next item, the previous item if it was last, or the list heading if empty |
| Accordion or disclosure toggles | Nowhere; stay on the trigger |
| Toast appears | Nowhere; announce it |
| First page load | Nowhere |

- Make a heading focusable from script with `tabindex="-1"`.
- Move focus after the framework has updated the DOM. Calling `focus()` on an element that is not rendered or still hidden does nothing.
- On back and forward navigation, restore the previous position where possible.

## Dialogs

Prefer the native element. `showModal()` makes the rest of the page inert, closes on Escape and returns focus to the opener in most cases.

```html
<dialog id="confirm" aria-labelledby="confirm-title">
  <h2 id="confirm-title">Delete project?</h2>
  <form method="dialog">
    <button value="cancel" autofocus>Cancel</button>
    <button value="delete">Delete</button>
  </form>
</dialog>
```

If a custom overlay is unavoidable:

1. Save `document.activeElement`.
2. Use `role="dialog"`, `aria-modal="true"` and a label.
3. Set `inert` on the rest of the page. It blocks focus, clicks and the screen reader's virtual cursor, which handling Tab alone does not.
4. Move focus inside.
5. If Tab must be wrapped by hand, find the focusable elements on each key press. A stored list becomes outdated. Skip disabled, hidden and `tabindex="-1"` elements.
6. Support Escape and a visible close button.
7. On close, remove `inert` first, then restore focus.

Only the top dialog should handle keys when dialogs are nested. Better still, avoid nesting.

## Expected keys

| Widget | Keys |
| --- | --- |
| Button | Enter, Space |
| Link | Enter |
| Tabs | Arrows between tabs, Home, End |
| Menu | Arrows, Enter, Escape closes and returns focus, typing jumps to an item |
| Combobox | Arrows through options, Enter selects, Escape closes |
| Dialog | Tab stays inside, Escape closes |
| Radio group | Arrows |

Follow the WAI-ARIA Authoring Practices for a widget that is not listed. Do not invent keys.

Application shortcuts:

- Ignore them while the user is typing in a field.
- Do not override browser or screen reader shortcuts.
- Let users turn off or change single-character shortcuts.
- Call `preventDefault()` only for keys you handled.

## Roving tabindex

A composite widget has one Tab stop, and arrows move inside it. Set `tabindex="0"` on the current item and `tabindex="-1"` on the others. On an arrow key, update both values and call `focus()` on the new item.

When focus must stay in a text field, as in a combobox, use `aria-activedescendant` with the id of the highlighted option, and scroll that option into view yourself.

## Common mistakes

- `tabindex` greater than 0, which breaks the natural order.
- Menus that open only on hover.
- Focus left on a link that no longer exists after navigation.
- Focus moved during typing or on every small update.
- A sticky header that covers the focused element; use `scroll-padding`.
