# About mechub

Background for the [mechub organization page](https://github.com/mechubsec).

## The name

**mechub** stands for **M**achine **E**xecuted & **C**hecked · **Hub**.

It started as *mechanic hub*: a workshop for network-security tools you can open up and work on. The name now also says how they work. Machines execute the change, deterministic checks decide whether it stands, and a human approves. The hub is where the MCP servers for each vendor meet, on hardware you own.

## How the projects fit together

- **Libraries.** [rustnetconf](https://github.com/mechubsec/rustnetconf) speaks NETCONF, and [rustez](https://github.com/mechubsec/rustez) adds Junos automation on top of it. [mecmcp](https://github.com/mechubsec/mecmcp) holds what every MCP server shares: tokens and scopes, change sets, approval and audit records.
- **MCP servers.** Each one fronts one vendor’s management interface. An agent never holds the device’s own credentials. Over HTTP it holds a token, and the server enforces the token’s scope, so a prompt cannot widen it.
- **Data.** [ssdf](https://github.com/mechubsec/ssdf) stores security logs and answers an agent’s questions about them.
- **Bots and agents.** [mecbots](https://github.com/mechubsec/mecbots) are small scheduled reports, and [mecagents](https://github.com/mechubsec/mecagents) are the riskier tier: a local model with skills and read-only tools, graded by code. Their reports go to Discord, which is not self-hosted, so they are scrubbed first.
- **Evaluation.** [onlythis](https://github.com/mechubsec/onlythis) tests a firewall change on a simulated SRX, and [mechubbench](https://github.com/mechubsec/mechubbench) scores an agent’s tool calls.

## Principles

- **Self-hosted by default.** Your hardware, your models, your rules. If you connect a model from an LLM cloud provider, what the tools return goes to that provider.
- **Deterministic decides.** Code makes the safety-relevant call, the model explains it, and a human approves it.
- **Honest maturity.** If something is partial or unverified, we say so. A version number does not show maturity: a server with a small vendor interface can stay on 0.x for a long time. The [server list](https://github.com/mechubsec/mecmcp/blob/main/docs/reference.md#servers-built-on-mecmcp) has the status of each one.

## License

Public mechub projects are MIT licensed. Each repository has its own license file.
