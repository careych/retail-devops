# retail-devops

CI/CD for a Databricks orders pipeline (Bronze → Silver → Gold) with GitHub Actions and AWS.
GitHub Actions signs in to AWS through OIDC, so the repo stores no access keys.

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| Debug OIDC | Manual | Prints the token's `sub` claim and `GITHUB_SUB_PREFIX` for the IAM trust policy |
