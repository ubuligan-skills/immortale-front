# Component APIs

## Contents

- Props
- Composition
- Controlled and uncontrolled
- Events
- Changing an API
- Common mistakes

## Props

Replace groups of booleans with one union:

```ts
// Four combinations per pair, some of them meaningless
type Before = { primary?: boolean; danger?: boolean; small?: boolean; large?: boolean }

// Only valid choices
type After = { variant?: 'primary' | 'danger' | 'neutral'; size?: 'sm' | 'lg' }
```

Use a discriminated union when some props are valid only together:

```ts
type Props =
  | { kind: 'link'; href: string }
  | { kind: 'button'; onPress: () => void }
```

- Make a prop required if the component is meaningless without it. A default that hides a missing value turns a compile error into a production bug.
- Choose the default that is safe and most common.
- Name by purpose (`tone="danger"`), not by appearance (`red`).
- Forward remaining native attributes to one documented element, usually the root or the input. Type them from the native element, and merge `class`, `style` and event handlers instead of replacing them.
- For web components, pass strings through attributes, and objects and functions through properties.

## Composition

**Children or slots** keep the structure fixed while the content varies. If props such as `headerIcon`, `headerTitle` and `headerAction` keep growing, replace them with one `header` slot.

**Render props or scoped slots** suit a component that owns state, such as the highlighted index, while the caller decides how an item looks.

**Compound components** suit parts that share implicit state:

```tsx
<Tabs defaultValue="profile">
  <Tabs.List>
    <Tabs.Tab value="profile">Profile</Tabs.Tab>
    <Tabs.Tab value="billing">Billing</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel value="profile">...</Tabs.Panel>
  <Tabs.Panel value="billing">...</Tabs.Panel>
</Tabs>
```

Give a clear error when a part is used outside its parent.

**Prop drilling**: first try passing the composed element down, so that the layers between do not need its data. Use context or injection for values needed at many depths that rarely change.

**Generics** let data-driven components keep the item type: `Table<Row>` gives callers a typed `renderCell`.

## Controlled and uncontrolled

- **Controlled**: the parent passes `value` and `onChange`, and owns the state.
- **Uncontrolled**: the component owns the state, and the parent may pass `defaultValue`.

Support both for general inputs when practical. Decide the mode by whether `value` is provided, and do not allow switching during the component's life. Do not copy `value` into internal state, because the two will drift apart.

## Events

- Name callbacks for what happened: `onSelect`, `onOpenChange`.
- Pass the useful value first, such as `onSelect(item)`. A raw DOM event exposes internal structure.
- Type the signature explicitly.
- Document whether a callback can prevent the default action.

## Changing an API

Adding is easy and removing is not, so release the smallest useful version. To remove a prop, keep the old one working for a period with a deprecation note, and migrate the callers in the repository.

## Common mistakes

- A new prop for every variant request. Ask whether it is really a different component.
- Wrappers that only set defaults and hide the original API.
- A `className` escape hatch used to restyle internals. Provide a variant or a design token.
- Blind prop spreading that places unknown attributes on the DOM.
