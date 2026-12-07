# company-usage

- **Builder:** [Tomas Neira](https://github.com/tineira)
- **Built from:** none. It was built first, from 2026-11-16 to 2026-12-06, and the spec was written from it on 2026-12-06.
- **Built with:** Claude Code and other coding agents, working from written issues, with the builder deciding along the way.
- **Made for:** agentic-os, the rules, roles and routing the builder's agents follow (private). It decides which agent takes each piece of work in that workflow.
- **Runs on:** Windows. A command that agents call before they start work, and a tray app with a usage panel and a settings window.
- **Your repository (optional):** not shared.
- **Independent build?** **No.** This is the build the spec came from, so it cannot tell whether the spec alone is enough. Weigh it as the reference the spec was checked against, not as a result of the experiment.

## What I chose

- **Providers ([D1](../../SPECIFICATION.md#d1-providers)):** Anthropic, OpenAI, Google, xAI through a Cursor plan, and Z.ai (turned off since its key lost its coding plan). Two of them are read in an undocumented way; see [`PATTERNS.md`](../../PATTERNS.md).
- **Optional blocks ([D2](../../SPECIFICATION.md#d2-optional-blocks)):** O1 to O10. Not O11: adding a provider means changing the code.
- **Who may spend beyond the plan ([D3](../../SPECIFICATION.md#d3-who-may-spend-beyond-the-plan)):** only a person turns on paid overage or marks a reset; a person or an agent may release the reserve.
- **Paid overage ([D5](../../SPECIFICATION.md#d5-what-paid-overage-allows)):** in practice, a safety net only.
- **Agent workflow ([D6](../../SPECIFICATION.md#d6-your-agent-workflow)):** in agentic-os, the coordinating agent asks the router for a role before each piece of work and launches the agent it names, with the model and effort it gives; the roles are agentic-os's own.

## How it went against the cases

The spec was written from this build and checked against its code and its 486 tests on 2026-12-06. It has not been checked again case by case since.

- **Cases that pass:** the core use-time cases (N2 to N8) and the optional blocks O1 to O10, as far as that check went.
- **Cases that fail or were left out:**
  - The build-time cases (B1 to B7) do not apply as written: the build grew over three weeks, and each decision was made when it came up, not asked up front.
  - B4, comparing the first reading with what the provider shows, was done by eye, not as a step the build asks for.
  - O11 is not built.
- **Cases that were unclear:** none found in the build itself. The places where the build and the first draft of the spec disagreed are listed under what was learned.

## Screenshots

![The usage panel in light theme](panel-sample.png)

The usage panel: each provider's windows, how spent each one is, and the mark where an even pace would stand now. Drawn from the sample reading the app ships for its own tests, taken on 2026-11-19; it holds no account details.

![The usage panel in dark theme, with a reset marked and news from the providers](panel-reset-dark.png)

The same reading in dark theme, with a reset marked as available for one provider (O6), which then goes first, and the news lines for new models, a new window and a window gone (N8).

The settings window (O2) below shows this build's own providers, agents and roles over the same sample reading, with the change history left empty and the settings in their default place.

![The settings window, Companies tab](settings-companies.png)

**Companies:** each provider's windows against their pace, how it is read and whether its sign-in was found, and its switches: route to it (O8), a reset available (O6), the reserve and releasing it (O5), and the short-window limit (N4.2).

![The settings window, Agents tab](settings-agents.png)

**Agents:** each model the provider lists, an agent for each effort switched on, its roles and the windows it spends (N3).

![The settings window, Roles tab](settings-roles.png)

**Roles:** which agents of each provider play each role, where a role escalates (O7), and a button that shows the order routing would pick now (O2.4).

## What I learned

- **Providers change under you, often.** In three weeks: the xAI reading stopped when Cursor's command line moved its login into the system's credential store; Google stopped reporting a window; Z.ai answered "success" for a key that had no plan. That is why following each provider's changes ([N8](../../SPECIFICATION.md#n8-follow-each-providers-changes-use-time)) is core and not an extra.
- **A reading fails quietly unless you make it speak.** A Claude login that ran out left the reading old with no reason, until the login renewal and its outcome were shown ([N7](../../SPECIFICATION.md#n7-say-when-a-provider-cannot-be-read-use-time)).
- **Software that sits next to logins has to check everything it prints.** Checking each answer against every credential read, and withholding a whole value rather than part of one, came from that ([C1](../../SPECIFICATION.md#constraints)).
- **Many agents ask at once.** On Windows a file cannot be replaced while another process has it open, so settings writes and reads failed under load until they waited and retried ([C2](../../SPECIFICATION.md#constraints)).
- **A reading can spend tokens by accident.** One usage read run through Git Bash had its command rewritten into a path and reached the model as a real prompt. That led to [C5](../../SPECIFICATION.md#constraints) and a pattern.
- **Writing the spec from the code found things the code had wrong or never said:**
  - Paid overage barely changed routing, which became a decision for each builder ([D5](../../SPECIFICATION.md#d5-what-paid-overage-allows)).
  - Releasing the reserve had no check on who did it, which became a separate answer in D3.
  - "Since when does a provider fail" cannot be known, only how old the last good reading is ([N7.1](../../SPECIFICATION.md#n71-the-last-good-reading-and-why)).
  - A test's name still said a failed model list is read again after a day, while the code waits an hour.
- **Most features are not for everyone.** The panel, the settings window, shared settings and the reserve were built for one person's habits. Splitting the spec into a small core and optional blocks came from looking at that list.

## What I thought of the experience

My case is a special one: I did not build it from the spec; the spec came from it. Even so, I love exercises like this one, finding out new things along the way, and thinking about what the future will look like, with how fast everything is changing with AI. I like the idea of an open spec, and I hope this experiment works.
