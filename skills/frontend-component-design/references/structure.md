# Structure

## Single responsibility and separation of concerns

They are different questions:

- **Single responsibility** is about the size of a unit: does this function or component have one job?
- **Separation of concerns** is about layers: does this kind of code belong here?

A typical set of layers:

| Layer | Job | Must not |
| --- | --- | --- |
| Service | Calls the API and maps backend fields to application objects | Know about components |
| Rules | Pure functions for validation, pricing, permissions | Fetch or render |
| Hook or container | Loads data, holds state, connects the layers | Contain detailed markup |
| Presentation | Turns props into UI | Fetch, or know backend names |

```ts
// service: the only place that knows the backend's names
export async function getUser(id: string): Promise<User> {
  const raw = await api.get(`/users/${encodeURIComponent(id)}`)
  return { id: raw.user_id, name: raw.full_name, joinedAt: new Date(raw.created_at) }
}
```

For a small feature, a component and one hook are enough. Add a layer when it removes a real problem, such as an unstable API or rules that need isolated tests. Agree as a team on which layer owns ambiguous work such as date formatting.

Group files by feature first, and by type inside the feature if needed. Move code to a shared folder when a second feature actually uses it.

## Presentational and container

Use this split when:

- The same UI shows data from different sources.
- Visual work and data work happen separately.
- You want to render every state in tests or a component gallery without mocks.

```tsx
type Props =
  | { status: 'loading' }
  | { status: 'failed'; onRetry: () => void }
  | { status: 'ready'; users: User[]; onSelect: (id: string) => void }

function UserList(props: Props) {
  if (props.status === 'loading') return <ListSkeleton />
  if (props.status === 'failed') return <ErrorMessage onRetry={props.onRetry} />
  if (props.users.length === 0) return <EmptyState />
  return (
    <ul>
      {props.users.map((u) => (
        <li key={u.id}>
          <button type="button" onClick={() => props.onSelect(u.id)}>{u.name}</button>
        </li>
      ))}
    </ul>
  )
}
```

A hook or composable is usually better than a wrapper component as the container. In server-rendered frameworks, a server component can take the container role. Do not split a small component that is used once.

Watch for containers that collect every unrelated piece of logic. They need splitting too.

## Barrel exports

An index file defines what a module offers to the outside.

```ts
// features/cart/index.ts
export { CartPanel } from './CartPanel'
export { useCart } from './useCart'
export type { CartItem } from './types'
```

- Export named public items. Avoid `export *`, which exposes internals and hides name conflicts.
- Code inside a module imports its siblings directly, never through its own barrel. That is the usual cause of circular imports.
- Barrels must not import each other in a circle.
- Avoid one barrel for a whole application or large icon set. It slows development builds and tests, and can keep unused code in the bundle.
- Enforce the boundary with a lint rule, because a convention alone will be bypassed.
