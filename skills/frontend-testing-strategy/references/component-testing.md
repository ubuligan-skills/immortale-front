# Component testing

## Contents

- Structure
- Queries
- States to cover
- Mocking
- Test data
- Flaky tests
- What a simulated DOM cannot check

## Structure

Render, act as a user, and check what the user would notice.

```tsx
test('shows an error and keeps the input when saving fails', async () => {
  const user = userEvent.setup()
  const save = vi.fn().mockRejectedValue(new Error('offline'))
  render(<ProfileForm onSave={save} />)

  await user.type(screen.getByLabelText('Name'), 'Aysel')
  await user.click(screen.getByRole('button', { name: 'Save' }))

  expect(await screen.findByRole('alert')).toHaveTextContent('could not save')
  expect(screen.getByLabelText('Name')).toHaveValue('Aysel')
})
```

- Name the test after the behavior, not the function.
- Check one behavior per test. Several assertions about the same behavior are fine.
- Prefer `userEvent` to low-level events. It also produces focus and key events, and respects disabled controls.

## Queries

In order of preference:

1. `getByRole` with `name`
2. `getByLabelText` for form fields
3. `getByText` for other content
4. `getByTestId` only if nothing else is suitable

If an element cannot be found by role or label, the component may have an accessibility problem. Fix the component first.

- `getBy` for what must be present now.
- `findBy` for what appears later.
- `queryBy` only to check that something is absent.

## States to cover

- Success
- Loading: a promise that never settles
- Failure: a rejected promise, then retry
- Empty result
- Limits: very long text, zero, one and many items
- Keyboard use for interactive components
- Callbacks: called with the right value, and not called twice

## Mocking

- Mock the network at the request level, for example with Mock Service Worker. The component's own data code is then tested too.
- Pass callbacks as mock functions.
- Use real providers, router and store through a shared render helper, with a fresh instance for each test.
- Control time with fake timers where behavior depends on it, and restore them afterward. Configure `userEvent` to advance the fake timers, or it will hang.
- If a test needs many mocks, it is either at the wrong level or the component has too many responsibilities.

## Test data

Use builders with sensible defaults, so that each test shows only what matters:

```ts
export const buildUser = (over: Partial<User> = {}): User => ({
  id: 'user-1',
  name: 'Test User',
  role: 'member',
  ...over,
})

const admin = buildUser({ role: 'admin' })
```

Keep builders near the types they create. Do not share mutable objects between tests.

## Flaky tests

| Cause | Fix |
| --- | --- |
| Fixed delay | Wait for a visible result with `findBy` |
| Action inside `waitFor` | Act once outside, and only assert inside |
| Missing `await` | Await every user action and async query |
| State shared between tests | Reset stores, caches, storage and handlers |
| Real date or random value | Inject or freeze it |
| `act` warning | Wait for the update that the test did not expect |

Do not hide the cause with automatic retries or longer timeouts.

## Snapshots

Large snapshots are updated without being read. Use small, focused ones for stable output, or replace them with explicit assertions.

## What a simulated DOM cannot check

jsdom has no layout or painting. It cannot detect overlap, scrolling, responsive behavior, contrast, or real focus visibility. Use browser-based component tests, visual tests or end-to-end tests for those.

An automated check with axe finds missing names and invalid ARIA in component tests, but not a confusing focus order or unclear announcements.
