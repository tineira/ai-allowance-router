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

### Anthropic (Claude plans), through Claude Code's login

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **Kind:** undocumented. It reads the login Claude Code keeps on the machine.
- **The way:** take the access token from the login file Claude Code keeps in its configuration folder, and ask the usage endpoint that Claude Code's own usage screen asks. It returns the 5-hour window, the weekly window and the weekly windows of single models, which are part of the general weekly one. Its numbers are percentages: 0.6 means 0.6%, not 60%. The model list comes from the provider's model list with the same login.
- **When the login has run out, or the endpoint refuses it:** do not renew the token yourself. Ask Claude Code to report its own login status, which sends no prompt and renews the login as a side effect, then read the file again and ask once more. One renewal and one retry per read, never a loop.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the endpoint refuses the login even after a renewal, or the numbers differ from what Claude Code's usage screen shows.
- **Why it works:** it is the same request Claude Code makes for its own usage screen, with the login Claude Code already keeps fresh.

### OpenAI (ChatGPT plans), through Codex

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N3.2](SPECIFICATION.md#n32-an-effort-the-model-does-not-offer), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **Kind:** the provider's own tool reporting it.
- **The way:** start Codex in its app-server mode, which takes requests and sends no prompt, and ask it for the account's rate limits. When it reports several limit buckets, read every bucket and ignore the single-bucket summary, so nothing is counted twice. A spending cap can come without any window: its reset time is known, but not its period. The same server lists the models, with the efforts each model offers.
- **A login with an API key** has no plan windows: read it as a live answer with no windows, and do not start Codex when there is no subscription login.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the server stops answering the rate-limit request, or the buckets differ from what the ChatGPT usage page shows.
- **Why it works:** it asks Codex itself, which knows its own plan's limits.

### Google (Gemini plans), through Antigravity

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **Kind:** the provider's own tool reporting it.
- **The way:** run Antigravity's usage report without a session. It prints one line per window: group, window, the share **remaining** (turn it into the share spent) and the reset time. The model list comes from its models command.
- **On Windows:** turn off Antigravity's automatic update for that run. Otherwise its updater starts in the background and flashes a window every so often.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the report no longer prints that table, or windows appear and disappear between readings ([N8.6](SPECIFICATION.md#n86-a-window-that-is-gone)).
- **Why it works:** it is the report Antigravity shows its own users.

### xAI (Grok), through a Cursor plan

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **Kind:** undocumented. It asks the service behind Cursor's usage dashboard.
- **The way:** with a Cursor API key whose only permission is signing in to the Cursor command line, trade the key for an access token the way Cursor's command line does, and ask the dashboard service for the current period's usage with that token. The key goes only to that exchange. Use the percentages Cursor reports: dividing spend by the limit reads past them, because bonus usage is spend with no allowance behind it. The included meters run on the billing cycle, unless the plan says its included allowance is weekly. The model list comes from Grok's command line.
- **Without a key:** the Cursor command line's or the editor's own login also works, but on 2026-11-22 the command line moved its login into the system's credential store and the editor's token was refused. The key is the steadier way.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the exchange or the dashboard refuses the token, or the meters differ from Cursor's usage dashboard.
- **Why it works:** it is what Cursor's own dashboard asks, signed in the way Cursor's command line signs in.

### Z.ai (GLM coding plans), with an API key

- **Helps with:** [N2](SPECIFICATION.md#n2-read-the-usage-use-time), [N2.7](SPECIFICATION.md#n27-no-login-or-no-plan-no-reading), [N8](SPECIFICATION.md#n8-follow-each-providers-changes-use-time).
- **Kind:** an official way, with the user's API key.
- **The way:** ask the quota monitor of the coding plan with the API key. It returns a rolling 5-hour window and a weekly one, with reset times in milliseconds. Keys for the global service and for the service in China go to different hosts. The model list comes from the coding plan's model list with the same key.
- **A key with no coding plan:** the service still answers as a success, but with no data and a message about the coding plan. Read that as no plan ([N2.7](SPECIFICATION.md#n27-no-login-or-no-plan-no-reading)), not as a plan with no windows.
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
