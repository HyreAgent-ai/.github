# .github

This is the [HyreAgent.ai](https://github.com/HyreAgent-ai) organization's **special `.github` repository**. It serves three purposes:

1. **The org profile page** — `profile/README.md` is shown on https://github.com/HyreAgent-ai
2. **Shared community health files** — `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md` are inherited by every other repo in the org that doesn't define its own
3. **Default templates** — `ISSUE_TEMPLATE/` and `PULL_REQUEST_TEMPLATE.md` are the default for every repo

## Layout

```
.github/
├── profile/
│   └── README.md              # ← shown on github.com/HyreAgent-ai
├── ISSUE_TEMPLATE/
│   ├── bug.yml
│   ├── feature.yml
│   ├── task.yml
│   ├── docs.yml
│   ├── security.yml
│   └── config.yml             # routes "blank issue" clicks to the right places
├── PULL_REQUEST_TEMPLATE.md
├── CODEOWNERS                 # default template — copy to each repo
├── SECURITY.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── SUPPORT.md
```

## Making changes

Templates here propagate to every other repo by inheritance. Treat changes as cross-cutting: open an issue + PR with reviewers from at least 2 engineering teams once the org has more than one contributor.

## Standardized labels

The full label catalogue is in [`labels.json`](https://github.com/HyreAgent-ai/.github/blob/main/labels.json). Apply to a new repo with:

```bash
./scripts/seed-labels.sh <repo-name>
```
