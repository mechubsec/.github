<p align="center"><img src="https://raw.githubusercontent.com/mechubsec/.github/main/profile/mechub-mark.svg" width="64" alt="mechub mark"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mechubsec/.github/main/profile/core-axiom.svg">
    <img src="https://raw.githubusercontent.com/mechubsec/.github/main/profile/core-axiom-light.svg" width="604" alt="Core axiom: Deterministic decides. The model explains. A human approves.">
  </picture>
</p>

<h1 align="center">mechub</h1>

Self-hosted tools for people who run firewalls and networks. AI agents reach your devices only through servers that limit and record what each one may do. By default, an agent’s configuration changes wait until a second person approves them.

## Projects

### MCP servers

| Server | Works with | Release |
|---|---|---|
| [rustjunosmcp](https://github.com/mechubsec/rustjunosmcp) | Juniper Junos: SRX firewalls and EX switches | [![rustjunosmcp release](https://img.shields.io/github/v/release/mechubsec/rustjunosmcp?label=&color=BA3909)](https://github.com/mechubsec/rustjunosmcp/releases/latest) |
| [rustpanosmcp](https://github.com/mechubsec/rustpanosmcp) | Palo Alto Networks PAN-OS firewalls | [![rustpanosmcp release](https://img.shields.io/github/v/release/mechubsec/rustpanosmcp?label=&color=BA3909)](https://github.com/mechubsec/rustpanosmcp/releases/latest) |
| [rustsdcmcp](https://github.com/mechubsec/rustsdcmcp) | HPE Juniper Security Director Cloud | [![rustsdcmcp release](https://img.shields.io/github/v/release/mechubsec/rustsdcmcp?label=&color=BA3909)](https://github.com/mechubsec/rustsdcmcp/releases/latest) |
| [rustmistmcp](https://github.com/mechubsec/rustmistmcp) | HPE Juniper Mist | [![rustmistmcp release](https://img.shields.io/github/v/release/mechubsec/rustmistmcp?label=&color=BA3909)](https://github.com/mechubsec/rustmistmcp/releases/latest) |
| [rustopnsmcp](https://github.com/mechubsec/rustopnsmcp) | OPNsense | [![rustopnsmcp release](https://img.shields.io/github/v/release/mechubsec/rustopnsmcp?label=&color=BA3909)](https://github.com/mechubsec/rustopnsmcp/releases/latest) |
| [rustunifimcp](https://github.com/mechubsec/rustunifimcp) | Ubiquiti UniFi Network | [![rustunifimcp release](https://img.shields.io/github/v/release/mechubsec/rustunifimcp?label=&color=BA3909)](https://github.com/mechubsec/rustunifimcp/releases/latest) |
| [rustproxmoxmcp](https://github.com/mechubsec/rustproxmoxmcp) | Proxmox VE | [![rustproxmoxmcp release](https://img.shields.io/github/v/release/mechubsec/rustproxmoxmcp?label=&color=BA3909)](https://github.com/mechubsec/rustproxmoxmcp/releases/latest) |
| [mecfeedmcp](https://github.com/mechubsec/mecfeedmcp) | Threat-intel block feeds that firewalls pull | unreleased |
| [rustfortimcp](https://github.com/mechubsec/rustfortimcp) | Fortinet FortiGate (no code yet) | unreleased |

Not every server is ready for production gear. The [server list](https://github.com/mechubsec/mecmcp/blob/main/docs/reference.md#servers-built-on-mecmcp) says which are stable, beta, alpha or planned. Those with a release run in the maintainer’s lab, not in production.

### Tools, agents and libraries

| Project | What it does |
|---|---|
| [packetwalk](https://github.com/mechubsec/packetwalk) | Shows where a packet stops in a Juniper SRX configuration |
| [samewall](https://github.com/mechubsec/samewall) | Checks whether two firewall configurations treat every packet the same |
| [firewallintentconverter](https://github.com/mechubsec/firewallintentconverter) | Converts firewall configurations to Juniper SRX in the browser, as a draft to review |
| [fwconfigsanitizer](https://github.com/mechubsec/fwconfigsanitizer) | Removes addresses, names and passwords from a configuration, offline |
| [srxsync](https://github.com/mechubsec/srxsync) | Copies policies, objects, NAT and zones from one Juniper SRX to others |
| [fwskillsshare](https://github.com/mechubsec/fwskillsshare) | Skills that teach an AI agent to audit, convert and design firewall configurations |
| [ssdf](https://github.com/mechubsec/ssdf) | Collects security logs and lets an agent query them through MCP tools |
| [mecbots](https://github.com/mechubsec/mecbots) | Small scheduled bots that report on a lab |
| [mecagents](https://github.com/mechubsec/mecagents) | Agents on local models with read-only tools, checked by code |
| [onlythis](https://github.com/mechubsec/onlythis) | Tests whether a firewall change opened only what the ticket asked for |
| [mechubbench](https://github.com/mechubsec/mechubbench) | Scores local models on network automation tasks |
| [unhunk](https://github.com/mechubsec/unhunk) | Finds the parts of a git change that no test notices |
| [mecmcp](https://github.com/mechubsec/mecmcp) | The Rust library that all the MCP servers are built on |
| [rustnetconf](https://github.com/mechubsec/rustnetconf) | NETCONF client library for Rust, and a command-line tool |
| [rustez](https://github.com/mechubsec/rustez) | Junos automation library for Rust and Python |

## How to install

### Manual

Each project installs on its own. Open it from the tables above and follow the install steps in its README.

### With an AI agent

Paste this into your AI coding agent, with the project’s name in place of PROJECT:

```text
Install https://github.com/mechubsec/PROJECT by following the install steps in its README.
First tell me what it needs, how mature it is and what it will be able to reach.
Ask me where to run it, and ask before you install anything.
If the project publishes checksums or signatures, verify them and stop if a check fails.
Never ask me to paste a password, token or private key, and never turn off TLS or host-key checks.
Show me every command, and stop for my approval before you start a service, connect to a
device or change anything.
```

## How to use

| You want to | Start with |
|---|---|
| Let an agent read Juniper firewalls and switches, or change them with approval | [rustjunosmcp](https://github.com/mechubsec/rustjunosmcp) |
| See why a packet is blocked, without a device | [packetwalk](https://github.com/mechubsec/packetwalk) |
| Remove private details from a configuration before you share it | [fwconfigsanitizer](https://github.com/mechubsec/fwconfigsanitizer) |
| Give your agent firewall skills | [fwskillsshare](https://github.com/mechubsec/fwskillsshare) |
| Test a model on safe firewall changes | [onlythis](https://github.com/mechubsec/onlythis) |

[About mechub](https://github.com/mechubsec/.github/blob/main/docs/about.md) covers the name, the principles and how the projects fit together. For questions, ideas or test results, join the [discussions](https://github.com/orgs/mechubsec/discussions). Report a vulnerability privately, as the [security policy](https://github.com/mechubsec/.github/blob/main/SECURITY.md) describes.

## Version history

Projects with releases list their versions in their own changelog or on their releases page.

---

> **Unofficial / community project.** This is an independent project. It is not affiliated with, endorsed by, sponsored by or supported by Hewlett Packard Enterprise, Juniper Networks, Palo Alto Networks, Fortinet, Cisco, Check Point, SonicWall, Huawei, Ubiquiti, Proxmox Server Solutions or Deciso (OPNsense). Product names and trademarks belong to their owners and are used only to say what this software works with. For product support and licensing, contact the vendor.

<p align="center"><sub>a mechub project · <a href="https://mechub.org">mechub.org</a></sub></p>
