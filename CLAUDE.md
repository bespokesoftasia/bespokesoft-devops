# bespokesoft-devops

DevOps &amp; CI/CD workflows from Bespokesoft – showcasing GitHub Actions, automated testing, and infrastructure-as-code stubs. Built from our experience delivering scalable apps and e-commerce platforms for leading enterprises.

## Status
This repository currently contains only a README (and licence/gitignore). There is no code, build or test setup yet.

## When adding code
- Document the stack, install, run, lint and test commands in this file and in the README.
- Add a test command and wire it into CI from the start.
- **This repository is public.** Never commit secrets, `.env` files, customer data, internal hostnames or references to private repositories.

## Workflow rules
- Never commit or push directly to `main`. Create a branch (`feat/…`, `fix/…`, `chore/…`) and open a PR into `main`.
- Before opening a PR, run the checks listed above and say in the PR description what you ran.
- Never read, print, or commit `.env` files or any other secrets. Use `.env.example` (if present) for variable names only.
- Do not force-push shared branches or rewrite published history.
