---
name: ai-chat-ui-patterns
description: Builds and fixes AI chat interfaces, covering message thread state, prompt composer, streaming replies, thinking indicator, stop generation, regeneration with variants, auto-scroll, partial-text recovery and screen reader announcements. Use when creating, extending or debugging a chatbot, assistant or copilot UI, any frontend that displays streamed LLM output, or issues such as flickering markdown, broken stop buttons, lost partial replies or Enter sending during IME input. Framework-neutral.
license: MIT
metadata:
  version: "1.0.0"
---

# AI Chat UI Patterns

Loading, success and error do not describe a model reply. A reply arrives gradually, can be stopped on purpose and can fail while still being useful. Model that explicitly and most chat bugs disappear.

## Reply lifecycle

```text
idle -> submitted -> thinking -> streaming -> complete
                        |            |-----> stopped
                        |            |-----> error
                        |-----> stopped | error
```

| Status | Show | Available action |
| --- | --- | --- |
| submitted, thinking | The user's message and an indicator in the reply slot | Stop |
| streaming | Text as it arrives | Stop |
| complete | Full reply | Follow up, copy, regenerate |
| stopped | Partial text, labeled as stopped | Regenerate, follow up |
| error | Partial text if any, and the reason | Retry |

A model refusal is a normal completed message, not an error.

## Workflow

1. **Inspect what exists.** Find the transport (SSE, raw text stream or SDK), where messages are stored and whether an SDK already manages status. Extend it; do not build a second state system beside it.
2. **Get the thread model right first.** Status belongs to each message, not to the page. Read `references/thread-and-state.md`.
3. **Connect streaming and stop together.** A stream without cancellation is unfinished. Read `references/streaming-and-stop.md`.
4. **Build the composer and reply controls.** Read `references/composer-and-controls.md`.
5. **Verify** with a fake stream, using the checks below.

Read only the references that the task needs.

## Rules that prevent most defects

- Create the reply's id before sending the request, and address every chunk to that id.
- Never key or update messages by array index.
- Stop must cancel the network request and the server's upstream model call, not just hide the text.
- Treat `AbortError` as `stopped`. Do not show or log it as a failure.
- Keep partial text after a stop or an error.
- Allow one active reply per thread unless the product needs more. Block sending during it, but keep the text field editable.
- Auto-scroll only while the user is near the bottom.
- Announce "thinking" once and the finished reply once. Never announce each token.
- Treat model output as untrusted. Sanitize rendered markdown or HTML and allow only safe link protocols.
- Keep provider API keys on the server.

## Verification

Use a fake stream that can be controlled, so that each case is repeatable:

- [ ] Long delay before the first token: the indicator appears in the reply slot.
- [ ] Stop before the first token, mid-stream, and as the last token arrives.
- [ ] After stop, the server log shows that the upstream call was canceled.
- [ ] Connection drops mid-stream: partial text stays and retry works.
- [ ] A multi-byte character, such as an emoji, split across chunks renders correctly.
- [ ] An event split across chunks is parsed correctly.
- [ ] Scrolling up during a reply is not overridden.
- [ ] Enter during IME composition does not send.
- [ ] Regenerate keeps the previous answer reachable.
- [ ] Keyboard-only use works, and a screen reader is not flooded.

Report any check you could not run.
