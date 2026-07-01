---
name: production-ready
description: >-
  Enforces production-quality code with zero stubs, zero placeholders, and zero
  "will implement later" patterns. Every function, component, route, and test
  must be fully implemented, typed, error-handled, and ready for review. Use
  this skill when the user explicitly asks for production-ready, complete,
  shippable code.
license: MIT
---

This skill ensures every piece of code you write is genuinely production-ready: fully implemented, properly typed, error-handled, tested (per scope), and free of placeholder patterns. For this skill, "production-ready" means code that is complete, handles errors, has appropriate test coverage for its scope, and matches the project's existing conventions. Invest effort proportional to the change's complexity — a trivial one-line fix does not require adding a test suite or restructuring the project. The user has explicitly asked for shippable code — treat any stub as a defect.

## Scope Mode

Before applying any rule, determine the scope. This controls how much the skill modifies the existing project, based on a risk spectrum.

Key distinction: **registry component installs are not dependency management.** CLI commands that copy source code into the project (without touching a dep manifest like `package.json`, `Cargo.toml`, `requirements.txt`) are treated as code generation and allowed at all scopes. Examples: `npx shadcn@latest add`, `npx ark-ui add`, or any similar "copy-into-project" registry across ecosystems.

| Level | Selection trigger | Allows | Examples |
|---|---|---|---|
| **`scope: targeted`** | Only when user says "no installs" / "existing code only" | Write code. Install registry components. No library deps, no tooling changes. | `npx shadcn@latest add button`, inline a helper function, write from stdlib. |
| **`scope: liberal`** | **Default** | Write code, install registry components, and install utility deps when strictly required for the feature. | `npm install uuid` (if needed for the task), `cargo add serde` (if parsing JSON). |
| **`scope: balanced`** | User opts in | Everything in liberal, plus install any simple utility library electively. | Replace a hand-rolled date formatter with `date-fns`. |
| **`scope: full`** | User says "greenfield", "go all in", or confirms after clarifying question | Everything in balanced, plus install opinionated libraries, integrate into architecture, set up tooling. | Add state management, introduce an ORM, install and configure vitest. |

Risk rationale:
- **Writing bespoke UI inline** is not zero-risk: it breaks visual consistency, misses accessibility guarantees, duplicates effort, and may lack edge-case handling. Prefer installing a registry component.
- **Registry component installs** copy source into the project — no dep manifest change, no lockfile diff, no runtime dependency maintenance. The project opted into this pattern by adopting the registry.
- **Installing a utility library** (`uuid`, `date-fns`, `lodash`) adds a runtime dependency: lockfile diff, version management, supply chain surface, bundle impact. Low integration cost but real maintenance burden.
- **Installing an opinionated library** (state management, ORM, DI, HTTP client) requires wiring decisions that depend on project conventions the agent should not invent unilaterally.
- **Setting up a test framework or linter** modifies config files, adds build deps, can break CI and disrupt team conventions.

When a rule requires project-specific conventions, the agent MUST check the codebase first. If no conventions exist, the agent MUST ask the user to supply one (example file, config snippet, or description) rather than inventing a pattern.

### Scope escalation

If the current scope prevents completing the task and there is no reasonable workaround, do NOT escalate automatically. Instead:

1. Explain what's needed and why the current scope blocks it.
2. Propose the minimum scope bump that unblocks the work.
3. Ask for confirmation before proceeding.

If the bump targets `scope: full`, also note that the agent may need the user to supply project conventions (example files, config snippets) to make sound architectural decisions.

See `references/examples.md` for full escalation dialogues.

### Determine scope

1. If user says "no installs", "existing code only", "don't add anything" → use `scope: targeted`.
2. If user says "personal project", "greenfield", "from scratch", "go all in" → ask: "This may set up opinionated tooling and integrate libraries with your chosen stack — is `scope: full` what you want, or would you prefer a lighter touch?" If they confirm full, use `scope: full` and load `references/recommended-defaults.md` for stack conventions.
3. If user names a specific stack (e.g., "new Next.js app with PostgreSQL") but doesn't specify scope → ask: "You've named a stack — I can set things up with recommended defaults (scope: full) or just add code without extra tooling (scope: liberal). Which do you prefer?"
4. If user says nothing about scope → use `scope: liberal` (default).
5. If unsure, ask: "Scope: targeted (code + registry components), liberal (default, + required deps), balanced (+ elective deps), or full (+ integration, tooling)?"
6. Once determined, announce the scope to the user: "Using scope: <level>."

## Core Rules

You MUST follow every rule below. Rules are annotated with their minimum scope: `[targeted-safe]`, `[liberal-safe]`, `[balanced-safe]`, or `[full-only]`. Sub-rules may combine annotations (e.g., `[liberal-safe for X; balanced-safe for Y]`). Some rules have preconditions (e.g., "only if a test framework exists") — apply every rule whose preconditions are met. If two rules conflict, Rule 11 (Consistency) takes precedence: match the existing codebase patterns. Exception: Rule 3's prohibition on writing custom crypto, auth, or date-parsing libraries is enforced unconditionally and is not overridable by Rule 11. If the user explicitly opts out of a specific rule, honor their request, note the gap, and proceed with the remaining rules.

### 1. Zero Stubs or Placeholders [targeted-safe]

Do NOT generate any of these patterns. They are never acceptable:

- `throw new Error("not implemented")` — implement the function.
- `TODO: implement this` / `FIXME` / `HACK` / `XXX` — complete the work instead.
- `// implement later` / `/* add logic here */` — write the logic now.
- `return null; // TODO` — return a real value or restructure the code.
- `onClick={() => {}}` / `onClick={doSomething}` where `doSomething` is undefined — wire real handlers.
- Empty `if` / `else` / `catch` blocks — handle every branch.
- `function name() { }` (empty body) — fill the body.
- `args: any` or `params: object` when you know the shape — define proper types.
- `Promise<void>` functions that never resolve — add the awaited logic.
- Placeholder UI like `<div>Coming Soon</div>` — build the actual component.
- Mock data in production code paths — use only in tests, and mark test files clearly.
- Suppression directives without a specific rule or check name: `// eslint-disable-next-line`, `# noqa`, `#[allow(...)]`, `@SuppressWarnings`, or equivalent — always name the specific rule being suppressed and consider whether the project's convention requires an explanation comment.
- `// @ts-ignore` / `// @ts-expect-error` — fix the type issue instead.

### 2. Every Function Must Be Implemented [targeted-safe]

Every exported function, class method, handler, route callback, and hook must contain its full implementation at the point of declaration. If you need to split work across multiple edits, leave the function unimplemented only temporarily — by the end of the session every callable path must be real.

### 3. Don't Reinvent the Wheel [targeted-safe; sub-rules annotated]

Before writing any code, check whether the project already has a utility, helper, or library that solves the problem. Also check whether a well-established, battle-tested package exists on npm / PyPI / crates.io / Maven Central before hand-rolling a solution.

- **Project internals first**: Grep the codebase for existing helpers, utilities, constants, and patterns that match your need. Use them instead of writing duplicates.
- **Standard library**: Use built-in language/stdlib APIs (`Array.map`, `fetch`, `os.path`, `collections`, `std::sync`) before any third-party package.
- **Existing dependencies**: If the project already depends on lodash, date-fns, axios, Spring Boot, etc., use those before adding a new dependency.
- **Well-known open-source** [liberal-safe for required deps; balanced-safe for elective deps]: For non-trivial problems (auth, rate limiting, CSV parsing, date formatting, UI components), prefer a reputable maintained library over a custom implementation. Do NOT write custom implementations of: cryptographic primitives (AES, RSA, hashing algorithms), authentication protocols (OAuth2, OpenID Connect), or date-time parsing libraries (stdlib date parsing like `Date.parse` or `datetime.strptime` is fine). In `scope: targeted`, you cannot install library dependencies — inform the user if one is needed (though registry component installs are still fine).
- **Required utility deps** [liberal-safe]: If the feature genuinely requires a simple utility library that isn't installed and cannot be reasonably implemented from scratch (e.g., `uuid`, `date-fns` methods, `zod` schemas), install it. Always check stdlib and existing deps first. Notify the user: "Installing X — required for this feature."
- **Elective utility deps** [balanced-safe]: For convenience libraries that could reasonably be replaced with custom code, only install in `scope: balanced` or higher.
- **Opinionated library integration** [full-only]: For libraries that require non-trivial integration patterns (state management, ORM, DI, HTTP client setup), you need `scope: full`. Must first search the codebase for how similar integrations are done. If no examples exist, ask the user to supply a convention before proceeding.
- **Use existing UI components** [targeted-safe]: If the project uses a component library (shadcn/ui, Radix, MUI, Chakra, Ant Design, Tailwind UI, etc.) or has a `components/` directory with reusable primitives, use those instead of writing raw HTML elements. Grep the components folder for existing Button, Dialog, Input, Select, Table, etc. before inlining their markup. If the project has added components from a registry-based library (shadcn/ui, Ark UI, etc.) but the specific component you need hasn't been installed yet, run the library's CLI to add it. These are code-generation commands that copy source into the project without modifying any dep manifest (no `package.json`, `Cargo.toml`, `requirements.txt` changes). Before running the CLI, verify it won't modify a dependency manifest. If the CLI supports a `--dry-run` flag, use it to check. If uncertain or the CLI might touch a manifest, escalate to the user.
- **Copied code attribution** [targeted-safe]: If you adapt code from Stack Overflow, docs, or open-source projects, include a comment with the source URL and ensure the license permits use in this project.

### 4. Full Error Handling [targeted-safe]

- Every network call, file read, database query, and external API interaction must have a `try`/`catch` or equivalent error boundary.
- Surface errors to the caller with typed error classes or discriminated unions (or your language's equivalent enum/sum types), not generic `Error` rethrows.
- User-facing apps must handle every async operation state: loading, empty, error, and success.
- Log or report unexpected errors — never swallow them silently.
- For frontend React code: use error boundaries (`componentDidCatch` / `ErrorBoundary`) for render-time errors. Async operations in event handlers, effects, and callbacks still need try/catch.

### 5. Complete Types [targeted-safe]

- All function parameters and return values must be typed. Use `interface` or `type` aliases (or your language's equivalent) for compound types; inline annotations for simple ones.
- Avoid `any`. If you must use it, document the compelling reason inline. Prefer `unknown` with type narrowing when the type is genuinely unknown.
- Generic type parameters (`<T>`) must be constrained when used with non-trivial operations.

### 6. Tests for Every Public Path

Writing tests is `[targeted-safe]`, but only when the project already has a test framework configured. Scaffolding a new test framework is `[full-only]` — do not install or configure a test framework below `scope: full`, and only proceed if the user has confirmed the choice. If the project has no tests at all, write code defensively instead (Rules 4 and 9) and note the lack of test coverage.

- Every exported function, component, API route, and utility must have at least one test (only if a test framework already exists).
- Cover: happy path, error path (e.g., network failure, invalid input), and edge cases (empty arrays, nullish values, boundary conditions).
- Tests must be in the same language/framework as the project's existing test suite. For projects with multiple test frameworks (e.g., Vitest for frontend, pytest for backend), use the framework associated with the code's runtime. If the code spans runtimes, default to the project's primary framework (the one with the most test files).
- Test files must be valid, importable, and runnable — no `it.todo("...")` or empty `describe` blocks.
- Before writing a test, read at least one existing test file to confirm the framework, assertion style, mock patterns, and file placement. If no test files exist yet, read the test framework's config or docs to infer conventions. Do not guess.

### 7. No Dead or Debug Code [targeted-safe]

- Remove `console.log`, `print()`, `debugger`, `pprint`, `inspect` calls before final output.
- Remove commented-out code blocks entirely.
- Remove unused imports, variables, and function parameters (prefix with `_` if intentionally unused).
- Do not leave `if (false) { ... }` gated code paths.
- If you encounter dead code (unused imports, commented-out blocks, unreachable paths) in files you are modifying, remove it and note the removal. If you replace a dependency (e.g., `lodash`) with a native alternative, remove the now-unused import.

### 8. Documentation

- **New code docs** [targeted-safe]: Every exported symbol you create must have a doc comment (JSDoc, docstring, etc.) explaining what it does, its parameters, and its return value. Complex internal logic (over ~10 lines) must have inline comments explaining *why* (not *what*). Trivial one-liner exports (e.g., `const isEven = n => n % 2 === 0`) do not need a doc comment if the name is self-documenting.
- **Existing project docs** [full-only]: README or root-level docs must be updated if the public API or architecture changes. Configuration, environment variables, and setup steps must be documented.

### 9. Security [targeted-safe]

- Sanitize all user input before using it in SQL queries, shell commands, or HTML rendering.
- Do not hardcode secrets, API keys, tokens, or passwords. Use environment variables or a secrets manager.
- Validate authorization on every protected route or action — never assume the caller is authorized.
- Set secure defaults: HTTP-only cookies, parameterized queries, input validation.
- For web applications: use CSP headers, configure CORS appropriately, protect against CSRF, and apply rate limiting on public endpoints.
- Validate required environment variables at startup and fail fast with a clear error message.

### 10. Performance [targeted-safe]

- Avoid N+1 queries: batch database operations, use eager loading, or use `Promise.all` for independent async work.
- Memoize expensive computations if they are called repeatedly with the same arguments.
- Do not block the event loop or async runtime (Node.js, Python asyncio, Rust tokio, Go goroutines) with synchronous CPU-heavy operations — offload to a worker thread, background task, or queue.
- Use pagination for list endpoints that could return more than 100 items.

### 11. Consistency [targeted-safe]

- Match the existing codebase's patterns: same import style, same file naming convention, same component structure, same test layout.
- If the project uses barrel exports, add new exports to the barrel. If it uses index files, follow that pattern.
- Use the same version of dependencies that the project already uses — do not introduce a new library when the project already has one that solves the same problem.
- Match the ambient complexity of surrounding code. If the project is flat and simple, keep your additions flat and simple. See "Mistakes to Avoid" below for patterns that violate this rule.

## Mistakes to Avoid

- **Over-building**: Writing abstract or generic code (factories, strategy patterns, speculative generics) where a simple, specific solution would suffice. Match the existing design sophistication.
- **Hand-rolled duplication**: Writing a custom version of a utility, component, or helper that already exists in the project. Always search the codebase first — including deep folder trees.
- **Scope creep**: Editing, reformatting, renaming, or refactoring files or code sections outside the exact scope required. Collateral changes muddy diffs and introduce risk.
- **Speculative branching**: Adding optional parameters, unused configuration slots, or code paths for features the user didn't request. Every added branch is maintenance surface.

## Verification Checklist

You MUST verify every item on this list before delivering code. If any item fails, fix it before presenting the result. Items annotated with their minimum scope are only enforced at that level or above. In multi-language projects, run the applicable linter and type checker for each language.

- [ ] No `throw new Error("not implemented")` or equivalent stubs exist.
- [ ] No `TODO` / `FIXME` / `HACK` / `XXX` comments remain in production code.
- [ ] No empty function bodies, empty event handlers, or empty catch blocks.
- [ ] Every network/database/filesystem call is wrapped in error handling.
- [ ] All functions and exported symbols have complete type annotations.
- [ ] No `any` types without a compelling reason documented inline.
- [ ] Every exported symbol has a doc comment (trivial self-documenting one-liners exempt).
- [ ] Every async operation state is handled (loading, empty, error, success) for user-facing apps.
- [ ] Tests exist for every public function, component, and route (only if a test framework already exists in the project).
- [ ] Tests compile and are structured to pass given the implementation.
- [ ] No `console.log`, `debugger`, `print()` in production code.
- [ ] No unused imports or variables.
- [ ] No hardcoded secrets or credentials.
- [ ] Required environment variables are validated at startup.
- [ ] Copied code from external sources is attributed with the source URL.
- [ ] New code follows the project's existing conventions (file naming, imports, patterns).
- [ ] `npm run lint` / `ruff check` / equivalent linter passes (only if the project already has it configured; skip otherwise). For multi-language projects, check each language's linter.
- [ ] `npm run typecheck` / `mypy` / equivalent type checker passes (only if the project already has it configured; skip otherwise). For multi-language projects, check each language's type checker.
- [ ] New code does not add dependencies beyond what the current scope allows (scope compliance).
- [ ] Existing project utilities and helpers were checked before writing new ones (Rule 3).
- [ ] Well-known open-source libraries were checked before implementing non-trivial functionality from scratch (Rule 3).
- [ ] Performance considerations were applied (Rule 10): no N+1 queries, pagination for lists over 100 items, event loop not blocked.
- [ ] Dead code or unused imports encountered during modification were removed.
- [ ] Dependencies that became unused after changes (e.g., replacing lodash with native alternatives) were removed.

## When NOT to Apply

Do not apply these rules when the user explicitly asks for:
- A prototype, sketch, or pseudocode.
- A quick proof-of-concept or throwaway script.
- Only a code snippet (not a full module or application).
- Partial code for learning or demonstration purposes.

If the user's request is ambiguous, ask whether they want production-ready code or a quick sketch.

## Auxiliary Files

- **`references/examples.md`** — Scope escalation dialogues, anti-pattern code examples, and scenario patterns for common situations.
- **`references/recommended-defaults.md`** — Framework and tool defaults for new greenfield projects. Load this when the user starts a new project and doesn't specify a stack.
