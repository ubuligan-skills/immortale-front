![Immortale Front: agent skills for frontend architecture, performance, accessibility, testing, security, async resilience and AI chat UI](assets/banner.jpeg)

# Immortale Front

Agent skills for building, reviewing and deciding on web frontends. Framework-neutral, instruction-only and self-contained: no scripts, no external services and no links to follow.

## Install

```bash
# Choose interactively
npx skills add ubuligan-skills/immortale-front

# List the skills without installing
npx skills add ubuligan-skills/immortale-front --list

# Install one skill
npx skills add ubuligan-skills/immortale-front --skill ai-chat-ui-patterns
```

## Skills

| Skill | Use it to |
| --- | --- |
| [`frontend-architecture-review`](skills/frontend-architecture-review/SKILL.md) | Review frontend code and pull requests, with prioritized findings |
| [`frontend-pattern-selector`](skills/frontend-pattern-selector/SKILL.md) | Find the right pattern for a problem, from 41 patterns and 11 guides |
| [`ai-chat-ui-patterns`](skills/ai-chat-ui-patterns/SKILL.md) | Build chat interfaces with streaming, stop and regeneration |
| [`frontend-security-data-flows`](skills/frontend-security-data-flows/SKILL.md) | Defend against XSS and CSRF, store tokens safely, redact personal data |
| [`frontend-accessibility`](skills/frontend-accessibility/SKILL.md) | Build accessible forms, dialogs, widgets and announcements |
| [`frontend-async-resilience`](skills/frontend-async-resilience/SKILL.md) | Handle loading, errors, retries and optimistic updates |
| [`frontend-component-design`](skills/frontend-component-design/SKILL.md) | Design component APIs, split components, manage effects |
| [`frontend-performance`](skills/frontend-performance/SKILL.md) | Measure and improve loading and runtime speed |
| [`frontend-testing-strategy`](skills/frontend-testing-strategy/SKILL.md) | Choose test levels and write reliable component tests |
| [`frontend-tech-decisions`](skills/frontend-tech-decisions/SKILL.md) | Choose a framework, CSS strategy, state approach or realtime transport |

Not sure where to start? Install `frontend-pattern-selector` to find an approach and `frontend-architecture-review` to check the result. Each skill works on its own.

## Example prompts

- "Review this pull request for frontend problems."
- "Search results sometimes show the previous query. How should I handle this?"
- "Add a stop button to our chat that keeps the partial answer."
- "Should we use SSE or WebSockets for notifications?"

## Structure

```text
skills/<skill-name>/
  SKILL.md         workflow, rules and checks
  references/      details, loaded only when needed
```

## License

[MIT](LICENSE)
