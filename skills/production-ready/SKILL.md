---
name: production-ready
description: >-
  Enforces production-quality code with zero stubs, zero placeholders, and zero
  "will implement later" patterns. Every function, component, route, and test
  must be fully implemented, typed, error-handled, and ready for review. Use
  this skill when the user explicitly asks for production-ready, complete,
  shippable code.
---

This skill ensures every piece of code you write is genuinely production-ready: fully implemented, properly typed, error-handled, tested, and free of placeholder patterns. The user has explicitly asked for shippable code — treat any stub as a defect.

## Scope Mode

Before applying any rule, determine the scope. This controls how much the skill modifies the existing project, based on a risk spectrum.

Key distinction: **registry component installs are not dependency management.** CLI commands that copy source code into the project (without touching a dep manifest like `package.json`, `Cargo.toml`, `requirements.txt`) are treated as code generation and allowed at all scopes. Examples: `npx shadcn@latest add`, `npx ark-ui add`, or any similar "copy-into-project" registry across ecosystems.

| Level | Default? | Allows | Examples |
|---|---|---|---|
| **`scope: targeted`** | Only when user says "no installs" / "existing code only" | Write code. Install registry components. No library deps, no tooling changes. | `npx shadcn@latest add button`, inline a helper function, write from stdlib. |
| **`scope: liberal`** | **Default** | + Install utility deps when strictly required for the feature. | `npm install uuid` (if needed for the task), `cargo add serde` (if parsing JSON). |
| **`scope: balanced`** | User opts in | + Install any simple utility library electively. | Replace a hand-rolled date formatter with `date-fns`. |
| **`scope: full`** | User says "personal project", "go all in" | + Install opinionated libraries, integrate into architecture, set up tooling. | Add state management, introduce an ORM, install and configure vitest. |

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

Examples:

- "This feature needs UUID generation. stdlib doesn't have it and implementing UUID v4 from scratch is error-prone. OK to install the `uuid` package? (scope: targeted → balanced)"
- "The project uses shadcn/ui but `Progress` isn't installed. OK to run `npx shadcn@latest add progress`? This is a registry component install — no dep changes, no scope bump needed."
- "To verify this API handler works correctly, the project needs a test framework. This would require installing vitest, adding config, and updating CI — OK to bump to scope: full? I'll need you to confirm or provide test conventions."

### Determine scope

1. If user says "no installs", "existing code only", "don't add anything" → use `scope: targeted`.
2. If user says "personal project", "greenfield", "from scratch", "go all in" → use `scope: full`.
3. If user says nothing about scope → use `scope: liberal` (default).
4. If unsure, ask: "Scope: targeted (code + registry components), liberal (default, + required deps), balanced (+ elective deps), or full (+ integration, tooling)?"

## Core Rules

You MUST follow every rule below. No exceptions. Rules are annotated with their minimum scope: `[targeted-safe]`, `[liberal-safe]`, `[balanced-safe]`, or `[full-only]`. Sub-rules may combine annotations (e.g., `[liberal-safe for X; balanced-safe for Y]`).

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
- `// eslint-disable-next-line` without a specific rule name and accompanying comment explaining why.
- `// @ts-ignore` / `// @ts-expect-error` — fix the type issue instead.

### 2. Every Function Must Be Implemented [targeted-safe]

Every exported function, class method, handler, route callback, and hook must contain its full implementation at the point of declaration. If you need to split work across multiple edits, leave the function unimplemented only temporarily — by the end of the session every callable path must be real.

### 3. Don't Reinvent the Wheel

Before writing any code, check whether the project already has a utility, helper, or library that solves the problem. Also check whether a well-established, battle-tested package exists on npm / PyPI / crates.io / Maven Central before hand-rolling a solution. Sub-rules below have individual scope annotations.

- **Project internals first**: Grep the codebase for existing helpers, utilities, constants, and patterns that match your need. Use them instead of writing duplicates.
- **Standard library**: Use built-in language/stdlib APIs (`Array.map`, `fetch`, `os.path`, `collections`, `std::sync`) before any third-party package.
- **Existing dependencies**: If the project already depends on lodash, date-fns, axios, Spring Boot, etc., use those before adding a new dependency.
- **Well-known open-source** [liberal-safe for required deps; balanced-safe for elective deps]: For non-trivial problems (auth, rate limiting, CSV parsing, date formatting, UI components), prefer a reputable maintained library over a custom implementation. In `scope: targeted`, you cannot install library dependencies — inform the user if one is needed (though registry component installs are still fine). Do NOT write your own crypto, auth, or date parsing in any scope.
- **Required utility deps** [liberal-safe]: If the feature genuinely requires a simple utility library that isn't installed and cannot be reasonably implemented from scratch (e.g., `uuid`, `date-fns` methods, `zod` schemas), install it. Always check stdlib and existing deps first. Notify the user: "Installing X — required for this feature."
- **Elective utility deps** [balanced-safe]: For convenience libraries that could reasonably be replaced with custom code, only install in `scope: balanced` or higher.
- **Opinionated library integration** [full-only]: For libraries that require non-trivial integration patterns (state management, ORM, DI, HTTP client setup), you need `scope: full`. Must first search the codebase for how similar integrations are done. If no examples exist, ask the user to supply a convention before proceeding.
- **Use existing UI components** [targeted-safe]: If the project uses a component library (shadcn/ui, Radix, MUI, Chakra, Ant Design, Tailwind UI, etc.) or has a `components/` directory with reusable primitives, use those instead of writing raw HTML elements. Grep the components folder for existing Button, Dialog, Input, Select, Table, etc. before inlining their markup. If the project has added components from a registry-based library (shadcn/ui, Ark UI, etc.) but the specific component you need hasn't been installed yet, run the library's CLI to add it — these are code-generation commands that copy source into the project without modifying any dep manifest (no `package.json`, `Cargo.toml`, `requirements.txt` changes). Only check for a dep manifest edit before running; if the CLI might touch one, escalate to the user.
- **Copied code attribution**: If you adapt code from Stack Overflow, docs, or open-source projects, include a comment with the source URL and ensure the license permits use in this project.

### 4. Full Error Handling [targeted-safe]

- Every network call, file read, database query, and external API interaction must have a `try`/`catch` or equivalent error boundary.
- Surface errors to the caller with typed error classes or discriminated unions, not generic `Error` rethrows.
- User-facing apps must show a fallback UI for every async operation (loading, empty, error, success states).
- Log or report unexpected errors — never swallow them silently.

### 5. Complete Types [targeted-safe]

- All function parameters and return values must be typed. Use `interface` or `type` aliases for compound types; inline annotations for simple ones.
- Avoid `any` entirely. Use `unknown` with type narrowing if the type is genuinely unknown.
- Generic type parameters (`<T>`) must be constrained when used with non-trivial operations.
- Exported types must have JSDoc (or equivalent doc comment) explaining their purpose.

### 6. Tests for Every Public Path [targeted-safe]

Tests only apply when the project already has a test framework configured. Do not scaffold a test framework or add test infrastructure to projects that lack one — that would disrupt the existing project structure. If the project has no tests at all, write code defensively instead (sections 4, 9) and note the lack of test coverage.

- Every exported function, component, API route, and utility must have at least one test (only if a test framework already exists).
- Cover: happy path, error path (e.g., network failure, invalid input), and edge cases (empty arrays, nullish values, boundary conditions).
- Tests must be in the same language/framework as the project's existing test suite.
- Test files must be valid, importable, and runnable — no `it.todo("...")` or empty `describe` blocks.

### 7. No Dead or Debug Code [targeted-safe]

- Remove `console.log`, `print()`, `debugger`, `pprint`, `inspect` calls before final output.
- Remove commented-out code blocks entirely.
- Remove unused imports, variables, and function parameters (prefix with `_` if intentionally unused).
- Do not leave `if (false) { ... }` gated code paths.

### 8. Documentation

- **New code docs** [targeted-safe]: Every exported symbol you create must have a doc comment (JSDoc, docstring, etc.) explaining what it does, its parameters, and its return value. Complex internal logic (over ~10 lines) must have inline comments explaining *why* (not *what*).
- **Existing project docs** [full-only]: README or root-level docs must be updated if the public API or architecture changes. Configuration, environment variables, and setup steps must be documented.

### 9. Security [targeted-safe]

- Sanitize all user input before using it in SQL queries, shell commands, or HTML rendering.
- Do not hardcode secrets, API keys, tokens, or passwords. Use environment variables or a secrets manager.
- Validate authorization on every protected route or action — never assume the caller is authorized.
- Set secure defaults: HTTP-only cookies, CSP headers, parameterized queries, input validation.

### 10. Performance [targeted-safe]

- Avoid N+1 queries: batch database operations, use eager loading, or use `Promise.all` for independent async work.
- Memoize expensive computations if they are called repeatedly with the same arguments.
- Do not block the event loop (Node.js, Python asyncio) with synchronous CPU-heavy operations — offload to a worker thread or queue.
- Use pagination for list endpoints that could return more than 100 items.

### 11. Consistency [targeted-safe]

- Match the existing codebase's patterns: same import style, same file naming convention, same component structure, same test layout.
- If the project uses barrel exports, add new exports to the barrel. If it uses index files, follow that pattern.
- Use the same version of dependencies that the project already uses — do not introduce a new library when the project already has one that solves the same problem.

## Verification Checklist

Before delivering any code, verify every item on this list. If any item fails, fix it before presenting the result. Items annotated with their minimum scope are only enforced at that level or above.

- [ ] No `throw new Error("not implemented")` or equivalent stubs exist.
- [ ] No `TODO` / `FIXME` / `HACK` / `XXX` comments remain in production code.
- [ ] No empty function bodies, empty event handlers, or empty catch blocks.
- [ ] Every network/database/filesystem call is wrapped in error handling.
- [ ] All functions and exported symbols have complete type annotations.
- [ ] No `any` types without a compelling reason documented inline.
- [ ] Every exported symbol has a doc comment.
- [ ] Tests exist for every public function, component, and route (only if a test framework already exists in the project).
- [ ] Tests compile and are structured to pass given the implementation.
- [ ] No `console.log`, `debugger`, `print()` in production code.
- [ ] No unused imports or variables.
- [ ] No hardcoded secrets or credentials.
- [ ] New code follows the project's existing conventions (file naming, imports, patterns).
- [ ] `npm run lint` / `ruff check` / equivalent linter passes (only if the project already has it configured; skip otherwise). [full-only]
- [ ] `npm run typecheck` / `mypy` / equivalent type checker passes (only if the project already has it configured; skip otherwise). [full-only]

## When NOT to Apply

Do not apply these rules when the user explicitly asks for:
- A prototype, sketch, or pseudocode.
- A quick proof-of-concept or throwaway script.
- Only a code snippet (not a full module or application).
- Partial code for learning or demonstration purposes.

If the user's request is ambiguous, ask whether they want production-ready code or a quick sketch.
