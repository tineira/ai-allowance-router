# company-usage

- **Builder:** [Tomas Neira](https://github.com/tineira)
- **Spec version:** none: it was built first, from 2026-11-16 to 2026-12-06, and spec 1.0 was written from it. Compared against 1.0.
- **Repository copy:** the spec's own history; this report was written with it.
- **Built with:** Claude Code and other coding agents, working from written issues, with the builder deciding along the way.
- **Runs on:** Windows. A command that agents call before they start work, and a tray app with a usage panel and a settings window.
- **Your repository (optional):** not shared.
- **Independent build?** **No.** This is the build the spec came from, so it cannot tell whether the spec alone is enough. Weigh it as the reference the spec was checked against, not as a result of the experiment.
- **Finished?** Yes, for what it does; see the differences below.

## What I chose

- **Your agent workflow ([D1](../../SPECIFICATION.md#d1-your-agent-workflow)):** made for agentic-os, the rules, roles and routing the builder's agents follow (private). Its coordinating agent asks the router for a role before each piece of work and launches the agent it names, with the model and effort it gives; the roles are agentic-os's own.
- **Providers ([D2](../../SPECIFICATION.md#d2-providers)):** Anthropic, OpenAI, Google, xAI through a Cursor plan, and Z.ai (turned off since its key lost its coding plan). Two of them are read in an undocumented way; see [`PATTERNS.md`](../../PATTERNS.md).
- **Optional blocks ([D5](../../SPECIFICATION.md#d5-optional-blocks)):** all of O1 to O9. It also has two things 1.0 left out: settings shared across computers through a synced folder, and marking a provider whose allowance is about to reset so it gets work first.
- **Agents with only short windows ([D4](../../SPECIFICATION.md#d4-agents-that-spend-only-short-windows)):** before every agent with a score.
- **Who may spend beyond the plan ([D6](../../OPTIONAL.md#d6-who-may-spend-beyond-the-plan)):** only a person turns on paid overage; a person or an agent may release the reserve.
- **Paid overage ([O7](../../OPTIONAL.md#o7-paid-overage)):** in practice, used only as a safety net: it never sends new work past 100%.
- **Defaults you changed:** the short-window limit is set per provider, between 95% and 98%.

## Goals

| Goal | Met? | How it was shown | Confirmed by the user? |
|---|---|---|---|
| G1 | Yes | Each provider's reading compared by eye with the provider's own screen | Yes, the builder |
| G2 | Yes | Its routing tests, and daily use routing agentic-os's work | Yes, the builder |
| G3 | Partly | No read through a provider's own tool leaves a conversation; paid overage and releasing the reserve follow D6. B6 was not run for every provider | Yes, the builder |
| G4 | Yes | The panel and the answers say why a provider cannot be read and how old its reading is | Yes, the builder |
| G5 | Yes | agentic-os's coordinating agent asks it before every piece of work and reports limits to it | Yes, the builder |

## Cases

Not filled in case by case: the spec was written from this build and checked against its code and its 486 tests on 2026-12-06, before the review that shaped version 1.0. What is known:

- **Close to 1.0:** the constraints, the core use-time cases and the blocks O1 to O9, as far as that check went, except for the differences below.
- **Different from 1.0:**
  - Usage entered by hand ([U1.9](../../SPECIFICATION.md#u19-usage-entered-by-hand)) is not built.
  - A limit report clears at the next good read below 100%, with no wait after the report ([U5.3](../../SPECIFICATION.md#u53-when-a-report-stops-holding)).
  - With no settings yet, it starts from default settings it ships with instead of refusing ([U2.7](../../SPECIFICATION.md#u27-no-settings-yet)).
  - Paid overage never lists a provider as a paid last resort ([O7.2](../../OPTIONAL.md#o72-only-when-nobody-else-has-room)).
- **Build-time cases:** B5, comparing the first reading with what the provider shows, was done by eye. B6, reads leave no trace, was checked for the reads that use a provider's own tool (no saved conversation). The rest did not apply: the build grew over three weeks, and each decision was made when it came up.

## What I adapted

Nothing on purpose: the differences above come from building before the spec, not from adapting it.

## Effort and use

- **Building it took:** three weeks, from 2026-11-16 to 2026-12-06, about 146 commits, issue by issue.
- **In use?** Yes, every day since mid-November, routing the work of agentic-os.

## Where the agent had to guess

Nowhere in the spec, since the spec came after. Writing it, though, found places the build never had to say: how agents are ranked, where a reading stops being live, and what clears a limit report. A review by three other AIs found the same places.

## How much the user had to help

All of it: the builder decided every case as it came up, over three weeks of issues.

## Screenshots

![The usage panel in light theme](panel-sample.png)

The usage panel: each provider's windows, how spent each one is, and the mark where an even pace would stand now. Drawn from the sample reading the app ships for its own tests, taken on 2026-11-19; it holds no account details.

![The usage panel in dark theme, with a reset marked and news from the providers](panel-reset-dark.png)

The same reading in dark theme, with a reset marked as available for one provider, a feature 1.0 left out, which then goes first, and the news lines for new models, a new window and a window gone (O9, U6).

The settings window (O2) below shows this build's own providers, agents and roles over the same sample reading, with the change history left empty and the settings in their default place.

![The settings window, Companies tab](settings-companies.png)

**Companies:** each provider's windows against their pace, how it is read and whether its sign-in was found, and its switches: route to it (O6), a reset available (left out of 1.0), the reserve and releasing it (O4), and the short-window limit (U3.2).

![The settings window, Agents tab](settings-agents.png)

**Agents:** each model the provider lists, an agent for each effort switched on, its roles and the windows it spends (U2).

![The settings window, Roles tab](settings-roles.png)

**Roles:** which agents of each provider play each role, where a role escalates (O5), and a button that shows the order routing would pick now (O2.3).

## What I learned

- **Providers change under you, often.** In three weeks: the xAI reading stopped when Cursor's command line moved its login into the system's credential store; Google stopped reporting a window; Z.ai answered "success" for a key that had no plan. That is why the provider changes that affect routing ([U6](../../SPECIFICATION.md#u6-provider-changes-that-affect-routing)) are in the core.
- **A reading fails quietly unless you make it speak.** A Claude login that ran out left the reading old with no reason, until the login renewal and its outcome were shown ([U1.7](../../SPECIFICATION.md#u17-when-a-read-fails)).
- **Software that sits next to logins has to check everything it prints.** Checking each answer against every credential read, and withholding a whole value rather than part of one, came from that ([C1](../../SPECIFICATION.md#c1-a-credential-is-never-shown)).
- **Many agents ask at once.** On Windows a file cannot be replaced while another process has it open, so settings writes and reads failed under load until they waited and retried ([C2](../../SPECIFICATION.md#c2-a-change-never-silently-overwrites-another)).
- **A reading can spend tokens by accident.** One usage read run through Git Bash had its command rewritten into a path and reached the model as a real prompt. That led to [C4](../../SPECIFICATION.md#c4-reading-the-usage-leaves-the-users-things-alone) and a pattern.
- **Writing the spec from the code found things the code had wrong or never said:**
  - Paid overage barely changed routing, which led to defining it as a paid last resort ([O7](../../OPTIONAL.md#o7-paid-overage)).
  - Releasing the reserve had no check on who did it, which became a separate answer in D6.
  - "Since when does a provider fail" cannot be known, only how old the last good reading is ([U1.7](../../SPECIFICATION.md#u17-when-a-read-fails)).
  - A test's name still said a failed model list is read again after a day, while the code waits an hour.
- **Most features are not for everyone.** The panel, the settings window, shared settings and the reserve were built for one person's habits. Splitting the spec into a small core and optional blocks came from looking at that list.

## What I thought of the experience

My case is a special one: I did not build it from the spec; the spec came from it. Even so, I love exercises like this one, finding out new things along the way, and thinking about what the future will look like, with how fast everything is changing with AI. I like the idea of an open spec, and I hope this experiment works.
