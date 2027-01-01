# README template

Every mechub README has these parts, in this order and nothing else. Keep it short enough to read in a minute or two. [rustnetconf](https://github.com/mechubsec/rustnetconf) is a complete example.

````markdown
<p align="center"><img src="docs/assets/mechub-mark.svg" width="64" alt="mechub mark"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/core-axiom.svg">
    <img src="docs/assets/core-axiom-light.svg" width="604" alt="Core axiom: Deterministic decides. The model explains. A human approves.">
  </picture>
</p>

<h1 align="center">REPO</h1>

<p align="center">
  <a href="https://github.com/OWNER/REPO/releases"><img alt="REPO version" src="https://img.shields.io/github/v/release/OWNER/REPO?label=REPO&color=BA3909"></a>
  <a href="https://github.com/OWNER/REPO/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-393834.svg"></a>
</p>

DESCRIPTION

## How to install

### Manual

### With an AI agent

Paste this into your AI coding agent:

## How to use

## Version history

Versions and the features added in each one are in [CHANGELOG.md](CHANGELOG.md).

---

> **Unofficial / community project.** This is an independent project. It is not affiliated with, endorsed by, sponsored by or supported by VENDORS. Product names and trademarks belong to their owners and are used only to say what this software works with. For product support and licensing, contact the vendor.

<p align="center"><sub>a mechub project · <a href="https://github.com/mechubsec">github.com/mechubsec</a></sub></p>
````

## Filling it in

- **Images.** Copy the mark and both Core Axiom images from [`profile/`](profile/) unchanged.
- **Name.** The H1 is the repository name, exactly as the slug is written. GitHub draws a line under it, so do not add `---` there.
- **Badges.** Version, CI and license, in one row. For a published package, use its crates.io, npm or PyPI badge. Leave out a badge that has nothing to show. The license appears nowhere else in the README.
- **Description.** One to three plain sentences on what the project does. Say so here if it is alpha, beta or not usable yet.
- **Screenshot.** Only for a project with an app or a web page; it follows the description directly. Show one image of the current version’s main view, with sample or made-up data only: no real addresses, hostnames, serials or customer data. Replace it when the interface changes visibly. Write alt text that says what the view shows, and use this markup:

  ```markdown
  <p align="center">
    <img src="docs/images/VIEW.png" alt="REPO showing WHAT THE VIEW SHOWS" width="900">
  </p>
  ```
- **How to install.** *Manual* has the requirements and the exact commands. *With an AI agent* has a prompt in a fenced `text` block that works when pasted alone. It uses the same commands, never asks for a password or key, and stops for approval before it changes a device or a running system.
- **How to use.** The main commands, the flags people need, and one short code sample for a library. Link longer detail, in `docs/reference.md`, at the end.
- **Version history.** One line that links to the changelog. Release notes go there, not in the README.
- **Notice.** Change only VENDORS, and name each company whose products the project works with. If there is none, leave out the quoted notice and keep the last line.

Build and test steps go in `CONTRIBUTING.md`, and lab notes in `docs/`. Take every command from the current source and run it before you publish. A tool count must match the release it describes.

If the repository calls the shared version check, keep its [`mechub-version` marker](docs/workflows.md#the-mechub-version-marker).

## Status words

Use one of these words for a project’s maturity. The [server list](https://github.com/mechubsec/mecmcp/blob/main/docs/reference.md#servers-built-on-mecmcp) is the only list of MCP server statuses, so link to it instead of copying a status badge.

| Status | Use when |
| --- | --- |
| Planned | The project is proposed or not yet usable. |
| Alpha | An early usable version exists; interfaces and behaviour may change. |
| Beta | The project is usable for evaluation; interfaces are stabilising. |
| Stable | The supported path is established and maintained. |

Do not write `In production` about a maintainer's own lab. Write `running in the maintainer's lab`, and keep production claims for deployments and evidence that the project can support.
