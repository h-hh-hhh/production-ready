# Recommended Defaults

Apply these defaults for **new greenfield projects** when the user doesn't specify a stack. These are conventions, not requirements — always respect the user's explicit choices when given.

When the user specifies a framework or tool, use it. When they don't, pick from the appropriate row below. For stacks not listed, use the most widely-adopted modern equivalent.

## Web (Frontend)

| Concern | Default | Rationale |
|---|---|---|
| Build tool | Vite | Fast, widely adopted, good TypeScript support |
| UI framework | React 19 with shadcn/ui + Tailwind CSS v4 | shadcn provides accessible, copy-into-project components; Tailwind v4 is the current version with CSS-first config. Registry installs are code generation, not deps. |
| Type safety | TypeScript strict mode | Catches null/undefined at compile time |
| Testing | Vitest + @testing-library/react | Fast, Vite-native, good React integration |
| Linting | ESLint + typescript-eslint (flat config) | Industry standard for JS/TS projects |
| Formatting | Prettier | Zero-config, consistent formatting |

## Web (Backend — Node.js)

| Concern | Default | Rationale |
|---|---|---|
| Runtime | Node.js 22 LTS (with TypeScript via tsx) | Current LTS, stable |
| Framework | Hono or Fastify | Lightweight, typed, good DX |
| Validation | Zod | Runtime validation with inferred types |
| Database | Drizzle ORM (SQL) or Prisma | Type-safe query builders |
| Testing | Vitest | Consistent with frontend tooling |

## Web (Backend — Python)

| Concern | Default | Rationale |
|---|---|---|
| Runtime | Python 3.12+ | Current stable |
| Framework | FastAPI | Async, auto-docs, typed |
| Validation | Pydantic v2 | Built into FastAPI |
| Database | SQLAlchemy 2.0 + Alembic | Mature ORM with migrations |
| Testing | pytest | Standard for Python |
| Linting | ruff | Fast Rust-based linter replacing flake8/isort |

## Web (Backend — Rust)

| Concern | Default | Rationale |
|---|---|---|
| Framework | Axum | Modern, async, tower-based |
| ORM | SeaORM or Diesel | Mature, type-safe |
| Testing | Built-in `#[cfg(test)]` | Rust stdlib, no extra deps |
| Linting | clippy | Official Rust linter |

## General

| Concern | Default | Rationale |
|---|---|---|
| Git | Initialize repo on first commit | Standard practice |
| Pre-commit hooks | None (don't force) | Respect existing dev workflow |
| CI | Skip (let user set up) | CI configs vary by platform |
| Docs | README with setup + usage | Minimal, focused on getting started |
