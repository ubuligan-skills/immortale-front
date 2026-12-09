# Composer and reply controls

## Prompt input

Use a `<textarea>` with a label inside a real `<form>`. The form gives correct semantics and, with a server action, can work before scripts load.

```ts
function onKeyDown(e: KeyboardEvent) {
  if (e.key !== 'Enter' || e.shiftKey) return
  if (e.isComposing || e.keyCode === 229) return // confirming IME text, not sending
  e.preventDefault()
  form.requestSubmit()
}
```

In React, read `e.nativeEvent.isComposing`. The `229` check covers browsers that report composition late.

- Trim and reject empty prompts in the submit handler, so that button and keyboard behave the same.
- While a reply is active, the submit handler must also refuse to send. A disabled button alone does not stop Enter.
- Clear the field and reset its height after a successful send. If the request fails before it is accepted, restore the text.
- Tell users about Shift+Enter, because Enter-to-send is not universal. On touch keyboards, consider letting Enter add a line and sending only with the button.

**Growing with content**: use CSS `field-sizing: content` with a `max-height` where supported. Otherwise set the height to `auto` and then to `scrollHeight` on input, up to the maximum.

## Send and stop button

- Show stop for as long as a reply is active, including before the first token.
- Give each state its own accessible name: "Send message", "Stop generating".
- Swap in place and keep keyboard focus. If two separate buttons are used, move focus deliberately so that it does not fall back to `body`.
- Make stop `type="button"` so that it does not submit the form.
- Return to send as soon as the reply ends.

## Regeneration

1. Append an empty variant to the assistant message and show it.
2. Request a reply with the history up to, but not including, that assistant message.
3. Stream into the new variant with the same code as a normal reply, including stop and retry.
4. Provide previous and next controls with a position such as "2 of 3".

Rules:

- Offer it on the latest turn only. Later turns depend on the answer that was shown when they were written.
- Send the variant that is shown as part of the history for the next prompt.
- Decide how the pager behaves during streaming. Disabling it is simplest.
- If variants are nearly identical, add an instruction to take a different approach. Adjust temperature only if the model supports it.

## Editing an earlier prompt

Everything after the edited message was based on the old text. Remove it and generate again, and warn the user first if substantial content will be lost. If the product must keep both paths, model the conversation as a tree; do not simulate it with variants.

## Other controls

- Copy should copy the source text of the shown variant, and confirm through the status region.
- Retry after an error reuses the same prompt. Do not append the user message a second time.
- Reveal controls on keyboard focus as well as on hover, and keep them visible on touch devices.
