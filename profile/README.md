# HyreAgent.ai

> The autonomous job-search platform. Daily scrape, AI-assisted analysis, automatic resume tailoring, and structured outreach — built to take the soul-crushing reps out of finding a job.

**Mission:** turn the 40-hour-a-week job hunt into a 5-hour-a-week one without sacrificing match quality. Open-source where it can be, multi-tenant by design, and built with the same engineering discipline as a real product company even though we start with a team of one.

---

## What's here

Public-facing artifacts are in this `.github` repo's profile. Engineering and product work lives in 13 sibling repos:

### Code (6 repos)
| Repo | Purpose |
| --- | --- |
| [`webapp`](https://github.com/HyreAgent-ai/webapp) | React 18 + Vite SPA — the user-facing application |
| [`extension`](https://github.com/HyreAgent-ai/extension) | Chrome MV3 extension — one-click apply across Greenhouse, Lever, Workday |
| [`platform`](https://github.com/HyreAgent-ai/platform) | Backend monorepo — API gateway + 8 services (Auth, Jobs, Applications, AI, Networking, Scraping, Notifications, Platform) |
| [`resume-compiler`](https://github.com/HyreAgent-ai/resume-compiler) | Cloud Run Flask + Tectonic LaTeX service for PDF generation |
| [`database`](https://github.com/HyreAgent-ai/database) | Postgres schema, migrations, RLS policies |
| [`infrastructure`](https://github.com/HyreAgent-ai/infrastructure) | Vercel, Cloud Run, Supabase, CI/CD configuration |

### Team-as-repo (6 repos)
| Repo | Purpose |
| --- | --- |
| [`docs`](https://github.com/HyreAgent-ai/docs) | Architecture, ADRs, audit reports, wikis (the company brain) |
| [`prod`](https://github.com/HyreAgent-ai/prod) | Product Management — PRDs, feature specs, roadmap |
| [`proj`](https://github.com/HyreAgent-ai/proj) | Project Management — milestones, sprints, capacity |
| [`ux`](https://github.com/HyreAgent-ai/ux) | UX designs, mockups, design system |
| [`qa`](https://github.com/HyreAgent-ai/qa) | Test plans, regression suites, manual test cases |
| [`security`](https://github.com/HyreAgent-ai/security) | Security audits, threat models, compliance |

---

## Architecture at a glance

```
        Clients (SPA · Extension · future CLI / Mobile)
                          │
                          ▼
              ┌──────────────────────────┐
              │   API Gateway (api/v1)   │  ← auth · rate-limit · idempotency
              │   Vercel Functions       │
              └──────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
   Backend services   Async queue     Observability
   (8 logical, share  (Vercel/Upstash) (Sentry · OTel ·
    Vercel runtime)         │           UptimeRobot)
        │                   ▼
        ▼              Cloud Run worker
   Postgres (RLS)     (resume-compiler)
        │
        ▼
   External APIs (Groq · Serper · Apify · JSearch · Adzuna · USAJobs · Resend)
   — always behind one-file adapters for swap-ability
```

Full architecture deep-dive in [`docs` wiki → Architecture](https://github.com/HyreAgent-ai/docs/wiki/Architecture).

---

## How we work (the rituals)

We model our cadence on lean-multi-tenant open-source projects (e.g., [saayam-for-all](https://github.com/saayam-for-all)) so the structure works when the team is one person and when it's twenty.

| Cadence | What happens |
| --- | --- |
| **Daily** | End-of-day commit-log review + one-line journal entry in `proj/` |
| **Weekly (Friday)** | Retrospective + roadmap re-rank |
| **Weekly (Sunday)** | Sprint planning — write `PLAN.md` for the next phase via [GSD](https://github.com/jpschroeder/gsd) |
| **Monthly** | Architecture review against [`docs/wiki/Architecture`](https://github.com/HyreAgent-ai/docs/wiki/Architecture); ADR backlog triage |
| **Quarterly** | Full audit (security + cost + UX); update the 10-dim scorecard in `docs/wiki/Audit-Scorecard` |

---

## Engineering standards

- **Branching:** `main` (prod) ← `dev` (integration) ← `<username>_<issue#>_<short-feature>`
- **PR rules:** all CI checks green (lint, typecheck, test, security scan); 1 approval (solo: self-review checklist); squash-merge to `dev`, fast-forward to `main` on release
- **Test coverage:** 60% minimum today, ramping to 80% over 6 months. Hard-fail in CI below the floor.
- **Conventional commits** (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, `perf:`, `ci:`)
- **Languages:** TypeScript-first; Python for ML/scraping; Flask for the LaTeX compiler service. New services default to TypeScript unless there's a measurable reason otherwise.
- **Issue templates:** every repo uses the standard set from this `.github` repo
- **CODEOWNERS:** every repo has one; reviews route automatically

---

## Getting involved

Today, the team is one person ([@Siddardth7](https://github.com/Siddardth7)). This will change.

If you find HyreAgent.ai and want to contribute:
1. Look at the issue labels — `good first issue` items in any repo
2. Read [`docs/wiki/Contributing`](https://github.com/HyreAgent-ai/docs/wiki/Contributing)
3. Open an issue or DM — we'll find work that fits

---

## Contact

- **Founder / current sole contributor:** Siddardth Pathipaka
- **Issues:** open them in the relevant repo
- **Security disclosures:** see [`SECURITY.md`](./SECURITY.md)

---

*Built in the open. Designed to scale to many. Run today by one.*
