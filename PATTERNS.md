# Patterns

**Guidance, not instructions.** These are ways that worked for builders at some point. Use a pattern as a starting point, confirm it still holds, and drop it if it does not. Only [`SPECIFICATION.md`](SPECIFICATION.md) and the chosen blocks of [`OPTIONAL.md`](OPTIONAL.md) are binding: an out-of-date pattern can slow a build down, but it never changes what must hold.

Unlike the spec, patterns name real providers and tools: that is the knowledge they carry. Several of the provider ways were first worked out by the [Omarchy](https://github.com/basecamp/omarchy) project.

## How a pattern is written

- **Helps with:** the cases it serves.
- **Kind:** for a way to read a provider, which kind of way it is, in the terms of [D2](SPECIFICATION.md#d2-providers).
- **Terms:** for a provider, what its terms say about this way, with the date they were checked.
- **The way:** in words, with no code.
- **Last verified:** the date someone last saw it work.
- **How to tell it stopped working:** what you would see.
- **Why it works:** so an agent can adapt it when a detail changed.

Found a pattern that no longer works, or a better way? Update it, or add one, by pull request.

## Providers

### Anthropic (Claude plans)

- **Helps with:** [U1](SPECIFICATION.md#u1-read-the-usage).
- **Kind:** none known within the terms.
- **Last verified:** 2026-12-06, the terms.
- **Terms (checked 2026-12-06):** Anthropic's [legal page for Claude Code](https://code.claude.com/docs/en/legal-and-compliance) says the sign-in of a Claude plan is meant only for ordinary use of Claude Code and Anthropic's own apps, and that other software may not collect, store or intermediate Claude.ai credentials or session tokens.
- **The way:** none known within those terms, so this entry describes none. A way that takes the login Claude Code keeps on the machine and asks Anthropic's servers with it goes against them. A candidate to check is Claude Code reporting its own usage, as its usage screen does, if that can be read without a prompt ([C4](SPECIFICATION.md#c4-reading-the-usage-leaves-the-users-things-alone)). Until then, the user can enter usage by hand ([U1.9](SPECIFICATION.md#u19-usage-entered-by-hand)).
- **What is known about the windows:** a 5-hour window, a weekly window, and weekly windows for single models, which are part of the general weekly one ([U2.1](SPECIFICATION.md#u21-an-agent-spends-what-its-windows-share)).

### OpenAI (ChatGPT plans), through Codex

- **Helps with:** [U1](SPECIFICATION.md#u1-read-the-usage), [U2.2](SPECIFICATION.md#u22-an-effort-the-model-does-not-offer).
- **Kind:** the provider's own tool reporting it.
- **Terms:** not checked yet.
- **The way:** start Codex in its app-server mode, which takes requests and sends no prompt, and ask it for the account's rate limits. When it reports several limit buckets, read every bucket and ignore the single-bucket summary, so nothing is counted twice. Name each window by its length, with a named bucket's name in front ("Spark Weekly"). A spending cap can come without a window: its reset is known, its period is not. An account out of credits is its own state, apart from a window at 100%. The same server lists the models, page by page, with the efforts each offers.
- **A login with an API key** has no plan windows: a good read with no windows. Do not start Codex when there is no subscription login; the login may live in the system's credential store, so a missing login file alone does not prove there is none.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the server stops answering the rate-limit request, or the buckets differ from ChatGPT's usage page.
- **Why it works:** it asks Codex itself, which knows its own plan's limits.

### Google (Gemini plans), through Antigravity

- **Helps with:** [U1](SPECIFICATION.md#u1-read-the-usage).
- **Kind:** the provider's own tool reporting it.
- **Terms:** not checked yet.
- **The way:** run Antigravity's usage report without a session. It prints one line per window: group, window, the share **remaining** (turn it into the share spent) and the reset. Rows for a single model become windows of their own, named after the model. The model list comes from its models command; a notice to update, or a line saying it could not fetch the list, is a failed read, not an empty list.
- **It spends nothing, as long as it arrives as a command.** Antigravity answers the usage report by itself: a real prompt leaves a saved conversation, and usage reads leave none. Start Antigravity directly, never through a shell that rewrites arguments: Git Bash on Windows turns the leading slash of the usage command into a folder path, and Antigravity then answers a real prompt with the model and spends allowance.
- **On Windows:** turn off Antigravity's automatic update for each run; otherwise its updater flashes a window every so often.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the report no longer prints that table, or windows appear and disappear between reads ([U6.4](SPECIFICATION.md#u64-a-window-that-is-gone)).
- **Why it works:** it is the report Antigravity shows its own users.

### xAI (Grok), through a Cursor plan

- **Helps with:** [U1](SPECIFICATION.md#u1-read-the-usage).
- **Kind:** undocumented. It asks the service behind Cursor's usage dashboard.
- **Terms (checked 2026-12-06):** a personal Cursor API key is meant for ["your own scripts, the legacy Cursor CLI (cursor-agent), and the SDK"](https://cursor.com/docs/security/api-keys). But usage data is public only through the [Admin and Analytics APIs](https://docs.grok.com/build/agents-window/api) (Cursor's documentation now lives at docs.grok.com), for Enterprise teams, and the dashboard service is not part of the documented API. Cursor's [terms](https://cursor.com/terms-of-service) (1.5) forbid reverse engineering the service and extracting data from it, and Cursor staff have said on its forum that calling private endpoints goes against them. Reading your own usage with your own key this way is the user's call.
- **The way:** with a Cursor API key whose only permission is signing in to the Cursor command line, trade the key for an access token the way that command line does, and ask the dashboard service for the current period's usage. The key goes only to that exchange; an exchange that answers without a token is not a sign-in. Use the percentages Cursor reports: spend over the limit reads past them, because bonus usage has no allowance behind it. The included meters run on the billing cycle unless the plan says its allowance is weekly; when asking for the plan fails, keep the billing cycle. The on-demand meter is the individual spending limit and the amount used, in cents; drop it when the limit is 0. The meters carry no length, so their lengths come from their names or the user. The model list comes from the Grok command line: strip its color codes and read the models under its "available models" header.
- **Without a key:** the Cursor command line's or the editor's own login also works, but those logins are meant for those tools, and on 2026-11-22 the command line moved its login into the system's credential store. The key is steadier.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the exchange or the dashboard refuses the token, or the meters differ from Cursor's usage dashboard.
- **Why it works:** it is what Cursor's dashboard asks, signed in the way Cursor's command line signs in.

### Z.ai (GLM coding plans), with an API key

- **Helps with:** [U1](SPECIFICATION.md#u1-read-the-usage), [U1.7](SPECIFICATION.md#u17-when-a-read-fails).
- **Kind:** an official way, with the user's API key.
- **Terms:** not checked yet.
- **The way:** ask the quota monitor of the coding plan with the key itself, with no prefix. Keys for the global service and for the service in China go to different hosts, chosen by the name the key is kept under. Keep the rolling 5-hour and the weekly windows; resets come in milliseconds. The model list comes from the coding plan's model list with the same key; compare model names with and without the plan's prefix. Its models offer the efforts low, high and max, known even without the list.
- **A key with no coding plan:** the request succeeds, but the answer says it did not, carries no data, and mentions the coding plan. That is no plan ([U1.7](SPECIFICATION.md#u17-when-a-read-fails)), not a plan with no windows.
- **Last verified:** before 2026-11-23; the key in use has had no coding plan since.
- **How to tell it stopped working:** the answer has neither windows nor the no-plan message.
- **Why it works:** it is the provider's own quota service for the coding plan.

## General

### Read often only while things move

- **Helps with:** [U1.2](SPECIFICATION.md#u12-three-ways-to-ask), [U5](SPECIFICATION.md#u5-an-agent-hit-the-limit).
- **The way:** read a provider again after a minute while its readings are moving or an agent reported it used up in the last half hour, and after 10 minutes once its last 3 readings match, always within the spec's live period.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** a provider starts asking you to wait, or readings lag behind what agents run into.
- **Why it works:** usage moves in bursts while agents work, and stays still between them.

### Check every answer at the door

- **Helps with:** [C1](SPECIFICATION.md#c1-a-credential-is-never-shown).
- **The way:** remember every credential read while answering, and check every answer, log line and filled-in value against them before it leaves. Withhold the whole value on a hit.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** [C1.1](SPECIFICATION.md#c11-a-credential-planted-in-a-providers-answer) fails.
- **Why it works:** credentials enter through few doors, and every answer leaves through one.

### Stop a read and everything it started

- **Helps with:** [U1.7](SPECIFICATION.md#u17-when-a-read-fails), [C3](SPECIFICATION.md#c3-one-provider-never-stops-another).
- **The way:** when a read reaches its time limit, stop it together with any program it started, so nothing keeps running in the background.
- **Last verified:** 2026-11-16.
- **How to tell it stopped working:** provider tools pile up as running programs.
- **Why it works:** a provider's tool can hang on a prompt or an update; stopping only the waiting leaves it running.

### How each tool takes the model and the effort

- **Helps with:** [U4](SPECIFICATION.md#u4-answer-the-agent).
- **The way:** Claude Code takes the model and the effort as two options. Codex takes the model as an option and the reasoning effort as a configuration setting on the same call. Antigravity takes no effort option: the effort is the end of the model's name. Grok takes the model and a reasoning-effort option. OpenCode takes the model and the effort joined by a hash sign. With no effort, each takes the model alone. None needs an option that changes the tool's permissions.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** the tool refuses the option, or runs at another effort than asked.
- **Why it works:** these are the options each tool documents for its users.

### A window's length from its name

- **Helps with:** [U1.8](SPECIFICATION.md#u18-what-a-window-may-lack).
- **The way:** when a provider gives a window without its length, a name such as "5h", "Weekly" or "Monthly" says it. Use it only when the provider gives none, and let the user correct it.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** a window's pace mark sits far from where its reset says it should.
- **Why it works:** providers name their windows after their length.

### Several writers at once (Windows)

- **Helps with:** [C2](SPECIFICATION.md#c2-a-change-never-silently-overwrites-another).
- **The way:** write the new settings to a temporary file and replace the old one in one step, inside a lock held from the read to the write. On Windows a file cannot be replaced while another program has it open, and a reader that opens it at that moment is refused: retry both for up to two seconds.
- **Last verified:** 2026-12-06.
- **How to tell it stopped working:** with many agents asking at once, a read or a save fails with "cannot be read" or "cannot be written".
- **Why it works:** the lock keeps changes in order, and the retries ride out the moment another program holds the file.

### Find a tool again when it moves (long-running programs)

- **Helps with:** [U1](SPECIFICATION.md#u1-read-the-usage).
- **The way:** a program that stays open keeps the search path it started with. Before starting a provider's tool, look it up again on the search path as the system keeps it now.
- **Last verified:** 2026-11-25.
- **How to tell it stopped working:** a read fails with "tool not found" right after the tool was installed or moved.
- **Why it works:** the system's current search path knows about installs made after the program started.
