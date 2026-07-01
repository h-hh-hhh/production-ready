# production-ready

[![skills.sh](https://skills.sh/b/h-hh-hhh/production-ready)](https://skills.sh/h-hh-hhh/production-ready)

A Kilo/Claude/Cline skill that enforces production-quality code — zero stubs, zero placeholders, zero "will implement later" patterns. Every function, component, route, and test must be fully implemented, typed, error-handled, and ready for review.

## Installation

```bash
npx skills add h-hh-hhh/production-ready
```

Or copy the `skills/production-ready/` directory into your agent's skills path.

## Usage

The skill activates when the user explicitly asks for production-ready, complete, shippable code. It enforces:

- **Zero stubs or placeholders** — every function must be implemented
- **Full error handling** — every network call, file read, and DB query wrapped in proper error boundaries
- **Complete types** — no `any`, typed parameters and return values
- **Test coverage** — tests for every public path (if a test framework exists)
- **Security** — input sanitization, no hardcoded secrets, parameterized queries
- **Performance** — no N+1 queries, pagination, memoization
- **Consistency** — matches existing codebase patterns

### Scope Levels

The skill operates on a scope system to control how invasive changes are:

| Level | What's allowed |
|---|---|
| `targeted` | Code + registry component installs only |
| `liberal` (default) | Code + registry + required utility deps |
| `balanced` | Everything in liberal + elective utility deps |
| `full` | Everything in balanced + opinionated libraries, tooling, architecture |

## Contents

```
skills/production-ready/
├── SKILL.md                          # Skill instructions (rules, scope, verification)
└── references/
    ├── examples.md                   # Scope escalation dialogues & anti-pattern examples
    └── recommended-defaults.md       # Framework/tool defaults for greenfield projects
```

## License

MIT
