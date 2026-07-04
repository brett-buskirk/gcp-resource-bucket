# Contributing

- **No direct commits to `main`** — branch → PR (`gh pr create`) → green checks → merge.
- **AgentGate runs on every PR** — `secrets` + `dangerous_patterns` block; `scope` is advisory.
- **Commits are signed & Verified**; never commit secrets (`.env`, keys are gitignored).
- Branch naming: `feat/…`, `fix/…`, `docs/…`, `chore/…`.

## Validating changes

Before opening a PR, format and validate the Terraform:

```bash
terraform fmt -check
terraform validate
terraform plan          # requires a gitignored terraform.tfvars + service-account key
```

Never commit `terraform.tfvars`, `*.tfstate`, or service-account JSON keys.
