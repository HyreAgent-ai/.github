# Security Policy

## Supported versions

HyreAgent.ai is pre-1.0; only the `main` branch of each repo receives security fixes today.

| Version | Supported |
| --- | --- |
| `main` (rolling) | ✅ |
| `dev`, `test`, feature branches | ⚠️ best-effort |
| Tagged releases ≥ 1.0 | will follow semver LTS policy at GA |

## Reporting a vulnerability

**Do NOT open a public issue for security vulnerabilities.**

Instead, use one of:

1. **GitHub Security Advisories** (preferred): use the "Report a vulnerability" button on the affected repo's Security tab — this opens a private channel.
2. **Email:** `security@hyreagent.ai` (set up post-launch; until then, use the GitHub channel above).

Please include:
- A clear description of the issue and the impact
- Reproduction steps or proof-of-concept (no destructive testing against production)
- Affected component (repo + file:line if known)
- Your suggested severity (CRITICAL / HIGH / MEDIUM / LOW)

## Response timeline (target)

| Severity | Acknowledgment | Triage | Fix in production |
| --- | --- | --- | --- |
| CRITICAL | within 24 hours | within 48 hours | within 7 days |
| HIGH | within 72 hours | within 7 days | within 30 days |
| MEDIUM | within 7 days | within 14 days | within 60 days |
| LOW | within 14 days | within 30 days | next scheduled release |

## Scope

In scope:
- Any repo under https://github.com/HyreAgent-ai
- Live deployments: `https://hyreagent.ai`, `https://*.hyreagent.ai`, `https://jobagent-web.vercel.app` (legacy URL during migration)
- The Chrome extension when published to the Chrome Web Store
- The Cloud Run resume-compiler service

Out of scope:
- Findings that require root-level access on a user's machine
- Social-engineering attacks on contributors
- Denial of service via simple volumetric attacks
- Third-party services (Supabase, Vercel, Cloud Run, Groq, Serper, Apify) — report to the respective vendor
- Issues in dependencies that we cannot mitigate (report upstream)

## Safe harbor

We follow the principles of [disclose.io](https://disclose.io/). Good-faith security research that complies with this policy is welcome. We will not pursue legal action against researchers who:
- Make a good-faith effort to avoid privacy violations, data destruction, and service interruption
- Report vulnerabilities promptly via the channels above
- Do not exploit vulnerabilities beyond what is necessary to demonstrate the issue
- Give us reasonable time to remediate before disclosing publicly

## Audit history

Initial security audit completed 2026-05-12. See [`security/`](https://github.com/HyreAgent-ai/security) for the full report and findings catalogue.
