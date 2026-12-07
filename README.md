# AI Allowance Router

**An open spec, not open source.** This repository holds no code. Give it to your coding agent: it reads the spec, asks you what it needs, builds its own implementation in your language and on your machine, and checks it against the cases here. When a better model comes out, build it again.

## Why this repository exists

It is an experiment: **does an open spec work?** Can people who never saw each other's code each build working software from the same written spec, with their own agents?

1. Anyone who wants to reads the spec and builds their own implementation.
2. They share the result by pull request, in [`builds/`](builds/): screenshots, what they learned, and what they thought of the experience.
3. **Results, not code.** A report holds no implementation code. It may link the builder's own repository.
4. **Builds stay independent.** While building, an agent does not read the reports in `builds/`; see [`AGENTS.md`](AGENTS.md).

## What it is

People who work with AI agents often pay for several AI subscriptions at once, each with its own allowance that runs out and resets on its own schedule. AI Allowance Router knows how much each one has left, and when an agent is about to start a piece of work, it says which subscription, model and effort should take it, so the work goes where there is room.

## Who it is for

Anyone who runs AI agents on more than one AI subscription and would rather not find out a subscription is spent halfway through a task.

## Made to fit your own agent workflow

AI Allowance Router was built to serve one person's agent workflow: agentic-os, the rules, roles and routing its builder's agents follow. It is not a product to adopt as it is. Your agent builds it to fit how your agents already work: what starts them, who picks their model, which roles you use, where they report trouble. Change it until it fits your workflow completely; the spec asks about it first ([D6](SPECIFICATION.md#d6-your-agent-workflow)).

## How you know it works

- What it reports for each subscription matches what that provider itself shows.
- An agent is never sent to a subscription with no room while another one that can do the work has room.
- When it cannot read a subscription, it says so, why, and how old its last good reading is.

## What is here

| File | What it holds | Binding? |
|---|---|---|
| [`SPECIFICATION.md`](SPECIFICATION.md) | The constraints that are never negotiated, and the business cases, each with its expected result | Yes |
| [`PATTERNS.md`](PATTERNS.md) | What builders have learned: known ways to do things, dated | **No: guidance** |
| [`builds/`](builds/) | Reports from people who built it: screenshots, learnings, opinions | No. Do not read while building |
| [`AGENTS.md`](AGENTS.md) | What a coding agent must know before it builds or contributes | Yes, for agents |

The spec says *what* must hold. The patterns say *what has worked*, so your agent does not start from zero. A pattern can be out of date; a case cannot be skipped.

## Two moments

Each case says which moment it belongs to:

- **Build time:** what your agent does with you while it builds: which AI providers you use, how to read each one's usage, what you prefer when there is a choice.
- **Use time:** what the built software does every day.

## Contributing

- **Built it?** Share your report: see [`builds/README.md`](builds/README.md).
- **Found a case the spec misses, a pattern that stopped working, or a new way to read a provider?** Open an issue or a pull request.

Contributions are accepted under the same license as the rest of the repository.

## License

[CC BY 4.0](LICENSE). Implementations built from this spec are yours: you may license them as you choose.

## Related

The idea of sharing the spec instead of the code is also explored by [Open Specification](https://open-specification.org/).
