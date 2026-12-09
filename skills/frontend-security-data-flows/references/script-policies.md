# Script policies: CSP and SRI

## Content Security Policy

CSP limits what the browser may load and run. It is a backstop for when injection gets past encoding and sanitization, not a replacement for them.

A strict starting point:

```text
default-src 'self';
script-src 'self' 'nonce-{RANDOM}';
style-src 'self';
img-src 'self' data:;
connect-src 'self';
object-src 'none';
base-uri 'none';
frame-ancestors 'none';
form-action 'self'
```

Adjust to the application. For example, list API origins in `connect-src`, and set `frame-ancestors` to the sites that are allowed to embed the page.

### Rollout

1. Inventory the scripts, styles, frames and connections actually used.
2. Send the policy as `Content-Security-Policy-Report-Only` with a reporting endpoint.
3. Fix legitimate violations. Move inline scripts to files, or authorize them with a nonce or hash.
4. Enforce once real traffic is clean, and keep monitoring reports.

### Nonces

- Generate a new unpredictable value for each response. A fixed nonce gives no protection.
- A cached page reuses its nonce. Use hashes for static or cached HTML.
- Frameworks often need explicit configuration to add the nonce to their own scripts.

### Mistakes

- Keeping `'unsafe-inline'` or `'unsafe-eval'` for scripts.
- Allowing a wildcard or a whole public CDN, which lets an attacker load any file hosted there.
- Sending the policy in a `<meta>` element and expecting `frame-ancestors` or report-only to work. Those need the HTTP header.
- Breaking development tools, then loosening the production policy to match. Keep the two configurations separate.

## Subresource Integrity

SRI makes the browser compare a downloaded file with a known hash before using it.

```html
<script
  src="[CDN URL of one exact version]"
  integrity="sha384-[base64 hash]"
  crossorigin="anonymous"></script>
```

- First ask whether the file can be self-hosted or bundled. That removes the dependency on the third party.
- Use SRI only for immutable, versioned files. With a "latest" URL, the next update changes the hash and the browser blocks the file.
- Include `crossorigin="anonymous"` for cross-origin files, and confirm that the CDN sends CORS headers. Otherwise the browser cannot verify the file and blocks it.
- Update the hash in the same change that updates the version.
- A blocked file only appears as a console error. For critical files, detect the failure and load a self-hosted copy.
- Use SHA-384 or SHA-512, and let the build tool generate hashes for your own bundles.

SRI does not fit third-party scripts that change often, such as tag managers. For those, limit the origin with CSP, isolate the script in a sandboxed frame if possible, and question whether it is needed on sensitive pages.
