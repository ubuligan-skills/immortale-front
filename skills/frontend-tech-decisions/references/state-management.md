# Choosing a state management approach

## Classify first

| Kind | Examples | Best place |
| --- | --- | --- |
| Derived | Filtered list, totals | Compute it; do not store it |
| UI | Open panel, hover | Local component state |
| URL | Filters, tab, page, search | Query string or path |
| Form | Values, errors, touched fields | Local state, or a form library if complex |
| Server | Users, orders | Framework loader or server-state library |
| Shared client | Cart before login, editor selection | Lifted state, then a store |

Much of what is placed in global stores is server data or belongs in the URL. After moving those, little usually remains.

## Escalation ladder

1. **Local state.** The default.
2. **Lifted state.** Siblings need it, so the nearest common parent owns it.
3. **Context or injection.** Many depths need a value that changes rarely, such as theme, locale or current user.
4. **Store library.** Many distant consumers read and write values that change often, and need to subscribe to parts of them.

A step up needs a reason that you can point to in the code. Passing a prop through two levels is not a problem.

Beside the ladder:

- **Server-state library**: when API data is cached, shared, refreshed or updated optimistically.
- **State machine**: when there are many states with strict transitions, such as checkout or media recording.

## Deciding questions

- How many components need it, and how far apart are they?
- How often does it change?
- Does the server own it?
- Should it survive a reload, or be shareable as a link?
- Is the decision easy to reverse?

## Common mistakes

- Copying server data into a client store. You then maintain a second cache, and it becomes outdated.
- Frequently changing values in one large context. Every consumer updates. Split the context or use a store with selectors.
- Storing the same fact twice. Store the id of the selected item, not a copy of the item.
- Copying props into state to "initialize" it, then missing later changes.
- Creating one store instance for a whole server. Requests of different users would share data. Create it per request.
- Not resetting user-specific state at logout.

## Introducing a store

Keep stores small and organized by feature. Export hooks or selectors instead of the raw store, so that the library can be replaced. Update state through named actions, and keep server requests out where a server-state tool is in use.
