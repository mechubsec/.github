<p align="center"><img src="https://raw.githubusercontent.com/mechubsec/.github/main/profile/mechub-mark.svg" width="96" alt="mechub mark"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mechubsec/.github/main/profile/core-axiom.svg">
    <img src="https://raw.githubusercontent.com/mechubsec/.github/main/profile/core-axiom-light.svg" width="604" alt="Core axiom: Deterministic decides. The model explains. A human approves.">
  </picture>
</p>

<h1 align="center">mechub</h1>

<p align="center">
  <b>sovereign network-security automation</b>
</p>

---

mechub is an ecosystem of self-hosted, MCP-driven automation for the people
who run firewalls, networks, and security operations at scale. It puts real
AI leverage in every operator's hands: **with local models, not one byte of
operational data leaves the building, and attribution is better than before AI
arrived.**

A gateway-brokered agent platform, not a chatbot with credentials: agents
reach infrastructure only through MCP servers fronting each management plane,
every tool call is scoped and audited, and autonomy is granted rung by rung,
enforced by token scope at the server rather than by prompt.

## The name

**mechub** — **M**achine **E**xecuted & **C**hecked · **Hub**.

It started as *mechanic hub*: a workshop for network-security tools you can
open up and work on. It now also says how they work — machines execute the
change, deterministic checks decide whether it stands, a human approves, and
the hub is where every vendor's MCP server meets, on hardware you own.

## The ecosystem

| Layer | Projects |
|---|---|
| **Foundation** | [`mecmcp`](https://github.com/mechubsec/mecmcp) · [`rustnetconf`](https://github.com/mechubsec/rustnetconf) · [`rustez`](https://github.com/mechubsec/rustez) |
| **MCP servers** | see maturity table below |
| **Data** | [`ssdf`](https://github.com/mechubsec/ssdf) — sovereign security data fabric |
| **Evaluation** | [`mechubbench`](https://github.com/mechubsec/mechubbench) — tool-call benchmark corpus and runner for network-automation agents · [`onlythis`](https://github.com/mechubsec/onlythis) — hardware-free test of safe firewall change: did the change open only what the ticket asked for? |
| **Skills & tools** | [`fwskillsshare`](https://github.com/mechubsec/fwskillsshare) · [`firewallintentconverter`](https://github.com/mechubsec/firewallintentconverter) · [`fwconfigsanitizer`](https://github.com/mechubsec/fwconfigsanitizer) · [`packetwalk`](https://github.com/mechubsec/packetwalk) · [`samewall`](https://github.com/mechubsec/samewall) · [`srxsync`](https://github.com/mechubsec/srxsync) · [`unhunk`](https://github.com/mechubsec/unhunk) |
| **Bots & agents** | [`mecbots`](https://github.com/mechubsec/mecbots) — small scheduled bots: deterministic reports, local-model advice, scrubbed Discord posts · [`mecagents`](https://github.com/mechubsec/mecagents) — local-model agents on read-only MCP tokens, every finding checked by code (both alpha). Discord is not sovereign: it only receives scrubbed reports, and a self-hosted ntfy option is planned |

### MCP server maturity

Version numbers alone don't carry the maturity story — a server can sit on a
low 0.x for a long time because its vendor surface is small, not because it's
less field-tested. The status column is the honest signal; read it alongside
the version, not instead of it.

| Server | Latest release | Status |
|---|---|---|
| [`rustjunosmcp`](https://github.com/mechubsec/rustjunosmcp) | [v3.4.0](https://github.com/mechubsec/rustjunosmcp/releases/tag/v3.4.0) | ![status](https://img.shields.io/badge/status-stable-brightgreen) |
| [`rustproxmoxmcp`](https://github.com/mechubsec/rustproxmoxmcp) | [v1.2.1](https://github.com/mechubsec/rustproxmoxmcp/releases/tag/v1.2.1) | ![status](https://img.shields.io/badge/status-stable-brightgreen) |
| [`rustsdcmcp`](https://github.com/mechubsec/rustsdcmcp) | [v1.1.1](https://github.com/mechubsec/rustsdcmcp/releases/tag/v1.1.1) | ![status](https://img.shields.io/badge/status-stable-brightgreen) |
| [`rustpanosmcp`](https://github.com/mechubsec/rustpanosmcp) | [v0.19.3](https://github.com/mechubsec/rustpanosmcp/releases/tag/v0.19.3) | ![status](https://img.shields.io/badge/status-beta-yellow) |
| [`rustunifimcp`](https://github.com/mechubsec/rustunifimcp) | [v0.10.1](https://github.com/mechubsec/rustunifimcp/releases/tag/v0.10.1) | ![status](https://img.shields.io/badge/status-beta-yellow) |
| [`rustopnsmcp`](https://github.com/mechubsec/rustopnsmcp) | [v1.1.2](https://github.com/mechubsec/rustopnsmcp/releases/tag/v1.1.2) | ![status](https://img.shields.io/badge/status-beta-yellow) |
| [`rustmistmcp`](https://github.com/mechubsec/rustmistmcp) | [v0.8.3](https://github.com/mechubsec/rustmistmcp/releases/tag/v0.8.3) | ![status](https://img.shields.io/badge/status-alpha-orange) |
| [`rustfortimcp`](https://github.com/mechubsec/rustfortimcp) | unreleased | ![status](https://img.shields.io/badge/status-planned-lightgrey) |
| [`mecfeedmcp`](https://github.com/mechubsec/mecfeedmcp) | unreleased | ![status](https://img.shields.io/badge/status-planned-lightgrey) |

`rustjunosmcp`, `rustproxmoxmcp` and `rustsdcmcp` are tagged `stable`; all are
running in a mechub lab, not production, regardless of version number.

## Start here

- **Foundation:** Start with [`mecmcp`](https://github.com/mechubsec/mecmcp) for shared MCP orchestration and deterministic change-control foundations.
- **MCP servers:** Try [`rustjunosmcp`](https://github.com/mechubsec/rustjunosmcp) first, or [`rustunifimcp`](https://github.com/mechubsec/rustunifimcp) as a second released vendor-facing example.
- **Data:** Explore [`ssdf`](https://github.com/mechubsec/ssdf) for the sovereign security data fabric.
- **Skills & tools:** Use [`fwskillsshare`](https://github.com/mechubsec/fwskillsshare), [`firewallintentconverter`](https://github.com/mechubsec/firewallintentconverter), [`fwconfigsanitizer`](https://github.com/mechubsec/fwconfigsanitizer), or [`srxsync`](https://github.com/mechubsec/srxsync) for focused operator utilities. Paste an SRX config into [`packetwalk`](https://github.com/mechubsec/packetwalk) to see where a packet gets stopped, compare two firewall configs with [`samewall`](https://github.com/mechubsec/samewall) to see whether they treat every packet the same (SRX, FortiGate, PAN-OS and ASA; only SRX and PAN-OS rule matching was checked on real devices), and run [`unhunk`](https://github.com/mechubsec/unhunk) on a git change to find the parts no test notices.
- **Evaluation:** Point a model at [`onlythis`](https://github.com/mechubsec/onlythis), or work a ticket yourself in its offline page, to see whether a firewall change on a simulated SRX opened only what the ticket asked for. [`mechubbench`](https://github.com/mechubsec/mechubbench) scores the tool calls of network-automation agents.
- **Bots & agents:** Read [`mecbots`](https://github.com/mechubsec/mecbots) to build a first bot, then [`mecagents`](https://github.com/mechubsec/mecagents) for the riskier tier: a local model with skills and read-only tools, graded by code.

Get in touch / testers wanted: for questions, ideas, or testing feedback, join the [mechub Discussions](https://github.com/orgs/mechubsec/discussions). Report vulnerabilities privately via [SECURITY.md](https://github.com/mechubsec/.github/blob/main/SECURITY.md).

## Principles

- **Self-hosted by default.** Your realm, your models, your rules.
- **Deterministic decides.** Code makes the safety-relevant call; the model
  explains it; a human approves it.
- **Honest maturity.** If something is partial or unverified, we say so.

Public mechub projects are MIT licensed. Report vulnerabilities privately via
the **Security** tab of the affected repository. If it has no
**"Report a vulnerability"** button, use the
[private form on mechubsec/.github](https://github.com/mechubsec/.github/security/advisories/new)
and name the affected repository in your report.

<p align="center"><sub>🌐 <a href="https://mechub.org">mechub.org</a></sub></p>

---

> **Unofficial / community project.** This is an independent project. It is not affiliated with, endorsed by, sponsored by or supported by Hewlett Packard Enterprise, Juniper Networks, Palo Alto Networks, Fortinet, Cisco, Check Point, SonicWall, Huawei, Ubiquiti, Proxmox Server Solutions or Deciso (OPNsense). Product names and trademarks belong to their owners and are used only to say what this software works with. For product support and licensing, contact the vendor.
