<p align="center"><img src="profile/mechub-mark.svg" width="64" alt="mechub mark"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="profile/core-axiom.svg">
    <img src="profile/core-axiom-light.svg" width="604" alt="Core axiom: Deterministic decides. The model explains. A human approves.">
  </picture>
</p>

<h1 align="center">.github</h1>

<!-- mechub-version: unreleased -->

<p align="center">
  <a href="https://github.com/mechubsec/.github/actions/workflows/security.yml"><img alt="CI" src="https://github.com/mechubsec/.github/actions/workflows/security.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-393834.svg"></a>
</p>

Shared files for the [mechubsec](https://github.com/mechubsec) organization: the organization page, default community files, templates and reusable GitHub workflows.

## How to install

### Manual

There is nothing to install for the community files. GitHub shows [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) in every public mechubsec repository that has no copy of its own.

To add the shared secret scan to a repository, create `.github/workflows/security.yml` there. Replace `COMMIT` with the full SHA of the newest commit on `main` here:

```yaml
name: security
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  secrets:
    uses: mechubsec/.github/.github/workflows/gitleaks.yml@COMMIT
```

### With an AI agent

Paste this into your AI coding agent, inside a clone of the mechubsec repository:

```text
Add the mechubsec shared files to this repository, following the README of
https://github.com/mechubsec/.github. You need git and the GitHub CLI (gh).
Get the commit to pin with "gh api repos/mechubsec/.github/commits/main -q .sha".
Create .github/workflows/security.yml from the README, with that SHA in place of COMMIT.
If the repository has no .github/dependabot.yml, copy dependabot/dependabot.yml from
mechubsec/.github, follow the notes at its top and keep only the ecosystems this repository uses.
Show me the diff, and stop for my approval before you commit or push.
```

## How to use

| File | What it is for |
|------|----------------|
| [README-TEMPLATE.md](README-TEMPLATE.md) | The layout of every mechub README |
| [STYLE_GUIDE.md](STYLE_GUIDE.md) | Names, wording and repository descriptions |
| [dependabot/](dependabot/) | A Dependabot configuration to copy, because repositories can’t inherit it |
| [gitleaks.yml](.github/workflows/gitleaks.yml) | Reusable workflow: secret scan |
| [readme-version.yml](.github/workflows/readme-version.yml) | Reusable workflow: checks the version that a README declares |
| [profile/README.md](profile/README.md) | The organization page |

The [workflow reference](docs/workflows.md) covers what each workflow scans, how to pin it and the `mechub-version` marker.

## Version history

This repository has no releases. Pin a commit and read the [commit history](https://github.com/mechubsec/.github/commits/main) before you move the pin.

---

<p align="center"><sub>a mechub project · <a href="https://github.com/mechubsec">github.com/mechubsec</a></sub></p>
