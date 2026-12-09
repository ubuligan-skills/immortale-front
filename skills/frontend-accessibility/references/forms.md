# Accessible forms

## Example

```html
<form novalidate>
  <label for="email">Email <span aria-hidden="true">*</span></label>
  <input id="email" name="email" type="email" autocomplete="email" required
         aria-invalid="true" aria-describedby="email-hint email-error">
  <p id="email-hint">We send the receipt here.</p>
  <p id="email-error">Enter an email address, such as name@example.com.</p>
  <button>Continue</button>
</form>
```

## Labels and structure

- Give each input a visible label with matching `for` and `id`, or wrap the input in the label.
- A placeholder is not a label. It disappears while typing and often has low contrast.
- Generate ids with the framework's stable id helper when a component can appear more than once.
- Use `required`. Adding `aria-required` to the same native input is redundant. Hide a decorative asterisk and explain its meaning once.
- Group radio buttons, checkboxes and related fields with `fieldset` and `legend`.
- Use the right `type`, `inputmode` and `autocomplete`.

## Errors

- Validate on submit. After a field has an error, re-check it on change or blur. Do not announce on every keystroke.
- Set `aria-invalid="true"` only while the field is invalid.
- Link the error with `aria-describedby`, and reference only ids that exist at that moment.
- Say what is wrong and how to fix it. "Invalid value" is not enough.
- Do not rely on red alone. Use text, optionally with an icon.

After a failed submit, choose one approach:

- **Short form**: move focus to the first invalid field. Its linked error is read with it.
- **Long form**: move focus to an error summary that links to each field.

For an error that appears without a focus change, such as a failed save, use `role="alert"`. Avoid giving every field error this role, because several will then be announced at once.

`novalidate` turns off browser messages so that yours can be used. If scripts may not load, add it from script so that native validation remains as the fallback.

## Submitting

- Keep the submit button enabled while the form is incomplete, and explain problems on submit. A disabled button does not say why.
- While saving, prevent a second submission and change the visible label, for example to "Saving...".
- Keep entered values after an error.
- After success, announce it or move focus to the confirmation heading.

## Common mistakes

- Error text that is visible but not linked to its field.
- Custom select or date picker without keyboard support.
- Label text that differs from the accessible name.
- Focus that moves to the next field automatically.
