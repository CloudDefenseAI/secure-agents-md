# Threat Modeling (Lightweight, Works for Most Repos)
**Goal:** Identify what can go wrong, what matters most, and what controls/tests prevent it — in a way that’s fast enough to do on every meaningful change.

> Use this doc for features, APIs, agents/LLM workflows, infra/IaC, data pipelines, and releases.  
> Keep it short. A good threat model is **specific**, not long.

---

## 0) When to do threat modeling
Threat modeling is **REQUIRED** when a change touches any of:
- New/changed external interfaces (APIs, webhooks, CLIs, file upload/ingest)
- Authentication, authorization, sessions, identity, roles/permissions
- Secrets, crypto, signing, key management, tokens
- Data handling (PII/PHI/financial), logging/telemetry, exports, analytics
- New dependencies, build/release pipelines, CI/CD workflows
- Network egress, integrations, third-party services
- Agent/LLM features, RAG, tool execution, automation, background jobs
- Infrastructure/IaC, IAM policies, storage buckets, security groups/firewalls
- Anything “admin”, “payments”, “prod”, “customer data”, “multi-tenant”

---

## 1) One-page threat model template (copy/paste into PRs)
Fill this section in PR description (or link to a doc).

### 1.1 Change summary
- **What changed?**
- **Why now?**
- **What is in scope / out of scope?**

### 1.2 Assets to protect (pick the real ones)
- [ ] Credentials/secrets (API keys, tokens, certs, KMS keys)
- [ ] Customer data (PII/PHI/financial), tenant isolation
- [ ] Source code / IP
- [ ] Service availability (DoS/cost blowups)
- [ ] Integrity of builds/releases/artifacts
- [ ] Permissions/IAM posture
- [ ] Logs/telemetry (can leak sensitive data)

### 1.3 Trust boundaries & entry points
List where untrusted data crosses into trusted systems.

**Entry points (examples):**
- API endpoints:
- Webhooks/events:
- CLI args:
- File ingest/upload:
- Message queue/job:
- Third-party integration:
- Admin actions:
- Agent inputs (issues/PR comments/docs/RAG content):
- LLM outputs used as code/commands/queries:

### 1.4 Data flow (text is enough)
Describe the path in 3–8 bullets.

Example format:
1) Client → API Gateway → Service A
2) Service A → DB (read/write)
3) Service A → Third-party API (egress)
4) Service A → Queue → Worker → Storage

### 1.5 Threats (what could go wrong?)
Write the realistic threats. Use these categories to prompt thinking:

**Spoofing / identity**
- Could someone impersonate a user/service/tenant?

**Tampering / integrity**
- Could an attacker alter data, config, prompts, artifacts, or requests?

**Repudiation**
- Could an attacker do harmful actions without leaving evidence?

**Information disclosure**
- Could secrets/PII leak via logs, errors, exports, prompts, artifacts?

**Denial of service / cost**
- Could an attacker cause outages, high compute, runaway retries, token burn?

**Elevation of privilege**
- Could someone gain admin or cross-tenant access?

### 1.6 Abuse cases (attacker stories)
Write 2–5 short stories:
- “As an attacker, I can…”
- “Because…”
- “Impact is…”

Example:
- As an attacker, I upload a huge zip-bomb → parsing worker OOMs → queue backlog → service outage.

### 1.7 Mitigations (what prevents it?)
For each major threat/abuse case, list concrete controls:
- Validation / schema enforcement:
- Authorization checks (server-side):
- Rate limits / quotas / budgets:
- Timeouts / bounded retries:
- Allowlists (domains, paths, commands, file types):
- Sandboxing/isolation:
- Secrets handling / redaction:
- Audit logs:
- Monitoring/alerts:
- Build/release hardening (pinning, signing, provenance):

### 1.8 Residual risk (what’s still risky?)
- What remains possible?
- Why is it acceptable?
- What follow-up task is needed?

### 1.9 Verification (how we prove it)
List the exact checks/tests you added or updated:
- Unit tests:
- Integration tests:
- Security tests:
- Rate-limit tests:
- Authz tests:
- Fuzz tests (if parsing):
- CI checks:

---

## 2) Fast checklists by scenario (pick what applies)

### 2.1 Web/API feature checklist
- [ ] AuthN uses proven library/framework
- [ ] AuthZ enforced server-side on every sensitive action
- [ ] Inputs validated at boundary (types, schema, length, format)
- [ ] Output encoded correctly (HTML/JSON/templates)
- [ ] Rate limits + pagination limits + payload size caps
- [ ] Timeouts + bounded retries on outbound calls
- [ ] Errors don’t leak internals; logs redact secrets
- [ ] CSRF/CORS configured safely (no wildcard for credentialed requests)

### 2.2 File upload / parsing / ingestion checklist
- [ ] Allowlist file types + enforce size limits
- [ ] Reject nested archives / zip bombs; cap recursion depth
- [ ] Use streaming parse where possible; avoid loading entire file
- [ ] Sandbox parser or isolate (least privilege, no network, limited CPU/mem)
- [ ] Scan or validate content if required
- [ ] Store files with random names; avoid path traversal
- [ ] Never trust file metadata; verify MIME/type by content

### 2.3 Background jobs / queues checklist
- [ ] Idempotency: retries won’t duplicate side effects
- [ ] Bounded retries + dead-letter strategy
- [ ] Job payload size limits
- [ ] Timeouts and cancellation
- [ ] Authz for job enqueuing and consumption
- [ ] Poison message handling
- [ ] Observability: metrics and alerts for backlog/latency

### 2.4 Agent/LLM feature checklist (tool-using agents)
- [ ] Treat all retrieved context as untrusted (prompt injection aware)
- [ ] Never execute raw model output as shell/SQL/code
- [ ] Tool allowlists (commands, file paths, network domains)
- [ ] Explicit approval gates for risky actions (IAM/infra/secrets)
- [ ] Egress restrictions (domain allowlist) where feasible
- [ ] Budget controls (timeouts, token limits, tool-call limits)
- [ ] Secrets never exposed to model by default
- [ ] Audit log of tool calls (redacted) with trace IDs

### 2.5 Auth/IAM/policy changes checklist
- [ ] Default deny; no wildcard permissions without justification
- [ ] Least privilege scopes and short-lived credentials
- [ ] Privileged paths require MFA (where applicable)
- [ ] All policy changes reviewed by owners
- [ ] Break-glass procedure documented (if needed)
- [ ] Tests verify permission boundaries

### 2.6 Dependency / supply-chain checklist
- [ ] New dependency justified (need + maintenance health + license)
- [ ] Version pinned (lockfile) and update strategy defined
- [ ] CI actions pinned to immutable refs (commit SHA)
- [ ] No new build scripts that can exfiltrate secrets
- [ ] SBOM/provenance impact considered (for release repos)

### 2.7 Infrastructure / IaC checklist
- [ ] No public exposure by default; explicit justification for public endpoints
- [ ] Security groups/firewalls: least open ports; restricted sources
- [ ] Storage buckets: private by default; encryption enabled; access logged
- [ ] Secrets not stored in manifests/state
- [ ] IAM: scoped resources/actions; no broad wildcard policies
- [ ] Rollback plan for infra changes

---

## 3) Common threat prompts (quick mental model)
Use these to find “forgotten” threats quickly:

### 3.1 The 5 questions
1) What’s the worst thing an attacker could do here?
2) What input could they control that we currently “trust”?
3) What happens at max scale (size/time/cost)?
4) What is the easiest path to privilege escalation?
5) What could leak data unintentionally (logs/errors/exports/prompts)?

### 3.2 Multi-tenant prompt
- Can tenant A affect tenant B (data, compute, model context, storage)?
- Are tenant IDs enforced server-side everywhere?
- Are caches/indexes scoped by tenant?

---

## 4) Deliverables: what “good” looks like
A good threat model output is:
- 3–8 bullets of data flow
- 2–5 abuse cases
- Mitigations mapped to abuse cases
- At least 1 new/updated test for a major risk (or explanation why not)

---

## 5) Example (mini)
**Change:** Add webhook endpoint to ingest events.

- Assets: API token, event payloads, service availability
- Entry points: `/webhook`, outbound call to queue, DB write
- Threats: spoofed events, replay attacks, payload bombs, SSRF via URLs, log leakage
- Mitigations: HMAC signature validation + timestamp window, idempotency keys, size limits, schema validation, timeouts, redact logs, rate limiting
- Verification: unit tests for HMAC + replay window + size limit; integration test for queue path; negative tests for invalid signatures

---
