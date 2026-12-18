# bespokesoft-devops
DevOps &amp; CI/CD workflows from Bespokesoft – showcasing GitHub Actions, automated testing, and infrastructure-as-code stubs. Built from our experience delivering scalable apps and e-commerce platforms for leading enterprises.

Shared, reusable GitHub Actions workflows for BespokeSoft projects.

| Workflow | What it does |
|---|---|
| [`node-ci.yml`](.github/workflows/node-ci.yml) | Frozen install → lint (report-only by default) → build → test → upload build artifact |
| [`deploy-static.yml`](.github/workflows/deploy-static.yml) | Manual SPA deploy with release dirs, atomic symlink switch and auto-rollback |
| [`deploy-node-pm2.yml`](.github/workflows/deploy-node-pm2.yml) | Manual Node/PM2 deploy with zero-downtime reload, health check and auto-rollback |
| [`rollback.yml`](.github/workflows/rollback.yml) | Manual rollback to a previous release |

Usage:

```yaml
jobs:
  ci:
    uses: bespokesoftasia/bespokesoft-devops/.github/workflows/node-ci.yml@v1
    with:
      package-manager: yarn
      run-test: true
```

Always pin to a version tag (`@v1`), never `@main`. Caller templates are in [`templates/`](templates/);
operating procedures are in [`docs/RUNBOOK.md`](docs/RUNBOOK.md).

**This repository is public.** Do not commit hostnames, IPs, server paths, domains, client names or credentials.
