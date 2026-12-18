# CI/CD Runbook

Generic operating guide for repositories that use the reusable workflows in this repo.
**This repo is public.** Never commit hostnames, IPs, server paths, domains, client names, keys or tokens here.
Everything sensitive lives in each private app repo's GitHub **Secrets / Variables / Environments**.

---

## 1. What lives where

| File | Purpose | Trigger |
|---|---|---|
| `.github/workflows/node-ci.yml` | Install (frozen lockfile) → lint (report-only by default) → build → test → upload `dist` (7 days) | `workflow_call` |
| `.github/workflows/deploy-static.yml` | Vite/SPA build → new release dir → atomic symlink switch → health check → auto-rollback → prune | `workflow_call` |
| `.github/workflows/deploy-node-pm2.yml` | API build → release dir → prod deps → symlink switch → `pm2 reload` → health check → auto-rollback | `workflow_call` |
| `.github/workflows/rollback.yml` | Point `current` at an earlier release (+ `pm2 reload` for APIs) | `workflow_call` |
| `templates/` | Caller files to copy into app repos | n/a |

Rules that every pipeline follows:

- **No automatic production deploys.** Deploys run only via `workflow_dispatch`.
- **Never runs DB migrations.** Migrations are manual, after a verified backup.
- **Never writes server `.env` files.** APIs symlink them from `<DEPLOY_PATH>/shared/`; SPAs get `VITE_*` from GitHub Environment variables at build time.
- Third-party actions are pinned to full commit SHAs. Callers use `@v1`, never `@main`.
- Least privilege: `permissions: contents: read`.

## 2. Versioning (`v1`)

- `v1` is a **moving major tag**. Non-breaking fixes: commit to `main`, then move the tag:
  `git tag -f v1 && git push -f origin v1` (also create an immutable `v1.x.y` tag for traceability).
- Breaking input changes → new major (`v2`); migrate callers one by one.
- To bump a pinned action: resolve the new tag's commit SHA (`git ls-remote https://github.com/<owner>/<action> refs/tags/<tag>`), update the SHA and the `# vX.Y.Z` comment.

## 3. Onboarding a new repo

1. Copy `templates/ci.yml` → `<repo>/.github/workflows/ci.yml`. Set `node-version`, `package-manager`, `run-test`, `lint-command` (never `--fix`).
2. Run locally first: frozen install, lint, build, test. Do not change app code as part of CI work; report issues instead.
3. Branch `ci/setup-pipeline` → PR → watch the run → merge when green.
4. Phase 2 only when approved: copy `templates/static/*` or `templates/node-pm2/*`, create Environments and secrets (section 5).

> A private repo can call these workflows because this repo is public. If this repo is ever made private,
> enable *Settings → Actions → General → Access* for the org, or callers will fail.

## 4. Enabling branch protection (do this only once CI is consistently green)

For `main` and `staging` (Settings → Rules → Rulesets → New branch ruleset, or Settings → Branches):

1. Target branches: `main`, `staging`.
2. Require a pull request before merging (≥1 approval; dismiss stale approvals on new commits).
3. Require status checks to pass → add **`ci / install / lint / build / test`** (the check name appears after the first run). Enable "Require branches to be up to date".
4. Block force pushes; restrict deletions.
5. Optional: require linear history, require signed commits.
6. Lint stays non-blocking until each repo is lint-clean; then set `lint-blocking: true` in that repo's `ci.yml`.

## 5. Phase 2 setup (deploys)

### 5.1 Environments
Settings → Environments → create `staging` and `production`.
- `production`: **Required reviewers** (at least one person other than the deployer), *Prevent self-review*, deployment branches limited to `main` (and tags if used).
- `staging`: deployment branches limited to `staging` / `main`.

### 5.2 Secrets and variables (per Environment)

| Name | Kind | Used by | Notes |
|---|---|---|---|
| `DEPLOY_HOST` | secret | all | server address |
| `DEPLOY_USER` | secret | all | dedicated deploy user (not root) |
| `DEPLOY_SSH_KEY` | secret | all | private key, ed25519, deploy-only |
| `DEPLOY_KNOWN_HOSTS` | secret | all | output of `ssh-keyscan -t ed25519 <host>`, verified out-of-band. Strict host checking is always on |
| `DEPLOY_PATH` | secret | all | app root on server (contains `releases/`, `current`, `shared/`) |
| `DEPLOY_PORT` | secret (optional) | all | default 22 |
| `HEALTHCHECK_URL` | variable | API (required), SPA (optional) | API: checked **from the server** (a localhost URL is fine). SPA: checked from the runner |
| `REMOTE_PROFILE` | variable (optional) | API, rollback | e.g. `~/.nvm/nvm.sh` if node/yarn/pm2 are not on the non-interactive PATH |
| `VITE_*` (e.g. `VITE_API_URL`) | variable | SPA | every Environment variable starting with `VITE_` is exported at build. Never put secrets in `VITE_*`; they ship to browsers |

### 5.3 Dedicated deploy key (recommended)
1. `ssh-keygen -t ed25519 -C "gha-deploy-<repo>-<env>" -f deploy_key -N ""`. Use one key per repo per environment.
2. On the server, create a non-root user that owns only `<DEPLOY_PATH>` (and runs PM2 for APIs). No sudo.
3. In that user's `authorized_keys`, restrict the key:
   `from="<GitHub runner egress or bastion>",no-agent-forwarding,no-port-forwarding,no-X11-forwarding,no-pty ssh-ed25519 AAAA...`
   (Drop `from=` if runner IPs can't be pinned; consider a self-hosted runner or bastion later.)
4. Store the private key in `DEPLOY_SSH_KEY`; delete local copies. Rotate every 90 days or on staff change.

### 5.4 One-time server cutover (manual, in a maintenance window)
- **SPA (nginx):** create `<DEPLOY_PATH>/releases/`, copy the current build into a first release, `ln -sfn releases/<first> <DEPLOY_PATH>/current`, change nginx `root` to `<DEPLOY_PATH>/current`, `nginx -t && systemctl reload nginx`.
- **API (PM2):** create `<DEPLOY_PATH>/shared/` and move `.env` there. Seed a first release. Make sure the PM2 app's `cwd`/`script` resolve via `<DEPLOY_PATH>/current` (PM2 resolves symlinks at start; an app started from an old absolute path will keep running the old code on `reload`). Do one `pm2 delete <app> && pm2 start ecosystem.config.json` from `current`, then `pm2 save`. This one restart causes a brief interruption. Schedule it.
- Check the server has enough disk for `keep-releases` × (build + node_modules).

## 6. How to deploy

1. Make sure CI is green on the commit.
2. **Migrations?** If the release needs schema changes: take and verify a DB backup, run the migration manually, confirm, then deploy. The pipeline never does this for you.
3. Actions → **Deploy** → Run workflow → pick environment + commit SHA (prefer a SHA over a branch name).
4. For `production`, the reviewer approves in the Environment gate.
5. Watch the run: build → upload → switch → reload → health check. If the health check fails after the switch, the job **automatically switches back** and reloads; the run is marked failed.
6. Check the job summary for the release name.

## 7. How to roll back

- **Fast path:** Actions → **Rollback** → environment, leave target empty → switches to the release before `current` (and `pm2 reload` for APIs).
- **Specific release:** enter the release directory name (listed at the top of the rollback log).
- **Manual (if Actions is down):** on the server, `cd <DEPLOY_PATH> && ln -sfn releases/<name> current.tmp && mv -Tf current.tmp current`; APIs: `cd current && pm2 reload ecosystem.config.json --update-env`.
- Rollback does **not** undo DB migrations. Schema changes must be backward compatible with the previous release, or you restore from the backup.

## 8. Troubleshooting

| Symptom | Likely cause |
|---|---|
| `Host key verification failed` | `DEPLOY_KNOWN_HOSTS` missing/stale |
| `yarn/pm2: command not found` on server | set `REMOTE_PROFILE` |
| API reload succeeds but old code runs | PM2 was started from an absolute path, not `current` (see 5.4) |
| `missing <DEPLOY_PATH>/shared/.env` | create the shared file manually; CI never writes it |
| CI: `workflow was not found` | caller references a tag that doesn't exist yet, or this repo's Actions access setting changed |
