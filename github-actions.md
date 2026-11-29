# GitHub Actions hardening

Workflows in these repositories run with tokens that can push code, publish packages and sign releases. Review every
workflow change for these:

- **Pin every action to a full 40-character commit SHA**, with the version as a comment
  (`uses: actions/checkout@<sha> # v7.0.1`). Tags and branches can be moved by whoever controls the action.
  Local actions (`./…`) and `docker://` images pinned by digest are fine.
- **Least privilege.** The workflow sets `permissions: {}` at the top, and each job asks only for what it uses
  (`contents: read`, plus `packages: write`, `id-token: write`, etc. where needed). Flag `write-all`, missing top-level
  `permissions`, and write scopes a job doesn't use.
- **No script injection.** Never interpolate untrusted context (`github.event.*` titles, bodies, branch names, labels,
  commit messages, `github.head_ref`, inputs from forks) directly into `run:`. Pass it through `env:` and quote it
  (`"$TITLE"`).
- **`pull_request_target` and `workflow_run`** are flagged: they run with secrets on code an outsider may control.
  If one is genuinely needed, it must not check out or execute the pull request's code.
- **`actions/checkout` sets `persist-credentials: false`** unless a later step needs to push, and says why.
- **Harden-Runner** (`step-security/harden-runner`) is the first step of every job.
- **Secrets** are never echoed, written to files that are uploaded as artifacts, or passed on the command line where
  they show up in logs. Prefer OIDC (`id-token: write`) over long-lived credentials.
- **Third-party actions** that are new to the repository are called out, so someone looks at what they do.
- **Caches and artifacts** from untrusted workflows aren't restored into privileged ones (cache poisoning).
- **`concurrency`** is set where two runs at once could publish conflicting results.

These are the same rules `zizmor` and the OpenSSF Scorecard check; treat a finding they would raise as a real issue.
