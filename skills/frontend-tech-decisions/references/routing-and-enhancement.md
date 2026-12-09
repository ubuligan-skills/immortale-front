# Routing and progressive enhancement

## Contents

- How much should depend on JavaScript?
- Enhancing in layers
- Client-side routing
- Verification

## How much should depend on JavaScript?

Decide per area of the product and write it down:

| Approach | Fits | Baseline without JavaScript |
| --- | --- | --- |
| HTML first, enhanced | Content, marketing, search, checkout, sign-in | Reading, links and forms work |
| Mixed | Products with public pages and an application | Public pages work; the application explains its requirement |
| JavaScript first | Collaborative editors, design tools, complex dashboards | A clear message |

Scripts fail for many reasons besides being disabled: a weak connection, a blocked CDN, an extension, an error in another script, an old browser.

## Enhancing in layers

1. Render meaningful HTML on the server, with real links and forms.
2. Add CSS. Use `@supports` for newer features.
3. Add behavior with script, after checking that the feature exists.

```ts
if ('share' in navigator) {
  shareButton.hidden = false
}
```

- Detect features, never browser names.
- Show controls that need script only when the script is running.
- An enhanced form sends to the same endpoint as the plain form, with the same server validation.
- Prefer native elements to replacements that must rebuild keyboard and focus behavior.

## Client-side routing

It updates the view without a full page load, so state such as a playing video or an open panel survives.

| Choose | When |
| --- | --- |
| Full page navigation | Content sites. Simple, and the browser handles focus, scroll and history |
| Framework router with server rendering | Public pages that also need application behavior |
| Client-only router | Applications behind a login |
| Hash routing | Static hosts that cannot serve the app for every path |

Use the framework's router. If you must write or review one, check that it:

- Uses real `<a href>` links, and intercepts only plain left clicks to the same origin. Leave alone modified clicks, `target`, `download` and external links.
- Uses `pushState` for a new view and `replaceState` for corrections and redirects. Handles `popstate` for back and forward.
- Moves focus to the new view's heading and updates the document title.
- Scrolls to the top for new views, restores the position on back, and supports fragment links.
- Cancels loading for a view the user has already left.
- Removes its listeners when destroyed.
- Loads code per route, with loading and error states.

The server must return the app for each valid path, or a reload on a deep link gives a 404. Return a real 404 status for unknown paths where possible.

Route guards improve the experience but do not protect data. The server must check permission for each request.

## Verification

- [ ] Main flows work to the documented baseline with JavaScript disabled.
- [ ] The page is usable on a slow connection before scripts finish.
- [ ] Reload works on every route.
- [ ] Back and forward restore the view and scroll position.
- [ ] Open in new tab works on every link.
- [ ] Focus and title change with the view.
