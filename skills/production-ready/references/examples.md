# Scope Escalation Examples

These illustrate the escalation process defined in SKILL.md. When the current scope blocks completing a task, explain what's needed, propose the minimum bump, and ask for confirmation.

## Registry component (no bump needed)

> "The project uses shadcn/ui but `Progress` isn't installed. OK to run `npx shadcn@latest add progress`? This is a registry component install — no dep changes, no scope bump needed."

**Scenario**: Project has shadcn/ui, UI component exists in registry but not installed.  
**Scope constraint**: None — registry installs are allowed at all scopes.  
**Pattern**: Announce scope if not already stated, propose the install, note it's a code-generation command, no confirmation needed beyond this.

## Required utility dep (targeted → liberal)

> "This feature needs UUID generation. stdlib doesn't have it and implementing UUID v4 from scratch is error-prone. OK to install the `uuid` package? (scope: targeted → liberal)"

**Scenario**: Current scope is `targeted`, feature genuinely needs a utility library.  
**Scope constraint**: `targeted` doesn't allow library deps.  
**Pattern**: Explain the gap, explain why from-scratch is worse, propose the exact bump.

## Required utility dep (liberal — no bump needed)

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

> Agent: "This looks like a greenfield project. I can set up opinionated tooling and integrate libraries with your chosen stack (scope: full), or use a lighter touch if you prefer. Which would you like?"
> 
> User: "Full scope, go ahead."
> 
> Agent: "Using scope: full. I'll set up the recommended defaults from recommended-defaults.md unless you specify otherwise."

**Scenario**: User says "new project", "from scratch", "greenfield".  
**Scope**: `full` after confirmation.  
**Pattern**: Ask clarifying question on initial trigger, confirm choice, announce scope, reference defaults file, give user an out.

## Explicit no-installs

> Agent: "You asked for code-only — using scope: targeted. I won't install any dependencies. If I need something outside this scope, I'll ask."

**Scenario**: User says "no installs", "existing code only", "don't add anything".  
**Scope**: `targeted`.  
**Pattern**: Acknowledge the constraint, announce scope, set expectations.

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

```javascript
// INSTEAD
function calculateTotal(items: number[]): number {
  return items.reduce((sum, item) => sum + item, 0);
}

// INSTEAD
function handleSubmit(event: FormEvent) {
  event.preventDefault();
  const data = new FormData(event.target as HTMLFormElement);
  submitToAPI(Object.fromEntries(data));
}

// INSTEAD
<button onClick={handleSubmit}>Submit</button>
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

```python
# INSTEAD
async def send_notification(user_id: int, message: str) -> bool:
    user = await get_user(user_id)
    if not user.email:
        raise ValueError(f"User {user_id} has no email address")
    return await email_service.send(user.email, message)

# INSTEAD
@app.get("/api/orders")
async def get_orders(current_user: User = Depends(require_auth)):
    orders = await order_service.list_for_user(current_user.id)
    return {"orders": [order.to_dict() for order in orders]}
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

```typescript
// INSTEAD
function requireAuth(handler: Handler): Handler {
  return async (req, res, next) => {
    if (!req.session?.userId) {
      return res.status(401).json({ error: "unauthorized" });
    }
    req.user = await userRepo.findById(req.session.userId);
    return handler(req, res, next);
  };
}

// INSTEAD
try {
  await db.query(sql);
} catch (e) {
  logger.error("Database query failed", { error: e, sql });
  throw new DatabaseError("Failed to execute query", { cause: e });
}
```

## Untyped Code

```typescript
// NEVER
function process(data: any): any {
  return data.result;
}
```

```typescript
// INSTEAD
interface ProcessResult {
  status: string;
  value: number;
}

function process(data: unknown): ProcessResult {
  if (typeof data !== "object" || data === null) {
    throw new ValidationError("Expected an object");
  }
  if (!("result" in data) || typeof data.result !== "string") {
    throw new ValidationError("Expected result to be a string");
  }
  return { status: "ok", value: parseResult(data.result) };
}
```
