# Choosing a CSS strategy

## Options

| Option | Strong fit | Cost |
| --- | --- | --- |
| BEM or similar naming | Several teams, server templates, designer-led blocks, no build step | Depends on discipline and review |
| CSS Modules or framework-scoped styles | Component applications and shared libraries | Needs a build step; third-party global CSS can still interfere |
| Utility-first, such as Tailwind | Fast product work, consistent spacing and color | Long class lists; needs tokens, linting and component extraction |
| Runtime CSS-in-JS | Styles that depend strongly on props and themes | Runtime work, limits with server components |
| Build-time CSS-in-JS | Typed styles without runtime cost | Build integration, smaller communities |

## Deciding questions

- Is there a build step, and does the framework already include scoping?
- Is there a design system with tokens, or is it still developing?
- Who writes styles: frontend developers, designers, several teams?
- Are styles rendered by server components or in large lists, where runtime cost matters?
- What does the existing code use? Consistency usually wins.

## Defaults

- Component application without a strong preference: scoped styles or utilities, plus tokens.
- Published component library: CSS Modules or plain CSS with custom properties, so that consumers need no special tooling.
- Combining is fine if roles are clear, for example utilities for layout and scoped styles for complex components. Write the rule down.

## In every case

- Design tokens as custom properties are the single source for color, spacing, type and radius.
- Cascade layers (`@layer`) make the order of resets, libraries and overrides explicit.
- Enforce with a linter.

## Working with CSS Modules

```css
.card { padding: var(--space-4); }
.card[data-selected='true'] { border-color: var(--color-accent); }
```

- Only class names are made unique. A selector such as `.card h2` still affects headings of child components, so give the heading its own class.
- Pass dynamic values with custom properties: `style={{ '--progress': value }}`.
- Use `:global()` only for markup you do not control.
- Use `composes` sparingly, for shared rules within the design system.
- Generated types catch misspelled class names.

## Common mistakes

- Runtime styles with a new value for each list item. Use a custom property instead.
- Copying the same long utility list. Extract a component, not a CSS class.
- Hard-coded values that drift from the design system.
- Deep names such as `block__element__child`. They describe the DOM, not the component.
