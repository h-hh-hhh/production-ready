# Scope Escalation Examples

These illustrate the escalation process defined in SKILL.md. When the current scope blocks completing a task, explain what's needed, propose the minimum bump, and ask for confirmation.

## Registry component (no bump needed)

> "The project uses shadcn/ui but `Progress` isn't installed. OK to run `npx shadcn@latest add progress`? This is a registry component install — no dep changes, no scope bump needed."

**Scenario**: Project has shadcn/ui, UI component exists in registry but not installed.  
**Scope constraint**: None — registry installs are allowed at all scopes.  
**Pattern**: Propose the install, note it's a code-generation command, no confirmation needed beyond this.

## Required utility dep (targeted → balanced)

> "This feature needs UUID generation. stdlib doesn't have it and implementing UUID v4 from scratch is error-prone. OK to install the `uuid` package? (scope: targeted → balanced)"

**Scenario**: Current scope is `targeted`, feature genuinely needs a utility library.  
**Scope constraint**: `targeted` doesn't allow library deps.  
**Pattern**: Explain the gap, explain why from-scratch is worse, propose the exact bump.

## Required utility dep (liberal → balanced)

> "This feature needs UUID generation. stdlib doesn't have it. Current scope is `liberal` which allows required deps — installing `uuid`. No bump needed."

**Scenario**: Current scope is `liberal`, feature needs a utility library.  
**Scope constraint**: None — `liberal` allows required utility deps.  
**Pattern**: Install directly, notify the user.

## Opinionated library (any → full)

> "To verify this API handler works correctly, the project needs a test framework. This would require installing vitest, adding config, and updating CI — OK to bump to scope: full? I'll need you to confirm or provide test conventions."

**Scenario**: Feature requires a framework-level tool (test runner, state management, ORM).  
**Scope constraint**: Only `full` allows opinionated library integration.  
**Pattern**: Explain what's needed, why it's a `full` action, flag that conventions may be needed.

## New project scope

> "This is a greenfield project — using scope: full by default. I'll set up the recommended defaults from recommended-defaults.md unless you specify otherwise."

**Scenario**: User says "new project", "from scratch", "greenfield".  
**Scope**: `full` automatically.  
**Pattern**: Announce scope, reference defaults file, give user an out.

## Explicit no-installs

> "You asked for code-only — using scope: targeted. I won't install any dependencies. If I need something outside this scope, I'll ask."

**Scenario**: User says "no installs", "existing code only", "don't add anything".  
**Scope**: `targeted`.  
**Pattern**: Acknowledge the constraint, set expectations.

# Common Anti-Patterns

These are concrete patterns that violate the production-ready rules. They are never acceptable.

## Stubs and Placeholders

```javascript
// NEVER
function calculateTotal(items) {
  throw new Error("not implemented");
}

// NEVER
function handleSubmit() {
  // TODO: implement this
}

// NEVER
<button onClick={() => {}}>Submit</button>
```

## Fake Implementations

```python
# NEVER
def send_notification(user_id, message):
    pass  # TODO: wire up email service

# NEVER
@app.get("/api/orders")
async def get_orders():
    return {"status": "ok"}  # Returns nothing real
```

## Bypassed Safety

```typescript
// NEVER — auth check that always passes
function requireAuth(handler: Handler) {
  return handler;  // No auth applied
}

// NEVER — empty catch
try {
  await db.query(sql);
} catch (e) {
  // swallow
}
```

## Untyped Code

```typescript
// NEVER
function process(data: any): any {
  return data.result;
}
```
