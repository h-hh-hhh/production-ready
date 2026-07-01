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
| Coverage | Vitest `--coverage` via `@vitest/coverage-v8` | Track coverage — 80%+ target for new code |
| Package manager | pnpm (npm as fallback) | Disk-efficient, fast, strict resolution |
| Data fetching | TanStack Query | Caching, dedup, SSR — React/Vue/Svelte/Solid |
| E2E testing | Playwright | Cross-browser, reliable — all web stacks |

## Web (Backend — Node.js)

| Concern | Default | Rationale |
|---|---|---|
| Runtime | Node.js 22 LTS (TypeScript compiled via `tsc`, run with `node`) | Current LTS. Use `tsc` for compilation in production; `tsx` or `ts-node` for dev/typecheck only |
| Framework | Hono or Fastify | Lightweight, typed, good DX |
| Validation | Zod | Runtime validation with inferred types |
| Database | Drizzle ORM (SQL) or Prisma | Type-safe query builders |
| Testing | Vitest | Consistent with frontend tooling |
| Coverage | Vitest `--coverage` | Track coverage — 80%+ target for new code |
| Logging | pino | Structured, fast, LTS-compatible |
| Background jobs | BullMQ (with Redis) | Mature queue-based processing |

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
| Coverage | pytest-cov | Track coverage — 80%+ target for new code |
| Logging | structlog | Structured logging, FastAPI-friendly |

## Web (Backend — Rust)

| Concern | Default | Rationale |
|---|---|---|
| Framework | Axum | Modern, async, tower-based |
| ORM | SeaORM or Diesel | Mature, type-safe |
| Testing | Built-in `#[cfg(test)]` | Rust stdlib, no extra deps |
| Linting | clippy | Official Rust linter |
| Coverage | cargo-tarpaulin or cargo-llvm-cov | Track coverage — 80%+ target for new code |
| Logging | tracing + tracing-subscriber | Async-aware, structured, de facto standard |

## Web (Backend — Go)

| Concern | Default | Rationale |
|---|---|---|
| Framework | chi or Gin | Lightweight, idiomatic |
| Database | sqlx or GORM | Type-safe or ORM-based |
| Testing | Built-in `testing` package | Go stdlib, no extra deps |
| Linting | golangci-lint | Comprehensive linter suite |
| Coverage | `go test -coverprofile` | Built-in — 80%+ target for new code |
| Logging | slog (stdlib, Go 1.21+) or zap | Built-in; zap for hot paths |

## Web (Backend — Java/Kotlin)

| Concern | Default | Rationale |
|---|---|---|
| Framework | Spring Boot 3+ (Java) or Ktor (Kotlin) | Industry standard for Java; modern async for Kotlin |
| Build tool | Maven or Gradle | Standard build tools |
| Database | Hibernate (JPA) or jOOQ | Mature ORM or type-safe SQL |
| Testing | JUnit 5 + Mockito | Standard Java testing |
| Linting | Checkstyle (Java) / detekt (Kotlin) | Enforce code style |
| Coverage | JaCoCo | Track coverage — 80%+ target for new code |
| Logging | Logback (SLF4J) | Industry standard |

## General

| Concern | Default | Rationale |
|---|---|---|
| Git | Initialize repo on first commit | Standard practice |
| Pre-commit hooks | None (don't force) | Respect existing dev workflow |
| CI | Skip (let user set up) | CI configs vary by platform |
| Containerization | Dockerfile + .dockerignore | Standard for reproducible deployments |
| Docs | README with setup + usage | Minimal, focused on getting started |
| Package manager (JS/TS) | pnpm | Disk-efficient, strict resolution |
| Monorepo | pnpm workspaces + Turborepo | Workspaces + caching |
| E2E testing | Playwright | Cross-browser, all-language |
| Environment variables | `.env.example` + validation (zod/pydantic-settings) | Validate at startup, document required vars |

## Full-Stack Meta-Frameworks

| Concern | Default | Rationale |
|---|---|---|
| React | Next.js (App Router) | Most mature React meta-framework |
| Svelte | SvelteKit | Official, file-based routing |
| Vue | Nuxt | Official, auto-imports, modules |
| Content/Agnostic | Astro | Islands, zero-JS default |

## Mobile

| Concern | Default | Rationale |
|---|---|---|
| Cross-platform (TS) | React Native + Expo | Mature, managed builds |
| Cross-platform (Dart) | Flutter | Fast, single codebase |
| Native iOS | SwiftUI | Modern Apple UI |
| Native Android | Jetpack Compose + Kotlin | Modern Android UI |
| Testing | Detox (RN) / flutter_test (Flutter) | Platform-native |
| Linting | ESLint (RN) / dart analyze (Flutter) | Standard |

## Desktop

| Concern | Default | Rationale |
|---|---|---|
| Cross-platform (Rust) | Tauri | Small bundle, web frontend |
| Cross-platform (JS/TS) | Electron | Mature, extensive ecosystem |
| Cross-platform (Go) | Wails | Go backend, web frontend |

## CLI / Command-Line Tools

| Concern | Default | Rationale |
|---|---|---|
| Language (performance) | Rust (clap) | Fast, zero-cost abstractions, single binary |
| Language (scripting) | Go or Node.js (TypeScript) | Quick start, cross-platform, rich stdlib |
| Arg parsing (Rust) | clap v4 | Derive macros, auto-help, completions |
| Arg parsing (Go) | cobra + viper | De facto standard; flags, subcommands, config |
| Arg parsing (Node.js) | commander or yargs | Mature, widely adopted |
| Shell auto-completions | Built-in via clap/cobra/commander | Each framework generates completions natively |
| Testing | Same as language backend default | Vitest (Node), built-in (Go/Rust) |
| Distribution | Static binary or npm package | Single-file for compiled langs; npm for Node |

## Data / ML / AI

| Concern | Default | Rationale |
|---|---|---|
| Language | Python 3.12+ | De facto standard for ML/data ecosystem |
| Data manipulation | Polars | Faster than pandas, lazy evaluation, Arrow-native |
| Numerical computing | NumPy | Foundational, universal |
| ML framework | scikit-learn (classical) / PyTorch (deep learning) | sklearn for tabular; PyTorch for neural nets |
| Deep learning | PyTorch | Research-first, dynamic graphs, HuggingFace-native |
| Experiment tracking | MLflow or Weights & Biases | Logging params, metrics, artifacts |
| Data pipeline orchestration | Prefect or Dagster | Python-native DAGs, retries, observability |
| Feature stores | Feast | Open-source, consistent serving |
| Model serving | BentoML or FastAPI + ONNX | Production inference; ONNX for perf-critical |
| Data validation | Great Expectations | Unit tests for data quality |
| Workflow scheduling | Apache Airflow | Mature DAG scheduler for batch pipelines |
| Streaming data | Apache Kafka + Flink | Event streaming, real-time processing |
| Containerization | Docker | Reproducible training/serving environments |

## DevOps / Infrastructure

| Concern | Default | Rationale |
|---|---|---|
| Infrastructure as Code | Terraform (OpenTofu) | Declarative, multi-cloud; OpenTofu for OSS |
| Config management | Ansible | Agentless, YAML-based |
| Container orchestration | Kubernetes (k3s for local/dev) | Industry standard; k3s lightweight for dev |
| Docker image building | Dockerfile + .dockerignore | Standard, universal |
| CI/CD scaffolding | GitHub Actions | Tight GitHub integration, large ecosystem |
| Secret management | SOPS + age or HashiCorp Vault | Encrypted-at-rest; Vault for dynamic secrets |
| Monitoring / observability | Prometheus + Grafana | Metrics + dashboards standard |
| Log aggregation | Loki (Grafana) or ELK | Lightweight log aggregation (Loki) or full-text (ELK) |
| Tracing | OpenTelemetry | Vendor-neutral, W3C context propagation |
| Service mesh | Linkerd or Istio | mTLS, traffic splitting; Linkerd simpler |

## Game Development

| Concern | Default | Rationale |
|---|---|---|
| Engine (3D, C++) | Unreal Engine 5 | AAA quality, Blueprint + C++ |
| Engine (2D/3D, C#) | Unity | Largest ecosystem, cross-platform |
| Engine (2D, lightweight) | Godot (GDScript/C#) | FOSS, small binary, fast iteration |
| Engine (web/JS) | Phaser (2D) or Three.js (3D) | Browser-native, no install |
| Audio | FMOD or Wwise | Industry-standard middleware |
| Networking | Mirror (Unity) / Steamworks (Unreal) | Multiplayer, matchmaking |
| Physics | Built-in engine physics | Engines ship integrated physics |
| Build / CI | Unity Cloud Build / Unreal Build Automation | Platform-specific automation |

## Embedded / IoT

| Concern | Default | Rationale |
|---|---|---|
| Language | Rust or C | Memory-safe (Rust) or hardware-proximity (C) |
| RTOS | FreeRTOS or Zephyr | Mature, wide MCU support |
| Framework (Rust) | Embassy | Async embedded, HAL, USB, WiFi |
| Framework (C/C++) | ESP-IDF (ESP32) or Arduino | ESP-IDF for production; Arduino for prototyping |
| Communication | MQTT (Eclipse Mosquitto) | Lightweight pub/sub, IoT standard |
| Build system | CMake (C/C++) or cargo (Rust) | De facto standard / Rust-native |
| Testing | Built-in `#[cfg(test)]` (Rust) / Unity test (C) | Minimal deps, hardware-in-loop optional |
| OTA updates | MCUboot | Secure boot, swap-based, multi-image |

## Scripting / Automation

| Concern | Default | Rationale |
|---|---|---|
| Language | Python 3.12+ or shell (bash) | Readable, batteries-included; bash for simple orchestration |
| Task runner | Just (justfile) or Make | Modern, simple syntax (Just); universal (Make) |
| File processing | Python stdlib (pathlib, shutil) | No deps needed for most tasks |
| Structured data | Python stdlib (json, csv, configparser) | Built-in parsing for common formats |
| HTTP requests | Python httpx (for scripts) | Async-capable, modern API |
| CLI output | rich (Python) or chalk (Node.js) | Colored output, tables, progress bars |
| Secrets in scripts | python-dotenv + .env (local) | Simple env loading, never commit .env |
| Scheduling | cron / systemd timers (OS level) | Battle-tested, no extra infra |
| Logging | Python logging stdlib | Minimal, flexible, structured output |
