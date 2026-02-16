# Secure Coding Checklist (Practical)

Use this before merging changes.

## Secrets
- [ ] No credentials in code, logs, tests, screenshots
- [ ] Secrets sourced from env/secret manager

## AuthN / AuthZ
- [ ] Server-side authorization for sensitive actions
- [ ] Least privilege scopes & roles

## Input validation
- [ ] Validate at boundaries (API, files, webhooks, CLI)
- [ ] Allowlist for risky inputs (URLs, file types, commands)

## Injection defenses
- [ ] Parameterized queries
- [ ] Safe templating/escaping
- [ ] No unsafe deserialization

## Availability & abuse controls
- [ ] Rate limits, timeouts, bounded retries
- [ ] Payload size limits

## Supply chain
- [ ] Dependencies justified
- [ ] Versions pinned where possible
- [ ] Actions pinned to SHAs where possible
