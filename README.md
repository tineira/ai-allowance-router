# AI Allowance Router

**An open spec, not open source.** This repository holds no code. Give it to your coding agent: it reads the spec, asks you what it needs, builds its own implementation in your language, on your machine and fitted to how your agents work, and checks it against the goals and cases here. When a better model comes out, build it again.

## What it is

People who work with AI agents often pay for several AI subscriptions at once, each with its own allowance that runs out and resets on its own schedule. AI Allowance Router knows how much each one has left, and when an agent is about to start a piece of work, it says which subscription, model and effort should take it, so the work goes where there is room.

You know it works when it meets the spec's [goals](SPECIFICATION.md#goals): what it reports matches each provider, work goes where there is room, nothing spends beyond what you chose, trouble is visible, and it fits your workflow.

## Made to fit your own agent workflow

It was built to serve one person's agent workflow: agentic-os, the rules, roles and routing its builder's agents follow. It is not a product to adopt as it is. Your agent builds it to fit how your agents already work, and the spec asks about that first ([D1](SPECIFICATION.md#d1-your-agent-workflow)). Change it until it fits completely.

## Why this repository exists

It is an experiment: **does an open spec work?** Can people who never saw each other's code each reach the same business goal from the same written spec, with their own agents, each build adapted to their own way of working? The builds are not meant to be identical. Each builder shares the result, not the code, and the reports show where the spec held, where it had to be adapted, and where it fell short.

## What is here

| File | What it holds |
|---|---|
| [`AGENTS.md`](AGENTS.md) | The steps for a coding agent that builds from this repository. Start here |
| [`SPECIFICATION.md`](SPECIFICATION.md) | The core: constraints, the decisions to ask the user, and the cases. Binding |
| [`OPTIONAL.md`](OPTIONAL.md) | The optional blocks a user may choose. Binding for the blocks chosen |
| [`PATTERNS.md`](PATTERNS.md) | What builders have learned, dated. Guidance, not binding |
| [`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md) | The report a builder fills in. Read it before building |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each version of the spec |
| [`builds/`](builds/) | Reports from people who built it. Not to be read while building |

## Taking part

- **Build it:** give this repository to your coding agent and follow [`AGENTS.md`](AGENTS.md).
- **Report it:** fill in [`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md) as `builds/<name>/README.md`, add any screenshots, and open a pull request with that folder and your row in `builds/README.md`. A build that stopped halfway is worth a report too. Reports hold no code, no credentials and no account details.
- **Improve it:** open an issue or a pull request for a case the spec misses, a pattern that stopped working, or a new way to read a provider.

## How the spec changes

A report that finds a case unclear, or one that several builds fail the same way, opens an issue. The fix comes in a new version of the spec, and [`CHANGELOG.md`](CHANGELOG.md) names the reports that led to it. A report keeps the version it was built from and still counts for that version.

## License

[CC BY 4.0](LICENSE). Contributions are accepted under the same license. Implementations built from this spec are yours: you may license them as you choose.

## Related

The idea of sharing the spec instead of the code is also explored by [Open Specification](https://open-specification.org/).
