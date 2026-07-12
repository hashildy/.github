# .github — shared defaults for @hashildy

This is a special repository. GitHub uses the files here as **defaults for all my
other repositories** that don't define their own equivalents.

## What's in here

### Auto-inherited community health files
These apply automatically to every repo (public **and** private) that doesn't
override them — no per-repo setup needed:

| File | Purpose |
|------|---------|
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Default PR description |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Bug report + feature request forms |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution workflow |
| [`SECURITY.md`](SECURITY.md) | How to report vulnerabilities |
| [`SUPPORT.md`](SUPPORT.md) | Where to get help |

### Workflow templates (one click to add per repo)
GitHub Actions workflows **cannot** be inherited, but templates placed in
[`workflow-templates/`](workflow-templates) show up under
**Actions → New workflow → "By hashildy"** in every repo:

- **Python CI** — ruff (lint + format) · mypy · pytest
- **Go CI** — build · vet · golangci-lint · test (race + coverage)
- **Close stale PRs** — marks PRs stale after 23 days, closes after 30

### Dependabot configs (copy per repo)
`dependabot.yml` also can't be inherited, so [`templates/`](templates) holds
ready-to-copy configs:

- [`templates/dependabot-python.yml`](templates/dependabot-python.yml)
- [`templates/dependabot-go.yml`](templates/dependabot-go.yml)

Both also keep your GitHub Actions versions current.

## Onboarding a repo (≈2 minutes)

1. **Dependabot** — copy the matching `templates/dependabot-*.yml` into that repo as
   `.github/dependabot.yml`.
2. **CI + stale** — in the repo, go to **Actions → New workflow**, pick the
   templates under *"By hashildy"*, commit them.
3. **Branch protection** — see the snippet in [`CONTRIBUTING.md`](CONTRIBUTING.md),
   or run the `gh api` command below.
4. Community health files (PR/issue templates, etc.) — **nothing to do**, inherited.

### Quick branch protection (require PR + passing CI)

```bash
gh api -X PUT repos/hashildy/REPO/branches/main/protection \
  -H "Accept: application/vnd.github+json" \
  -F 'required_status_checks[strict]=true' \
  -F 'required_status_checks[contexts][]=CI' \
  -F 'enforce_admins=false' \
  -F 'required_pull_request_reviews[required_approving_review_count]=0' \
  -F 'restrictions=null'
```
