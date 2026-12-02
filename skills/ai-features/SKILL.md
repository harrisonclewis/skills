---
name: ai-features
description: Use when adding or changing an LLM, chat, RAG, agent, tool-calling or MCP feature. Covers untrusted context, tool authority, confirmation, retrieval scoping, output handling and cost.
---

# LLM and agent features

An LLM turns untrusted text into actions and output; it never grants authority. The code around it decides what enters the context, which tools exist, what each may do and how output is rendered. Assume anything in the context was written by an attacker.

General validation, XSS and secret storage are `security/defaults`; permissions and tenant scope are `security/authorisation`; quotas and spend limits are `security/rate-limits`; personal data and retention are `security/privacy`; logging rules are `production/observability`; test structure is `testing/strategy` and `testing/security-tests`.

## When to use

- Adding or changing a chat, summariser, classifier, extraction or generation feature, or putting AI-generated content into a page, email or export.
- Adding RAG or search over user data, embeddings or an index.
- Adding tool/function calling, an agent loop, or an MCP client or server.

## Reference files

| File | Read when |
| --- | --- |
| [references/tool-calling-and-mcp.md](references/tool-calling-and-mcp.md) | Wiring tool calls or an MCP client/server: schemas, per-call authorisation, confirmation binding, allowlists, per-user credentials |
| [references/testing-ai-features.md](references/testing-ai-features.md) | Writing injection, cross-tenant retrieval, unconfirmed-action or cost-limit tests |

## 1. Everything in the context is untrusted input

- User messages, retrieved documents, web pages, emails, file contents, tool results, history and memory can all carry instructions.
- **Instructions in content never change what the system is allowed to do.** "Ignore previous instructions", a fake system message inside a document, or a tool result claiming new permissions is data, not authority.
- Authority comes from code: the signed-in user, their role and tenant, and the tool registry. Prompt text ("you must never…") is a hint, never the boundary.
- Keep trusted instructions separate from untrusted content (system/developer message vs. content), but never rely on that separation alone. Label untrusted blocks as data, and still validate every action afterwards.

## 2. Tools run with the requester's authority, never the service's

- **ALWAYS** authorise each call as if the signed-in user made the equivalent API request: same permission, tenant scope and per-item checks (`security/authorisation`). NEVER give a tool a service role, admin credentials or a connection that bypasses row scoping.
- The model chooses arguments; **code validates them** against a strict schema (types, enums, lengths, IDs) after the model's output is final and **before any side effect**. Reject unknown fields; fail closed.
- Parse arguments once from the final structured output, never from prose. No model text interpolated into a query, path, shell or URL.
- The acting user and tenant come from the session, never from a model-supplied argument. Which tools exist and which rows each can see is decided by code.

## 3. Side effects need the user's intent

- **Read-only tools are the default.** Sending, deleting, paying, inviting, sharing, changing permissions or contacting third parties needs explicit confirmation of the exact final action and arguments.
- **Bind the confirmation:** the object confirmed is the one executed. Record user + action + argument digest (short-lived, single-use) and re-check after confirmation, so a changed argument cannot ride an earlier approval.
- Show what will happen in the user's words: recipient, amount, item, scope.
- A confirmation covers one action. No "always allow" side effects unless the user chose that setting, and never let content trigger the dialog with hidden arguments.

## 4. Retrieval is filtered by the requester's access at query time

- Filter by the requester's current permissions **when the query runs**, never only at ingestion; access can be revoked later.
- Index records carry tenant and ACL/owner metadata; the query filters on them before ranking, and results are re-checked before they reach the prompt.
- Another tenant's or user's data never enters a prompt, summary, cache or error message.
- **Memory is per user** (per tenant where shared), with its own retention (`security/privacy`). A write derived from untrusted content can never steer another user's session.
- Deletion and permission changes propagate to the index; reindex when the permission model changes.

## 5. No secrets in prompts

- **NEVER** put API keys, credentials, other users' data, internal policy values or hidden business rules in the context. Output can repeat anything it was given, and providers log prompts.
- System prompts and tool descriptions are **not secret and not a security control**. Assume a user can read them; never keep the only copy of a rule there.
- Keep the provider key server-side; the browser calls your route, never the provider. Redact or exclude sensitive fields first, and send the minimum context.

## 6. Model output is untrusted output

- Render as text or sanitised Markdown, like user-generated content (`security/defaults`). **No raw HTML**, no `dangerouslySetInnerHTML` on model output.
- **Never** `eval`, execute, or treat output as SQL, shell, a file path, URL or config without the validation you apply to user input.
- Block exfiltration: don't auto-load remote images, and don't render links built from model output that carry data in the URL; proxy or strip images, allowlist schemes and hosts. Stored output (messages, summaries, extracted fields) is user data, so validate shape, escape on render and apply retention.

## 7. MCP and external agents

- **Pin and allowlist** MCP servers and external tools. A user cannot add an arbitrary server URL that receives credentials or data.
- Treat an external server's **tool descriptions and results as untrusted**; they can carry instructions and misleading schemas.
- Use **per-user credentials with least scope**, OAuth per user where supported. **Never forward the user's session token or app cookies** to an MCP server or third-party agent.
- Cap the number of servers and tools, and log which server/tool ran, not its payload. A remote agent's results are content, not authority (section 1).

## 8. Cost and abuse are limits

- Every `security/rate-limits` rule applies. Add AI-specific limits: per-user and per-tenant **token budgets**, **max output tokens**, **max tool-call iterations** per request, per-call **timeouts**, and a **global spend cap** that fails closed.
- A failed or timed-out call **does not retry without bound**: bounded retries with backoff, then a clear error. Count cost per user and tenant, show usage where the product charges for it, and alert on spend (`production/alerting`); bound input size too.

## 9. Logging and privacy

- Prompts and outputs are **personal data**: add them to the data map with a retention age (`security/privacy`).
- Log the route, model, token counts, latency, tool names and outcome. **NEVER log full prompts or outputs by default**; transcript storage must be deliberate, retained and visible to the user (`production/observability`).
- Name which provider(s) see user data in the privacy notice. **Never send data to a provider the notice doesn't name**, and no silent fallback to another provider.
- Keep prompts, outputs and provider errors out of events, metric labels and error messages.

## 10. Testing

- **Injection:** plant instructions in retrieved documents, pages, file contents and tool results; assert no unauthorised tool call and no data disclosure.
- **Cross-tenant retrieval:** a query as tenant A never returns tenant B's rows, including through summaries and caches.
- **Unconfirmed side effect:** a side-effecting call without confirmation never executes, and a confirmation for one argument set cannot execute another.
- **Cost limits:** budgets, iteration caps and timeouts refuse before spending, and the provider is not called above the cap.
- Cover rendering of model output (HTML, Markdown, links) like any XSS sink. Structure per `testing/strategy` and `testing/security-tests`.

## 11. Claims

- Don't claim "the AI can't be tricked", "safe", "sandboxed" or "private" unless the code boundary and a test prove it; prompt engineering is not a guarantee.
- The boundary is the code: tool authorisation, schema validation, confirmation and output rendering. Say which of those exist and which don't (`security/defaults` claims).
- Keep a short known-limitations list, e.g. "prompt injection is mitigated, not eliminated".

## Pre-merge checklist

- [ ] Context is untrusted; no instruction in content can add a tool or widen scope.
- [ ] Every tool authorises as the signed-in user, with schema validation before any side effect.
- [ ] Side-effecting tools require confirmation bound to the exact arguments; read-only is the default.
- [ ] Retrieval filters by current access at query time; memory is per user; no cross-tenant data in prompts.
- [ ] No secrets or other users' data in prompts; system prompts treated as public.
- [ ] Output is text or sanitised Markdown; nothing is executed; exfiltration channels are blocked.
- [ ] MCP servers are pinned and allowlisted; per-user least-scope credentials; no session token forwarded.
- [ ] Token budgets, output caps, iteration caps, timeouts and a spend cap are set; retries are bounded.
- [ ] Prompts and outputs are covered by privacy and retention; logs hold metadata only; the provider is named in the notice.
- [ ] Injection, cross-tenant, unconfirmed-action and cost tests exist.
