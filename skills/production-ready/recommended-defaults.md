# Recommended Defaults

Apply these defaults for **new greenfield projects** when the user doesn't specify a stack. These are conventions, not requirements — always respect the user's explicit choices when given. If the user mentions an alternative ecosystem (Vue, Svelte, Go, Java/Kotlin, etc.), use the most widely-adopted modern equivalent for that ecosystem.

Coverage target: aim for 80%+ on new code for all stacks. When the user specifies a framework or tool, use it. When they don't, pick from the appropriate row below. For stacks not listed, use the most widely-adopted modern equivalent.

## Web (Frontend)

| Concern | Default | Rationale |
|---|---|---|
| Build tool | Vite | Fast, widely adopted, good TypeScript support |
| UI framework | React 19 with shadcn/ui + Tailwind CSS v4 | shadcn provides accessible, copy-into-project components; Tailwind v4 is the current version with CSS-first config. Registry installs are code generation, not deps. |
| State management | Zustand or Jotai (React) | Lightweight, TypeScript-friendly, minimal boilerplate. For Vue use Pinia; for Svelte use built-in stores. |
| Type safety | TypeScript strict mode | Catches null/undefined at compile time |
| Testing | Vitest + @testing-library/react | Fast, Vite-native, good React integration |
| Linting | ESLint + typescript-eslint (flat config) | Industry standard for JS/TS projects |
| Formatting | Prettier | Zero-config, consistent formatting |
| Coverage | Vitest `--coverage` via `@vitest/coverage-v8` | Track coverage (see default target above) |

## Web (Backend — Node.js)

| Concern | Default | Rationale |
|---|---|---|
| Runtime | Node.js 22 LTS (TypeScript compiled via `tsc`, run with `node`) | Current LTS. Use `tsc` for compilation in production; `tsx` or `ts-node` for dev/typecheck only |
| Framework | Hono or Fastify | Lightweight, typed, good DX |
| Validation | Zod | Runtime validation with inferred types |
| Database | Drizzle ORM (SQL) or Prisma | Type-safe query builders |
| Testing | Vitest | Consistent with frontend tooling |
| Coverage | Vitest `--coverage` | Track coverage (see default target above) |

## Web (Backend — Python)

| Concern | Default | Rationale |
|---|---|---|
| Runtime | Python 3.12+ | Current stable |
| Framework | FastAPI | Async, auto-docs, typed |
| Validation | Pydantic v2 | Built into FastAPI |
| Database | SQLAlchemy 2.0 + Alembic | Mature ORM with migrations |
| Testing | pytest | Standard for Python |
| Linting | ruff | Fast Rust-based linter replacing flake8/isort |
| Formatting | ruff format | Ruff also handles formatting; consistent with linting |
| Coverage | pytest-cov | Track coverage (see default target above) |

## Web (Backend — Rust)

| Concern | Default | Rationale |
|---|---|---|
| Framework | Axum | Modern, async, tower-based |
| ORM | SeaORM or Diesel | Mature, type-safe |
| Testing | Built-in `#[cfg(test)]` | Rust stdlib, no extra deps |
| Linting | clippy | Official Rust linter |
| Coverage | cargo-tarpaulin or cargo-llvm-cov | Track coverage (see default target above) |

## Web (Backend — Go)

| Concern | Default | Rationale |
|---|---|---|
| Framework | chi or Gin | Lightweight, idiomatic |
| Database | sqlx or GORM | Type-safe or ORM-based |
| Testing | Built-in `testing` package | Go stdlib, no extra deps |
| Linting | golangci-lint | Comprehensive linter suite |
| Coverage | `go test -coverprofile` | Built-in (see default target above) |

## Web (Backend — Java/Kotlin)

| Concern | Default | Rationale |
|---|---|---|
| Framework | Spring Boot 3+ (Java) or Ktor (Kotlin) | Industry standard for Java; modern async for Kotlin |
| Build tool | Maven or Gradle | Standard build tools |
| Database | Hibernate (JPA) or jOOQ | Mature ORM or type-safe SQL |
| Testing | JUnit 5 + Mockito | Standard Java testing |
| Linting | Checkstyle (Java) / detekt (Kotlin) | Enforce code style |
| Coverage | JaCoCo | Track coverage (see default target above) |

## General

| Concern | Default | Rationale |
|---|---|---|
| Git | Initialize repo on first commit | Standard practice |
| Pre-commit hooks | None (don't force) | Respect existing dev workflow |
| CI | Skip (let user set up) | CI configs vary by platform |
| Containerization | Dockerfile + .dockerignore | Standard for reproducible deployments |
| Docs | README with setup + usage | Minimal, focused on getting started |
