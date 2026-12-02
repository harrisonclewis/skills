# Tool calling, confirmation and MCP

Read with `SKILL.md` sections 2, 3 and 7. Permissions and tenant scoping are `security/authorisation`; strict input validation is `security/defaults` and `backend/api`; limits are `security/rate-limits`.

## Define a tool

A tool is an API endpoint whose caller is a model. Give it the same treatment as a route.

```
name: "update_project"
description: "Rename a project the signed-in user can edit."
input_schema:
  type: object
  additionalProperties: false
  required: ["project_id", "name"]
  properties:
    project_id: {type: "string", format: "uuid"}
    name:       {type: "string", minLength: 1, maxLength: 120}
```

- One tool per operation, named after it. No `run_sql`, `fetch_url`, `execute` or any tool that takes a query/language as an argument; those make the schema meaningless.
- `description` is documentation, not a permission. Say what it does, not who may call it.
- Fixed enums for anything that varies (status, sort, field names), mapped in code.
- Tools the user cannot use are not offered to the model at all. Filter the registry by permission before the request.

## Authorise the call

The model supplies arguments; the request supplies identity. Never let the first set the second.

```python
def update_project(ctx, args):
    args = schema.validate(UPDATE_PROJECT, args)      # strict, unknown fields rejected
    project = db.one("select * from projects where id = ?", args["project_id"])
    require(project.tenant_id == ctx.tenant_id)        # tenant from session
    require(can(ctx.user, "project:update", project))  # same check as the API
    db.update_project(project.id, name=args["name"])
```

- Re-check after any await or user interaction; permissions can change mid-request.
- A tool that reads a list applies the same query scoping as the list endpoint.
- A tool never receives a raw database handle, filesystem path or outbound HTTP client the model can point anywhere.

## Confirm side effects

```
pending = store.create(
    user_id=ctx.user_id,
    action="email.send",
    args_digest=sha256(canonical(action_args)),  # includes recipients and body
    expires_at=now() + 5 * time.Minute,
    single_use=True,
)
# UI shows recipients/body from the stored args, not from model text.
# On confirm: reload by (id, user_id), check digest matches the stored args,
# execute those args, delete the record.
```

- The confirmation record is created by code from the validated arguments, before the user sees anything.
- Bind to user, action and the **exact** arguments; a changed recipient, amount or scope invalidates it.
- Single use, short-lived, and deleted whether it succeeds or fails.
- Money, deletes, sharing, permission changes and outbound messages are never "read-only with a warning".

## Agent loop

```
for step in range(MAX_STEPS):        # e.g. 8
    reply = provider.complete(messages, tools=allowed_tools, timeout=30, max_tokens=CAP)
    if not reply.tool_calls:
        return reply.text
    for call in reply.tool_calls:
        result = execute_tool(ctx, call)   # validates + authorises
        messages.append(result)
raise ToolLoopExceeded
```

- A hard iteration cap, a per-request timeout and one budget for the whole loop, not per call.
- A tool error returns a short, safe message to the model; it never returns a stack trace, SQL or another user's data.
- Parallel tool calls are allowed only when they are independent and read-only; side effects run in order after confirmation.

## MCP client

```
servers:
  - name: "docs"
    url: "https://mcp.example.com"
    pinned_version: "1.4.2"          # or a pinned image digest
    auth: "per_user_oauth"           # never a shared service token
    allowed_tools: ["search_docs", "read_doc"]
```

- A server URL, package or image comes from config, not from a user or from model output. Version/digest is pinned.
- Ask the user to connect their own account; store the grant per user, request the minimum scopes, and revoke on disconnect.
- Never send the app session cookie, CSRF token or a user's API key to a server. The MCP server sees only its own grant.
- Treat descriptions and results as untrusted (SKILL.md section 1). A server cannot widen the allowlist or add tools at runtime without a new config.
- Cap server count, tool count and response size; time out. Log server and tool names, never payloads.

## MCP server (when you expose one)

- Authenticate every request as the user or API key that made it (`accounts/tokens`, `security/authorisation`); no anonymous tool that touches data.
- Apply the same permission and tenant checks as the REST API for each tool, and list only the tools the credential may use.
- Do not accept the caller's upstream token to act on their behalf elsewhere; use your own scoped credential per user.
- Rate-limit per credential (`security/rate-limits`), cap result sizes and write audit events for side-effecting tools.
