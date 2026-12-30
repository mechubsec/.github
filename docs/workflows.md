# Reusable workflows

Back to the [README](../README.md).

- [`.github/workflows/gitleaks.yml`](../.github/workflows/gitleaks.yml) — secret
  scan with the pinned gitleaks binary (no license needed). Call it from any
  mechubsec repo, pinned to a commit SHA:

  ```yaml
  jobs:
    secrets:
      uses: mechubsec/.github/.github/workflows/gitleaks.yml@<commit sha>
  ```

  It scans the PR (base..head) or push (before..after) range, as
  gitleaks-action did; manual/scheduled runs scan full history. It picks up
  the caller's `.gitleaks.toml` if present. Bump the gitleaks
  version here, once, then update callers' pinned SHA.

- [`.github/workflows/readme-version.yml`](../.github/workflows/readme-version.yml) —
  fails if a repo's README.md doesn't declare its released version, or
  declares the wrong one. Call it from any mechubsec repo, pinned to a
  commit SHA:

  ```yaml
  jobs:
    readme-version:
      uses: mechubsec/.github/.github/workflows/readme-version.yml@<commit sha>
  ```

## The `mechub-version` marker

The README.md of a repo that calls `readme-version.yml` carries one HTML-comment
marker line, invisible when rendered on GitHub, ideally near the top:

```md
<!-- mechub-version: v0.18.1 -->
```

or, for a repo with no release yet:

```md
<!-- mechub-version: unreleased -->
```

CI checks the marker instead of parsing README prose:

- If the repo has a `v*` tag, the marker must equal the latest one
  exactly (by version sort).
- If the repo has no `v*` tag yet, the marker must be exactly
  `unreleased`.
- A missing marker always fails the check.

The checker is [`.github/scripts/check-readme-version.sh`](../.github/scripts/check-readme-version.sh),
with fixture-based tests in
[`.github/scripts/test-check-readme-version.sh`](../.github/scripts/test-check-readme-version.sh).
