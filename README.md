# Secure AGENTS.md — Security Working Agreements for Coding Agents (and Humans)

A security-first **AGENTS.md template** you can drop into any repository so **coding agents** (and developers) follow guardrails that reduce real-world security flaws:
- secret leaks
- prompt/tool injection
- supply-chain compromise
- unsafe dependency changes
- weak authz, insecure input handling, and risky defaults

This project is maintained by **CloudDefense.AI** and the community.

---

## What is AGENTS.md?

Many agent tools read `AGENTS.md` files as persistent, repo-scoped instructions. Guidance can be layered with `AGENTS.override.md` for narrower directories and higher priority rules.

This repo provides:
- a hardened `AGENTS.md` baseline (copy/paste)
- checklists and threat-modeling notes
- OSS governance + security policy defaults

---

## Quick start (copy into your repo)

1. Copy `AGENTS.md` into the root of your repository.
2. Optionally add narrower overrides:
   - `AGENTS.override.md` in sensitive subfolders (e.g., `infra/`, `scripts/`, `services/payments/`)
3. Update placeholders:
   - supported languages/frameworks
   - security contacts
   - CI commands, linters, test commands

---

## Recommended companion files

This repo also ships common “serious OSS security” defaults:
- `SECURITY.md` — how to report vulnerabilities (private reporting encouraged)
- `.github/workflows/scorecard.yml` — OpenSSF Scorecard
- `.github/dependabot.yml` — dependency update automation
- PR + issue templates with security checklists
- `docs/SECURE_CODING_CHECKLIST.md` and `docs/THREAT_MODELING.md`

---

## Project goals

- Make it **easy** to do the secure thing by default
- Provide guardrails that work for **agentic workflows**
- Be practical: short, enforceable rules + checklists
- Stay tool-agnostic while supporting modern agent instruction discovery

---

## Contributing

See `CONTRIBUTING.md`. Security-sensitive changes (AGENTS rules, workflows, reporting guidance) require maintainer review.

---

## License

MIT — see `LICENSE`.
