# README opening template

Use this opening for every mechub repository. Keep the first screen useful to
an operator: state the value, show the maturity, explain the project, and give
the shortest safe path to a first local run.

```markdown
<p align="center"><img src="docs/assets/mechub-mark.svg" width="64" alt="mechub mark"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/core-axiom.svg">
    <img src="docs/assets/core-axiom-light.svg" width="604" alt="Core axiom: Deterministic decides. The model explains. A human approves.">
  </picture>
</p>

# <project name>

> a mechub project — <one sentence describing the value this project provides>

![Status: <Planned|Alpha|Beta|Stable>](https://img.shields.io/badge/status-<planned|alpha|beta|stable>-<color>)

<Two or three sentences explaining what the project does, who it is for, and
what it connects to or produces.>

## Quick start

<The smallest offline-capable setup and first useful command. Link to
prerequisites or configuration details when needed.>
```

## Status vocabulary

Use exactly one of these maturity labels in the status badge:

| Status | Badge | Use when |
| --- | --- | --- |
| Planned | `status-planned-lightgrey` | The project is proposed or not yet usable. |
| Alpha | `status-alpha-orange` | An early usable version exists; interfaces and behaviour may change. |
| Beta | `status-beta-yellow` | The project is usable for evaluation; interfaces are stabilising. |
| Stable | `status-stable-brightgreen` | The supported path is established and maintained. |

Use the matching Shields.io status segment in the opening badge; do not create
additional maturity labels or colors:

```markdown
![Status: Planned](https://img.shields.io/badge/status-planned-lightgrey)
![Status: Alpha](https://img.shields.io/badge/status-alpha-orange)
![Status: Beta](https://img.shields.io/badge/status-beta-yellow)
![Status: Stable](https://img.shields.io/badge/status-stable-brightgreen)
```

Do not use `In production` to describe a maintainer's own homelab or lab
deployment. Say `running in the maintainer's lab` in prose instead. Reserve
production claims for deployments and evidence that the project can actually
support.

## README maintenance rules

- Copy the mark and both Core Axiom images from [`profile/`](profile/) unchanged and
  show the axiom once, directly below the mark.
- Keep the value statement to one sentence and put it before the badge.
- Put release history and release narrative in `CHANGELOG.md`.
- Put lab notes, experiments, and deployment observations in `docs/`.
- Tool-count badges must match the release they describe. If a count is from
  the unreleased branch, label it `unreleased` rather than presenting it as a
  released capability. Reconcile the count whenever a release changes the
  available tools.
- Keep the quick start deterministic and offline-capable where the project
  permits; do not imply that model output performs an unreviewed change.
