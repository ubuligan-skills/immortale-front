---
name: frontend-security-data-flows
description: Secures frontend data flows with layered defenses, covering XSS prevention, output encoding, HTML sanitization, Trusted Types, Content Security Policy, Subresource Integrity, CSRF tokens, SameSite cookies, auth token storage and PII redaction in logs and analytics. Use when rendering user-generated or model-generated content, adding login or sessions, configuring cookies or security headers, loading third-party scripts, sending telemetry, or checking web frontend code for these weaknesses.
license: MIT
metadata:
  version: "1.0.0"
---

# Frontend Security for Data Flows

Stack defenses so that when one fails, another catches the problem. Never depend on a single layer, and never depend on the browser for a decision the server must make.

## Workflow

1. **Map the flows** touched by the task:
   - Where untrusted data enters: forms, URLs, storage, APIs, `postMessage`, third-party scripts, model output.
   - Where it is rendered or executed.
   - Where credentials are stored and sent.
   - Where data leaves: logs, analytics, error tracking.
2. **Find the root cause.** One unsafe sink usually has siblings, so search for the same pattern across the codebase.
3. **Fix the primary control first**, then add supporting layers from the table.
4. **Read the reference** for each control you implement.
5. **Verify** with a harmless test that the control blocks what it should, and that normal use still works.

## Controls by risk

| Risk | Primary control | Supporting layers | Reference |
| --- | --- | --- | --- |
| Script injection through text | Output encoding | CSP, Trusted Types | `references/rendering-untrusted-data.md` |
| Script injection through rich HTML | Sanitization before rendering | CSP, Trusted Types | `references/rendering-untrusted-data.md` |
| Unexpected or altered scripts | CSP | Subresource Integrity | `references/script-policies.md` |
| Forged state-changing requests | CSRF token | SameSite cookies, origin checks | `references/sessions-and-requests.md` |
| Stolen credentials | HttpOnly cookies | Short token lifetime, XSS controls | `references/sessions-and-requests.md` |
| Personal data in telemetry | Collect less | Allow-list redaction | `references/pii-redaction.md` |

## Rules

- Render plain text as text. Use raw HTML only for content that must be HTML, and sanitize it with a maintained library.
- Prefer allow-lists to deny-lists, for tags, URL protocols, script sources and logged fields.
- Repeat validation and authorization on the server. Client checks exist for convenience.
- Anything in client code or a client environment variable is public.
- Do not write your own sanitizer, encoder or cryptography.
- Do not weaken a control to silence an error. Adding `'unsafe-inline'`, a wildcard origin or a pass-through Trusted Types policy hides the problem.
- Roll out CSP and Trusted Types in report-only mode before enforcing them.
- Automate in CI: dependency scanning, lint rules for dangerous APIs, and a test for the security headers.

## Reporting

For each issue, give the location, the path from untrusted source to sink, the impact and the fix. Separate what you confirmed from what depends on server behavior or infrastructure you cannot see. Warn the user before changes that can end sessions or block existing scripts.
