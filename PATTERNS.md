# Patterns

**This file is guidance, not instructions.** It holds what builders have learned: known ways to do things that worked at some point. Your agent uses a pattern as a starting point, confirms it still holds, and drops it if it does not. Only [`SPECIFICATION.md`](SPECIFICATION.md) is binding: an out-of-date pattern can slow a build down, but it never changes what must hold.

## How a pattern is written

Each pattern says:

- **Helps with:** the case or cases it serves.
- **Kind:** for a way to read a provider, which kind of way it is ([D1](SPECIFICATION.md#d1-providers)).
- **The way:** described in words, with no code.
- **Last verified:** the date someone last saw it work.
- **How to tell it stopped working:** what you would see.
- **Why it works:** so an agent can adapt it when a detail changed.

Found that a pattern no longer works, or a better way? Update it, or add a new one, by pull request.

## How a provider's pattern is read

Unlike the spec, patterns name real providers and their tools: that is the knowledge they carry. Each provider pattern also says which **kind** of way it is, in the terms of [D1](SPECIFICATION.md#d1-providers), so the building agent can tell the user before using it.

Several of these ways were first worked out by the [Omarchy](https://github.com/basecamp/omarchy) project.

## Providers

### Anthropic (Claude plans)

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **What the terms say:** Anthropic's [legal page for Claude Code](https://code.claude.com/docs/en/legal-and-compliance) says the sign-in of a Claude plan is meant only for ordinary use of Claude Code and Anthropic's own apps, and that other software may not collect, store or intermediate Claude.ai credentials or session tokens. A way that takes the login Claude Code keeps on the machine and asks Anthropic's servers with it goes against that, so this pattern describes none.
- **What is known about the windows:** a 5-hour window, a weekly window, and weekly windows for single models, which are part of the general weekly one ([N3.1](SPECIFICATION.md#n31-an-agent-spends-what-its-windows-share)).
- **A way that fits the terms:** still to be found. A candidate to check is Claude Code reporting its own usage, as it does on its usage screen, if that can be read without a prompt ([C5](SPECIFICATION.md#constraints)). An account that pays by API key can read its spending through Anthropic's documented usage and cost reports, but those cover API spending, not a plan's windows.
- **Last verified:** 2026-12-06 (the terms).
- **How to tell it stopped working:** this pattern changes when Anthropic documents a way to read a plan's usage, or when someone finds a way within the terms.
- **Why:** a builder should not have to discover the terms after building on a way that breaks them.

### OpenAI (ChatGPT plans), through Codex

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N3.2](SPECIFICATION.md#n32-an-effort-the-model-does-not-offer), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **Kind:** the provider's own tool reporting it.
- **The way:** start Codex in its app-server mode, which takes requests and sends no prompt, and ask it for the account's rate limits. When it reports several limit buckets, read every bucket and ignore the single-bucket summary, so nothing is counted twice. A spending cap can come without any window: its reset time is known, but not its period. Name each window by its length, not by the slot it arrives in, and put a named bucket's name in front ("Spark Weekly"). An account out of credits is reported as its own state, apart from a window at 100%. The same server lists the models, page by page, with the efforts each model offers.
- **A login with an API key** has no plan windows: read it as a live answer with no windows, and do not start Codex when there is no subscription login. The login may live in the system's credential store, so a missing login file alone does not prove there is no login.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the server stops answering the rate-limit request, or the buckets differ from what the ChatGPT usage page shows.
- **Why it works:** it asks Codex itself, which knows its own plan's limits.

### Google (Gemini plans), through Antigravity

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **Kind:** the provider's own tool reporting it.
- **The way:** run Antigravity's usage report without a session. It prints one line per window: group, window, the share **remaining** (turn it into the share spent) and the reset time. Rows for a single model (a group named after a model, with its own weekly limit) become windows of their own, named after the model. When Antigravity is not installed, the reading is unknown; when it fails, the last reading is kept as old. The model list comes from its models command; a notice to update, or a line saying it could not fetch the list, is a failed read, not an empty list.
- **On Windows:** turn off Antigravity's automatic update for each run, the usage report and the model list alike. Otherwise its updater starts in the background and flashes a window every so often.
- **It spends nothing, if it reaches Antigravity as a command.** The usage report is a command Antigravity answers by itself: a real prompt leaves a saved conversation in Antigravity, and usage reads leave none (checked 2026-12-06 over 506 saved conversations). Start Antigravity directly, never through a shell that rewrites arguments: Git Bash on Windows turns the leading slash of the usage command into a folder path, and Antigravity then receives a real prompt, answers it with the model and spends tokens.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the report no longer prints that table, or windows appear and disappear between readings ([N8.6](SPECIFICATION.md#n86-a-window-that-is-gone)).
- **Why it works:** it is the report Antigravity shows its own users.

### xAI (Grok), through a Cursor plan

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **Kind:** undocumented. It asks the service behind Cursor's usage dashboard.
- **The way:** with a Cursor API key whose only permission is signing in to the Cursor command line, trade the key for an access token the way Cursor's command line does, and ask the dashboard service for the current period's usage with that token. The key goes only to that exchange. Use the percentages Cursor reports: dividing spend by the limit reads past them, because bonus usage is spend with no allowance behind it. The included meters run on the billing cycle, unless the plan says its included allowance is weekly; the plan can say so in several forms, and its reset can arrive in seconds or milliseconds. When asking for the plan fails, keep the billing-cycle dates and go on. The on-demand meter comes from the individual spending limit and the amount used, in cents; drop it when the limit is 0, and it keeps the billing cycle even when the included allowance is weekly. These meters carry no length of their own, so their lengths come from their names or from the user. The model list comes from Grok's command line: strip its color codes, read the models under its "available models" header, and treat any other shape as a failed read.
- **What the documentation and the terms say (checked 2026-12-06):** a personal API key is meant for ["your own scripts, the legacy Cursor CLI (cursor-agent), and the SDK"](https://cursor.com/docs/security/api-keys), so using one in your own tool is what it is for. But usage data is public only through the [Admin and Analytics APIs](https://docs.grok.com/build/agents-window/api), for Enterprise teams, and the dashboard service this way asks is not part of the documented API. Cursor's [terms](https://cursor.com/terms-of-service) (1.5) forbid reverse engineering the service and extracting data from it, and Cursor staff have said on its forum that calling its private endpoints goes against them. Reading your own usage with your own key this way is the user's call ([D1](SPECIFICATION.md#d1-providers)).
- **Without a key:** the Cursor command line's or the editor's own login also works, but on 2026-11-22 the command line moved its login into the system's credential store and the editor's token was refused. The key is the steadier way, and it is also closer to what the terms allow: the editor's and the command line's own logins are meant for those tools. An exchange that answers without a token is not a sign-in: do not go on to the dashboard. A command-line login whose token has lapsed gives way to the editor's.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the exchange or the dashboard refuses the token, or the meters differ from Cursor's usage dashboard.
- **Why it works:** it is what Cursor's own dashboard asks, signed in the way Cursor's command line signs in.

### Z.ai (GLM coding plans), with an API key

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N2.7](SPECIFICATION.md#n27-no-login-or-no-plan-no-reading), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **Kind:** an official way, with the user's API key.
- **The way:** ask the quota monitor of the coding plan with the API key. It returns a rolling 5-hour window and a weekly one, with reset times in milliseconds. Send the key itself, with no prefix. Keys for the global service and for the service in China go to different hosts, chosen by the name the key is kept under. Keep only the 5-hour and the weekly windows; the service also lists others. The model list comes from the coding plan's model list with the same key; its model names may carry the coding plan's prefix, so compare them with and without it. Its models offer the efforts low, high and max, which is known even without the list.
- **A key with no coding plan:** the request itself succeeds, but the answer says it did not, carries no data, and has a message about the coding plan. Read that as no plan ([N2.7](SPECIFICATION.md#n27-no-login-or-no-plan-no-reading)), not as a plan with no windows.
- **Last verified:** before 2026-11-23. After that date the key in use had no coding plan, so it could not be checked again.
- **How to tell it stopped working:** the answer has neither windows nor the no-plan message.
- **Why it works:** it is the provider's own quota service for the coding plan.

## General

### Read often only while things move

- **Helps with:** [N2.2](SPECIFICATION.md#n22-a-recent-reading-is-reused), [N6](SPECIFICATION.md#n6-an-agent-hit-the-limit-use-time).
- **The way:** read a provider again after a minute while its readings are moving or an agent reported it used up in the last half hour, and after 10 minutes once its last 3 readings match.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** a provider starts asking you to wait, or readings lag behind what agents run into.
- **Why it works:** usage moves in bursts while agents work, and stays still between them.

### Keep credentials out of every answer

- **Helps with:** [C1](SPECIFICATION.md#constraints), [N5.1](SPECIFICATION.md#n51-what-the-answer-holds).
- **The way:** remember every credential read while answering, and check every answer, log line and filled-in value against them before it leaves. When one would show, withhold the whole value, not part of it. Treat a model name or window name that contains a credential as an invalid answer from the provider.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** a test that plants a known fake credential in a provider's answer finds it in the output.
- **Why it works:** credentials enter through few doors, and the answer is checked at the one door it leaves by.

### Several writers at once on Windows

- **Helps with:** [C2](SPECIFICATION.md#constraints).
- **The way:** write the new settings to a temporary file and replace the old one in one step, inside a lock held from the read to the write. On Windows a file cannot be replaced while another process has it open, and a reader that opens it at that moment is refused: retry both for up to two seconds.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** with many agents asking at once, a read or a save fails with "cannot be read" or "cannot be written".
- **Why it works:** the lock keeps changes in order, and the retries ride out the moment another process holds the file.

### Find a tool again when it moves

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N7](SPECIFICATION.md#n7-say-when-a-provider-cannot-be-read-use-time).
- **The way:** a program that stays open keeps the search path it started with. Before starting a provider's tool, look it up again on the search path as the system keeps it now.
- **Last verified:** 2026-11-25.
- **How to tell it stopped working:** a reading fails with "tool not found" right after the tool was installed or moved.
- **Why it works:** the system's current search path knows about installs made after the program started.

### Never wait forever for a reading

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [C3](SPECIFICATION.md#constraints).
- **The way:** stop a reading that takes longer than 90 seconds, along with any process it started, and keep the last good reading.
- **Last verified:** 2026-11-16.
- **How to tell it stopped working:** a view or an agent waits with no answer.
- **Why it works:** a provider's tool can hang on a prompt or an update; stopping it keeps the other providers moving.

### How each tool takes the model and the effort

- **Helps with:** [N5](SPECIFICATION.md#n5-answer-the-agent-use-time).
- **The way:** Claude Code takes the model and the effort as two options. Codex takes the model as an option and the reasoning effort as a configuration setting given on the same call. Antigravity takes no effort option: the effort is the end of the model's name. Grok takes the model and a reasoning-effort option. OpenCode takes the model and the effort joined by a hash sign. With no effort, each takes the model alone. None of these needs an option that changes the tool's permissions.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the tool refuses the option, or runs at a different effort than asked.
- **Why it works:** these are the options each tool documents for its own users.

### A window's length from its name

- **Helps with:** [N2.10](SPECIFICATION.md#n210-what-a-window-may-lack), [N4.5](SPECIFICATION.md#n45-what-routing-cannot-judge-is-skipped).
- **The way:** when a provider gives a window without its length, a name such as "5h", "Weekly" or "Monthly" says it. Use it only when the provider gives none, and let the user correct it.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** a window's pace mark sits far from where its reset says it should.
- **Why it works:** providers name their windows after their length.
