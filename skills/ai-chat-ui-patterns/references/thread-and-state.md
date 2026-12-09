# Thread and state

## Data model

```ts
type ReplyStatus = 'thinking' | 'streaming' | 'complete' | 'stopped' | 'error'

type Variant = { id: string; text: string; status: ReplyStatus; error?: string }

type Message =
  | { id: string; role: 'user'; text: string }
  | { id: string; role: 'assistant'; variants: Variant[]; shown: number }
```

If the product will never offer regeneration, store `text` and `status` directly on the assistant message. Do not add variants for a need that does not exist.

Derive "is the thread busy" from the messages. A separate top-level `isStreaming` flag will eventually disagree with them.

## Sending a message

1. Trim the prompt and reject an empty one.
2. Generate ids for the user message and the assistant reply.
3. Append both in one update: the prompt, and an empty reply with status `thinking`.
4. Start the request with the reply id in scope.
5. On the first text, set `streaming`. Append every chunk to that id.
6. Set the final status exactly once.

## One reducer

Send every change through one function with explicit actions, such as `send`, `chunk`, `finish`, `stop`, `fail`, `regenerate`, `showVariant`.

- Ignore chunks for a reply that has already ended. This settles the race where stop is pressed as the last token arrives: the first ending wins.
- Update immutably, so that only the changed message renders again.
- Keep the network code outside the reducer, where it only dispatches actions. The reducer can then be tested without a network.

## Rendering

- Key by message id.
- Render user and assistant content differently for role, and add a visible label for `stopped` and `error`. Do not rely on color alone.
- For long threads, first make sure finished messages do not render again on each chunk. Add virtualization only if it is still slow, because it complicates auto-scroll, find-in-page and screen reader navigation.

## Thinking indicator

- Render it inside the assistant message slot while the reply is active and its text is empty. Streamed text then replaces it in place, without a jump.
- Use a static version when the user prefers reduced motion.
- Show phase labels such as "Searching files" only if the server reports that phase. Never invent progress.
- For long agent work, show real events or elapsed time.

## Announcements

Keep one visually hidden `role="status"` element in the page from the start, separate from the thread.

- Set it to a short text such as "Assistant is replying" when the prompt is sent.
- When the reply ends, set it to the finished text, or to a short notice if the reply is long.
- Announce stopped and failed outcomes too.
- Do not make the message list itself a live region while tokens stream. That announces fragments, and a second region announces everything twice.

## Saving and restoring

- When restoring a thread, convert any `thinking` or `streaming` status to `stopped`, unless the server supports resuming the stream.
- Conversations can contain personal data. Keep them out of analytics and error reports.
