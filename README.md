# SlopGuard GitHub Action

**Block AI slopsquatting, leaked API keys, CVEs, and viral AGPL/GPL licenses on every pull request.**

Built for engineering teams shipping with **Claude Code, Cursor, Codex, and Copilot**.

## What It Catches
1. **AI Hallucinated Packages (Slopsquatting)** — Verifies every npm & PyPI dependency against live registries to catch nonexistent or `<30`-day-old typosquat packages.
2. **Leaked Secrets in PR Diffs** — Flags AWS, Stripe, GitHub, OpenAI, Anthropic, Google, Slack, database URLs, and private keys before they hit git history.
3. **Known CVEs & Viral Copyleft Licenses** — Queries OSV.dev for known vulnerabilities and flags AGPL/GPL/SSPL license contamination.

## Quick Start (30 Seconds)

Add `.github/workflows/slopguard.yml` to your repository:

```yaml
name: SlopGuard PR Audit
on: [pull_request]

jobs:
  slopguard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 2
      - uses: TiallaGames/slopguard-action@v1
        with:
          fail-on-block: "true"
          # Optional for private repos (get a Pro/Team key at https://tialla.org/slopguard/)
          api-key: ${{ secrets.SLOPGUARD_API_KEY }}
```

## Live Sandbox & Pricing
- Try the instant scanner without login: **[https://tialla.org/intel/slopguard/](https://tialla.org/intel/slopguard/)**
- Free for public repositories; Pro (`$19`) and Team (`$49`) keys available for private repositories.
