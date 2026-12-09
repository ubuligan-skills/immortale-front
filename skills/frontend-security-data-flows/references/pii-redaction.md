# PII redaction

Personal data often leaks through helpful tools: an error report with a request body, an analytics event with an email in the URL, a log of a form object.

## Order of preference

1. Do not collect it.
2. Send an internal id instead of the personal value.
3. Redact at the boundary.

## Design

- Put one shared redactor at the point where data leaves the application. Every logger, analytics client and error tracker uses it. Separate scrubbing per tool will drift apart.
- Allow-list the fields that may leave. Unknown fields are dropped by default, so a new field is safe until someone approves it.
- Use a deny-list of sensitive keys and text patterns only as a second layer.

```ts
const SAFE_FIELDS = new Set(['event', 'route', 'status', 'durationMs', 'errorCode', 'message'])

const maskText = (s: string) =>
  s
    .replace(/[^\s@]+@[^\s@]+\.[^\s@]+/g, '[EMAIL]')
    .replace(/\b\d(?:[ -]?\d){12,18}\b/g, '[CARD]')
    .replace(/\bBearer\s+\S+/gi, 'Bearer [TOKEN]')

export function redact(event: Record<string, unknown>) {
  const out: Record<string, unknown> = {}
  for (const [key, value] of Object.entries(event)) {
    if (!SAFE_FIELDS.has(key)) continue
    if (typeof value === 'string') out[key] = maskText(value)
    else if (typeof value === 'number' || typeof value === 'boolean') out[key] = value
  }
  return out
}
```

This version deliberately drops nested objects. If nested data is needed, allow specific paths.

## Places that are often missed

- JSON stored as a string: parse it and filter its fields. Key-based rules do not see inside strings.
- URLs: query strings and path segments can contain emails, search terms and reset tokens.
- Error messages and stack traces that include user input.
- Breadcrumbs, console capture and session replay. Configure masking in the tool, because your redactor may not see that data.
- Request headers, especially `Authorization` and `Cookie`.
- Third-party SDKs that collect automatically and bypass your code.
- AI conversations, which can contain anything.

## Connecting tools

Use the hook that runs before sending, for example `beforeSend` and the breadcrumb hook in Sentry. If redaction throws, drop the event; do not send it unfiltered.

## Balance

Keep the fields needed for debugging: route, status, error code, duration and request id. Logs that contain only placeholders lead people to bypass the redactor.

## Verification

Write a test that passes an object with an email, card number, token, nested object and JSON string through the redactor, and asserts that none of them remain. Then trigger one real event in a test environment and inspect the network payload.
