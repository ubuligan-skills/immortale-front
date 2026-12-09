# Choosing a framework

## Questions, in order

1. **What is being built?** Mostly content, mostly interaction, or both?
2. **Who builds and maintains it?** Current skills, hiring market, expected lifespan.
3. **How must it render?** Static, server, client or mixed. Which of these can the host run?
4. **What must it integrate with?** Design system, existing code, required libraries.
5. **What would leaving cost?**

## Where each fits

| Option | Strong fit | Consider |
| --- | --- | --- |
| React | Large teams, broad library needs | Few built-in conventions; the team must set its own |
| Vue | Teams that want official routing and state tools | Smaller ecosystem than React |
| Svelte | Small output, performance-sensitive products | Smaller hiring pool and fewer libraries |
| Angular | Large organizations that want one opinionated framework | More concepts to learn, heavier for small sites |
| Solid | Fine-grained updates, experienced team | More to build yourself |
| Astro | Content-first sites with islands of interaction | Less suited to highly interactive applications |
| Qwik, Fresh | Content-first sites with very little initial JavaScript | Smaller communities |
| No framework | Mostly static pages with few interactions | Structure becomes your responsibility |

For React, also choose how it is run. A full-stack framework fits public pages that need server rendering. A client-only build fits tools behind a login.

## Rules

- For a site that is mainly read, start with an option that sends little JavaScript.
- With equal fit, choose what the team knows.
- Benchmarks of framework speed rarely decide real performance. Data loading, images and third-party scripts usually matter more.
- Check that the few critical libraries exist and are maintained, such as the editor, data grid, charts and accessibility primitives.

## Migration

Preference alone does not justify a rewrite. If there is a real reason:

- Migrate route by route or widget by widget, with both versions running.
- Move business rules and API code into framework-independent modules first. This helps even if the migration stops.
- Define what "finished" means, and plan the removal of the old framework.

## Prototype

Build one representative screen with real data, a form, authentication and a test. It answers more than a feature comparison.
