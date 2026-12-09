# Loading performance

## Contents

- Before splitting
- Code splitting
- Lazy loading
- Images
- Third-party scripts

## Before splitting

Run the bundle analyzer and look for:

- Two versions of the same library.
- A large library used for one function.
- Server-only or development code in the client bundle.
- Imports from a large barrel file that keep unused modules.
- Locale or icon data that is included completely.

Removing 50 KB is better than deferring 50 KB.

## Code splitting

Split where users naturally make a choice:

- Routes. Many frameworks already do this, so check before adding your own.
- Heavy widgets such as charts, editors and maps.
- Features for few users, such as admin tools.

```tsx
const loadChart = () => import('./Chart')
const Chart = lazy(loadChart)

<button onPointerEnter={loadChart} onFocus={loadChart} onClick={openReport}>Show report</button>

<ErrorBoundary fallback={<ChartLoadError />}>
  <Suspense fallback={<ChartSkeleton />}>
    {isOpen && <Chart />}
  </Suspense>
</ErrorBoundary>
```

- Create the lazy component outside rendering. Inside, it is a new component each time and loses its state.
- Preload on hover and focus, so that the click feels immediate.
- A chunk can fail after a deployment, when old files are gone. Keep old assets available for a while, and offer a reload. If you reload automatically, do it only once, to avoid a loop.
- `lazy` may cache a failed load. If so, retry needs a new lazy component or a page reload.
- Very small chunks add request overhead. Very large ones remove the benefit.
- Extract stable vendor code into its own chunk only if it improves caching between releases. Check the analyzer afterward for duplicates.

## Lazy loading

| Load now | Load later |
| --- | --- |
| Content visible on arrival | Content below the fold |
| Main image and critical font | Offscreen images and embeds |
| Code for the likely first action | Chat widgets, rarely used panels |

Do not lazy load dialogs or drawers that users expect to open instantly, unless they are preloaded.

Avoid excessive prefetching. It competes with important requests and uses the visitor's data.

## Images

```html
<!-- Main image -->
<img src="/hero.avif" width="1200" height="600" fetchpriority="high" alt="...">

<!-- Below the fold -->
<img src="/detail.avif" width="600" height="400" loading="lazy" decoding="async" alt="...">
```

- Always set `width` and `height`, or `aspect-ratio`, so that space is reserved.
- Never put `loading="lazy"` on the largest visible image.
- Provide suitable sizes with `srcset` and `sizes`, and use modern formats.
- Native lazy loading is enough in most cases. Use `IntersectionObserver` for other content or custom distances.

## Fonts

Use few families and weights, subset them, serve WOFF2 from your own origin, and choose a `font-display` value deliberately. Adjust fallback font metrics to reduce layout shift.

## Third-party scripts

- Ask first whether the script is needed, and on which pages.
- Load with `defer` or `async`, or after the first interaction.
- For video and chat, show a lightweight placeholder and load the real widget on click.
- Measure with and without each script. They are often the largest cost on the page.
