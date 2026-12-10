# Auto-Merge for `main`

> PRs targeting `main` merge themselves once the required CI checks pass, with no manual "Enable auto-merge" click.

## How it works

Two independent pieces combine:

1. Gate: branch rulesets block a PR from merging until checks pass.
2. Arming: a workflow turns on GitHub's auto-merge for every eligible PR, so it merges automatically the moment the gate clears.

```
PR opened/reopened/ready against main
  └─> .github/workflows/enable-automerge.yml arms auto-merge (merge commit)
        └─> GitHub holds the merge until ALL required gates are green:
              ├─ ruleset "Require CI tests on main": Lint, Pyright, Unit Tests,
              │                                       Deptry dependency health, Sec Scan
              └─ ruleset "protect Main and Dev":      CodeQL + Copilot review
        └─> all green -> GitHub merges via merge commit
```

Lint, Pyright, Unit Tests and Deptry dependency health are jobs in `.github/workflows/python-lint-test.yml`. Sec Scan is the Semgrep job in `.github/workflows/semgrep.yml`.

## The pieces

### Repo setting
- Allow auto-merge must stay enabled (Settings → General → Pull Requests).
  Check: `gh api repos/KristjanHS/kri-local-rag --jq '.allow_auto_merge'` → `true`.

### Workflow: `.github/workflows/enable-automerge.yml`
- Trigger: `pull_request` on `[opened, reopened, ready_for_review]`, `branches: [main]`.
- Uses `pull_request`, not `pull_request_target`: GitHub restricts `pull_request_target` on public repositories by default, and a restricted run ends in `startup_failure` before any job starts. The workflow's `permissions` block gives same-repo PRs, Dependabot and Renovate included, the write token that arming needs.
- Skips drafts and fork PRs (`if:` on the job). Mark a draft Ready for review to arm it. A fork PR gets a read-only token, so arm it by hand.
- Runs `gh pr merge --auto --merge "$PR_URL"` (merge commit, per the `dev`-is-permanent-integration convention). The PR is named explicitly via `$PR_URL` (`github.event.pull_request.html_url`) because the workflow never checks out any code, so there is no local git context for `gh` to infer the current PR.

### Rulesets (the gate)
| Ruleset | Applies to | Enforces |
|---------|-----------|----------|
| Require CI tests on main | `main` only | required status checks: Lint, Pyright, Unit Tests, Deptry dependency health, Sec Scan |
| protect Main and Dev | `main`, `dev` | PR required (0 approvals), CodeQL code-scanning, Copilot review, no deletion / force-push |

Inspect: `gh api repos/KristjanHS/kri-local-rag/rulesets` then `…/rulesets/<id>`.

## Why only those 5 checks are required

A required status check that is skipped (path-filtered or excluded) on a given PR stays pending forever and freezes the merge. Only checks that run on every PR to `main` are safe to require:

- Required, with no path filter: Lint, Pyright, Unit Tests, Deptry, Sec Scan.
- Not required, because a path filter would freeze unrelated PRs: Actionlint, Yamlfmt and Hadolint run only when YAML or Docker files change; uv audit and Trivy FS only when dependency or Docker files change.
- Integration, E2E and UI tests never run on GitHub CI (they run locally under `act`), so never require them.

CodeQL is already gated by the `code_scanning` rule in "protect Main and Dev", so it is not duplicated in the status-check list.

## Operating notes

- PR sits green but `BLOCKED`? Most likely waiting on the Copilot review from "protect Main and Dev". Confirm with `gh pr checks <n>` and the PR's "merge box".
- Add/remove a required check: edit the "Require CI tests on main" ruleset. Only add checks that run on every PR, since a skipped required check never reports and the merge waits forever.
- Disable auto-merge temporarily: disable the ruleset's enforcement, or convert the PR to a draft (the workflow skips drafts). Don't rely on memory; the gate is what guarantees tests pass.
- Manual one-off arm (e.g. before the workflow reaches a branch): `gh pr merge <n> --auto --merge`.

## Bootstrapping a brand-new clone of this setup

The arming workflow must already exist on `main` to arm PRs into `main`. The first PR that introduces the workflow can't self-arm, so arm it manually once (`gh pr merge <n> --auto --merge`). Every PR after it self-arms.
