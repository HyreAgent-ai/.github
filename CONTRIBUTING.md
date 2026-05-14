# Contributing to HyreAgent.ai

Thanks for your interest. HyreAgent.ai is solo today but built to onboard contributors cleanly when the time is right.

## Quick links

- [How we work](https://github.com/HyreAgent-ai/.github/blob/main/profile/README.md#how-we-work-the-rituals)
- [Architecture](https://github.com/HyreAgent-ai/docs/wiki/Architecture)
- [Code of Conduct](./CODE_OF_CONDUCT.md)
- [Security Policy](./SECURITY.md)

## Branching model

Every repo uses the same three-branch model:

| Branch | Purpose | Who pushes |
| --- | --- | --- |
| `main` | Production | Maintainers, via fast-forward from `dev` on release |
| `dev` | Integration; latest accepted work | Anyone via PR, after CI green |
| `<username>_<issue#>_<short-feature>` | Your in-flight work | You |

**Example branch name:** `siddardth7_42_rate-limit-groq`

## Pull request workflow

1. **Find an issue** — every change starts with an issue. If none exists, open one using the appropriate template.
2. **Self-assign** — claim the issue by commenting "I'll take this" or assigning yourself.
3. **Branch from `dev`:** `git checkout dev && git pull && git checkout -b <username>_<issue#>_<short>`
4. **Code** — follow the language conventions for the repo (TypeScript style, Python style, etc.).
5. **Test** — add or update tests. Target coverage is 60% today, 80% by mid-2026.
6. **Commit** using [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`, `perf:`, `ci:`, `build:`).
7. **Push and open a PR against `dev`** — never against `main` directly.
8. **Fill the PR template** — confirm CI checks, link the issue, note breaking changes.
9. **Pass CI** — lint, typecheck, test, security scan, code coverage floor.
10. **Get review** — at least one approval. Solo today; the maintainer self-reviews against a written checklist.
11. **Merge** — squash-merge to `dev`. Maintainers fast-forward `dev` → `main` on release.

## Commit message conventions

Format:

```
<type>(<scope>): <short summary>

<body — optional, why not what>

<footer — optional, e.g., "Fixes #42">
```

**Types:**

| Type | When |
| --- | --- |
| `feat` | New user-visible feature |
| `fix` | Bug fix |
| `chore` | Tooling, no user impact |
| `docs` | Documentation only |
| `refactor` | No behavior change |
| `test` | Adding or updating tests only |
| `perf` | Performance improvement |
| `ci` | CI / GitHub Actions changes |
| `build` | Build system / dependencies |

**Scopes** are the service or feature area, e.g., `feat(api): add rate limiting to /api/groq`.

## Code style

- **TypeScript:** strict mode on, no implicit any, ESLint with `@hyreagent-ai/eslint-config` (in `platform/tooling/`), Prettier for formatting.
- **Python:** Black + Ruff + mypy (strict mode for new code).
- **SQL:** lowercase keywords, snake_case identifiers, one statement per file in `database/ddl/` and `database/dml/`.

## Issue lifecycle

Labels are standardized across all repos. Status flows: `backlog` → `ready` → `in-progress` → `review` → `done`. Other labels (Type, Priority, Size, Service) are orthogonal.

## Definition of Done

A change is done when:
- [ ] CI is green (lint + typecheck + tests + security scan)
- [ ] Coverage above the floor (60% today)
- [ ] PR has been approved
- [ ] CHANGELOG.md updated if user-visible
- [ ] Wiki updated if the change affects an architecture decision
- [ ] Linked issue closed

## Asking for help

- Open a GitHub Discussion in the relevant repo
- Comment on the issue you're working on with `@maintainers` or specific names
- For urgent matters: see contact info in the repo's README

## Reporting bugs

Open an issue using the `Bug Report` template. Include:
- What you expected to happen
- What actually happened
- Reproduction steps (minimal)
- Environment (browser, OS, repo SHA)
- Logs / screenshots if available

## Suggesting features

Open an issue using the `Feature Request` template. Include:
- The problem you're trying to solve (not the solution)
- Who benefits (which user role)
- Why this is worth building now vs. later
- Alternatives considered

## License

By contributing, you agree your contributions will be licensed under the same license as the repo (typically Apache-2.0; see each repo's `LICENSE` file).

---

*The Saayam-style discipline at our scale: minimal bureaucracy, maximum quality.*
