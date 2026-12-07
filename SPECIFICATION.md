# Specification

**Version 1.0**, 2026-12-06. See [`CHANGELOG.md`](CHANGELOG.md). Ids never change once published: a case that changes keeps its id and the changelog says how, and the id of a removed case is never reused. Cite the version you built from in your report.

> **Building from this spec?** Do not read the reports under [`builds/`](builds/) until your build works and your own report is written. See [`AGENTS.md`](AGENTS.md).

This file is binding. It holds the core; the optional blocks are in [`OPTIONAL.md`](OPTIONAL.md). Neither names a language, package, library, command or file format: those are the builder's choice.

## How this spec works

The point of this spec is that every build reaches the same **business goal**, each adapted to how its user's own agents and AI tools work. Builds are not meant to be identical.

Everything here is one of five things:

- **Goal:** what every build must achieve ([Goals](#goals)). How it gets there is the builder's.
- **Constraint:** fixed for everyone. No answer of the user and no choice of the builder changes it.
- **Mandatory decision:** the user decides, but the building agent must ask. The spec gives the question, the options, what each implies and a recommendation.
- **Default:** a number the spec sets and the user may change at build time, such as how long a reading stays live; a build need not offer it as a setting afterwards. All of them are in [Defaults](#defaults). The cases use the defaults unless they say otherwise.
- **Free:** whatever the spec does not settle is the builder's choice: the language, how things are stored, how the router is asked, how an interface looks.

The cases, and the rules written as prose beside them (the request and the answer, the rank, how blocks combine), are the reference behavior described below.

The **core** is what every build does: everything in this file. The **optional blocks**, in [`OPTIONAL.md`](OPTIONAL.md), are chosen by the user ([D5](#d5-optional-blocks)).

The **cases** (U, and O in the chosen blocks) are the **reference behavior**: what a build does unless its user's way of working calls for something else. A build may adapt any case to fit that way of working, as long as every goal and every constraint still holds. The report marks the case **adapted** and says what changed and why. The goals, the constraints and their cases (C), and the mandatory decisions are not adapted.

A build **meets the spec** when every goal is shown met, every constraint case passes, every mandatory decision that applies was asked, and every other case of the core and of the chosen blocks passes, is adapted with a reason, or did not apply because its situation never came up. Leaving out a case the user has no use for is an adaptation, and an adapted case passes its adapted test. A case that fails or stays unclear means the build does not meet the spec yet; its report still counts.

### How to read a case

Each case has three parts:

- **Given:** the state of the world, with concrete numbers, times and states.
- **When:** what happens.
- **Then:** the expected result of the reference behavior. A build that keeps the case passes or fails it, with no interpretation.

When the reason is not obvious, a **Why** line says it, so a builder can keep the intent where the details differ. An **And** line adds a second check to the same case.

The ids say what kind of case it is:

- **C:** a constraint and its cases. Write an executable test for each one.
- **D** and **B:** a mandatory decision, and the build-time cases under it. The building agent and the user check B cases together, while building, and record the result in the report. They are not automated tests.
- **G:** a goal. Show how the build meets it.
- **U:** a use-time case of the core. Write an executable test for each one, kept or adapted.
- **O:** an optional block's use-time case, in `OPTIONAL.md`. Write an executable test for each one of the blocks the user chose, kept or adapted.

Use-time tests run against made-up providers and a clock the test sets, so each case's numbers and times can be reproduced. A case about what a person sees may be checked by hand with the user. Times in the cases are the user's local time.

### Not in this spec

- **The router does not count work it has handed out.** Two requests at the same moment may get the same answer; the next reading corrects it.
- **Builds do not need to talk to each other** or share any format.
- **The size of a piece of work is not weighed.** The role carries it.
- **Only allowances are routed.** Every agent spends at least one window, so a pay-per-use key or a local model with no allowance window is not routed to.

## Goals

Every build meets these, however it is adapted. Each says how a builder shows it.

- **G1. What it reports matches the provider.** For each provider, what the build reports agrees with what the provider itself shows. *Shown by:* [B5](#b5-the-reading-matches-the-provider), with the user, for every provider read by the build; a provider entered by hand is the user's own figure.
- **G2. Work goes where there is room.** No work is sent to a subscription with no room while another that can do the work has room. *Shown by:* [U3.3](#u33-a-spent-window), kept or adapted.
- **G3. Nothing spends beyond what the user chose.** Reading usage spends nothing the user did not accept, and the router never recommends work past a plan's allowance unless the user allowed it. *Shown by:* [B6](#b6-reading-the-real-provider-leaves-no-trace) on each real provider, [B4](#b4-a-way-to-read-that-spends-allowance) when a way that spends was accepted, [C4](#c4-reading-the-usage-leaves-the-users-things-alone), and [U3.3](#u33-a-spent-window).
- **G4. Trouble is visible.** When a provider cannot be read, the build says why and how old its last good reading is. *Shown by:* [U1.7](#u17-when-a-read-fails), kept or adapted.
- **G5. It fits the user's workflow.** The callers the user named in [D1](#d1-your-agent-workflow) can ask it who should do the work, get an answer they can use, and report a limit they hit. *Shown by:* [B1](#b1-the-build-fits-the-workflow-the-user-already-has), with the user.

## Words

- **Provider:** an AI subscription the user pays for. Two accounts with the same company are two providers.
- **Window:** one allowance of a provider that runs out and resets on its own clock, such as "5 hours" or "weekly". A provider has one or more.
- **Short window:** a window of a day or less. **Long window:** longer than a day.
- **Spent:** the share of a window already used, from 0% to 100%, or past 100% where a plan bills usage beyond its allowance.
- **Reset:** the moment a window starts over at 0%.
- **Part of:** a window that spends the same allowance as another one on the same clock, such as a weekly limit for one model inside the provider's general weekly limit. Spending it spends the other one too.
- **Read:** one attempt to learn a provider's windows, or its model list. A **good read** returns a usage report, or a model list.
- **Reading:** what is known of a provider's windows, and when it was learned. It is **live** for the live period after a good read ([Defaults](#defaults)), then **old**, with its age. It is **unknown** when there is none.
- **Tool:** the program an agent runs in, which the user's workflow starts.
- **Agent:** a provider's model at an effort level, run in a given tool. It plays any number of roles and spends one or more windows. In this spec "agent" means such an entry; the agent that builds is the **building agent**, and whatever asks the router is a **caller**.
- **Effort:** how hard a model works on a task, at the levels its provider offers. Some models have none.
- **Role:** a kind of work, such as "coding, medium effort" or "security review". The user names the roles.
- **Model list:** the models a provider offers, and the efforts of each when the provider says so.
- **Settings:** what the user chose: providers, agents, roles, how each tool takes the model and the effort, the limits and defaults the user changed, and what the chosen blocks add.
- **Room:** what a window has left that may still be planned.
- **Pace:** how much of a long window should be spent by now if it were used evenly until its reset.
- **Score:** how far ahead of its pace an agent's allowance is ([the rank](#the-rank)).
- **Caller:** whatever asks the router or changes the settings: an agent at work, a script, or a person. Not to be confused with an agent in the settings, which routing ranks.

## Defaults

The user may change any of these. The cases use them as written here.

| Default | Value | Used in |
|---|---|---|
| Live period of a reading | 15 minutes | [U1.4](#u14-a-reading-turns-old) |
| Shortest gap between two reads of one provider | 1 minute | [U1.5](#u15-a-fresh-reading-on-demand) |
| Wait when a provider asks to wait without saying how long | 15 minutes | [U1.6](#u16-the-provider-asks-to-wait) |
| A read that has not finished counts as failed after | 90 seconds | [U1.7](#u17-when-a-read-fails) |
| Short-window limit, for every provider | 95% | [U3.2](#u32-a-short-window-nearly-full-takes-no-new-work) |
| A reported window with no known reset counts as spent for | 1 hour | [U5.2](#u52-a-whole-provider-or-a-window-with-no-known-reset) |
| A report is cleared only by a good read taken at least this long after it | 10 minutes | [U5.3](#u53-when-a-report-stops-holding) |
| Model lists are read at most | once a day | [U6.1](#u61-model-lists-are-not-read-on-every-request) |
| After a failed model-list read, wait | 1 hour | [U6.1](#u61-model-lists-are-not-read-on-every-request) |
| After a provider asks to wait on its model list without saying how long, wait | 6 hours | [U6.1](#u61-model-lists-are-not-read-on-every-request) |
| A model list is not trusted when it is | empty, or under half of a last good list of 4 or more | [U6.3](#u63-a-model-list-that-looks-wrong) |
| A window is gone after missing from every good read for | 24 hours and at least 3 good reads | [U6.4](#u64-a-window-that-is-gone) |

## Constraints

These hold at build time and at use time, in the core and in every chosen block.

### C1. A credential is never shown

A password, key, token or session that the software or the building agent reads, holds or is given never appears in anything the software or the building agent shows, prints, logs, answers or saves outside the place the user keeps it. When an answer would reveal one, the whole value it is in is withheld, or the whole answer when cutting part of it could change what it means, and the answer says so. A credential is sent only to its own provider, and is never part of the settings. A provider's answer that carries a credential, such as inside a model name, is not a good read.

#### C1.1 A credential planted in a provider's answer

- **Given** a test provider A whose key is set to a made-up value, and whose model list carries that value inside a model name,
- **when** usage, routing and every log are produced,
- **then** the made-up value appears in none of them, the model list counts as a failed read, and the answer says a value was withheld.

### C2. A change never silently overwrites another

A change that names only what it changes is applied to the settings as they are when it is saved, so two such changes to different things both hold. A whole copy of the settings saved after they changed since it was taken, such as from an editor opened before someone else saved, is refused, says why, and can be made again on top.

#### C2.1 Two changes at the same moment

- **Given** one caller changes provider A's short-window limit while another adds a role, at the same moment,
- **when** both are saved,
- **then** both changes hold.

#### C2.2 Someone else saved first

- **Given** a person took a whole copy of the settings at 10:00 and changed A's short-window limit in it, and at 10:05 a caller changed a setting,
- **when** the person saves the copy at 10:10,
- **then** the save is refused because the settings changed since the copy was taken, and the person can take the new settings and make the change again.

### C3. One provider never stops another

When one provider cannot be read, or one of its credentials cannot be found, the others are read and routed as usual.

#### C3.1 The others go on

- **Given** reading provider A has failed since 11:00, and B and C read fine,
- **when** a caller asks who should do work at 12:00,
- **then** B and C are routed as usual, and A is treated as [U1.7](#u17-when-a-read-fails) says.

### C4. Reading the usage leaves the user's things alone

A read never writes the user's logins or any file of the provider's tools, and never looks through the user's sessions, conversations or history. It may ask the provider's own tool to do what that tool does in its ordinary use, such as renewing its own login, when the user accepted that way in [D2](#d2-providers). It spends none of the provider's allowance, unless the user accepted a way that does ([B4](#b4-a-way-to-read-that-spends-allowance)).

#### C4.1 Ten reads change nothing

- **Given** provider A is read with a way that spends nothing and needs no renewal,
- **when** A is read 10 times,
- **then** the user's logins and the files of A's tools are as they were before, and A's allowance is unchanged by the reads.

### C5. What a tool is handed sets only the model and the effort

An answer carries only what sets the model and the effort, never anything that changes a tool's permissions or skips its approvals; the rest of the launch belongs to whoever launches it. Each value is handed over as data: never inside a line a shell reads, and never a value a tool would take as an option or as more than one value.

#### C5.1 A value that is unsafe to pass on

- **Given** agent X's model name starts with a dash, or holds a space or a line break,
- **when** routing considers X,
- **then** X is skipped, and the reason says the value is unsafe to pass to a tool; no answer ever carries it.

## Mandatory decisions

The building agent asks D1 and D2, sets up each chosen provider and confirms its first reading and that reads leave no trace ([B5](#b5-the-reading-matches-the-provider), [B6](#b6-reading-the-real-provider-leaves-no-trace)), then asks D3 to D5, and then the decisions of the blocks the user chose ([`OPTIONAL.md`](OPTIONAL.md)). D3 needs the windows and models the first readings show. The answers belong to the user: they are kept with the user, outside this repository, by decision id and with the spec version, so a rebuild reuses them and asks only what is new, or what no longer fits, such as a way to read that changed.

### D1. Your agent workflow

- **Asked first.** The router fits into the way the user already works with agents, not the other way round.
- **Questions:** How do your agents start work today, and who picks their model? Who will ask the router: an orchestrating agent, a script, or you? Which roles or kinds of work do you already name? Where do your agents report when they hit a limit?
- **Then:** the build answers ([U4](#u4-answer-the-agent)) and takes reports ([U5](#u5-an-agent-hit-the-limit)) where and how that workflow expects.
- **Recommendation:** change the build until it fits the workflow completely.

#### B1. The build fits the workflow the user already has

- **Given** the workflow the user described in D1,
- **when** the build is done,
- **then** the building agent and the user run it end to end: a caller from that workflow asks the router for a role, gets an answer it uses to start the work, and an agent reports a limit from where that workflow reports trouble, and the router takes the report.
- **For example,** an orchestrating agent with roles "light", "heavy" and "review" that builds its own launch line puts the router's model and effort into that line.

### D2. Providers

- **Question:** which AI providers do you pay for, and which ones should be routed to?
- **Then, for each one included:** the agent researches how to read its usage and tells the user what kind of way it found before using it. The kinds, from most to least stable: an official, documented way; the provider's own tool reporting it; reading what the provider's tool keeps on the machine; an undocumented way, which may break without notice. A way that spends allowance, or that relies on the provider's tool renewing its own login, is presented as such and used only if the user accepts. For the way it means to use, the agent reads the provider's terms and says whether they allow it, forbid it, say nothing, or could not be found, quoting the line it relies on, with its source and date. The account is the user's, and so is the decision.
- **Recommendation:** include every provider the user pays for; read each one in the most stable way available that spends nothing and that its terms allow.

#### B2. A way to read that needs what the user lacks

- **Given** the only way the agent found to read provider A needs a key the user does not have,
- **when** the agent finishes researching,
- **then** it explains what is missing and what it is for, and asks whether the user prefers to get it, enter A's usage by hand ([U1.9](#u19-usage-entered-by-hand)), or leave A out, and goes on as the user chose.

#### B3. The user picks how a provider is read

- **Given** the agent found two ways to read provider A: an official one that needs a key with read-only rights, and an undocumented one that works with the login already on the machine,
- **when** it presents them,
- **then** it names the kind of each, says the undocumented one may break without notice, quotes what A's terms say about each, recommends the official one, and uses the one the user picks.

#### B4. A way to read that spends allowance

- **Given** a way to read provider A sends A a short prompt, which spends a little of A's allowance each time,
- **when** the agent presents it, whether it is the only way or one of several,
- **then** it says what one read costs, or the most it can cost, and how often the software would read A, and uses it only if the user accepts. When no bound on the cost can be found, it offers to enter A's usage by hand or to leave A out instead.
- **And** once accepted, A is read no more often than the user agreed, and A's reading says that reading it has a cost.

#### B5. The reading matches the provider

- **Given** provider A is set up,
- **when** the agent shows the user the first good read,
- **then** it asks the user to compare it with what A itself shows, and A counts as set up only once the user confirms it matches. When the user has two subscriptions with one company, the user also confirms that the tool the router will name for A runs on A's subscription.
- **Why:** this is the only check that does not depend on how the reading was obtained.

#### B6. Reading the real provider leaves no trace

- **Given** provider A is set up with a way that spends nothing,
- **when** the building agent reads A three times on the user's real account,
- **then** A's allowance, as A itself shows it, is unchanged by the reads; no conversation or session appears in A's tools; and the user's login files are unchanged, except a renewal the user accepted.
- **Why:** a test against a made-up provider ([C4.1](#c41-ten-reads-change-nothing)) cannot see this. A usage read once reached a model as a real prompt and spent allowance, because a shell rewrote it.

### D3. Roles and agents

- **The building agent proposes** the answers from the first readings and [`PATTERNS.md`](PATTERNS.md), and the user confirms or corrects them.
- **Questions:** which roles do you use? For each, which agents play it: the provider, the model, the effort and the tool? Which windows does each agent spend, and which windows are part of others? How does each tool take the model and the effort? For a window whose length the provider does not give, how long is it, or may it be taken from the window's name?
- **Recommendation:** start from the roles the workflow already has (D1); with none, from a few roles by effort (light, medium, heavy) and one for review. The user can change all of it later ([U2.6](#u26-settings-change-without-a-screen)).

### D4. Agents that spend only short windows

- **Asked only when** an agent spends no long window.
- **Question:** an agent that spends no long window has no pace to compare, so it has no score. Does it rank before every agent with a score, or after them? Among themselves, such agents keep the order of the settings.
- **Recommendation:** first. A short window starts over within a day, so its allowance is the most likely to go unused.

### D5. Optional blocks

- **Question:** which optional blocks do you want? (See [`OPTIONAL.md`](OPTIONAL.md).)
- **Recommendation:** the human view and the change history; the rest when the user has a reason for it.

## Core

### U1. Read the usage

#### U1.1 What a reading holds

- **Given** provider A has a 5-hour window 40% spent that resets at 15:00 and a weekly window 70% spent that resets Thursday at 02:00,
- **when** A is read at 12:00,
- **then** the reading lists both windows with their share spent and reset time, says it was read at 12:00, and is live.

#### U1.2 Three ways to ask

Usage can be asked for in three ways: **known** (no provider is asked), **usual** (a provider whose reading is not live is read first), and **fresh** ([U1.5](#u15-a-fresh-reading-on-demand)). Routing asks the usual way. Whether the software also reads on its own schedule is free; if it does, the same gaps and waits hold.

- **Given** A's reading is 20 minutes old and A has not asked to wait,
- **when** a caller asks who should do work,
- **then** A is read before routing answers. If that read fails, routing treats A as [U1.7](#u17-when-a-read-fails) says for that failure.
- **And** the shortest gap counts from any read of A, good or failed: a provider whose last read failed less than a minute ago is not read again, and routing treats it as U1.7 says. A request that arrives while a read of A is under way waits for that read instead of starting another. Providers are read side by side, so a caller waits at most one read limit.

#### U1.3 A recent reading is reused

- **Given** A was read 10 minutes ago,
- **when** anyone asks for A's usage the usual way,
- **then** A is not asked again, and the reading is returned as live.
- **Why:** asking a provider on every request wastes its rate limits.

#### U1.4 A reading turns old

- **Given** A's last good read was 15 minutes ago,
- **when** anyone asks what is known,
- **then** A's reading is returned as old, with its age, and no provider is asked.

#### U1.5 A fresh reading on demand

- **Given** A was read 3 minutes ago,
- **when** someone asks for a fresh reading,
- **then** A is read again.
- **And** had A been read 30 seconds ago, it would not be read again, and that reading would be returned.

#### U1.6 The provider asks to wait

- **Given** A's last good read was at 11:40, and A answers at 12:00 that it should not be asked again for 10 minutes,
- **when** anyone asks for a fresh reading of A at 12:05,
- **then** A is not read, and the 11:40 reading is returned as old. At 12:10 A may be read again.
- **And** when A asks to wait without saying how long, it is not read again for 15 minutes. A wait holds over every way of asking, a fresh one included.

#### U1.7 When a read fails

- **Given** A's last good read was at 11:40, and the read at 12:00 ends as the first column says,
- **when** anyone asks for A's usage, or a caller asks who should do work,
- **then** the result is as the row says. B and C are not affected ([C3](#c3-one-provider-never-stops-another)).

| The read at 12:00 | A's reading | A's agents | The answer says |
|---|---|---|---|
| Failed, did not finish within 90 seconds, or returned something that is not a usage report | The 11:40 one, old | Routed on it | Why the read failed, and the reading's age |
| A refused the login, or the login is out of date and the provider's tool could not renew it | The 11:40 one, old | Routed on it | That the login needs fixing, what the user can do, and the reading's age |
| There is no login for A, or A says the account has no plan | Dropped: unknown | Skipped | Why, and the age of the reading dropped |
| A asked to wait | The 11:40 one, old | Routed on it | Until when A asked to wait, and the reading's age |
| A good read that lists no window at all | Live, with no windows | Skipped: no window to spend | That the plan reports no windows, as of that read |
| No good read ever | Unknown | Skipped | Why the reads fail |

- **Why:** a refused login leaves the plan intact, so its last reading is still the best guess. With no login or no plan, a kept reading would look usable again once its windows reset.
- **And** each reason is said as itself (a login out of date, the provider's tool not found, a renewal that did not finish, a read that timed out), and stays until a good read of A replaces it. Answers that are not good reads never make one of A's windows gone ([U6.4](#u64-a-window-that-is-gone)).

#### U1.8 What a window may lack

- **Given** A reports a window without a reset time, and another without its length,
- **when** A is read,
- **then** both are kept: the first with its reset unknown, the second with its length unknown. When A does not give a length, the user may set it ([D3](#d3-roles-and-agents)), or accept there that it is taken from the window's name, such as "5h" or "weekly"; when A gives it, A's wins.

#### U1.9 Usage entered by hand

- **Given** the user chose to enter provider A's usage by hand, and at 09:00 enters A's weekly window as 40% spent, resetting Thursday at 02:00,
- **when** anyone asks for A's usage at 09:10, and again at 10:00,
- **then** at 09:10 the reading is live and says it was entered by hand; at 10:00 it is old, with its age, and routing uses it ([U3](#u3-decide-who-gets-the-work)). A is never read. A reset that passes rolls the window to 0% ([U3.4](#u34-a-reset-that-has-passed)), and a report from an agent ([U5](#u5-an-agent-hit-the-limit)) holds as for any provider. The user may enter a new reading at any time.

### U2. Agents, roles and settings

#### U2.1 An agent spends what its windows share

- **Given** agent X spends provider A's "model weekly" window, which is part of A's general weekly window; "model weekly" is 30% spent and the general weekly is 100% spent,
- **when** a caller asks who should do work that X can play,
- **then** X is skipped because the general weekly window is spent.

#### U2.2 An effort the model does not offer

- **Given** agent X is set to effort "max", and A's model list says X's model offers only "low", "medium" and "high",
- **when** routing considers X,
- **then** X is skipped, and the reason names the effort that is not offered.
- **And** when the model list says nothing about the efforts of X's model, or A has no model list, X is not skipped for its effort. A model the list does not have at all is [U6.2](#u62-a-retired-model).

#### U2.3 An unknown role is refused

- **Given** the roles are "coding-light", "coding-medium" and "review",
- **when** a caller asks who should do work for "backend",
- **then** the request is refused, and the answer lists the known roles. Nothing is kept from it, and no provider or model list is read.
- **Why:** an empty answer would read as "nobody has room".

#### U2.4 No role: every agent

- **Given** a caller asks who should do work without naming a role,
- **when** routing answers,
- **then** it considers every agent, including agents with no role.

#### U2.5 Settings with a mistake

A mistake is: an agent playing a role that does not exist; a role listed twice; an agent naming a provider or tool that does not exist; a share outside 0% to 100%; or removing a role an agent still plays.

- **Given** the settings have one of these mistakes,
- **when** anyone asks for usage or for who should do work,
- **then** usage is read and shown as usual; routing is refused with a message that names the mistake and where the settings are; no model list is read, and nothing is marked retired; and the software never repairs or overwrites the settings.
- **And** a change that would make one of these mistakes is refused, naming it.
- **And** when the settings cannot be read at all, usage and routing are both refused, with a message saying so and where they are.

#### U2.6 Settings change without a screen

- **Given** any optional blocks, or none,
- **when** the user or a caller changes a setting the core names (a provider, an agent, a role, a window's length, how a tool takes the model and the effort, a short-window limit, replacing or forgetting a gone window),
- **then** the change is applied ([C2](#c2-a-change-never-silently-overwrites-another)), in a way the builder chooses, with no rebuild.

#### U2.7 No settings yet

- **Given** the decisions were never finished, so there are no settings,
- **when** anyone asks for usage or for who should do work,
- **then** both are refused with a message saying the setup is not finished, and no model list is read.

### U3. Decide who gets the work

#### The request and the answer

A request may name a role, things to leave out (a provider, a model, a tool), how many agents it wants (one unless it says more), and whether they must come from different providers. The answer lists the agents with room in rank order, cut to that number, each with its provider, model, effort, what to give its tool ([U4](#u4-answer-the-agent)), its score and the window that limits it, followed by every agent skipped with its reason. When it lists fewer agents than asked, it says how many are missing.

#### The rank

- **A long window's score** is what is left of its usable share over the share of the window still to run: `(usable − spent) / (usable × time left ÷ window length)`. Usable is 100% in the core ([O4](OPTIONAL.md#o4-reserve) changes it). A window whose reset is unknown has its whole length still to run. A score of 1 is exactly on pace; above 1, the allowance is ahead of its pace and likely to go unused.
- **An agent's score** is the lowest score among the long windows it spends, the windows they are part of included. That window is the one that limits it. Short windows are never scored: they only skip an agent at their limit ([U3.2](#u32-a-short-window-nearly-full-takes-no-new-work)).
- **Agents with room are listed from the highest score down.** An agent with no long window ranks as [D4](#d4-agents-that-spend-only-short-windows) says. Equal scores keep the order of the agents in the settings.
- **At or after a window's reset** it starts a new cycle: 0% spent, with its next reset the first one still ahead, counting whole window lengths from the one that passed ([U3.4](#u34-a-reset-that-has-passed)). So its time left is never 0.
- **Changes from optional blocks:** a reserve changes usable ([O4](OPTIONAL.md#o4-reserve)), escalation fills a shortfall from another role ([O5](OPTIONAL.md#o5-role-escalation)), and paid overage may add agents after all others ([O7](OPTIONAL.md#o7-paid-overage)). [`OPTIONAL.md`](OPTIONAL.md) says how they combine.

#### U3.1 The allowance most likely to go unused comes first

- **Given** provider A's weekly window is 60% spent with 3.5 of its 7 days left, and provider B's weekly window is 30% spent with 2 of its 7 days left, and both have an agent for the role,
- **when** a caller asks for two agents for that role,
- **then** B's agent comes first, with a score of 2.45, and A's follows, with 0.8.

#### U3.2 A short window nearly full takes no new work

- **Given** provider A's 5-hour window is 96% spent, with the default short-window limit of 95%,
- **when** a caller asks who should do work that A's agents can play,
- **then** A's agents are skipped, and the reason names the 5-hour window. At exactly 95% they are skipped too.
- **Why:** work started that close to the limit is likely to be cut off midway.

#### U3.3 A spent window

- **Given** A and B both have an agent for "coding, medium effort"; A's 5-hour window is 100% spent until 15:00; B's agent has room,
- **when** at 14:10 a caller asks who should do work for that role,
- **then** the answer lists B's agent, and says A's was skipped because its 5-hour window is spent until 15:00.
- **And** a long window whose score is 0 or less is spent the same way.

#### U3.4 A reset that has passed

- **Given** A's last reading says its 5-hour window is 100% spent and resets at 15:00, and it is now 15:10 with no newer reading,
- **when** routing considers A's agents,
- **then** that window counts as 0% spent, in a new cycle that resets at 20:00, the first 5-hour mark after 15:00 still ahead, until a reading says otherwise.

#### U3.5 What routing cannot judge is skipped

- **Given** A's reading is unknown, or one of the windows an agent spends has no known length,
- **when** routing considers that agent,
- **then** it is skipped, with the reason.
- **And** an old reading is not a reason to skip: routing uses it, as the best that is known.

#### U3.6 The tightest window limits the agent

- **Given** agent X spends A's weekly window, 60% spent with 3.5 of 7 days left (score 0.8), and A's monthly window, 20% spent with 15 of 30 days left (score 1.6), and A's 5-hour window, 20% spent,
- **when** routing ranks X,
- **then** X's score is 0.8, and the answer names the weekly window as the one that limits X.

#### U3.7 A window the reading does not show

- **Given** agent X spends A's "model weekly" window, and A's latest reading lists A's other windows but not this one,
- **when** routing considers X,
- **then** that window counts as not started (0% spent, its whole length to run) until it is gone ([U6.4](#u64-a-window-that-is-gone)). If it is part of another window, X still spends that one.
- **And** a window no read has ever shown, and whose length the user did not set, has no known length, so X is skipped as [U3.5](#u35-what-routing-cannot-judge-is-skipped) says.

#### U3.8 The provider says the account is out of credits

- **Given** A's windows are below 100%, but A reports that the account is out of credits,
- **when** routing considers A's agents,
- **then** they are skipped, and the reason says A is out of credits. A window at 95% or 100% is never read as "out of credits" by itself.

#### U3.9 Leaving someone out

- **Given** the agent asking wrote the work and wants a review from someone else,
- **when** it asks for a reviewer and leaves out its own model, or its provider, or its tool,
- **then** every agent that matches what was left out is skipped as excluded.
- **And** a value that matches nothing is pointed out, so a typo does not go unnoticed, and the rest of the request goes on.

#### U3.10 Several from different providers

- **Given** a role has five agents with room, three from provider A, one from B and one from C,
- **when** a caller asks for three from different providers,
- **then** it gets the best-ranked agent of each of A, B and C.

#### U3.11 Fewer than asked

- **Given** only two agents for a role have room,
- **when** a caller asks for three,
- **then** it gets the two, and the answer says one is missing.
- **And** the same holds when it asks for three from different providers and only two providers have an agent with room.

#### U3.12 Nobody has room

- **Given** a role has two agents, and both are skipped,
- **when** a caller asks who should do work for that role,
- **then** the answer lists no agent, says none has room, and gives each skipped agent with its reason. It is an answer, not a refusal.

#### U3.13 Equal scores

- **Given** agents X and Y play a role, X listed before Y in the settings, and both have a score of 1.2,
- **when** a caller asks for one agent for that role,
- **then** the answer is X.

#### U3.14 An agent that spends only short windows

- **Given** agent X spends only A's 5-hour window, 30% spent, and agent Y has a score of 1.5,
- **when** routing ranks them,
- **then** X comes before Y when the user answered [D4](#d4-agents-that-spend-only-short-windows) "before", and after Y when they answered "after".

### U4. Answer the agent

#### U4.1 What the answer holds

- **Given** provider A's agent X, model "m-large" at effort "high", run in tool T, comes first,
- **when** the answer is given,
- **then** it names the provider, the model, the effort and the tool, and, where the user's workflow ([D1](#d1-your-agent-workflow)) needs it, what to give tool T so it runs that model at that effort, in the form that workflow takes ([C5](#c5-what-a-tool-is-handed-sets-only-the-model-and-the-effort)).

#### U4.2 Not known how to tell the tool

- **Given** nobody set how tool T takes the model and the effort,
- **when** X is the answer,
- **then** the answer names the model and the effort and says it does not know how to give them to T, instead of guessing.

### U5. An agent hit the limit

A limit report names the provider, and may name the agent, the window and its reset. A report naming a provider, agent or window the settings do not have is refused, naming the known ones.

#### U5.1 One window

- **Given** a reading at 11:00 shows A's 5-hour window at 80%, and at 11:20 an agent running on A gets an "allowance used up" error on that window, which resets at 13:00,
- **when** it reports it,
- **then** routing treats that window as spent until 13:00, and the reason says it was reported at 11:20. A fresh read of A is asked for.

#### U5.2 A whole provider, or a window with no known reset

- **Given** an agent reports that provider A is used up without naming a window,
- **when** it is reported,
- **then** every window of A, those A's agents spend but the last reading did not show included, counts as spent until its own reset. A window whose reset is unknown, or already past, counts as spent for 1 hour.

#### U5.3 When a report stops holding

- **Given** A's 5-hour window was reported spent at 11:20,
- **when** a good read taken at 11:21 shows it at 80%, and another taken at 11:35 shows it at 60%,
- **then** the report still holds after the 11:21 read, and no longer holds after the 11:35 read: a good read taken 10 minutes or more after the report that shows the window below 100% ends it. It also stops holding at the window's reset. A good read that does not show the window leaves the report as it is.
- **Why:** a provider's figure lags behind what agents run into, as the 80% at 11:00 did in U5.1.
- **And** a read taken before the report, even if it arrives later, never clears it. When the report covered several windows, each clears on its own.

### U6. Provider changes that affect routing

#### U6.1 Model lists are not read on every request

- **Given** A's model list was read 3 hours ago,
- **when** a caller asks who should do work,
- **then** the list is not read again. It is read at most once a day unless the user asks, and never twice within the shortest gap. After a failed read it waits 1 hour, unless the user asks. After A asks to wait, it waits as long as A says, or 6 hours when A does not say, even if the user asks.

#### U6.2 A retired model

- **Given** agent X uses model "m-old", and A's latest good model list no longer has it,
- **when** routing considers X,
- **then** X is skipped as retired.

#### U6.3 A model list that looks wrong

- **Given** A's last good model list had 10 models,
- **when** A's next list comes back empty, or with 4 models,
- **then** it is not trusted: it counts as a failed read ([U6.1](#u61-model-lists-are-not-read-on-every-request)), the last good list is kept, marked old, and no agent is marked retired because of it. A list of 6 would be trusted.
- **Why:** a broken answer would otherwise retire every agent of A at once.

#### U6.4 A window that is gone

- **Given** A's "model weekly" window has been missing from every good read of A for 24 hours, over at least 3 good reads,
- **when** routing considers the agents that spend it,
- **then** the window is gone: it no longer blocks anyone. An agent whose only windows are gone is skipped, and the reason says to pick new ones. An agent whose gone window was part of another keeps spending that other one.
- **And** a window that shows up again is no longer gone. A kept reading shown again is not a new good read.

#### U6.5 Forget or replace a gone window

- **Given** "model weekly" is gone, and A now shows "model weekly v2",
- **when** the user replaces the first with the second,
- **then** every agent and setting that named the old window names the new one. Forgetting it instead removes it from every agent and setting.
- **And** a window that good reads still show cannot be forgotten: it would come back at the next read.
