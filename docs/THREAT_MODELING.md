# Lightweight Threat Modeling (for Agentic + Standard Apps)

## Step 1 — What changed?
- New endpoint? new parser? new dependency? new workflow?
- New tool access (filesystem/network/secrets)?

## Step 2 — Identify trust boundaries
- External user input (API/CLI/webhooks/files)
- Third-party systems (CI, package registries, LLM tools)
- Privileged actions (deploy, rotate, delete, modify permissions)

## Step 3 — Agentic risks (if any)
- Prompt injection via untrusted text
- Tool misuse (commands, network calls)
- Identity/privilege abuse (tokens, scopes)
- Unbounded consumption (cost/DoS)

## Step 4 — Mitigations
- Validate/allowlist inputs
- Tight permissions and minimal tokens
- Rate limits + timeouts + budgets
- Redaction and audit logs
- Safe-by-default behaviors

## Step 5 — Tests
- Authz tests
- Validation tests
- Abuse-case tests (limits, retries, timeouts)
