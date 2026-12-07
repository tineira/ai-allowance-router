# Specification

**Version 1.0**, 2026-12-06. See [`CHANGELOG.md`](CHANGELOG.md). Ids never change once published: a case that changes keeps its id and the changelog says how, and the id of a removed case is never reused. Cite the version you built from in your report.

> **Building from this spec?** Do not read the reports under [`builds/`](builds/) until your build works and your own report is written. See [`AGENTS.md`](AGENTS.md).

This file is binding. It names no language, package, library, command or file format: those are the builder's choice.

## How this spec works

Everything here is one of four things:

- **Constraint:** fixed for everyone. No answer of the user and no choice of the builder changes it.
- **Mandatory decision:** the user decides, but the building agent must ask. The spec gives the question, the options, what each implies and a recommendation.
- **Default:** a number the spec sets and the user may change, such as how long a reading stays live. All of them are in [Defaults](#defaults). The cases use the defaults unless they say otherwise.
- **Free:** whatever the spec does not settle is the builder's choice: the language, how things are stored, how the router is asked, how an interface looks.

The **core** is what every build does. The **optional blocks** are chosen by the user ([D5](#d5-optional-blocks)). A chosen block is optional to choose, not to finish: every case in it holds. A block adds behavior and changes no core case, except where it says **Changes the core** and names the case.

### How to read a case

Each case has three parts:

- **Given:** the state of the world, with concrete numbers, times and states.
- **When:** what happens.
- **Then:** the expected result. An implementation passes or fails it, with no interpretation.

When the reason is not obvious, a **Why** line says it, so a builder can keep the intent where the details differ. An **And** line adds a second check to the same case.

The ids say what kind of case it is:

- **C:** a constraint and its cases.
- **D** and **B:** a mandatory decision, and the build-time cases under it. The building agent and the user check B cases together, while building, and record the result in the report. They are not automated tests.
- **U:** a use-time case of the core. Write an executable test for each one.
- **O:** an optional block and its use-time cases. Write an executable test for each one of the blocks the user chose.

Times in the cases are the user's local time.

### Not in this spec

- **The router does not count work it has handed out.** Two requests at the same moment may get the same answer; the next reading corrects it.
- **Builds do not need to talk to each other** or share any format.
- **The size of a piece of work is not weighed.** The role carries it.

## Words

- **Provider:** an AI subscription the user pays for. Two accounts with the same company are two providers.
- **Window:** one allowance of a provider that runs out and resets on its own clock, such as "5 hours" or "weekly". A provider has one or more.
- **Short window:** a window of a day or less. **Long window:** longer than a day.
- **Spent:** the share of a window already used, from 0% to 100%.
- **Reset:** the moment a window starts over at 0%.
- **Part of:** a window that spends the same allowance as another one on the same clock, such as a weekly limit for one model inside the provider's general weekly limit. Spending it spends the other one too.
- **Read:** one attempt to learn a provider's windows. A **good read** returns a usage report.
- **Reading:** what is known of a provider's windows, and when it was learned. It is **live** for the live period after a good read ([Defaults](#defaults)), then **old**, with its age. It is **unknown** when there is none.
- **Tool:** the program an agent runs in, which the user's workflow starts.
- **Agent:** a provider's model at an effort level, run in a given tool. It plays one or more roles and spends one or more windows.
- **Role:** a kind of work, such as "coding, medium effort" or "security review". The user names the roles.
- **Model list:** the models a provider offers, and the efforts of each when the provider says so.
- **Settings:** what the user chose: providers, agents, roles, how each tool takes the model and the effort, and the limits and defaults the user changed.
- **Room:** what a window has left that may still be planned.
- **Pace:** how much of a long window should be spent by now if it were used evenly until its reset.
- **Score:** how far ahead of its pace an agent's allowance is ([the rank](#the-rank)).
- **Who made a change:** a person or an agent, and which one. How the software knows is free, but where [D6](#d6-who-may-spend-beyond-the-plan) says only a person may, an agent can never pass as one.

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
| Change history keeps at least | the last 50 changes | [O3.4](#o34-how-much-is-kept) |
| A reset mark starts watching above, and ends at or below | 10%, 5% | [O6.3](#o63-the-mark-ends-by-itself) |
| Routing log entries are kept for | 90 days | [O10.3](#o103-how-long-it-is-kept) |

## Constraints

These hold at both moments, in the core and in every block.

### C1. A credential is never shown

A password, key, token or session never appears in anything the software or the building agent shows, prints, logs, answers or saves outside the place the user keeps it. When an answer would reveal one, the whole value it is in is withheld, or the whole answer when cutting part of it could change what it means, and the answer says so. A provider's answer that carries a credential, such as inside a model name, is not a good read.

#### C1.1 A credential planted in a provider's answer

- **Given** a test provider A whose key is set to a made-up value, and whose model list carries that value inside a model name,
- **when** usage, routing and every log are produced,
- **then** the made-up value appears in none of them, the model list counts as a failed read, and the answer says a value was withheld.

### C2. A change never silently overwrites another

A change to the settings touches only what it changes and is applied to the settings as they are when it is saved. A change worked out on a copy of the settings that has changed since, such as an editor opened before someone else saved, is refused, says why, and can be made again on top.

#### C2.1 Two changes at the same moment

- **Given** one agent changes provider A's short-window limit while another agent adds a role, at the same moment,
- **when** both are saved,
- **then** both changes hold.

#### C2.2 Someone else saved first

- **Given** a person took a copy of the settings at 10:00 to change it, and an agent changed the settings at 10:05,
- **when** the person saves at 10:10,
- **then** the save is refused because the settings changed, and the person can take the new ones and make the change again.

### C3. One provider never stops another

When one provider cannot be read, or one of its credentials cannot be found, the others are read and routed as usual.

#### C3.1 The others go on

- **Given** reading provider A has failed since 11:00, and B and C read fine,
- **when** an agent asks who should do work at 12:00,
- **then** B and C are routed as usual, and A is treated as [U1.7](#u17-when-a-read-fails) says.

### C4. Spending beyond the plan follows the user's answer

Whatever lets work spend more than the plan allows (releasing a reserve, marking a reset, paid overage) can be turned on only by whom the user chose for it in [D6](#d6-who-may-spend-beyond-the-plan).

#### C4.1 Only whom the user chose

- **Given** the user answered D6 with "only a person" for releasing the reserve,
- **when** an agent tries to release provider A's reserve,
- **then** it is refused, and the reason says only a person may.

### C5. Reading the usage leaves the user's things alone

A read never writes the user's logins or any file of the provider's tools, and never looks through the user's sessions, conversations or history. It may ask the provider's own tool to do what that tool does in its ordinary use, such as renewing its own login, when the user accepted that way in [D2](#d2-providers). It spends none of the provider's allowance, unless the user accepted a way that does ([B5](#b5-a-way-to-read-that-spends-allowance)).

#### C5.1 Ten reads change nothing

- **Given** provider A is read with a way that spends nothing and needs no renewal,
- **when** A is read 10 times,
- **then** the user's logins and the files of A's tools are as they were before, the sessions and history were not opened, and A's allowance is unchanged by the reads.

## Mandatory decisions

The building agent asks these in the order below. The answers belong to the user: they are kept with the user, outside this repository, by decision id and with the spec version, so a rebuild reuses them ([B8](#b8-a-rebuild-reuses-the-answers)).

### D1. Your agent workflow

- **Asked first.** The router fits into the way the user already works with agents, not the other way round.
- **Questions:** How do your agents start work today, and who picks their model? Who will ask the router: an orchestrating agent, a script, or you? Which roles or kinds of work do you already name? Where do your agents report when they hit a limit?
- **Then:** the build answers ([U4](#u4-answer-the-agent)) and takes reports ([U5](#u5-an-agent-hit-the-limit)) where and how that workflow expects.
- **Recommendation:** change the build until it fits the workflow completely.

#### B1. The build fits the workflow the user already has

- **Given** an orchestrating agent starts every piece of work for roles named "light", "heavy" and "review", and passes each agent its model through a launch line it builds itself,
- **when** the agent builds the router,
- **then** "light", "heavy" and "review" become the roles of [D3](#d3-roles-and-agents), the orchestrating agent can ask the router for a role and get what to put in its launch line, and an agent that hits a limit can report it from where that workflow already reports trouble.

### D2. Providers

- **Question:** which AI providers do you pay for, and which ones should be routed to?
- **Then, for each one included:** the agent researches how to read its usage and tells the user what kind of way it found before using it. The kinds, from most to least stable: an official, documented way; the provider's own tool reporting it; reading what the provider's tool keeps on the machine; an undocumented way, which may break without notice. A way that spends allowance, or that relies on the provider's tool renewing its own login, is presented as such and used only if the user accepts. For the way it means to use, the agent reads the provider's terms and says whether they allow it, forbid it, say nothing, or could not be found, quoting the line it relies on, with its source and date. The account is the user's, and so is the decision.
- **Recommendation:** include every provider the user pays for; read each one in the most stable way available that spends nothing and that its terms allow.

#### B2. Only the providers the user chose

- **Given** the user pays for providers A, B and C and chose A and B,
- **when** the software is built and used,
- **then** it never asks C for anything, and C appears nowhere until the user adds it.

#### B3. A way to read that needs what the user lacks

- **Given** the only way the agent found to read provider A needs a key the user does not have,
- **when** the agent finishes researching,
- **then** it explains what is missing and what it is for, and asks whether the user prefers to get it, enter A's usage by hand ([U1.9](#u19-usage-entered-by-hand)), or leave A out, and goes on as the user chose.

#### B4. The user picks how a provider is read

- **Given** the agent found two ways to read provider A: an official one that needs a key with read-only rights, and an undocumented one that works with the login already on the machine,
- **when** it presents them,
- **then** it names the kind of each, says the undocumented one may break without notice, quotes what A's terms say about each, recommends the official one, and uses the one the user picks.

#### B5. A way to read that spends allowance

- **Given** a way to read provider A sends A a short prompt, which spends a little of A's allowance each time,
- **when** the agent presents it, whether it is the only way or one of several,
- **then** it says what one read costs, or the most it can cost, and how often the software would read A, and uses it only if the user accepts. When no bound on the cost can be found, it offers to enter A's usage by hand or to leave A out instead.
- **And** once accepted, A is read no more often than the user agreed, and A's reading says that reading it has a cost.

#### B6. The reading matches the provider

- **Given** provider A is set up,
- **when** the agent shows the user the first good read,
- **then** it asks the user to compare it with what A itself shows, and A counts as set up only once the user confirms it matches.
- **Why:** this is the only check that does not depend on how the reading was obtained.

### D3. Roles and agents

- **Questions:** which roles do you use? For each, which agents play it: the provider, the model, the effort and the tool? Which windows does each agent spend, and which windows are part of others? How does each tool take the model and the effort? For a window whose length the provider does not give, how long is it?
- **Recommendation:** start from the roles the workflow already has (D1); with none, from a few roles by effort (light, medium, heavy) and one for review. The user can change all of it later ([U2.6](#u26-settings-change-without-a-screen)).

### D4. Agents that spend only short windows

- **Question:** an agent that spends no long window has no pace to compare, so it has no score. Does it rank before every agent with a score, or after them? Among themselves, such agents keep the order of the settings.
- **Recommendation:** first. A short window starts over within a day, so its allowance is the most likely to go unused.

### D5. Optional blocks

- **Question:** which optional blocks do you want? (See [Optional blocks](#optional-blocks).)
- **Before offering a block that only fits some situations, ask about the situation:** do you work on more than one computer (O4)? Do you expect to add or drop providers often (O11)?
- **Recommendation:** the human view and the change history; the rest when the user has a reason for it.

#### B7. Optional blocks follow the situation

- **Given** the user said they work on one computer,
- **when** the agent asks D5,
- **then** it does not offer shared settings across computers.

### D6. Who may spend beyond the plan

- **Asked only when** a chosen block offers it: releasing the reserve (O5), marking a reset (O6), paid overage (O9).
- **Question, for each one offered:** who may turn it on: only you, or also an agent? Each gets its own answer.
- **Options:** *only a person*: an agent that tries is refused and told why. *A person or an agent*: either may, and the change records which.
- **Recommendation:** only a person for paid overage, which costs money, and for marking a reset. For releasing the reserve, either is reasonable: it only spends what the user set aside, until the next reset.

### D7. What paid overage allows

- **Asked only when** the user chose paid overage (O9).
- **Question:** when paid overage is on for a provider and one of its windows is at 100%, may new work still go there?
- **Options:** *a safety net only*: routing plans as if the allowance ended at 100%, and overage only means work already running is not cut off by the provider. *New work too*: that provider's agents still get new work past 100%, after every agent with room in its allowance.
- **Recommendation:** a safety net only. New work past 100% is paid for, and an agent would choose it without the user seeing the bill.

#### B8. A rebuild reuses the answers

- **Given** the user answered every decision for a build of version 1.0, and version 1.1 adds one new decision,
- **when** an agent builds the software again from 1.1,
- **then** it reuses the earlier answers and asks only the new decision.

## Core

### U1. Read the usage

#### U1.1 What a reading holds

- **Given** provider A has a 5-hour window 40% spent that resets at 15:00 and a weekly window 70% spent that resets Thursday at 02:00,
- **when** A is read at 12:00,
- **then** the reading lists both windows with their share spent and reset time, says it was read at 12:00, and is live.

#### U1.2 Three ways to ask

Usage can be asked for in three ways: **known** (no provider is asked), **usual** (a provider whose reading is not live is read first), and **fresh** ([U1.5](#u15-a-fresh-reading-on-demand)). Routing asks the usual way. Whether the software also reads on its own schedule is free; if it does, the same gaps and waits hold.

- **Given** A's reading is 20 minutes old and A has not asked to wait,
- **when** an agent asks who should do work,
- **then** A is read before routing answers. If that read fails, routing treats A as [U1.7](#u17-when-a-read-fails) says for that failure.
- **And** the shortest gap counts from any read of A, good or failed, and a request that arrives while a read of A is under way waits for that read instead of starting another.

#### U1.3 A recent reading is reused

- **Given** A was read 30 seconds ago,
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

- **Given** A answers at 12:00 that it should not be asked again for 10 minutes,
- **when** anyone asks for a fresh reading of A at 12:05,
- **then** A is not read, and its last reading is returned as old. At 12:10 A may be read again.
- **And** when A asks to wait without saying how long, it is not read again for 15 minutes. A wait holds over every way of asking, a fresh one included.

#### U1.7 When a read fails

- **Given** A's last good read was at 11:40, and the read at 12:00 ends as the first column says,
- **when** anyone asks for A's usage, or an agent asks who should do work,
- **then** the result is as the row says. B and C are not affected ([C3](#c3-one-provider-never-stops-another)).

| The read at 12:00 | A's reading | A's agents | The answer says |
|---|---|---|---|
| Failed, did not finish within 90 seconds, or returned something that is not a usage report | The 11:40 one, old | Routed on it | Why the read failed, and the reading's age |
| A refused the login, or the login is out of date and the provider's tool could not renew it | The 11:40 one, old | Routed on it | That the login needs fixing, and what the user can do |
| There is no login for A, or A says the account has no plan | Dropped: unknown | Skipped | Why |
| A good read with no windows, because the plan has none | Live, with no windows | Skipped: no window to spend | That the plan reports no windows |
| No good read ever | Unknown | Skipped | Why the reads fail |

- **Why:** a refused login leaves the plan intact, so its last reading is still the best guess. With no login or no plan, a kept reading would look usable again once its windows reset.
- **And** each reason is said as itself (a login out of date, the provider's tool not found, a renewal that did not finish, a read that timed out), and stays until a good read of A replaces it. Answers that are not good reads never make one of A's windows gone ([U6.4](#u64-a-window-that-is-gone)).

#### U1.8 What a window may lack

- **Given** A reports a window without a reset time, and another without its length,
- **when** A is read,
- **then** both are kept: the first with its reset unknown, the second with its length unknown. When A does not give a length, the user may set it ([D3](#d3-roles-and-agents)); when A gives it, A's wins.

#### U1.9 Usage entered by hand

- **Given** the user chose to enter provider A's usage by hand, and at 09:00 enters A's weekly window as 40% spent, resetting Thursday at 02:00,
- **when** anyone asks for A's usage at 09:10, and again at 10:00,
- **then** at 09:10 the reading is live and says it was entered by hand; at 10:00 it is old, with its age, and routing uses it ([U3](#u3-decide-who-gets-the-work)). A is never read. A reset that passes rolls the window to 0% ([U3.4](#u34-a-reset-that-has-passed)), and a report from an agent ([U5](#u5-an-agent-hit-the-limit)) holds as for any provider. The user may enter a new reading at any time.

### U2. Agents, roles and settings

#### U2.1 An agent spends what its windows share

- **Given** agent X spends provider A's "model weekly" window, which is part of A's general weekly window; "model weekly" is 30% spent and the general weekly is 100% spent,
- **when** an agent asks who should do work that X can play,
- **then** X is skipped because the general weekly window is spent.

#### U2.2 An effort the model does not offer

- **Given** agent X is set to effort "max", and A's model list says X's model offers only "low", "medium" and "high",
- **when** routing considers X,
- **then** X is skipped, and the reason names the effort that is not offered.
- **And** when the model list says nothing about the efforts of X's model, does not list it, or A has no model list, X is not skipped for its effort.

#### U2.3 An unknown role is refused

- **Given** the roles are "coding-light", "coding-medium" and "review",
- **when** an agent asks who should do work for "backend",
- **then** the request is refused, and the answer lists the known roles. Nothing is kept from it, and no provider or model list is read.
- **Why:** an empty answer would read as "nobody has room".

#### U2.4 No role: every agent

- **Given** an agent asks who should do work without naming a role,
- **when** routing answers,
- **then** it considers every agent, including agents with no role.

#### U2.5 Settings with a mistake

- **Given** the settings have a mistake, such as an agent playing a role that does not exist, or cannot be read at all,
- **when** anyone asks for usage or for who should do work,
- **then** usage is read and shown as usual; routing is refused with a message that names the mistake, or says the settings cannot be read, and where they are; no model list is read, and nothing is marked retired; and the software never repairs or overwrites the settings.

#### U2.6 Settings change without a screen

- **Given** no optional block is chosen,
- **when** the user or an agent changes something the core names (a window's length, how a tool takes the model and the effort, a short-window limit, replacing or forgetting a gone window),
- **then** the change is applied ([C2](#c2-a-change-never-silently-overwrites-another)), in a way the builder chooses, with no rebuild.

#### U2.7 No settings yet

- **Given** the decisions were never finished, so there are no settings,
- **when** anyone asks for usage or for who should do work,
- **then** both are refused with a message saying the setup is not finished, and no model list is read.

### U3. Decide who gets the work

#### The request and the answer

A request may name a role, things to leave out (a provider, a model, a tool), how many agents it wants (one unless it says more), and whether they must come from different providers. The answer lists the agents with room in rank order, cut to that number, each with its provider, model, effort, what to give its tool ([U4](#u4-answer-the-agent)), its score and the window that limits it, followed by every agent skipped with its reason. When it lists fewer agents than asked, it says how many are missing.

#### The rank

- **A long window's score** is what is left of its usable share over the share of the window still to run: `(usable − spent) / (usable × time left ÷ window length)`. Usable is 100% in the core ([O5](#o5-reserve) changes it). A window whose reset is unknown has its whole length still to run. A score of 1 is exactly on pace; above 1, the allowance is ahead of its pace and likely to go unused.
- **An agent's score** is the lowest score among the long windows it spends, the windows they are part of included. That window is the one that limits it. Short windows are never scored: they only skip an agent at their limit ([U3.2](#u32-a-short-window-nearly-full-takes-no-new-work)).
- **Agents with room are listed from the highest score down.** An agent with no long window ranks as [D4](#d4-agents-that-spend-only-short-windows) says. Equal scores keep the order of the agents in the settings.
- **Changes from optional blocks:** a reserve changes usable ([O5](#o5-reserve)); a provider marked with a reset goes first ([O6](#o6-reset-available)); escalation fills a shortfall from another role ([O7](#o7-role-escalation)); paid overage may add agents after all others ([O9](#o9-paid-overage)).

#### U3.1 The allowance most likely to go unused comes first

- **Given** provider A's weekly window is 60% spent with 3.5 of its 7 days left, and provider B's weekly window is 30% spent with 2 of its 7 days left, and both have an agent for the role,
- **when** an agent asks who should do work for that role,
- **then** B's agent comes first, with a score of 2.45, and A's follows, with 0.8.

#### U3.2 A short window nearly full takes no new work

- **Given** provider A's 5-hour window is 96% spent, with the default short-window limit of 95%,
- **when** an agent asks who should do work that A's agents can play,
- **then** A's agents are skipped, and the reason names the 5-hour window. At exactly 95% they are skipped too.
- **Why:** work started that close to the limit is likely to be cut off midway.

#### U3.3 A spent window

- **Given** A and B both have an agent for "coding, medium effort"; A's 5-hour window is 100% spent until 15:00; B's agent has room,
- **when** at 14:10 an agent asks who should do work for that role,
- **then** the answer lists B's agent, and says A's was skipped because its 5-hour window is spent until 15:00.
- **And** a long window whose score is 0 or less is spent the same way.

#### U3.4 A reset that has passed

- **Given** A's last reading says its 5-hour window is 100% spent and resets at 15:00, and it is now 15:10 with no newer reading,
- **when** routing considers A's agents,
- **then** that window counts as 0% spent, with its whole length to run until the next reading says otherwise.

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

- **Given** agent X spends A's "model weekly" window, and A's latest reading does not list it,
- **when** routing considers X,
- **then** that window counts as not started (0% spent, its whole length to run) until it is gone ([U6.4](#u64-a-window-that-is-gone)). If it is part of another window, X still spends that one.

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
- **when** an agent asks for three from different providers,
- **then** it gets the best-ranked agent of each of A, B and C.

#### U3.11 Fewer than asked

- **Given** only two agents for a role have room,
- **when** an agent asks for three,
- **then** it gets the two, and the answer says one is missing.
- **And** the same holds when it asks for three from different providers and only two providers have an agent with room.

#### U3.12 Nobody has room

- **Given** a role has two agents, and both are skipped,
- **when** an agent asks who should do work for that role,
- **then** the answer lists no agent, says none has room, and gives each skipped agent with its reason. It is an answer, not a refusal.

#### U3.13 Equal scores

- **Given** agents X and Y play a role, X listed before Y in the settings, and both have a score of 1.2,
- **when** routing ranks them,
- **then** X comes first.

#### U3.14 An agent that spends only short windows

- **Given** agent X spends only A's 5-hour window, 30% spent, and agent Y has a score of 1.5,
- **when** routing ranks them,
- **then** X comes before Y when the user answered [D4](#d4-agents-that-spend-only-short-windows) "before", and after Y when they answered "after".

### U4. Answer the agent

#### U4.1 What the answer holds

- **Given** provider A's agent X, model "m-large" at effort "high", run in tool T, comes first,
- **when** the answer is given,
- **then** it names the provider, the model, the effort and the tool, and, where the user's workflow ([D1](#d1-your-agent-workflow)) needs it, what to give tool T so it runs that model at that effort, as separate values, never as one line for a command shell to read.

#### U4.2 How a tool takes them is a setting

- **Given** tool T changes how it takes the effort,
- **when** the user, or an agent, updates how T takes the model and the effort,
- **then** the next answers use the new form, with no rebuild.

#### U4.3 Not known how to tell the tool

- **Given** nobody set how tool T takes the model and the effort,
- **when** X is the answer,
- **then** the answer names the model and the effort and says it does not know how to give them to T, instead of guessing.

#### U4.4 Only the model and the effort

- **Given** an agent gets an answer for tool T,
- **when** it reads what to give T,
- **then** it finds only what sets the model and the effort. The answer never carries anything that changes T's permissions or skips T's own approvals: the rest of the launch belongs to whoever launches it.

#### U4.5 A model name that is unsafe to pass on

- **Given** agent X's model name starts with a dash, or holds anything other than letters, digits and the signs `.` `_` `-` `/` `:`,
- **when** routing considers X,
- **then** X is skipped, and the reason says its model name is unsafe to pass to a tool.

### U5. An agent hit the limit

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
- **then** the report still holds after the 11:21 read, and no longer holds after the 11:35 read. It also stops holding at the window's reset.
- **Why:** a provider's figure lags behind what agents run into, as the 80% at 11:00 did in U5.1.
- **And** a read taken before the report, even if it arrives later, never clears it. When the report covered several windows, each clears on its own.

### U6. Provider changes that affect routing

#### U6.1 Model lists are not read on every request

- **Given** A's model list was read 3 hours ago,
- **when** an agent asks who should do work,
- **then** the list is not read again. It is read at most once a day unless the user asks, and never twice within the shortest gap. After a failed read it waits 1 hour, unless the user asks. After A asks to wait, it waits as long as A says, or 6 hours when A does not say, even if the user asks.

#### U6.2 A retired model

- **Given** agent X uses model "m-old", and A's latest good model list no longer has it,
- **when** routing considers X,
- **then** X is skipped as retired.

#### U6.3 A model list that looks wrong

- **Given** A's last good model list had 10 models,
- **when** A's next list comes back empty, or with 4 models,
- **then** it is not trusted: the last good list is kept, marked old, and no agent is marked retired because of it. A list of 6 would be trusted.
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

## Optional blocks

The user picks these at build time ([D5](#d5-optional-blocks)).

| Block | What it adds | Needs |
|---|---|---|
| [O1. Human view](#o1-human-view) | A person sees each provider's windows against their pace, and what is old or cannot be read | |
| [O2. Settings editor for humans](#o2-settings-editor-for-humans) | A person changes the settings and sets provider keys | |
| [O3. Change history](#o3-change-history) | Every change keeps who, why and the version before; any version can be brought back | |
| [O4. Settings shared across computers](#o4-settings-shared-across-computers) | Every computer that chooses a shared place uses the same settings | O3 |
| [O5. Reserve](#o5-reserve) | A share of each long window that routing never plans, and releasing it until the next reset | |
| [O6. Reset available](#o6-reset-available) | A provider with a reset to use goes first until its allowance is spent | |
| [O7. Role escalation](#o7-role-escalation) | When a role has no room, routing asks the next role in a chain the user sets | |
| [O8. Turn a provider off](#o8-turn-a-provider-off) | A provider is left out of everything without forgetting how it was set up | |
| [O9. Paid overage](#o9-paid-overage) | A provider whose plan bills usage past its allowance may be relied on past 100% | |
| [O10. Routing log](#o10-routing-log) | A record of what routing answered and why | |
| [O11. Providers added after the build](#o11-providers-added-after-the-build) | Add or remove a provider whose way of reading was not built in, with no rebuild | |
| [O12. Provider news](#o12-provider-news) | New models and new windows are announced until the user deals with them | |

### O1. Human view

#### O1.1 Each window against its pace

- **Given** provider A's weekly window is 60% spent, and 3.5 of its 7 days have run,
- **when** a person looks at A,
- **then** they see the window 60% spent next to a mark at 50%, where an even pace would stand now.

#### O1.2 Looking never reads a provider

- **Given** the view is open and refreshes what it shows every few minutes,
- **when** it refreshes,
- **then** it shows what is known and reads no provider. A provider is read only when the person asks for a refresh, which is a fresh reading ([U1.5](#u15-a-fresh-reading-on-demand)).
- **Why:** a view that is always open would otherwise spend the providers' rate limits on its own.

#### O1.3 Old and unknown are visible

- **Given** A's reading is 40 minutes old and B cannot be read because its login is out of date,
- **when** a person looks,
- **then** A shows its age, and B shows why it cannot be read ([U1.7](#u17-when-a-read-fails)).

#### O1.4 What the view may change

- **Given** a person is looking at the view,
- **when** they act on it,
- **then** nothing in the settings changes from the view, except what another chosen block lets a person do there and [D6](#d6-who-may-spend-beyond-the-plan) allows, such as releasing a reserve.

### O2. Settings editor for humans

#### O2.1 A mistake is refused, naming it

- **Given** a person sets an agent's role to one that does not exist,
- **when** they save,
- **then** nothing is saved, and the refusal names the setting that is wrong and why. The same holds for removing a role an agent still plays, listing a role twice, an agent naming a provider or tool that does not exist (a removed provider is the exception, [O11.4](#o114-remove-a-provider)), and a share outside 0% to 100%.

#### O2.2 A key is set, never shown again

- **Given** provider A is read with a key,
- **when** a person sets A's key in the editor,
- **then** from then on the editor shows only whether the key is set and where it is kept, never its value. Removing it asks for a confirmation first.
- **And** when the key could come from more than one place, the editor says which is in use; a blank key counts as not set; and when the place a key is kept cannot be read, the key shows as unknown, not as not set.

#### O2.3 Sign-in status per provider

- **Given** A's login is missing on this computer,
- **when** a person opens the editor,
- **then** A shows a warning that says what is missing and how to fix it.

#### O2.4 See the order before saving

- **Given** a person changed which agents play "coding-medium", without saving,
- **when** they ask to see the order for "coding-medium",
- **then** they see the order routing would give now with those changes, each agent's score and the window that limits it, or why it is skipped. Nothing is saved, and no log entry is kept ([O10](#o10-routing-log)).

### O3. Change history

#### O3.1 Who, why and what

- **Given** an agent lowers provider A's short-window limit from 95% to 90% and says why,
- **when** the change is saved,
- **then** the history keeps whether a person or an agent made it, who, the reason, a short description of what changed, and the settings as they were before.
- **And** a change that does not say who makes it and why is refused; an editor may give the reason for the person it acts for. A change that would change nothing keeps no new version.

#### O3.2 Going back

- **Given** the history has changes 1 to 12,
- **when** someone goes back to before change 10,
- **then** the settings are as they were before change 10, and going back is itself a new change, so it can be undone too.

#### O3.3 Going back never spends beyond the plan

- **Given** paid overage ([O9](#o9-paid-overage)) was turned off after change 10, and a reset was marked ([O6](#o6-reset-available)) after change 11,
- **when** someone goes back to before change 10,
- **then** paid overage stays off and the reset stays marked: going back never changes what [D6](#d6-who-may-spend-beyond-the-plan) protects.
- **Why:** an undo meant for an agent's settings must not turn on spending nobody chose again.
- **And** when the current settings cannot be read, going back is refused, because what it must keep cannot be known; the refusal says how to recover.

#### O3.4 How much is kept

- **Given** there have been 80 changes,
- **when** someone looks at the history,
- **then** at least the last 50 are there.

### O4. Settings shared across computers

**Changes the core:** while the shared settings cannot be used, routing runs on a kept copy and every change is refused ([O4.3](#o43-the-shared-settings-cannot-be-used)).

#### O4.1 What is shared and what stays

- **Given** a person chooses a shared place for the settings,
- **when** the change is made,
- **then** the settings and their history are kept there. The readings, the credentials, the reports of used-up windows and a released reserve stay on each computer. Choosing the same place again changes nothing.

#### O4.2 The place already has settings

- **Given** another computer chose the same place first,
- **when** this computer chooses it,
- **then** the person is asked whether to use the settings already there or replace them with this computer's. Replaced settings stay in the history.

#### O4.3 The shared settings cannot be used

- **Given** the shared settings cannot be reached, are damaged, or were written by a newer version of the software,
- **when** an agent asks who should do work,
- **then** routing uses the copy this computer kept at its last good use of them, the answer says so and why, and every change is refused until the shared settings can be used again.
- **Why:** a computer never stops routing because the shared place is offline, and never overwrites settings it cannot read.
- **And** a computer with no copy yet refuses to route and says why, rather than falling back to settings nobody chose.

#### O4.4 Two computers change the settings

- **Given** two computers save changes to the shared settings while one of them cannot reach the shared place,
- **when** the shared place is reached again,
- **then** [C2](#c2-a-change-never-silently-overwrites-another) holds across computers: no change is lost without the person being told, and a change made on a copy that has changed since is refused or set aside for the person to resolve.

#### O4.5 Back to this computer

- **Given** this computer uses the shared settings,
- **when** the person brings them back to this computer,
- **then** this computer keeps the settings as the shared ones are at that moment, and the shared place is left as it is.

### O5. Reserve

**Changes the core:** usable in [the rank](#the-rank) becomes 100% minus the reserve.

#### O5.1 The reserve is never planned

- **Given** provider A has a 20% reserve, and A's weekly window is 80% spent with 3 of its 7 days left,
- **when** routing considers A's agents,
- **then** they are skipped, and the reason names the weekly window: what is left is the reserve. The reserve applies to long windows only; short windows keep their limit.

#### O5.2 A reserve does not lower a provider's rank

- **Given** A has a 20% reserve and its weekly window is 40% spent, B has no reserve and its weekly window is 50% spent, and both windows are halfway through,
- **when** routing ranks them,
- **then** both score exactly 1, and neither ranks below the other because of A's reserve.
- **Why:** pace is measured against what may be planned. With the reserve set aside, A may plan 80%, and halfway through it has spent half of that.

#### O5.3 Releasing the reserve

- **Given** A has a 20% reserve, its weekly window resets Thursday at 02:00 and its monthly window on the 1st, and on Tuesday the reserve is released,
- **when** routing considers A until Thursday at 02:00,
- **then** A's long windows may be planned to 100%, A ranks by its score like any other, and its short windows keep their limit. At Thursday 02:00, the earliest of those resets still ahead, the reserve holds again by itself, with no reading needed.
- **And** the release keeps who made it and when. Releasing again replaces the earlier release, and holding the reserve ends a release at once. When what was released cannot be read, nothing counts as released.

#### O5.4 Nothing to release against

- **Given** none of A's long windows has a known reset,
- **when** someone tries to release A's reserve,
- **then** it is refused, and the reason says to read A first.

### O6. Reset available

**Changes the core:** a marked provider's agents go first in [the rank](#the-rank), and its reserve and short-window limit do not hold it back.

#### O6.1 The marked provider goes first

- **Given** A is marked as having a reset to use; A's agent has a lower score than B's; A's 5-hour window is 97% spent; and A has a 20% reserve,
- **when** an agent asks for two agents,
- **then** A's agent comes first and B's second, and neither A's reserve nor its short-window limit holds A back. A window at 100% still counts as spent, and every other reason to skip still holds, such as an unknown reading, a window reported used up, or an exclusion.
- **Why:** the reset will give A a fresh allowance anyway, so whatever A has left is worth spending now.

#### O6.2 One at a time

- **Given** A is marked,
- **when** B is marked,
- **then** A no longer is.
- **And** marking A again while it is marked changes nothing. With the change history ([O3](#o3-change-history)), marking, clearing and the mark ending by itself each keep an entry, the last with the software as its author.

#### O6.3 The mark ends by itself

- **Given** A was marked, and a good read since then showed its most spent window at 70%,
- **when** a later good read, after the reset, shows that window at 3%,
- **then** the mark ends by itself. It ends at the first good read at 5% or less after one above 10%; a mark on a provider that never goes above 10% stays until someone clears it.
- **And** A's most spent window decides. Old, failed or unknown readings, and other providers' readings, change nothing.

### O7. Role escalation

**Changes the core:** when a role has fewer agents with room than asked, the answer is filled from the next role in the chain.

#### O7.1 The next role fills the gap

- **Given** "coding-light" escalates to "coding-medium", and an agent asks for two agents for "coding-light", which has only one agent with room,
- **when** routing answers,
- **then** the "coding-light" agent comes first, the best "coding-medium" agent follows and says it came from "coding-medium", and the answer lists the roles it asked. The asked role's agents come first even when an escalated agent has a higher score, and a role that already has enough agents with room never escalates. Exclusions and "from different providers" apply across the whole answer.

#### O7.2 No loops

- **Given** a person sets "coding-medium" to escalate to "coding-light", where "coding-light" already escalates to "coding-medium",
- **when** they save,
- **then** the change is refused because the chain would loop. A role with no next role never escalates.

#### O7.3 An agent is listed once

- **Given** an agent plays both "coding-light" and "coding-medium" and was skipped for "coding-light",
- **when** routing escalates to "coding-medium",
- **then** that agent is not listed a second time.

#### O7.4 A role a chain names stays

- **Given** "coding-light" escalates to "coding-medium",
- **when** someone removes "coding-medium",
- **then** it is refused until the chain no longer names it.

### O8. Turn a provider off

**Changes the core:** a provider turned off is skipped, a reason the core does not have.

#### O8.1 Off means left alone

- **Given** provider A is turned off,
- **when** anyone asks for usage, a fresh reading or a model list,
- **then** A is never read, and routing never picks A's agents. Asked about directly, A's last reading is shown and marked off; the human view ([O1](#o1-human-view)) leaves A out, and, when [O12](#o12-provider-news) is chosen, A's news is not announced.

#### O8.2 On again, as it was

- **Given** A was off for a week, with its windows, agents and roles kept,
- **when** A is turned on again,
- **then** every one of them is back as it was, and A is read the usual way before routing uses it.

### O9. Paid overage

Paid overage means A's plan bills usage past its allowance, the provider has that billing on, and the user lets routing rely on it. What it allows is [D7](#d7-what-paid-overage-allows).

**Changes the core**, only when D7 is "new work too": a provider's agents with a spent window may be listed after every agent with room.

#### O9.1 Turning it on

- **Given** provider A's plan bills usage past its allowance,
- **when** whom the user chose in [D6](#d6-who-may-spend-beyond-the-plan) turns paid overage on for A,
- **then** a person confirms it, with a confirmation that names A, before it takes effect, also when an agent turned it on; the change records who turned it on and who confirmed it.

#### O9.2 Past 100%, as a safety net only

- **Given** D7 is "a safety net only", paid overage is on for A, and A's weekly window is 100% spent,
- **when** routing considers A's agents,
- **then** they are skipped, and the reason names the weekly window, as without overage.

#### O9.3 Past 100%, new work too

- **Given** D7 is "new work too", paid overage is on for A, A's weekly window is 100% spent, and B's agent has room,
- **when** an agent asks for two agents that both can play,
- **then** B's agent comes first and A's second; A's agent is not skipped as spent, and the answer says it runs on paid overage.

### O10. Routing log

#### O10.1 Every answer is recorded

- **Given** the routing log is chosen,
- **when** an agent asks who should do work for "review", leaving out provider B,
- **then** the log keeps when it was asked, the role, what was left out, the first agents with their score and the window that limits each, the agents skipped with their reasons, and any reset mark or escalation. It never keeps what to give the tool ([U4](#u4-answer-the-agent)). A refused request ([U2.3](#u23-an-unknown-role-is-refused)) keeps no entry.

#### O10.2 A preview leaves no trace

- **Given** a person looks at the order for a role before saving ([O2.4](#o24-see-the-order-before-saving)),
- **when** the order is shown,
- **then** nothing is added to the log.

#### O10.3 How long it is kept

- **Given** the log has entries from 100 days ago,
- **when** a new entry is added,
- **then** the entries older than 90 days are dropped.

### O11. Providers added after the build

A build made to measure reads only the providers chosen at build time ([D2](#d2-providers)). This block lets the user add or remove a provider later. How a provider is described (a definition, a script, a plugin) is the builder's choice. Every constraint and every core case holds for an added provider as for one built in.

#### O11.1 Add a provider without a rebuild

- **Given** the software was built for providers A and B, and the user adds a description of provider E: how to read its usage, where its credential is kept, and which kind of way it is,
- **when** the user approves it ([O11.2](#o112-nothing-runs-before-the-user-approves)),
- **then** E is read and routed like A and B, with no rebuild. When E's description cannot be loaded, E shows why, and A and B go on.

#### O11.2 Nothing runs before the user approves

- **Given** the user adds a description of provider E that starts a program on the machine, or reads E in an undocumented way,
- **when** it is added,
- **then** the user is shown the kind of way it is ([D2](#d2-providers)), what it will run, and its cost if reading spends allowance ([B5](#b5-a-way-to-read-that-spends-allowance)), and nothing of it runs until the user approves. An approved description that changes asks for approval again.
- **Why:** a description someone else wrote runs with the user's rights and next to the user's credentials.

#### O11.3 A credential is named, never held

- **Given** a description of provider E,
- **when** it is added,
- **then** it names where E's credential is kept and never holds the credential itself. A description that holds one is refused, without showing it ([C1](#c1-a-credential-is-never-shown)).

#### O11.4 Remove a provider

- **Given** agents X and Y and the role "review" use provider E,
- **when** the user removes E,
- **then** E is no longer read or routed, and the user is told which agents and roles used E. X and Y are skipped with the reason that E was removed, until the user changes or removes them. Removing E is not a mistake in the settings ([U2.5](#u25-settings-with-a-mistake)): routing goes on for the rest.

### O12. Provider news

**Announced** means shown where the user's workflow ([D1](#d1-your-agent-workflow)) or the human view shows news, until the user deals with it: makes an agent with a new model or dismisses it, or acknowledges a new window.

#### O12.1 The first look only records

- **Given** A's model list has never been read,
- **when** it is read for the first time,
- **then** every model in it is recorded as known, and none is announced as new.

#### O12.2 A new model

- **Given** A's model list was read yesterday, and today it has a model nobody has seen before, that no agent uses and that the user has not dismissed,
- **when** the list is read,
- **then** the model is announced as new until the user makes an agent with it or dismisses it.
- **And** a model announced as new that leaves A's list and comes back is announced again.

#### O12.3 A new window

- **Given** A's good reads have always shown a 5-hour and a weekly window, and today's also shows a "monthly" window,
- **when** the read arrives,
- **then** "monthly" is announced as a new window until the user acknowledges it.
