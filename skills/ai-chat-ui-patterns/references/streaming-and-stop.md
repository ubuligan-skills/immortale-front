# Streaming and stop

## Reading the stream

```ts
async function streamReply(body: unknown, signal: AbortSignal, onText: (t: string) => void) {
  const res = await fetch('/api/chat', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
    signal,
  })
  if (!res.ok || !res.body) throw new Error(`Chat request failed: ${res.status}`)

  const reader = res.body.getReader()
  const decoder = new TextDecoder()
  while (true) {
    const { done, value } = await reader.read()
    if (done) break
    onText(decoder.decode(value, { stream: true }))
  }
  const rest = decoder.decode()
  if (rest) onText(rest)
}
```

This reads a plain text stream. Two details matter:

- `{ stream: true }` keeps incomplete multi-byte characters until the next chunk.
- `response.json()` and `response.text()` wait for the whole reply, so they remove streaming.

## Server-Sent Events

A network chunk is not an event. One chunk can contain several events, or half of one.

1. Append decoded text to a buffer.
2. Split off complete events, which end with a blank line. Accept both `\n\n` and `\r\n\r\n`.
3. Keep the incomplete remainder in the buffer.
4. Join the `data:` lines of each event, then parse. Handle the provider's end marker and its error events.

Prefer the provider SDK or an existing parser if the project has one. The browser's `EventSource` supports only GET and cannot set custom headers, so chat requests normally use `fetch`.

An error can arrive inside a stream that started with status 200. Check for it.

## Stop

```ts
const controller = new AbortController()
try {
  await streamReply(body, controller.signal, (text) => dispatch({ type: 'chunk', id, text }))
  dispatch({ type: 'finish', id })
} catch (err) {
  if (controller.signal.aborted) dispatch({ type: 'stop', id })
  else dispatch({ type: 'fail', id, error: toUserMessage(err) })
}
```

- Use one controller per reply, and have the stop button call `controller.abort()`.
- Also abort when the user leaves or switches thread, unless replies are meant to continue in the background.
- On the server, pass the incoming request's abort signal to the upstream model call. Without this, stopped replies continue to cost money.
- If a timeout uses the same controller, record the reason so that a timeout is shown as an error and not as a user stop.

## Smooth rendering

- Collect chunks and update the UI at most once per animation frame. Tokens can arrive faster than the screen refreshes.
- Do not re-parse the whole reply as markdown for each token. Parse completed blocks once and re-render only the last, open block.
- An unclosed code fence makes later text flicker. Render the open block as plain text or as a code block until it closes.
- Sanitize the output of the markdown renderer.

## Auto-scroll

Measure the distance to the bottom before adding content. Follow only if it is small, for example under 80 px. If the user has scrolled up, leave the position alone and show a "Jump to latest" button.

## Failures

| Failure | Response |
| --- | --- |
| Network drop or 5xx before any text | Retry with backoff, a few times |
| Drop after partial text | Keep the text, offer retry |
| 429 | Wait for the time in `Retry-After`, and tell the user |
| Context too long | Shorten or summarize history; the same request will fail again |
| 401 or 403 | Ask the user to sign in, or explain the restriction |
| Refusal | Show as a normal message |

If text appears all at once in production but streams locally, a proxy, compression layer or platform is buffering. Check its settings and the response content type before changing client code.
