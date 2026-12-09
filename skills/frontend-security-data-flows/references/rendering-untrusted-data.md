# Rendering untrusted data

## Contents

- Choosing the control
- Output encoding
- Sanitization
- URLs
- Trusted Types

## Choosing the control

- Plain text, such as names, search terms and error messages: output encoding through normal framework binding.
- User-written or model-written rich HTML or markdown: sanitization.
- Many code paths write HTML: add Trusted Types so that there is one auditable path.

## Output encoding

Escape data for the exact place where it appears. Encoding for one context does not protect another.

| Context | Method |
| --- | --- |
| HTML text | Framework binding or `textContent` |
| HTML attribute | Framework binding; always quote in templates |
| URL query value | `encodeURIComponent` or `URLSearchParams` |
| Data for an inline script | See below |
| CSS value | Custom property set through the DOM API, from validated input |

**Inline script data**: `JSON.stringify` alone is not safe inside a `<script>` element, because a string containing `</script>` ends the element. Also replace `<` with `\u003c`, or use a maintained serializer.

Review every use of `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `dangerouslySetInnerHTML`, `v-html` and `{@html}`. Each should have a sanitizer directly beside it or a reason why the content is trusted.

Common mistakes:

- Encoding before storage and again at output, so users see entities such as `&amp;`.
- Placing untrusted data in event handler attributes. No encoding makes that a good design.

## Sanitization

```ts
import DOMPurify from 'dompurify'

const clean = DOMPurify.sanitize(dirty, {
  ALLOWED_TAGS: ['p', 'br', 'strong', 'em', 'ul', 'ol', 'li', 'a', 'code', 'pre', 'blockquote'],
  ALLOWED_ATTR: ['href', 'title'],
})
```

- Sanitize immediately before rendering, even if the data was cleaned when saved. Stored data can come from older code or other writers.
- Do not modify the string after sanitizing it. Changes can make it unsafe again.
- Convert markdown to HTML first, then sanitize the HTML.
- Validate format and length at entry, and repeat on the server.
- Keep the library up to date. Bypasses are found and fixed regularly.
- Sanitized HTML is safe as HTML only. It is not safe for SQL, shell commands, attributes or URLs.

## URLs

A framework escapes the attribute but does not reliably reject a `javascript:` URL. Parse and allow-list the protocol:

```ts
function safeUrl(input: string): string | null {
  try {
    const url = new URL(input, window.location.origin)
    return ['http:', 'https:', 'mailto:'].includes(url.protocol) ? url.href : null
  } catch {
    return null
  }
}
```

For redirects after login, also require that the origin matches the application's own.

## Trusted Types

With `require-trusted-types-for 'script'` in the CSP, supporting browsers reject plain strings at DOM sinks such as `innerHTML`. Only values created by an allowed policy are accepted.

```ts
const policy = window.trustedTypes?.createPolicy('app-html', {
  createHTML: (input) => DOMPurify.sanitize(input),
})
```

1. Start with the report-only header and collect violations.
2. Replace each unsafe sink with safe DOM APIs, or route it through the policy.
3. List the allowed policy names in the `trusted-types` directive.
4. Enforce.

- A `default` policy that returns its input unchanged removes the protection.
- Third-party libraries may write to sinks internally, so test them during the report-only phase.
- Check browser support for the project's audience. Sanitization must still work where Trusted Types is absent.
- Confirm that the header reaches production. Proxies and CDNs can remove or replace it.
